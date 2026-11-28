---
slug: single-responsibility-principle
title: "The Single Responsibility Principle"
topic: solid
kind: concept
summary: "A module should answer to one group of people. Why \"do one thing\" is a misreading, and how to split a class that serves three groups at once."
goal: "Find the groups of people a class serves, and split it so each part has one reason to change."
requires: [coupling-and-cohesion]
tags: [solid, srp, responsibility, cohesion]
related: [coupling-and-cohesion, open-closed-principle, use-case-interactors]
---
## Why you need it

> **Key idea:** most accidental breakage comes from **two people's changes** landing in one class.

The café's accountant asks for a change to how VAT appears on the monthly report. A developer edits
the `Order` class, the tests pass, and the next morning the kitchen screen prints the wrong item
names. How did a tax change break the kitchen?

This lesson names the problem and the principle that prevents it. It is the first of five principles
known together as **SOLID**.

## SOLID

> **Key idea:** SOLID is five **design principles** for arranging functions and data into modules.

Robert C. Martin collected these principles in the late 1990s and early 2000s; the acronym itself was
suggested later by Michael Feathers. Each letter is one principle:

| Letter | Principle | Lesson |
|---|---|---|
| S | Single Responsibility | this one |
| O | Open-Closed | 3.2 |
| L | Liskov Substitution | 3.3 |
| I | Interface Segregation | 3.3 |
| D | Dependency Inversion | 4.1 |

They are about the middle level of a program: how to group code into classes and modules so the
whole thing stays easy to change. Clean Architecture applies the same ideas at the level of layers.

## The principle

> **Key idea:** a module should be responsible to **one, and only one, actor**.

The usual short form is "a class should have only one reason to change". In *Clean Architecture*,
Martin sharpens it: a module should be responsible to one **actor**, meaning one group of people who
would ask for it to change.

In the café, three different groups care about orders:

- the **kitchen**, who want clear tickets of what to make,
- the **accountant**, who wants totals and VAT for the books,
- the **IT person**, who looks after how orders are stored.

Each group asks for changes at different times, for different reasons. A module that answers to all
three will be changed by all three, and their changes will collide.

## A class with three actors

> **Key idea:** look at **who** each method is for, not at how many methods there are.

```typescript
// src/order-record.ts
import { DatabaseSync } from 'node:sqlite';

export class OrderRecord {
  readonly id: number;
  readonly lines: { name: string; quantity: number; priceCents: number }[];

  constructor(id: number, lines: OrderRecord['lines']) {
    this.id = id;
    this.lines = lines;
  }

  kitchenTicket(): string {             // for the kitchen
    return this.lines.map((l) => `${l.quantity} x ${l.name}`).join('\n');
  }

  vatCents(rate: number): number {      // for the accountant
    const total = this.lines.reduce((sum, l) => sum + l.priceCents * l.quantity, 0);
    return Math.round(total - total / (1 + rate));
  }

  save(db: DatabaseSync): void {         // for whoever runs the database
    db.prepare('INSERT INTO orders (id, lines) VALUES (?, ?)').run(this.id, JSON.stringify(this.lines));
  }
}
```

Three methods, three actors. Now imagine the accountant asks to leave free loyalty drinks out of the
VAT. A developer "helpfully" sets that line's quantity to zero inside `lines` before working out the
VAT. The kitchen ticket now says `0 x Latte`, and the barista makes nothing. The
change was right for one actor and wrong for another, because both read the same data in the same
class.

The class also imports SQLite, so a kitchen screen that only wants tickets now depends on the
database too (lesson 2.2's coupling, arriving through the back door).

## Splitting by actor

> **Key idea:** give each actor its **own** module, and share only plain data between them.

```typescript
// src/order-data.ts
export interface OrderData {
  id: number;
  lines: { name: string; quantity: number; priceCents: number }[];
}
```

```typescript
// src/kitchen-ticket.ts
import type { OrderData } from './order-data.ts';

export function kitchenTicket(order: OrderData): string {
  return order.lines.map((l) => `${l.quantity} x ${l.name}`).join('\n');
}
```

```typescript
// src/vat-report.ts
import type { OrderData } from './order-data.ts';

export function vatCents(order: OrderData, rate: number): number {
  const total = order.lines.reduce((sum, l) => sum + l.priceCents * l.quantity, 0);
  return Math.round(total - total / (1 + rate));
}
```

Saving moves to its own module too (chapter 9 builds that properly). Now the accountant's changes
happen in `vat-report.ts`, the kitchen's in `kitchen-ticket.ts`, and neither file can break the
other. Each module has high cohesion: everything in it changes for one actor's reasons.

## Not "do one thing"

> **Key idea:** SRP is about **reasons to change**, not about tiny functions.

> **You might think:** SRP means every function or class should do exactly one thing.
>
> **Actually:** "a function should do one thing" is a separate, good habit for small functions. SRP
> is about **people**: `vat-report.ts` could have ten functions and still answer only to the
> accountant.

Splitting everything into one-method classes does not follow SRP; it just scatters each actor's work
across many files, which is the low cohesion of lesson 2.2 in a new form.

## Common mistakes

- **Splitting by technical step instead of by actor.** `OrderValidator`, `OrderCalculator` and
  `OrderFormatter` may all still mix the kitchen's and the accountant's rules.
- **Sharing one method between actors.** If tickets and reports both call a private
  `lineTotal()`, a change for one can still break the other. Duplicate small code if the actors
  differ.
- **Ignoring imports.** A class that serves one actor but imports the database still changes when the
  database changes.

## Recap

- SOLID is five principles for arranging code into modules; SRP is the S.
- A module should be responsible to one actor: one group of people who ask for changes.
- When one class serves several actors, one actor's change can break another's feature.
- Split by actor and share plain data; SRP is not the same as "do one thing".

**You now know how to give each module one reason to change.** Next, lesson 3.2 shows how to add
behaviour without editing code that already works.
