---
slug: project-cafe-order-system
title: "Project: the café order system"
topic: testing
kind: build
summary: "Put Track 2 together: entities, two use cases, web and terminal adapters, SQLite, a composition root and tests, then trace one request through every file."
goal: "Assemble a complete system in Clean Architecture style and follow one request through every layer."
requires: [test-doubles-and-test-pyramid]
tags: [project, clean-architecture, typescript, node]
related: [main-component, testing-through-the-boundary, input-and-output-ports]
---
## What you'll build

> **Key idea:** every part from Track 2, working **together** for the first time.

The finished café order system:

- takes orders from a **web API** (`POST /orders`) and from a **counter terminal**;
- cancels orders through the web (`POST /orders/<id>/cancel`), but only before the kitchen starts;
- stores orders in **SQLite**, or in memory for tests;
- has a test suite with rule tests, an adapter test and one end-to-end test.

Everything runs on Node 24 with nothing to install. Here is where every file lives and which layer it
belongs to:

```text
src/
  orders/                      entities and use cases (the inside)
    money.ts                   value object          lesson 6.2
    order.ts                   entity                lessons 6.1, 9.3
    order-repository.ts        driven port           lesson 8.2
    place-order.ts             use case + its ports  lessons 7.2, 8.2
    cancel-order.ts            use case + its ports  this lesson
  db/                          driven adapters (gateways)
    in-memory-orders.ts        lesson 9.3
    sqlite-orders.ts           lesson 9.3
    static-menu.ts             lesson 9.3
  web/                         driving adapter
    order-controller.ts        controller            lesson 9.1
    json-presenters.ts         presenters            lesson 9.2
    web-server.ts              framework glue        lesson 9.1
  terminal/                    driving adapter
    terminal-controller.ts     lesson 9.1
    receipt-presenter.ts       lesson 9.2
  main.ts                      composition root      lesson 10.1
test/                          lessons 6.1, 9.3, 11.1, 11.2
```

## Steps

**Step 1. Entities.** Write `money.ts` (lesson 6.2) and `order.ts` (lesson 6.1, plus `restore()`
from lesson 9.3). Run the entity tests before going on.

**Step 2. Place an order.** Write `order-repository.ts` and the final `place-order.ts` with its input
and output ports (lessons 7.2 and 8.2).

**Step 3. Cancel an order.** This use case is new in this lesson, but it follows exactly the same
pattern. First the ports:

```typescript
// src/orders/cancel-order.ts
import type { OrderRepository } from './order-repository.ts';
import type { OrderStatus } from './order.ts';

export interface CancelOrderInput {
  orderId: string;
}

export type CancelOrderRejection =
  | { reason: 'not-found'; orderId: string }
  | { reason: 'too-late'; status: OrderStatus };

export interface CancelOrderOutput {
  cancelled(orderId: string): void;
  rejected(rejection: CancelOrderRejection): void;
}

export interface CancelOrderUseCase {
  execute(input: CancelOrderInput, output: CancelOrderOutput): Promise<void>;
}
```

Then the interactor. It asks the entity whether cancelling is allowed instead of checking the status
itself (lesson 6.3):

```typescript
// src/orders/cancel-order.ts (continued)
export class CancelOrder implements CancelOrderUseCase {
  private readonly orders: OrderRepository;

  constructor(orders: OrderRepository) {
    this.orders = orders;
  }

  async execute(input: CancelOrderInput, output: CancelOrderOutput): Promise<void> {
    const order = await this.orders.findById(input.orderId);
    if (!order) return output.rejected({ reason: 'not-found', orderId: input.orderId });
    if (!order.canBeCancelled()) return output.rejected({ reason: 'too-late', status: order.status });

    order.cancel();
    await this.orders.save(order);
    output.cancelled(order.id);
  }
}
```

**Step 4. Gateways.** Write the three files in `src/db/` (lesson 9.3).

**Step 5. Presenters and controllers.** Write `json-presenters.ts` with both presenters, the two
controllers and `web-server.ts` (lessons 9.1 and 9.2). `JsonCancelOrderPresenter` follows the same
pattern as the place-order one:

```typescript
// src/web/json-presenters.ts (continued)
export class JsonCancelOrderPresenter implements CancelOrderOutput {
  viewModel: HttpViewModel = { status: 500, body: { error: 'No result' } };

  cancelled(orderId: string): void {
    this.viewModel = { status: 200, body: { id: orderId, status: 'cancelled' } };
  }

  rejected(rejection: CancelOrderRejection): void {
    this.viewModel = rejection.reason === 'not-found'
      ? { status: 404, body: { error: `No order ${rejection.orderId}.` } }
      : { status: 409, body: { error: `Too late: the order is already ${rejection.status}.` } };
  }
}
```

Add `import type { CancelOrderOutput, CancelOrderRejection } from '../orders/cancel-order.ts';` at the
top of that file, and give `OrderController` its `cancel()` method:

```typescript
// src/web/order-controller.ts (inside the class)
  async cancel(orderId: string): Promise<HttpViewModel> {
    const presenter = new JsonCancelOrderPresenter();
    await this.cancelOrder.execute({ orderId }, presenter);
    return presenter.viewModel;
  }
```

**Step 6. Main.** Write `main.ts` (lesson 10.1).

**Step 7. Tests.** Write the tests from lessons 6.1, 9.3, 11.1 and 11.2.

## Check your work

**The test suite.** Run `node --test "**/*.test.ts"`. All nine tests pass; the end of the output:

```text
✔ placing an order saves it and reports the total (1.6009ms)
✔ a sold-out item is rejected and nothing is saved (0.8325ms)
✔ an order survives a round trip through SQLite (1.7386ms)
✔ the web API places an order end to end (48.3895ms)
ℹ tests 9
ℹ suites 0
ℹ pass 9
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 283.6178
```

**The web API.** Start `node src/main.ts`, then from a second bash terminal place an order and cancel
it twice (use the id you get back):

```bash
curl -X POST http://localhost:3000/orders -d '{"customer":"Ann","items":[{"itemId":"latte"}]}'
curl -X POST http://localhost:3000/orders/494ac147/cancel
curl -X POST http://localhost:3000/orders/494ac147/cancel
```

```text
{"id":"494ac147","total":"$4.50"}
{"id":"494ac147","status":"cancelled"}
{"error":"Too late: the order is already cancelled."}
```

**The Dependency Rule.** List the imports of the inside:

```bash
grep -h "^import" src/orders/*.ts
```

Every line should point at `./` files in the same folder. If you see `node:sqlite`, `node:http`,
`../db/`, `../web/` or `../terminal/`, an arrow points outwards; lesson 5.3 shows how to fix it.

### Trace one request

Follow one order through every file, and you have seen the whole architecture. When Ann's order arrives over the web:

1. `web-server.ts` (framework) reads the body and calls `controller.place(json)`.
2. `order-controller.ts` (adapter) checks the shape, builds a `PlaceOrderInput`, creates a
   `JsonPlaceOrderPresenter`, and calls the **input port** `execute()`.
3. `place-order.ts` (use case) asks the `Menu` port for the latte; `static-menu.ts` answers.
4. `place-order.ts` creates an `Order`; `order.ts` (entity) checks its rules.
5. `place-order.ts` saves through the `OrderRepository` port; `sqlite-orders.ts` writes two tables.
6. `place-order.ts` calls `placed()` on the **output port** with a `PlacedOrder`.
7. `json-presenters.ts` (adapter) turns 450 cents into `"$4.50"` and status 201.
8. `web-server.ts` writes the view model to the response, without any decisions of its own.

Control went out to the edge and back twice (steps 3 and 5) and ended at the presenter. Yet no file in
`src/orders/` mentions any file outside it.

## Recap

- The finished system has two use cases, two driving adapters, two kinds of storage and one Main.
- `CancelOrder` follows the same pattern as `PlaceOrder`: ports, interactor, entity rule, output port.
- Tests cover rules at the bottom, one adapter in the middle, and one end-to-end path at the top.
- A single `grep` over the imports checks the Dependency Rule.

**You have built a complete system in Clean Architecture style.** Track 3 now looks at larger
questions: components, packaging, boundaries and when not to use all of this. You can take
chapters 12 to 15 in any order.
