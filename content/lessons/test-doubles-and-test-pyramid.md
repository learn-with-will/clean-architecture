---
slug: test-doubles-and-test-pyramid
title: "Test doubles and the test pyramid"
topic: testing
kind: concept
summary: "The five kinds of stand-in a test can use, from dummies to fakes, and how to balance many fast use-case tests with a few end-to-end ones."
goal: "Name the five kinds of test double, pick the right one for a test, and balance tests across the levels of the pyramid."
requires: [testing-through-the-boundary]
tags: [testing, test-doubles, mocks, test-pyramid]
related: [testing-through-the-boundary, gateways-and-repositories, controllers]
---
## Why you need it

> **Key idea:** "mock" means **five different things**, depending on who is talking.

Lesson 11.1 used a spy output and an in-memory gateway. Colleagues may call both "mocks", and a
library may call something else a mock entirely. The names matter, because each kind of stand-in
checks a different thing. And once tests are easy to write, a second question appears: how many tests
should go through the whole system, and how many should stop at the use case?

## Test doubles

> **Key idea:** a **test double** is any object that stands in for a real one during a test.

Gerard Meszaros introduced the general term **test double** (after a stunt double in films) and the
names for its five kinds. Martin Fowler's articles made them widely known. Here they are, with the
café's examples:

| Kind | What it does | In the café |
|---|---|---|
| **Dummy** | Is passed in but never used, only to fill a parameter | An output `{ placed() {}, rejected() {} }` in a test that only checks storage |
| **Stub** | Gives fixed answers to calls | A menu whose `findItem()` always returns a sold-out scone |
| **Spy** | Is a stub that also records how it was called | `SpyPlaceOrderOutput` from lesson 11.1 |
| **Mock** | Is set up with expectations beforehand and fails if they are not met | Usually made with a library |
| **Fake** | Really works, but with a shortcut unfit for production | `InMemoryOrders`: a real repository, kept in a `Map` |

Clean Architecture makes all five easy, because every port is a small interface you can implement in
a few lines.

## A stub and recorded calls

> **Key idea:** `node:test` can **record calls** for you with `mock.fn()`.

Node's test runner has a helper, `mock.fn()`, that wraps a function and remembers every call. Here it
stands in for both methods of the output port, with a stub menu:

```typescript
// test/doubles.test.ts
import { test, mock } from 'node:test';
import assert from 'node:assert/strict';
import { Money } from '../src/orders/money.ts';
import { PlaceOrder, type Menu, type PlacedOrder, type PlaceOrderRejection } from '../src/orders/place-order.ts';
import { InMemoryOrders } from '../src/db/in-memory-orders.ts';

test('a sold-out item is reported once and never placed', async () => {
  // Stub: always answers with the same sold-out scone.
  const menu: Menu = {
    findItem: async () => ({ id: 'scone', name: 'Scone', price: Money.ofCents(275), available: false }),
  };
  // Mock functions: they record every call, and the test checks them afterwards.
  const placed = mock.fn((_order: PlacedOrder) => {});
  const rejected = mock.fn((_rejection: PlaceOrderRejection) => {});

  await new PlaceOrder(menu, new InMemoryOrders()).execute(
    { customerName: 'Tom', items: [{ itemId: 'scone', quantity: 1 }] },
    { placed, rejected },
  );

  assert.equal(rejected.mock.callCount(), 1);
  assert.deepEqual(rejected.mock.calls[0].arguments, [{ reason: 'sold-out', itemName: 'Scone' }]);
  assert.equal(placed.mock.callCount(), 0);
});
```

Note the naming trap: Node calls these "mock functions", but because they record calls and are
checked *afterwards*, Meszaros' vocabulary would call them **spies**. A strict mock is told what to
expect *before* the code runs. The test also uses a **fake** (`InMemoryOrders`) for storage.

> **You might think:** more mocking makes better tests.
>
> **Actually:** every call you assert on is a detail the test locks in. Prefer checking **results**
> (what was reported, what was saved) over checking **which calls happened in which order**.

## The test pyramid

> **Key idea:** many **small** tests at the bottom, a few **big** ones at the top.

The **test pyramid** became widely known through Mike Cohn's book *Succeeding with Agile* (2009). Its
shape says how many tests of each size to write. Mapped onto the café:

| Level | What it tests | Café tests | Time each |
|---|---|---|---|
| Top: end to end | The whole system through a real adapter | One test through the real web server | about 49 ms |
| Middle: adapters | One adapter against the real technology | The SQLite round trip (lesson 9.3) | about 2 ms |
| Bottom: rules | Entities and use cases, with doubles | Order and use-case tests | about 1 ms |

The times are from one run of the café's tests on this course's machine; yours will differ, but the
ratio is typical. Here is the one end-to-end test, which starts the real server on a free port:

```typescript
// test/web-api.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import type { AddressInfo } from 'node:net';
import { PlaceOrder } from '../src/orders/place-order.ts';
import { CancelOrder } from '../src/orders/cancel-order.ts';
import { InMemoryOrders } from '../src/db/in-memory-orders.ts';
import { StaticMenu } from '../src/db/static-menu.ts';
import { OrderController } from '../src/web/order-controller.ts';
import { createWebServer } from '../src/web/web-server.ts';

test('the web API places an order end to end', async () => {
  const orders = new InMemoryOrders();
  const controller = new OrderController(new PlaceOrder(new StaticMenu(), orders), new CancelOrder(orders));
  const server = createWebServer(controller).listen(0);
  const { port } = server.address() as AddressInfo;
  const res = await fetch(`http://localhost:${port}/orders`, {
    method: 'POST',
    body: JSON.stringify({ customer: 'Mai', items: [{ itemId: 'latte', quantity: 2 }] }),
  });
  assert.equal(res.status, 201);
  assert.deepEqual(await res.json(), { id: 'order-1', total: '$9.00' });
  server.close();
});
```

`listen(0)` asks the system for any free port. This one test proves the controller, presenter, server
and use case are wired together correctly. It does not need to check every rule again: the fast tests
at the bottom already do that.

## The fragile test problem

> **Key idea:** tests coupled to **details** break when details change, even if nothing is wrong.

Martin describes the **fragile test problem**: when many tests go through the UI or know the
internal structure of the code, a harmless change (a renamed JSON field, a moved button, a split
class) breaks hundreds of tests at once. Teams then stop changing things, which defeats the purpose
of having tests.

The defence is the same one this course has used everywhere: depend on stable things. Tests that go
through the use case's ports depend only on request models, response models and rejections, which
change rarely.

## Common mistakes

- **An upside-down pyramid.** Mostly end-to-end tests means a slow, fragile suite. Push rule checks
  down to the use cases.
- **Asserting on every internal call.** Tests that check exact call sequences break on every
  refactoring. Check outcomes.
- **Fakes that drift from the real thing.** If `InMemoryOrders` behaves differently from SQLite, use
  the SQLite round-trip tests to keep them honest.

## Recap

- A test double stands in for a real object; the five kinds are dummy, stub, spy, mock and fake.
- `node:test`'s `mock.fn()` records calls (a spy, in Meszaros' terms).
- The test pyramid: many fast rule tests, some adapter tests, very few end-to-end tests.
- Tests that depend on details are fragile; testing through ports keeps them stable.

**You now know how to build a balanced test suite.** Next, lesson 11.3 puts all of Track 2 together
in one project.
