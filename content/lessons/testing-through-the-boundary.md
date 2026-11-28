---
slug: testing-through-the-boundary
title: "Testing through the boundary"
topic: testing
kind: task
summary: "Test the café's use cases through their ports, with an in-memory gateway and a spy presenter: no web server, no database, and each test in about a millisecond."
goal: "Write use-case tests that call the input port and check the output port, using in-memory gateways and spy presenters."
requires: [di-containers]
tags: [testing, use-cases, spies, node-test]
related: [test-doubles-and-test-pyramid, gateways-and-repositories, input-and-output-ports]
---
## Why you need it

> **Key idea:** the café's rules deserve tests that are **fast**, **reliable** and **easy** to write.

You could test *place an order* by starting the web server, sending a real request and reading the
SQLite file afterwards. It works, but each test needs a free port and a clean database, takes much
longer, and breaks whenever the JSON format or a table changes, even if the café's rules did not.

Clean Architecture gives you a better place to test: the use case's own boundary. Everything on the
other side of it can be swapped for something simpler.

## The test boundary

> **Key idea:** call the **input port**, check the **output port**, and swap the driven side.

A use-case test plays the part of every adapter at once:

| Real system | In the test |
|---|---|
| Web or terminal controller calls the input port | The test calls `execute()` itself |
| A presenter receives the answer | A **spy** records what it was told |
| The SQLite gateway stores orders | `InMemoryOrders` from lesson 9.3 |
| The real menu | `StaticMenu`, or a tiny object written in the test |

Nothing in the test knows about HTTP, JSON, SQL or text formatting, so none of those can break it.

> **You might think:** testability is the reason to use Clean Architecture.
>
> **Actually:** it is a **result**. Code whose rules do not depend on details is automatically easy
> to test; you did not have to add anything for testing.

## Try it

You need the café code from chapters 6 to 10.

**Step 1. Write a spy output.** A **spy** implements the output port and simply remembers every
call, so the test can check them afterwards:

```typescript
// test/spy-outputs.ts
import type { PlacedOrder, PlaceOrderOutput, PlaceOrderRejection } from '../src/orders/place-order.ts';

export class SpyPlaceOrderOutput implements PlaceOrderOutput {
  placedOrders: PlacedOrder[] = [];
  rejections: PlaceOrderRejection[] = [];

  placed(order: PlacedOrder): void {
    this.placedOrders.push(order);
  }

  rejected(rejection: PlaceOrderRejection): void {
    this.rejections.push(rejection);
  }
}
```

The same file also holds `SpyCancelOutput`, built the same way for *cancel an order*'s output
port (`cancelled(orderId)` and `rejected(rejection)`).

**Step 2. Test the success and the rejection.** Each test wires its own small system, like a tiny
Main (lesson 10.1):

```typescript
// test/place-order.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { PlaceOrder } from '../src/orders/place-order.ts';
import { InMemoryOrders } from '../src/db/in-memory-orders.ts';
import { StaticMenu } from '../src/db/static-menu.ts';
import { SpyPlaceOrderOutput } from './spy-outputs.ts';

test('placing an order saves it and reports the total', async () => {
  const orders = new InMemoryOrders();
  const output = new SpyPlaceOrderOutput();

  await new PlaceOrder(new StaticMenu(), orders).execute(
    { customerName: 'Mai', items: [{ itemId: 'latte', quantity: 2 }, { itemId: 'croissant', quantity: 1 }] },
    output,
  );

  assert.equal(output.placedOrders[0].totalCents, 1200);
  assert.equal((await orders.findById('order-1'))?.status, 'placed');
});
```

Below it, in the same file, the sold-out case checks the rejection *and* that nothing was saved:

```typescript
// test/place-order.test.ts (continued)
test('a sold-out item is rejected and nothing is saved', async () => {
  const orders = new InMemoryOrders();
  const output = new SpyPlaceOrderOutput();

  await new PlaceOrder(new StaticMenu(), orders).execute(
    { customerName: 'Tom', items: [{ itemId: 'scone', quantity: 1 }] },
    output,
  );

  assert.deepEqual(output.rejections, [{ reason: 'sold-out', itemName: 'Scone' }]);
  assert.equal(await orders.findById('order-1'), undefined);
});
```

**Step 3. Test a rule that needs earlier state.** *Cancel an order* must refuse an order the kitchen
has started. The test puts that order into the in-memory gateway first:

```typescript
// test/cancel-order.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { CancelOrder } from '../src/orders/cancel-order.ts';
import { Money } from '../src/orders/money.ts';
import { Order } from '../src/orders/order.ts';
import { InMemoryOrders } from '../src/db/in-memory-orders.ts';
import { SpyCancelOutput } from './spy-outputs.ts';

const lines = [{ itemId: 'latte', name: 'Latte', unitPrice: Money.ofCents(450), quantity: 1 }];

test('an order the kitchen has started cannot be cancelled', async () => {
  const orders = new InMemoryOrders();
  const order = new Order('order-1', 'Mai', lines);
  order.startPreparing();
  await orders.save(order);
  const output = new SpyCancelOutput();

  await new CancelOrder(orders).execute({ orderId: 'order-1' }, output);

  assert.deepEqual(output.rejections, [{ reason: 'too-late', status: 'preparing' }]);
});
```

**Step 4. Run them.**

```bash
node --test test/place-order.test.ts test/cancel-order.test.ts
```

```text
✔ an order the kitchen has started cannot be cancelled (1.5087ms)
✔ placing an order saves it and reports the total (1.1998ms)
✔ a sold-out item is rejected and nothing is saved (0.7662ms)
ℹ tests 3
ℹ suites 0
ℹ pass 3
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 157.7384
```

Each test runs in one or two milliseconds; most of the 158 ms is Node starting up. You can run
hundreds of these on every save.

## What these tests do not cover

> **Key idea:** use-case tests check **rules**; adapters need a few tests of their own.

These tests say nothing about whether the SQLite gateway really stores orders, or whether the web
controller reads JSON correctly. Those are separate, smaller groups of tests: the SQLite round trip
from lesson 9.3, and one or two tests through the real web server (lesson 11.2). Each kind of test
checks one side of a boundary.

## Common mistakes

- **Testing rules through the UI.** A test that sends HTTP to check "sold out" breaks when the JSON
  changes. Test rules at the use-case boundary.
- **Checking message text.** Assert on `{ reason: 'sold-out' }`, not on "Sorry, Scone is sold out
  today." The wording belongs to the presenter and may change.
- **Sharing state between tests.** Create a fresh `InMemoryOrders` in each test, so tests can run in
  any order.

## Recap

- Test use cases at their boundary: call the input port, check what a spy output received.
- Swap driven adapters for in-memory ones; nothing in the test knows HTTP, JSON or SQL.
- Each test wires its own small system and runs in about a millisecond.
- Testability is a result of the Dependency Rule, not an extra feature.

**You now know where the café's most valuable tests live.** Next, lesson 11.2 names the different
kinds of stand-ins and how many tests of each kind to write.
