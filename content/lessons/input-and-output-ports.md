---
slug: input-and-output-ports
title: "Input and output ports"
topic: ports
kind: task
summary: "Give PlaceOrder an input port and an output port, report rejections as data instead of errors, and follow one request across the boundary."
goal: "Declare input and output ports for a use case, and report results and rejections through the output port."
requires: [ports-and-adapters]
tags: [ports, boundaries, presenters, use-cases]
related: [ports-and-adapters, use-case-interactors, presenters-and-view-models]
---
## Why you need it

> **Key idea:** "sold out" is a normal **answer**, not a crash.

In lesson 7.2, `PlaceOrder` returned a result when all went well and *threw an error* when a scone was
sold out. Every caller then had to catch errors and read their message text to tell the customer
what happened. If someone reworded the message, the website's error handling broke.

A sold-out scone is not a program failure; it is one of the normal outcomes of placing an order. This
lesson gives the use case proper ports on both sides, so every outcome is reported as plain data.

## Two kinds of port

> **Key idea:** the **input port** is how you call a use case; the **output port** is how it answers.

| Port | Declared by | Implemented by | In the café |
|---|---|---|---|
| Input port | The use case | The interactor | `PlaceOrderUseCase` |
| Output port | The use case | A presenter (lesson 9.2) | `PlaceOrderOutput` |

Both are declared in the use-case layer, next to the use case. Controllers depend on the input port;
presenters implement the output port; the dependencies of both point inwards. The `Menu` and
`OrderRepository` interfaces from lesson 7.2 are ports too, on the driven side; Martin calls the
adapters that implement them **gateways** (lesson 9.3).

## Try it

Start from `src/orders/place-order.ts` as you left it in lesson 7.2.

**Step 1. Move the repository port to its own file.** *Cancel an order* will need it too, plus a way
to load an order by id:

```typescript
// src/orders/order-repository.ts
import type { Order } from './order.ts';

export interface OrderRepository {
  nextId(): Promise<string>;
  save(order: Order): Promise<void>;
  findById(id: string): Promise<Order | undefined>;
}
```

In `place-order.ts`, delete the old `OrderRepository` interface and import this one instead
(`import type { OrderRepository } from './order-repository.ts';`). Keep `MenuItem`, `Menu` and
`PlaceOrderInput` as they were.

**Step 2. Declare the ports.** Replace `PlaceOrderResult` with these declarations:

```typescript
// src/orders/place-order.ts (continued)
export interface PlaceOrderUseCase {
  execute(input: PlaceOrderInput, output: PlaceOrderOutput): Promise<void>;
}

export interface PlacedOrder {
  orderId: string;
  customerName: string;
  lines: { name: string; quantity: number; lineTotalCents: number }[];
  totalCents: number;
}

export type PlaceOrderRejection =
  | { reason: 'empty-order' }
  | { reason: 'unknown-item'; itemId: string }
  | { reason: 'sold-out'; itemName: string };

export interface PlaceOrderOutput {
  placed(order: PlacedOrder): void;
  rejected(rejection: PlaceOrderRejection): void;
}
```

`PlaceOrderRejection` is a **union type**: a value is exactly one of the three shapes, told apart by
`reason`. TypeScript checks that every `reason` is handled wherever you test it. The response model
now includes the lines, because receipts need them.

**Step 3. Report through the output port.** The interactor no longer returns or throws for expected
outcomes; it calls `output.placed()` or `output.rejected()`:

```typescript
// src/orders/place-order.ts (continued)
export class PlaceOrder implements PlaceOrderUseCase {
  private readonly menu: Menu;
  private readonly orders: OrderRepository;

  constructor(menu: Menu, orders: OrderRepository) {
    this.menu = menu;
    this.orders = orders;
  }

  async execute(input: PlaceOrderInput, output: PlaceOrderOutput): Promise<void> {
    if (input.items.length === 0) return output.rejected({ reason: 'empty-order' });
    const lines: OrderLine[] = [];
    for (const { itemId, quantity } of input.items) {
      const item = await this.menu.findItem(itemId);
      if (!item) return output.rejected({ reason: 'unknown-item', itemId });
      if (!item.available) return output.rejected({ reason: 'sold-out', itemName: item.name });
      lines.push({ itemId: item.id, name: item.name, unitPrice: item.price, quantity });
    }
    const order = new Order(await this.orders.nextId(), input.customerName, lines);
    await this.orders.save(order);
    output.placed(toPlacedOrder(order));
  }
}
```

**Step 4. Map the entity to the response model.** Below the class, one small function does the
copying from lesson 7.3:

```typescript
// src/orders/place-order.ts (continued)
function toPlacedOrder(order: Order): PlacedOrder {
  return {
    orderId: order.id,
    customerName: order.customerName,
    lines: order.lines.map((l) => ({
      name: l.name,
      quantity: l.quantity,
      lineTotalCents: l.unitPrice.times(l.quantity).cents,
    })),
    totalCents: order.total().cents,
  };
}
```

**Step 5. See a rejection arrive as data.** A test can pass a tiny output that just records what it
was told:

```typescript
// test/place-order-ports.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { Money } from '../src/orders/money.ts';
import { PlaceOrder, type PlaceOrderRejection } from '../src/orders/place-order.ts';

test('a sold-out item is reported as a rejection', async () => {
  const scone = { id: 'scone', name: 'Scone', price: Money.ofCents(275), available: false };
  const menu = { findItem: async () => scone };
  const orders = { nextId: async () => 'order-1', save: async () => {}, findById: async () => undefined };
  const rejections: PlaceOrderRejection[] = [];

  await new PlaceOrder(menu, orders).execute(
    { customerName: 'Tom', items: [{ itemId: 'scone', quantity: 1 }] },
    { placed: () => {}, rejected: (r) => rejections.push(r) },
  );

  assert.deepEqual(rejections, [{ reason: 'sold-out', itemName: 'Scone' }]);
});
```

Run `node --test "**/*.test.ts"` and it passes. The test checks *which* rejection happened, with no
message text involved; turning `sold-out` into a sentence is the presenter's job.

## One request across the boundary

> **Key idea:** control goes **in** through one port and **out** through the other.

```sequence
@steps
actor ctl: Controller | web or terminal @blue
actor uc: PlaceOrder | use case @primary
actor pr: Presenter | output port @green
ctl -> uc: execute(input, presenter)
= The controller has built a PlaceOrderInput and calls the input port.
note uc: Menu, Order, save @neutral
= Inside, the interactor loads the items, lets Order check its rules, and saves through OrderRepository.
uc -> pr: placed(order) or rejected(reason)
= The interactor calls the output port. It never knows which presenter it is.
ctl -> pr: read the view model
= Back in the controller, the presenter holds what to show (lesson 9.2).
```

Each request gets a fresh presenter, passed in as a parameter. That keeps two customers' answers
apart when requests arrive at the same time.

> **You might think:** an output port is overkill; returning a value is simpler.
>
> **Actually:** returning plain data is a fine choice for simple use cases. The output port pays off
> when there are **several kinds of outcome**, as here, because each becomes its own method.

## Common mistakes

- **Using exceptions for normal outcomes.** "Sold out" and "not found" are answers; report them through
  the output port. Keep exceptions for real failures, such as a broken database.
- **Putting message text in rejections.** `{ reason: 'sold-out' }` is a fact; the sentence belongs to
  the presenter.
- **Declaring ports in the adapters.** Both ports belong to the use case. If they lived in `web/`,
  the use case would import from the web.

## Recap

- The input port is the interface callers use; the output port is how the use case reports back.
- Both are declared in the use-case layer; controllers call the input port, presenters implement the
  output port.
- Expected outcomes such as "sold out" are reported as data, often as a union type.
- A request flows in through one port and out through the other, with dependencies pointing inwards.

**You now know how a use case talks to the world through ports.** Next, chapter 9 writes the
adapters on the other side: controllers, presenters and gateways.
