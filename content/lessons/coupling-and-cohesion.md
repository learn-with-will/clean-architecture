---
slug: coupling-and-cohesion
title: "Coupling and cohesion"
topic: dependencies
kind: concept
summary: "How much modules must know about each other (coupling) and how well each module's contents belong together (cohesion), shown on the café's code."
goal: "Spot tight coupling and low cohesion in code, and explain why loose coupling and high cohesion make changes cheaper."
requires: [dependencies]
tags: [coupling, cohesion, modules, change]
related: [dependencies, single-responsibility-principle, gateways-and-repositories]
---
## Why you need it

> **Key idea:** two words describe almost every reason code is **hard to change**.

Lesson 2.1 counted the café's dependencies. But two imports are not equally harmful. One file may use
a single small function from another; a second file may know the other's database columns by heart.
And a file may hold one job, or five unrelated ones.

**Coupling** and **cohesion** are the two words programmers use for exactly these differences. Both
come from the *structured design* work of the 1970s, and they are still the quickest way to explain
why a change hurts.

## Coupling

> **Key idea:** coupling is how much one module must **know** about another.

Two modules are **coupled** when a change in one can force a change in the other. The more one module
knows about the inside of the other, the **tighter** the coupling.

The café now wants to print receipts at the counter. Here is a receipt module written the quick way:

```typescript
// src/receipt.ts
import { DatabaseSync } from 'node:sqlite';

export function receiptText(orderId: number): string {
  const db = new DatabaseSync('cafe.db');
  const row = db.prepare('SELECT customer, total_cents FROM orders WHERE id = ?').get(orderId);
  if (!row) return 'No such order';
  return `${row.customer}: $${(Number(row.total_cents) / 100).toFixed(2)}`;
}
```

It works, but `receipt.ts` knows the database file name, the table name and two column names. If
someone renames `total_cents` to `total`, or moves orders to another database, the receipt breaks,
even though receipts have nothing to do with how orders are stored. That is **tight coupling**.

Here is the same receipt, loosely coupled. `db.ts` gets one more function that returns plain data:

```typescript
// src/db.ts (added to the module from lesson 2.1)
export interface StoredOrder {
  customer: string;
  totalCents: number;
}

export function findOrder(id: number): StoredOrder | undefined {
  const row = db.prepare('SELECT customer, total_cents FROM orders WHERE id = ?').get(id);
  return row ? { customer: String(row.customer), totalCents: Number(row.total_cents) } : undefined;
}
```

```typescript
// src/receipt.ts
import { findOrder } from './db.ts';

export function receiptText(orderId: number): string {
  const order = findOrder(orderId);
  if (!order) return 'No such order';
  return `${order.customer}: $${(order.totalCents / 100).toFixed(2)}`;
}
```

The receipt still depends on `db.ts`, but only on one small function and a two-field shape. The
table, the columns and SQLite itself can change, and only `db.ts` notices. That is **loose
coupling**: the dependency is still there, but it is narrow.

## Signs of tight coupling

> **Key idea:** watch for modules that know **how** something is done, not just **what** it does.

| Sign | Café example |
|---|---|
| Knowing another module's storage | `receipt.ts` writing SQL against the `orders` table |
| Sharing changeable global data | Two modules both editing one shared `prices` object at run time |
| Knowing the order of another's steps | A caller that must call `open()`, then `load()`, then `close()` |
| Many small calls back and forth | A screen that asks the order for each line, then each price, then each name |

None of these is forbidden. Each one simply means that two modules have to change together.

## Cohesion

> **Key idea:** cohesion is how well the things **inside** one module belong together.

A module has **high cohesion** when everything in it serves one purpose and changes for the same
reasons. It has **low cohesion** when it is a bag of unrelated jobs.

The café's first script (lesson 1.1) had very low cohesion: one file read HTTP requests, parsed JSON,
held the prices, added up totals, wrote SQL and formatted dollars. A new receipt format, a new
database and a new price rule would all have changed that one file, for three unrelated reasons.

After the split in lesson 2.1, `totals.ts` has high cohesion: it adds up orders, nothing else.
Everything in it changes when, and only when, the way totals work changes.

Low cohesion often hides in names. A file called `utils.ts`, `helpers.ts` or `OrderManager.ts` usually
collects whatever had nowhere else to go.

## How the two work together

> **Key idea:** aim for **loose** coupling between modules and **high** cohesion inside them.

The two ideas pull in the same direction:

- When each module does one job well (high cohesion), it needs to share less with others, so the
  coupling between modules drops.
- When modules share only narrow, plain-data interfaces (loose coupling), a change stays inside one
  module instead of spreading.

Look at the receipt again. Its formatting is now in one cohesive place, the storage details are in
another, and the only thing they share is `StoredOrder`. That is the shape every later chapter
builds: small parts, each with one job, talking through narrow interfaces.

> **You might think:** loose coupling means as few imports as possible.
>
> **Actually:** a module with one import of a huge, leaky module is **more** tightly coupled than one
> with three imports of small, focused functions. Count what is *known*, not the lines.

## Common mistakes

- **Moving code into more files without reducing what they know.** Ten files that all read the same
  table are still tightly coupled; splitting alone is not enough.
- **Splitting one purpose across many modules.** If adding a price rule means editing five files,
  cohesion is low in the other direction: one job, scattered.
- **Sharing database rows across the program.** Return plain data with names your program chooses,
  as `findOrder()` does, so storage stays a private detail.

## Recap

- Coupling is how much one module must know about another; tight coupling makes modules change
  together.
- Narrow interfaces that return plain data keep coupling loose.
- Cohesion is how well a module's contents belong together; high cohesion means one purpose and one
  set of reasons to change.
- Good designs combine loose coupling between modules with high cohesion inside them.

**You now know the two words behind most design advice.** Next, chapter 3 turns them into five
principles for classes and modules: SOLID.
