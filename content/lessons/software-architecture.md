---
slug: software-architecture
title: "Software architecture"
topic: software-architecture
kind: concept
summary: "What software architecture is, why a program's structure matters as much as what it does, and why the cost of change is what slows teams down."
goal: "Explain what software architecture is and why a system's structure decides how expensive every future change will be."
tags: [architecture, cost-of-change, behaviour, structure]
related: [clean-architecture, dependencies]
---
## Why you need it

> **Key idea:** code that **works today** can still be expensive tomorrow.

Corner Café wants to take orders online. A developer writes the whole thing in one afternoon: one
file that receives an order from the website, adds up the prices, saves the order in a database and
answers with the total. It works, the café is happy, and nobody thinks about "architecture".

Then the requests start. The staff want a terminal at the counter. The owner wants a loyalty card.
The accountant wants a test that proves the totals are right. Each request turns out to be harder
than the last, and nobody can say why. This lesson explains why, and what "architecture" has to do
with it.

## The café's order script

> **Key idea:** in a script, every concern sits in **one place**.

Here is the café's first version. You don't need to understand every line yet; just notice how many
different jobs share one file:

```typescript
// src/server.ts
import { createServer } from 'node:http';
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync('cafe.db');
db.exec('CREATE TABLE IF NOT EXISTS orders (id INTEGER PRIMARY KEY, customer TEXT, total_cents INTEGER)');
const prices: Record<string, number> = { latte: 450, croissant: 300, scone: 275 };

createServer((req, res) => {
  let body = '';
  req.on('data', (chunk) => (body += chunk));
  req.on('end', () => {
    const order = JSON.parse(body) as { customer: string; items: string[] };
    let total = 0;
    for (const item of order.items) total += prices[item];
    const saved = db.prepare('INSERT INTO orders (customer, total_cents) VALUES (?, ?)')
      .run(order.customer, total);
    res.writeHead(201, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ id: saved.lastInsertRowid, total: `$${(total / 100).toFixed(2)}` }));
  });
}).listen(3000, () => console.log('Café orders on http://localhost:3000'));
```

Run it with `node src/server.ts` (Node 24 runs TypeScript files directly) and place two orders from
a second terminal. The commands are for bash; on Windows, use Git Bash, because PowerShell treats
`curl` and the quotes differently:

```bash
curl -X POST http://localhost:3000 -d '{"customer":"Mai","items":["latte","latte","croissant"]}'
curl -X POST http://localhost:3000 -d '{"customer":"Tom","items":["muffin"]}'
```

```text
{"id":1,"total":"$12.00"}
{"id":2,"total":"$NaN"}
```

The first order is right. The second shows a missing rule: the café sells no muffins, but the script
saved the order anyway, with no total at all. Where should the rule "only items on the menu" go? Next
to the SQL? Inside the web handler? In this file there is no good answer, because there is no
"place" for café rules.

## Architecture

> **Key idea:** architecture is the **shape** of a system: its parts and how they depend on each other.

**Software architecture** is the way a system is divided into parts, and the way those parts are
allowed to talk to and depend on each other. It is not the folder names or the framework you
picked; it is the set of decisions that would be expensive to change later.

The café's script has an architecture too: one part, which does everything. That is a real choice,
and for a one-afternoon prototype it can be the right one. The question is what it costs once the
system has to change.

## Behaviour and structure

> **Key idea:** a program has **two** kinds of value: what it does, and how easy it is to change.

Robert C. Martin, whose book *Clean Architecture* (2017) this course follows, describes two values
in every program:

- **Behaviour:** what the program does today. The café script places orders. Users and managers see
  this value directly.
- **Structure:** how easy the program is to change. Nobody sees this value until a change is needed.

The word *software* itself hints at the second value: programs are meant to be *soft*, easy to
reshape. Behaviour feels more urgent, because a missing feature is visible today. But a program that
works and cannot be changed will soon stop working, because the café's needs keep changing. A
program that is easy to change can always be made to work.

## The cost of change

> **Key idea:** a tangled system makes **every** new change slower than the one before.

Look at the café's next requests against the script:

| Request | What has to change in `server.ts` |
|---|---|
| A counter terminal | Copy the price loop, because it lives inside the web handler. |
| A loyalty card | Edit the same loop, next to the SQL and the HTTP code. |
| A test of the totals | Start a web server and a database just to check a sum. |
| Another database | Rewrite the lines that also hold the price rules. |

Each change touches the same lines as the others, so each one risks breaking the rest. As the file
grows, people spend more time reading and less time changing, and features that once took an hour
take a day.

Martin states the goal of architecture in terms of that cost:

> "The goal of software architecture is to minimize the human resources required to build and
> maintain the required system."

In plain words: good architecture keeps the effort per change low, for the whole life of the system,
not just for the first version.

> **You might think:** architecture is for big systems; a café app is too small to need it.
>
> **Actually:** the size of the **future changes** matters more than the size of today's code. A
> small system that keeps changing needs structure sooner than a big one that never changes.

## Keeping options open

> **Key idea:** good architecture lets you **delay** decisions about details.

Notice which parts of the script are the café's real knowledge: the prices and how a total is worked
out. The web server, the JSON format and SQLite are tools. They matter, but they are *details*: the
café would still be the café with a different database or a phone app instead of a website.

A good architecture keeps those details at the edge, so they can be picked late and swapped cheaply.
The rest of this course is about one well-known way to do that.

## Common mistakes

- **Treating architecture as a diagram.** A picture of boxes is not an architecture; the real
  architecture is in which code imports which.
- **Saving structure for "later".** Once many features depend on a tangled design, untangling it costs
  more than any single feature. Small, early decisions are cheapest.
- **Over-building on day one.** A prototype that may be thrown away next week does not need layers.
  Lesson 16.2 shows how to choose how much structure a system needs.

## Recap

- Software architecture is the shape of a system: its parts and how they depend on each other.
- A program has two values: its behaviour today and how easy it is to change.
- The cost of change is what slows teams down; a tangled design makes every change touch everything.
- Good architecture keeps the effort per change low and keeps details such as databases and web
  servers at the edge.

**You now know why structure matters.** Next, lesson 1.2 gives you the big picture of Clean
Architecture, the design this course builds.
