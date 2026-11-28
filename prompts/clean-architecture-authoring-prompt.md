# Clean Architecture Course: Authoring Contract (guided format)

Every lesson and quiz question in this course follows this contract. Facts and tool behaviour below
were checked on **2026-11-28**. Re-check a fact in the checklist before editing a lesson that states
it, and update the date here.

## Audience and format

- Developers who can read TypeScript classes, interfaces and `import`, and are new to software
  architecture. Every term is explained the first time it appears; no lesson uses a term a later
  lesson teaches.
- Guided format of the shared course shell: `content/topics.json` (chapters = topics, with `track`),
  one Markdown file per lesson in `content/lessons/`, `content/glossary.json`, `quiz/questions.json`
  (at least 8 questions per chapter, each with `lesson`), `content/legacy.json` (the 24 lessons of the
  old React app → the new lessons).
- **Generated files:** `topics.json`, `legacy.json`, `glossary.json`, `questions.json` and
  `revamp/OUTLINE.md` come from `revamp/outline.json`, `revamp/quiz/<chapter>.json` and
  `revamp/glossary/<chapter>.json`. Edit those sources, then run `python revamp/build.py`.
- Front matter: `slug`, `title` (a noun), `topic`, `kind` (`concept`, `task`, `build`,
  `troubleshoot`), `summary` (≤160 chars), `goal` (≤160, starts with a capital, ends with a period),
  `requires` (earlier slugs), `tags` (1–6), `related` (≤4 lesson slugs).
- Sections: concept = `## Why you need it` … noun headings … `## Common mistakes` … `## Recap`;
  task adds `## Try it`; build = `What you'll build / Steps / Check your work / (Solution) / Recap`;
  troubleshoot = `What you see / Why it happens / How to fix it / Recap`. Common mistakes 1–5
  bullets, Recap 3–6.
- 900–1200 words of prose. Each section opens with `> **Key idea:** … **bold word** …`. Myths as
  `> **You might think:**` / `> **Actually:**`. Close with "**You now know …** Next, lesson X …".
- Code blocks ≤25 lines, first line `// src/path.ts` (shown as a file tab). Consecutive blocks with
  file names become one tabbed block, so put explanations after the last block of a group.
- At 375 px: tables of at most 3 short columns, no code spans with long unbreakable names in table
  cells; use bullets instead. `flow` diagrams scroll sideways on phones: prefer a table. Stepped
  `sequence` diagrams: at most 3 actors.

## Running example

**Corner Café's order system** (the same café as the Angular, Web Performance and Claude courses):
entities `Money`, `Order`; use cases *place an order*, *cancel an order*; a web API (`node:http`) and a
counter terminal; SQLite (`node:sqlite`) and in-memory gateways; `main.ts`; loyalty cards in lesson
16.3. Folders: `src/orders/` (inside), `src/db/`, `src/web/`, `src/terminal/`, `src/loyalty/`.

## The code contract

- TypeScript that **Node 24 runs directly** (type stripping, stable since Node 24.12). So: no
  parameter properties (`constructor(private x)` fails with `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX`), no
  enums, no decorators, `import type` for type-only imports, `.ts` extensions in relative imports.
- No npm packages in the café code. Lesson 13.3 is the only exception (dependency-cruiser).
- Every snippet is extracted from a lesson and run before it is published:
  `tsc --strict --noEmit` with `erasableSyntaxOnly`, `verbatimModuleSyntax`,
  `allowImportingTsExtensions`; then `node src/....ts` or `node --test "**/*.test.ts"`.
- Output blocks (`text`) are copied from real runs, never written by hand. Say so when output is
  shortened, and say when numbers (timings, random ids) differ per run.
- Tests: `node --test "**/*.test.ts"` with the quotes. Without a pattern, Node runs every file in
  `test/`, helpers included.

## Sources

Robert C. Martin, *Clean Architecture* (2017) and blog.cleancoder.com (*The Clean Architecture*,
2012; *Screaming Architecture*, 2011; *Clean Micro-service Architecture*, 2014); Alistair Cockburn,
*Hexagonal architecture* (alistair.cockburn.us, 2005); Jeffrey Palermo, *The Onion Architecture*
(2008); martinfowler.com (dependency injection 2004, inversion of control, anemic domain model 2003,
test doubles, test pyramid); Simon Brown on packaging (simonbrown.je); nodejs.org docs for v24;
dependency-cruiser's README and rules reference. At most one short quote per lesson; otherwise
explain in your own words.

## Where volatile facts live (update these lessons together)

| Fact | Lessons |
|---|---|
| Node version, type stripping limits | `use-case-interactors` (7.2), `di-containers` (10.2) |
| `node:sqlite` status | `gateways-and-repositories` (9.3) |
| `node --test` patterns and output | 6.1, 7.2, 11.1, 11.2, 11.3, 16.3 |
| dependency-cruiser and TypeScript versions | `enforcing-the-dependency-rule` (13.3), 16.3 |
| Measured numbers (call cost, code size, stability) | 12.2, 14.1, 16.1 |

## Facts checklist (verified 2026-11-28)

### Attributions and dates
- *The Clean Architecture* blog post: 13 August 2012. Lists five properties: independent of
  frameworks, testable, independent of UI, of database, of any external agency. Rule: "source code
  dependencies can only point inwards." Its "names in an outer circle" sentence has a typo ("in the an
  inner circle"): paraphrase it, don't quote it. Four circles named Entities, Use Cases, Interface
  Adapters, Frameworks and Drivers; "no rule that says you must always have just these four".
- Cockburn's article is dated 2005-09-04 and titled **Ports and Adapters** ("Alternative name:
  Hexagonal Architecture"). The number six is not important. Primary/driving (left) and
  secondary/driven (right) sides.
- Palermo, *The Onion Architecture: part 1*: 29 July 2008.
- OCP: Bertrand Meyer, *Object-Oriented Software Construction* (1988). LSP: Barbara Liskov's 1987
  keynote, Liskov & Wing paper 1994. DIP: Martin, C++ Report 1996. SOLID acronym suggested by Michael
  Feathers.
- Dependency injection named in Martin Fowler's January 2004 article. Inversion of control: Johnson &
  Foote 1988 (per Fowler), Hollywood Principle.
- Fowler, *Anemic Domain Model*, 25 November 2003, calls it an anti-pattern. DDD: Eric Evans (2003).
- Test doubles vocabulary: Gerard Meszaros (dummy, stub, spy, mock, fake). Test pyramid made widely
  known by Mike Cohn, *Succeeding with Agile* (2009). Humble Object: Meszaros (not re-verified online;
  xunitpatterns.com refused the connection).
- *Screaming Architecture*: 30 September 2011; "Frameworks are tools to be used, not architectures to
  be conformed to."; "The Web is a delivery mechanism, and your application architecture should treat
  it as such."
- *Clean Micro-service Architecture*: 1 October 2014; "Micro-services are a deployment option, not an
  architecture."
- Simon Brown: package by layer, by feature, ports and adapters, by component; his chapter in the
  book is *The Missing Chapter*; modular monolith.

### Tools (Node 24.22.1)
- `node:sqlite`: "Stability: 1.2 - Release candidate" in the v24 docs; added v22.5.0; no warning
  printed on 24.22, but `node --help` still lists `--no-experimental-sqlite`.
- Type stripping: stable since v24.12.0; not supported: enums, namespaces with runtime code, parameter
  properties, import aliases; decorators are a parser error.
- Package `exports`: unlisted subpaths fail with `ERR_PACKAGE_PATH_NOT_EXPORTED`. In an npm workspace,
  a package can still import another workspace package it does not declare.
- dependency-cruiser 18.9.0 supports TypeScript `>=2.0.0 <7.0.0||>=7.1.0 <8.0.0`; with TypeScript 7.0.2
  it cruises 0 modules. Use `typescript@5.9` and check `npx depcruise --info`. Set
  `"tsPreCompilationDeps": true` or type-only imports are not seen. Exit code = number of errors.

## Things never to claim

- That services, packages or a DI container enforce the Dependency Rule by themselves.
- That Clean Architecture requires four folders or four layers.
- Benchmark numbers that were not measured in this course, or measured numbers without "on this
  machine, numbers differ".
