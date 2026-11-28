---
slug: partial-boundaries
title: "Partial boundaries"
topic: boundaries
kind: concept
summary: "When a full boundary costs too much: skip the last step, make it one-sided, or put a facade in front. Boundaries as options you take up later."
goal: "Choose a partial boundary when a full one is not yet worth its cost, and know what each kind gives up."
requires: [boundary-strength]
tags: [boundaries, partial-boundaries, facade, strategy]
related: [boundary-strength, services, cost-of-clean-architecture]
---
## Why you need it

> **Key idea:** a full boundary is **expensive**, and you may not need it yet.

A full Clean Architecture boundary has input and output ports, request and response models, a
presenter, and possibly a separately built package on each side. That is a lot of code for a part of
the system that may never need to be separated.

The café owner mentions that a loyalty card "might come later". Building a fully separated loyalty
component today could be wasted work. Ignoring the possibility could mean an expensive untangling
next year. Martin describes three middle ways: **partial boundaries**.

## Skip the last step

> **Key idea:** build the boundary's **parts**, but keep both sides in **one** unit.

Write the interfaces, the separate folders, and the request and response models, as if the two sides
were separate components, but build and deploy them together as one program.

That is exactly the café today. `orders/`, `db/`, `web/` and `terminal/` are separated by ports and
checked by a rule (lesson 13.3), but they ship as one Node program. Turning `orders/` into its own
package later would be mostly mechanical, because the hard part (getting the dependencies right) is
already done.

What it gives up: nothing physical stops the boundary from eroding except your checks. Without the
rule from lesson 13.3, the line can blur over time.

## One-sided boundary

> **Key idea:** invert the dependency in **one direction** only.

A full boundary has interfaces on both sides. A one-sided boundary keeps just one: the important side
declares an interface, and the other side implements it. This is the Strategy pattern from the
Design Patterns world.

You have already built one: `KitchenDisplay` in lesson 4.1. The order code calls a `KitchenDisplay`;
the printer implements it. There is no matching interface for the printer to call back, no
separate component, no presenter. It is cheap, and it already lets the café swap the printer for a
tablet.

What it gives up: only one direction is protected, and nothing stops a later change from adding a
dependency the other way.

## Facade

> **Key idea:** put **one simple class** in front of a group of classes.

A **facade** is a single class whose methods pass each call on to the right class behind it. Clients
know only the facade:

```typescript
// src/orders/cafe-orders.ts
import { PlaceOrder, type Menu, type PlaceOrderInput, type PlaceOrderOutput } from './place-order.ts';
import { CancelOrder, type CancelOrderOutput } from './cancel-order.ts';
import type { OrderRepository } from './order-repository.ts';

// A facade: one simple entry point in front of the café's use cases.
export class CafeOrders {
  private readonly placeOrder: PlaceOrder;
  private readonly cancelOrder: CancelOrder;

  constructor(menu: Menu, orders: OrderRepository) {
    this.placeOrder = new PlaceOrder(menu, orders);
    this.cancelOrder = new CancelOrder(orders);
  }

  place(input: PlaceOrderInput, output: PlaceOrderOutput): Promise<void> {
    return this.placeOrder.execute(input, output);
  }

  cancel(orderId: string, output: CancelOrderOutput): Promise<void> {
    return this.cancelOrder.execute({ orderId }, output);
  }
}
```

A quick check, run with `node src/try-facade.ts`:

```typescript
// src/try-facade.ts
import { CafeOrders } from './orders/cafe-orders.ts';
import { InMemoryOrders } from './db/in-memory-orders.ts';
import { StaticMenu } from './db/static-menu.ts';

const cafe = new CafeOrders(new StaticMenu(), new InMemoryOrders());
await cafe.place({ customerName: 'Mai', items: [{ itemId: 'latte', quantity: 1 }] }, {
  placed: (o) => console.log('placed', o.orderId, o.totalCents),
  rejected: (r) => console.log('rejected', r.reason),
});
await cafe.cancel('order-1', {
  cancelled: (id) => console.log('cancelled', id),
  rejected: (r) => console.log('rejected', r.reason),
});
```

```text
placed order-1 450
cancelled order-1
```

A future kiosk app could depend on `CafeOrders` alone instead of on each use case. What it gives up:
the facade itself depends on every class behind it, so clients still depend on all of them
indirectly, and the dependency is not inverted at all. It is the cheapest option, and the weakest.

## Options, not decisions

> **Key idea:** a partial boundary keeps the option of a **full** one open, at a fraction of the cost.

Martin's view of architecture is about keeping options open (lesson 1.1). A partial boundary is a
cheap option: you pay a little now, and if the need for a full boundary arrives, most of the work is
done. If it never arrives, you paid little.

Deciding *where* to put boundaries, full or partial, is never finished. Martin's advice is to watch
the system as it grows: notice where changes keep crossing the same line, or where one part starts to
need its own deployment, and strengthen the boundary there. Weigh the cost of building a boundary now
against the cost of adding it later, and revisit that judgment as you learn.

> **You might think:** you must design every boundary up front.
>
> **Actually:** good boundaries are often **discovered** as the system grows. Partial boundaries let
> you prepare without guessing everything.

## Common mistakes

- **Building full boundaries everywhere "just in case".** That is over-engineering (lesson 16.1).
  Use a partial boundary where the future is uncertain.
- **Letting a skipped step rot.** A boundary that exists only by convention erodes. Keep it checked.
- **Mistaking a facade for inversion.** A facade simplifies calls; it does not change the direction
  of dependencies.

## Recap

- Partial boundaries prepare for separation without paying its full cost.
- Skip the last step: separate the code fully, but build and deploy it as one unit (the café today).
- One-sided boundary: invert one direction only, as `KitchenDisplay` does.
- Facade: one simple entry point; cheap, but nothing is inverted.
- Boundaries are options; revisit where to strengthen them as the system grows.

**You now know how to keep a boundary's options open.** Next, lesson 14.3 looks at the strongest
boundary of all: services.
