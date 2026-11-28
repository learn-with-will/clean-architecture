---
slug: liskov-and-interface-segregation
title: "Liskov substitution and interface segregation"
topic: solid
kind: concept
summary: "Two rules for interfaces: every implementation must keep the interface's promises, and no code should depend on methods it does not use."
goal: "Spot an implementation that breaks its interface's promises, and split a large interface so each user depends only on what it needs."
requires: [open-closed-principle]
tags: [solid, lsp, isp, interfaces, substitution]
related: [open-closed-principle, dependency-inversion-principle, input-and-output-ports]
---
## Why you need it

> **Key idea:** an interface is a **promise**, and both sides can break it.

Lesson 3.2 made the receipt depend on an interface, so new formats can be plugged in. That only works
if two things are true. Every implementation must really behave the way callers expect, or plugging
in a new one breaks the caller. And the interface must not drag in more than the caller needs, or
unrelated changes reach it anyway.

The L and the I of SOLID are those two rules.

## Liskov substitution

> **Key idea:** any implementation must be usable **wherever** the interface is expected.

Barbara Liskov described the idea in a 1987 conference keynote, and with Jeannette Wing gave a precise
definition in a 1994 paper. In everyday terms: if code works with a type, it must keep working with
every subtype or implementation of it, without knowing which one it got.

The café accepts card payments, and the cancel-order code refunds through an interface:

```typescript
// src/payments.ts
export interface PaymentMethod {
  charge(cents: number): void;
  refund(cents: number): void;
}

export function cancelPaidOrder(payment: PaymentMethod, totalCents: number): string {
  payment.refund(totalCents);
  return 'Order cancelled and refunded';
}
```

Then gift cards arrive. Gift-card money cannot be paid back in this café's system, so the developer
writes:

```typescript
// src/gift-card.ts
import type { PaymentMethod } from './payments.ts';

export class GiftCard implements PaymentMethod {
  charge(cents: number): void { /* take it off the card's balance */ }
  refund(cents: number): void {
    throw new Error('Gift cards cannot be refunded');
  }
}
```

TypeScript accepts it: the method names and types match. But `cancelPaidOrder()` was written for "a
payment method that can refund", and with a gift card it now crashes. The obvious patch is an
`if (payment instanceof GiftCard)` inside `cancelPaidOrder()`, and from then on every new payment type
means another special case in code that should not care. `GiftCard` **violates** Liskov substitution:
it has the right shape but breaks the promise.

The fix is an honest contract. Either refunds report what happened for every method, or refunding
is its own interface that gift cards simply do not implement:

```typescript
// src/payments.ts
export interface PaymentMethod {
  charge(cents: number): void;
}

export interface Refundable {
  refund(cents: number): void;
}

export function cancelPaidOrder(payment: Refundable, totalCents: number): string {
  payment.refund(totalCents);
  return 'Order cancelled and refunded';
}
```

```typescript
// src/gift-card.ts
import type { PaymentMethod } from './payments.ts';

export class GiftCard implements PaymentMethod {
  charge(cents: number): void { /* take it off the card's balance */ }
}
```

`GiftCard` no longer pretends it can refund. Card payments implement both interfaces. Now
`cancelPaidOrder(new GiftCard(), 450)` is a compile error (*Property 'refund' is missing in type
'GiftCard'*), and the café has to decide explicitly what cancelling a gift-card order means.
Nothing lies about what it can do.

> **You might think:** if it compiles with `implements`, it is substitutable.
>
> **Actually:** types check the **shape**. Liskov substitution is about **behaviour**: throwing new
> errors, refusing valid input, or returning surprising results all break it.

## Liskov at system scale

> **Key idea:** the same rule applies to **services**, not just classes.

Martin points out that LSP matters beyond classes. Suppose the café sends orders to several delivery
companies, all through one agreed format of web request. If one company insists on a different
format, the café's code fills up with "if it's that company, then..." branches. Any interface that many
implementations share, a class interface or a web API, needs every implementation to honour it.

## Interface segregation

> **Key idea:** no code should be forced to depend on methods it **does not use**.

Here is an order store that grew over time:

```typescript
// src/order-store.ts
export interface StoredOrder { id: number; customer: string; totalCents: number }

export interface OrderStore {
  save(customer: string, totalCents: number): number;
  find(id: number): StoredOrder | undefined;
  listToday(): StoredOrder[];
  delete(id: number): void;
  monthlyReport(month: string): { orders: number; revenueCents: number };
}
```

The receipt code only calls `find()`. But if it asks for an `OrderStore`, it depends on all five
methods. A test of the receipt needs a fake with five methods. A change to `monthlyReport()` for the
accountant forces the receipt's fakes to change too. That is the SRP problem from lesson 3.1 again,
arriving through an interface.

The **Interface Segregation Principle** says: split it. Each user declares the small interface it
needs:

```typescript
// src/receipt.ts
import type { StoredOrder } from './order-store.ts';

export interface OrderFinder {
  find(id: number): StoredOrder | undefined;
}

export function receiptText(orders: OrderFinder, id: number): string {
  const order = orders.find(id);
  return order ? `${order.customer}: $${(order.totalCents / 100).toFixed(2)}` : 'No such order';
}
```

One database class can still implement `save`, `find` and everything else. TypeScript checks
interfaces by shape, so any object with a matching `find()` fits `OrderFinder`, including a
two-line stand-in object in a test. The receipt now changes only when finding orders changes.

## Common mistakes

- **Throwing "not supported" from an interface method.** It compiles, but every caller now needs a
  special case. Split the interface instead.
- **Checking which implementation you got.** `instanceof` checks on an interface are a sign that some
  implementation breaks its promises.
- **One interface per database table.** Interfaces should be shaped by what the *caller* needs, not
  by what the storage happens to offer.

## Recap

- Liskov substitution: every implementation must keep the interface's promises, so callers never
  need to know which one they have.
- Matching types are not enough; behaviour such as new errors can break substitution.
- Interface segregation: depend only on the methods you use, by declaring small interfaces next to
  the code that uses them.
- Both rules keep the interfaces from lessons 3.2 and 4.1 safe to plug into.

**You now know four of the five SOLID principles.** Next, chapter 4 covers the fifth, the one Clean
Architecture leans on most: dependency inversion.
