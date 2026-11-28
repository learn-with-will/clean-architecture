---
slug: tangled-dependencies
title: "Tangled dependencies"
topic: dependency-rule
kind: troubleshoot
summary: "A test of a simple sum fails with a database error. Trace the failure to a business rule that imports the database, and untangle it."
goal: "Trace a failure in business-rule code to an outward dependency, and remove it by moving or inverting the call."
requires: [flow-of-control]
tags: [dependency-rule, debugging, testing, imports]
related: [flow-of-control, dependencies, testing-through-the-boundary]
---
## What you see

> **Key idea:** a test that only adds numbers **fails** with a database error.

The café's accountant wants proof that totals are right, so a developer writes the smallest test
possible for `orderTotal()` from lesson 2.1:

```typescript
// test/totals.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { orderTotal } from '../src/totals.ts';

test('adds up two lattes and a croissant', () => {
  assert.equal(orderTotal(['latte', 'latte', 'croissant']), 1200);
});
```

Running `node --test "**/*.test.ts"` on a fresh copy of the project fails before the test even runs
(output shortened):

```text
const db = new DatabaseSync('data/cafe.db');
           ^

Error: unable to open database file
  ...
  code: 'ERR_SQLITE_ERROR',
✖ test\totals.test.ts
ℹ pass 0
ℹ fail 1
```

On the developer's own computer, where a `data` folder exists, the same test passes, and quietly adds
a row to the real database every time it runs. Neither outcome makes sense for a test of addition.

## Why it happens

> **Key idea:** a business-rule file **imports** a tool, so loading the rule loads the tool.

The error points at `db.ts`, a file the test never mentions. Follow the imports from the test,
exactly as in lesson 2.1:

```bash
grep -n "import" src/menu.ts src/totals.ts
```

```text
src/totals.ts:2:import { prices } from './menu.ts';
src/totals.ts:3:import { logTotal } from './db.ts';
```

There it is. Some time ago someone asked for every total to be logged, and the easiest place to add
it was right inside the rule:

```typescript
// src/totals.ts
import { prices } from './menu.ts';
import { logTotal } from './db.ts';

export function orderTotal(items: string[]): number {
  const total = items.reduce((sum, item) => sum + prices[item], 0);
  logTotal(total);
  return total;
}
```

```typescript
// src/db.ts
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync('data/cafe.db');
db.exec('CREATE TABLE IF NOT EXISTS totals (cents INTEGER, at TEXT)');

export function logTotal(cents: number): void {
  db.prepare('INSERT INTO totals VALUES (?, ?)').run(cents, new Date().toISOString());
}
```

Importing a module runs its top-level code. So importing `totals.ts` imports `db.ts`, which opens
the database file at once. The arrow `totals.ts → db.ts` points from a business rule out to a tool:
the exact import the Dependency Rule forbids (lesson 5.1). The test failure is just where that
broken rule became visible.

## How to fix it

> **Key idea:** first ask whether the call **belongs** in the rule at all; if it does, invert it.

**Step 1. Find every outward arrow.** List the imports of every business-rule file, as above. Any
import of a tool (`node:sqlite`, `node:http`) or of a tool-wrapping file (`db.ts`) is a suspect.

**Step 2. Decide whether the call is a business rule.** "Log each total" is a record-keeping
feature, not part of how a total is worked out. So it does not belong in `orderTotal()` at all. Move
it to the code that runs the workflow:

```typescript
// src/totals.ts
import { prices } from './menu.ts';

export function orderTotal(items: string[]): number {
  return items.reduce((sum, item) => sum + prices[item], 0);
}
```

```typescript
// src/place-order.ts
import { orderTotal } from './totals.ts';
import { logTotal } from './db.ts';

export function placeOrder(items: string[]): number {
  const total = orderTotal(items);
  logTotal(total);
  return total;
}
```

**Step 3. Check again.** The same `grep` now shows only `import { prices } from './menu.ts'` in
`totals.ts`, and the test passes on any machine, without touching a database:

```text
✔ adds up two lattes and a croissant (0.7507ms)
ℹ tests 1
ℹ pass 1
```

**Step 4. If the rule really needs the outside world, invert.** Sometimes a rule truly needs
something from outside, for example "refuse items the kitchen has run out of" needs today's stock.
Then don't import the stock code: declare an interface next to the rule and receive an
implementation, exactly as `OrderStore` did in lesson 5.2.

`place-order.ts` still imports the database directly. That is acceptable for now, because it is
outside the rules. Chapter 7 turns *place an order* into a proper use case that reaches the database
through an interface too.

## Recap

- A business-rule file that imports a tool drags that tool into every test and every caller.
- Importing a module runs its top-level code, so the tool's side effects happen on import.
- Find outward arrows by listing the imports of rule files.
- Move calls that are not business rules out to the workflow code; invert the ones that are.

**You now know how to untangle a broken dependency.** That completes the foundations. Next, Track 2
rebuilds the café's orders layer by layer, starting with entities in lesson 6.1.
