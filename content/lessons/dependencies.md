---
slug: dependencies
title: "Dependencies"
topic: dependencies
kind: concept
summary: "What a dependency is, how to find every one by reading the import lines, and why the direction of each arrow matters more than how many there are."
goal: "Find the dependencies of a module from its imports, draw them as arrows, and say which modules are risky to change."
requires: [clean-architecture]
tags: [dependencies, imports, stability, direction]
related: [coupling-and-cohesion, dependency-rule, flow-of-control]
---
## Why you need it

> **Key idea:** architecture is mostly about **which code knows about which**.

Lesson 1.2 put the whole of Clean Architecture into one rule about dependencies. Before you can follow
that rule, you need to see dependencies clearly: where they are written, which way they point, and
why some of them are dangerous.

In this lesson the café's one-file script is split into a few files, and you read its dependencies
straight from the code.

## Dependencies

> **Key idea:** module A **depends on** module B when A's code names something from B.

A **module** here means one file of code. Module A **depends on** module B when A cannot be
understood, compiled or run without B. In TypeScript that almost always shows up as an `import`
line. If B changes the name or the parameters of something A uses, A breaks.

Here is the café's order code split into four modules:

```typescript
// src/menu.ts
export const prices: Record<string, number> = { latte: 450, croissant: 300, scone: 275 };

export function isOnMenu(item: string): boolean {
  return item in prices;
}
```

```typescript
// src/totals.ts
import { prices } from './menu.ts';

export function orderTotal(items: string[]): number {
  return items.reduce((sum, item) => sum + prices[item], 0);
}
```

```typescript
// src/db.ts
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync('cafe.db');
db.exec('CREATE TABLE IF NOT EXISTS orders (id INTEGER PRIMARY KEY, customer TEXT, total_cents INTEGER)');

export function saveOrder(customer: string, totalCents: number): number | bigint {
  return db.prepare('INSERT INTO orders (customer, total_cents) VALUES (?, ?)')
    .run(customer, totalCents).lastInsertRowid;
}
```

```typescript
// src/server.ts
import { createServer } from 'node:http';
import { isOnMenu } from './menu.ts';
import { orderTotal } from './totals.ts';
import { saveOrder } from './db.ts';

createServer((req, res) => {
  let body = '';
  req.on('data', (chunk) => (body += chunk));
  req.on('end', () => {
    const order = JSON.parse(body) as { customer: string; items: string[] };
    if (!order.items.every(isOnMenu)) {
      res.writeHead(400).end('Unknown item');
      return;
    }
    const total = orderTotal(order.items);
    const id = saveOrder(order.customer, total);
    res.writeHead(201, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ id, total: `$${(total / 100).toFixed(2)}` }));
  });
}).listen(3000);
```

The program does the same job as before, and now refuses the muffin with `400 Unknown item`. What
changed is that each job has its own file, so the dependencies between jobs have become visible.

## Reading the arrows

> **Key idea:** every `import` is an **arrow** from the importing file to the imported one.

Collect the imports of the café's own files:

| Module | Imports | Imported by |
|---|---|---|
| `menu.ts` | nothing | `totals.ts`, `server.ts` |
| `totals.ts` | `menu.ts` | `server.ts` |
| `db.ts` | SQLite | `server.ts` |
| `server.ts` | `menu.ts`, `totals.ts`, `db.ts`, HTTP | nothing |

SQLite and HTTP stand for Node's `node:sqlite` and `node:http` modules. The middle column lists
**outgoing** dependencies, the right one **incoming** dependencies. An
outgoing dependency is one a module has; an **incoming** dependency is one that other modules
have on it. Drawn as arrows, `server.ts` sits at the top with arrows going out to everything, and
`menu.ts` sits at the bottom with arrows coming in from two places.

Dependencies also travel along chains. `server.ts` imports `totals.ts`, which imports `menu.ts`, so a
change to `menu.ts` can reach `server.ts` even though the server only uses one function from it.

## Who gets hurt by a change

> **Key idea:** the more **incoming** arrows a module has, the more it costs to change.

When you change a module, every module that depends on it may need to change too. So:

- Changing `server.ts` is cheap: nothing imports it.
- Changing the shape of `menu.ts` (renaming `prices`, say) is expensive: two files break, and
  anything that depends on them must be checked.

A module with many incoming dependencies is called **stable**: not because it never changes, but
because it is hard to change. A module with many outgoing dependencies and few incoming ones is
**unstable**, or **volatile**: easy to change, and it changes often because so much can affect it.

> **You might think:** stable means good, unstable means bad.
>
> **Actually:** a system needs both. The trouble starts when code that **must change often** has many
> incoming arrows, or when stable code depends on volatile code.

## Direction

> **Key idea:** the important question is not *how many* arrows, but **which way** they point.

Look at the two kinds of code in the café:

- `menu.ts` and `totals.ts` hold the café's knowledge: what it sells and how totals work.
- `db.ts` and `server.ts` are about tools: SQLite and HTTP.

Right now every arrow between them points *from* the tool code *to* the café code. Suppose someone
adds one innocent line to `totals.ts` to log each total in the database:

```typescript
// src/totals.ts
import { prices } from './menu.ts';
import { saveOrder } from './db.ts';   // a new arrow: café knowledge → database
```

Now the café's rules depend on SQLite. A test of `orderTotal()` opens a database file. Replacing
SQLite means editing the file that adds up prices. One import line turned the direction around, and
that direction is exactly what the Dependency Rule (lesson 5.1) forbids.

So when you read a module's imports, ask two questions: *how many* modules will this one break, and
*does this arrow point from the tools to the rules, or the other way?*

## Common mistakes

- **Counting only direct imports.** A change can travel through a chain of imports; follow it.
- **Ignoring imports of tools.** `import { DatabaseSync } from 'node:sqlite'` is a dependency too,
  and the most important one to keep out of the café's rules.
- **Putting fast-changing code where many modules import it.** Every change then ripples outwards.

## Recap

- A module depends on another when its code names something from it, usually through `import`.
- Every import is an arrow; modules have outgoing and incoming dependencies.
- Many incoming dependencies make a module stable, meaning hard to change.
- The direction of an arrow matters most: the café's rules should not point at the tools.

**You now know how to read dependencies.** Next, lesson 2.2 looks at how tightly modules are tied
together, and how well each module's contents belong together.
