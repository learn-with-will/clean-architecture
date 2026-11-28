---
slug: enforcing-the-dependency-rule
title: "Enforcing the Dependency Rule"
topic: code-organization
kind: task
summary: "Make a forbidden import fail the build with a dependency-cruiser rule that also catches type-only imports, and use package exports to hide internals."
goal: "Set up an automated check that fails when the inside imports the outside, and know what package exports can and cannot stop."
requires: [packaging-strategies]
tags: [dependency-rule, dependency-cruiser, ci, package-exports]
related: [packaging-strategies, dependency-rule, tangled-dependencies]
---
## Why you need it

> **Key idea:** a rule that nobody checks **erodes**, one harmless-looking import at a time.

Lesson 12.2 showed how one `import type` line can make the café's core depend on the web. In a code
review, that line looks innocent. Lesson 11.3 used `grep` to check imports by hand, but nobody runs a
manual check on every change. This lesson turns the Dependency Rule into a check that runs on its own
and fails loudly.

## Try it

This lesson installs two packages from npm into the café project from lesson 11.3. Run the commands
in the project folder.

**Step 1. Install dependency-cruiser.** **dependency-cruiser** is an open-source tool that reads your
imports and checks them against rules you write. To read `.ts` files it needs the `typescript` package
in the same project:

```bash
npm install --save-dev dependency-cruiser typescript@5.9
```

The version matters. When this lesson was written, npm's newest TypeScript was 7.0.2, and
dependency-cruiser 18.9.0 (`npx depcruise --info`) listed the TypeScript versions it supports as
`>=2.0.0 <7.0.0||>=7.1.0 <8.0.0`. With 7.0.2 it silently found **0 modules** and reported no problems.
Run `npx depcruise --info` yourself and check that `.ts` shows a ✔.

**Step 2. Write the rule.** Create `.dependency-cruiser.json` in the project folder:

```json
{
  "forbidden": [
    {
      "name": "orders-stays-inside",
      "comment": "Entities and use cases may not import adapters, main or tools (the Dependency Rule).",
      "severity": "error",
      "from": { "path": "^src/orders/" },
      "to": { "pathNot": "^src/orders/" }
    }
  ],
  "options": {
    "tsPreCompilationDeps": true
  }
}
```

The rule says: any dependency *from* a file under `src/orders/` *to* anything outside `src/orders/` is
an error. That includes Node's own modules such as `node:sqlite`, which is exactly what you want for
the inside.

`tsPreCompilationDeps` matters too. By default dependency-cruiser looks at the code as it would be
*after* TypeScript compiles it, and compiling removes type-only imports and unused ones. Without this
option, `import type { HttpViewModel } from '../web/...'` slips through, and lesson 5.1 showed that a
type import is still a dependency.

**Step 3. Run it on the clean café.**

```bash
npx depcruise src --config .dependency-cruiser.json
```

```text
✔ no dependency violations found (23 modules, 52 dependencies cruised)
```

**Step 4. Break the rule on purpose.** Add these two lines to the imports of
`src/orders/place-order.ts`:

```typescript
// src/orders/place-order.ts (two added lines)
import type { HttpViewModel } from '../web/json-presenters.ts';
import { DatabaseSync } from 'node:sqlite';
```

Run the same command again:

```text
  error orders-stays-inside: src/orders/place-order.ts → src/web/json-presenters.ts
  error orders-stays-inside: src/orders/place-order.ts → node:sqlite

x 2 dependency violations (2 errors, 0 warnings). 23 modules, 54 dependencies cruised.
```

The command now exits with code 2 instead of 0. Remove the two lines again.

**Step 5. Run it on every change.** Any non-zero exit code fails a CI job, so add the same command
as a step in your CI workflow, next to `node --test`. From then on a pull request that breaks the
Dependency Rule cannot be merged without someone noticing.

## Package exports

> **Key idea:** a package's `exports` field hides **files**, not **dependencies**.

If the café splits into npm workspace packages (one folder per package, linked by npm), the core can
declare what it makes public in its `package.json`:

```json
{
  "name": "@cafe/orders",
  "type": "module",
  "exports": { ".": "./index.ts" }
}
```

Now `import { Money } from '@cafe/orders'` works, but reaching into the package fails (folder paths
shortened):

```text
Error [ERR_PACKAGE_PATH_NOT_EXPORTED]: Package subpath './money.ts' is not defined by "exports" in
...\ws\node_modules\@cafe\orders\package.json imported from ...\ws\packages\app\deep.ts
```

That is the package-by-component protection from lesson 13.2: internals stay internal.

But `exports` does **not** stop the *direction* of dependencies. In a test workspace, `@cafe/orders`
declared no dependency on `@cafe/app`, yet `import '@cafe/app/ok.ts'` from inside it still worked,
because npm links every workspace package into the shared `node_modules` folder. So use `exports` to
hide internals, and a rule like the one above to enforce direction.

> **You might think:** splitting into packages enforces the Dependency Rule by itself.
>
> **Actually:** with npm workspaces, any package can still import any other. Only a **check** enforces
> direction.

## Common mistakes

- **A check that finds nothing.** "0 modules cruised" means the tool is not reading your files. Check
  `--info` before trusting a green result.
- **Leaving out type-only imports.** Without `tsPreCompilationDeps`, the most common sneaky import goes
  unnoticed.
- **Rules only for the inside.** Add rules as the system grows: for example, `web/` must not import
  `db/` directly.

## Recap

- A dependency-cruiser rule can turn the Dependency Rule into a failing build.
- It needs a supported `typescript` package to read `.ts` files; check with `npx depcruise --info`.
- `tsPreCompilationDeps: true` makes type-only imports count.
- Package `exports` hide internal files but do not stop imports between workspace packages.

**You now know how to make the rule stick.** Next, chapter 14 looks at boundaries beyond folders:
packages, processes and services.
