---
slug: rich-and-anemic-models
title: "Rich and anemic domain models"
topic: entities
kind: concept
summary: "Objects that only hold data force every caller to repeat the rules, and one caller forgets. Where business rules should live, and how this relates to Domain-Driven Design."
goal: "Recognise an anemic domain model and move rules into the entities so no caller can skip them."
requires: [value-objects]
tags: [domain-model, anemic, entities, ddd]
related: [entities, use-cases, use-case-interactors]
---
## Why you need it

> **Key idea:** a rule that lives **outside** the object can be skipped.

Lesson 6.1 put the cancel rule inside `Order.cancel()`. Many codebases do the opposite: entities are
plain data with public fields, and the rules live in "service" functions around them. It looks
tidy, and it often works for months. Then someone writes a second service that touches the same data
and does not know the rule.

This lesson shows that failure on the café's code, and how to avoid it without going too far the
other way.

## The domain model

> **Key idea:** the **domain model** is the code that represents the business itself.

The **domain** is the area of business the software is for: here, a café taking orders. The
**domain model** is the set of entities and value objects that represent it in code: `Order`,
`OrderLine`, `Money`.

There are two broad ways to build it:

- **Rich:** objects hold data *and* the rules about that data, as `Order` does.
- **Anemic:** objects hold only data; all rules sit in separate functions or services.

## An anemic order

> **Key idea:** with public data, **every caller** must remember every rule.

```typescript
// src/anemic/order-data.ts
export interface OrderData {
  id: string;
  status: 'placed' | 'preparing' | 'cancelled';
  totalCents: number;
}
```

```typescript
// src/anemic/cancel-order.ts
import type { OrderData } from './order-data.ts';

export function cancelOrder(order: OrderData): void {
  if (order.status !== 'placed') throw new Error('Too late to cancel');
  order.status = 'cancelled';
}
```

```typescript
// src/anemic/refund-order.ts
import type { OrderData } from './order-data.ts';

// Written months later, by someone else, for the accountant.
export function refundOrder(order: OrderData): number {
  order.status = 'cancelled';
  return order.totalCents;
}
```

`cancelOrder()` checks the rule. `refundOrder()` does not, because its author never saw
`cancelOrder()`. Nothing stops it: `status` is a public field. Try it:

```typescript
// src/anemic/try-refund.ts
import { refundOrder } from './refund-order.ts';

const order = { id: 'order-7', status: 'preparing' as const, totalCents: 900 };
console.log(refundOrder(order), order.status);
```

```text
900 cancelled
```

The kitchen is already making those two lattes, and the order has just been cancelled and refunded.
The rule "only before the kitchen starts" existed, but only in one of the two places that needed it.

## The rich version

> **Key idea:** if the only way to change the status is a method, the rule **cannot be skipped**.

With the `Order` entity from lesson 6.1, `_status` is private. A refund use case has no choice but to
go through the entity:

```typescript
// src/orders/try-refund.ts
import { Money } from './money.ts';
import { Order } from './order.ts';

const order = new Order('order-7', 'Mai', [
  { itemId: 'latte', name: 'Latte', unitPrice: Money.ofCents(450), quantity: 2 },
]);
order.startPreparing();
try {
  order.cancel();
} catch (error) {
  console.log((error as Error).message);
}
```

```text
Cannot cancel a preparing order
```

Writing `order._status = 'cancelled'` instead does not even compile: TypeScript reports that
`_status` is private. (TypeScript checks `private` at compile time; a JavaScript `#status` field would
also block it at run time.) The rule is written once and enforced everywhere.

In a 2003 article titled *Anemic Domain Model*, Martin Fowler described the anemic version as an
**anti-pattern**: a common solution that causes more problems than it solves. His point: you pay for objects but lose the main thing
objects offer, keeping data and its rules together.

## Too much in the entity

> **Key idea:** entities hold **business** rules, not **workflow** or tools.

The opposite mistake also exists. An `Order` with `save()`, `sendToKitchenPrinter()` and
`emailReceipt()` has become the class from lesson 3.1 again, with three actors and outward imports.

Use this split:

| Belongs in the entity | Belongs in a use case (chapter 7) |
|---|---|
| An order needs at least one item | Look up each item on today's menu |
| The total is the sum of the lines | Save the order |
| Cancel only before preparing | Tell the customer the result |

The left column is true for every order the café will ever take. The right column is *this
application's* way of handling one request.

## Domain-Driven Design

> **Key idea:** DDD is a **larger** approach that also favours rich models.

You will often see rich models discussed under **Domain-Driven Design (DDD)**, from Eric Evans' book
of that name (2003). DDD goes far beyond this lesson: it is about modelling a business together with
the people who know it, and using their words in the code. Clean Architecture does not require DDD,
but they fit well together: DDD shapes what goes in the entities, and Clean Architecture keeps the
entities independent of everything else.

## Common mistakes

- **Public setters on entities.** `order.status = ...` from anywhere means every rule about status
  must be repeated by every caller.
- **Rules copied into use cases.** If two use cases both check "only before preparing", one will
  drift. Ask the entity (`canBeCancelled()`).
- **Entities that save or print themselves.** That drags tools into the innermost layer.

## Recap

- The domain model is the code that represents the business: entities and value objects.
- An anemic model keeps only data in the objects, so every caller must repeat the rules.
- A rich model keeps rules with the data, so they cannot be skipped.
- Entities hold business rules; workflow and tools belong to use cases and outer layers.

**You now know where business rules live.** Next, chapter 7 looks at the other kind of rule: what
this application does, written as use cases.
