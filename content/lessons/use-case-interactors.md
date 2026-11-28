---
slug: use-case-interactors
title: "Use-case interactors"
topic: use-cases
kind: task
summary: "Write the café's PlaceOrder use case as one class: load what the rules need, let the Order entity decide, save, and report back with plain data."
goal: "Write a use-case interactor that coordinates entities and interfaces, and test it without a database."
requires: [entities, value-objects, use-cases]
tags: [use-cases, interactor, place-order, testing]
related: [use-cases, request-and-response-models, input-and-output-ports]
---
## Why you need it

> **Key idea:** a use case needs a **home** in the code, or its steps end up scattered.

Lesson 7.1 listed what *placing an order* means at Corner Café: look up each item on the menu, refuse
anything sold out, build the order, save it, and tell the customer the total. If those steps live in
a web route handler, the counter terminal has to copy them. If half of them live in the database
code, nobody can find them.

Clean Architecture gives each use case its own class, called an **interactor**. In this lesson you
write the café's first one, `PlaceOrder`, and prove it works without a web server or a database.

> **Interactor:** an object that carries out one use case. It takes plain input data, works with the
> entities, and returns or reports plain output data.

## The shape of an interactor

> **Key idea:** the interactor **coordinates**; the entities **decide**.

Almost every interactor follows the same four steps:

| Step | What happens in `PlaceOrder` | Who does it |
|---|---|---|
| 1. Load | Find each requested item on the menu. | The interactor, through an interface |
| 2. Decide | Build an `Order`, which checks its own rules and works out its total. | The `Order` entity |
| 3. Save | Store the new order. | The interactor, through an interface |
| 4. Report | Return the order's id and total as plain data. | The interactor |

Notice what is *not* in the table: SQL, HTTP, JSON, screens. The interactor knows the café's
workflow, and nothing about how the café's computers are built.

## Try it

You need Node 24 or later and the `Money` and `Order` classes from lessons 6.1 and 6.2 in
`src/orders/`. As a reminder, `Order` refuses an empty order or a quantity below 1 in its
constructor, and its `total()` method returns a `Money`.

**Step 1. Say what the use case needs from outside.** The interactor must look up menu items and
save orders, but it should not know where menus and orders are kept. So it declares two interfaces
in its own file, exactly like `OrderStore` in lesson 5.2:

```typescript
// src/orders/place-order.ts
import type { Money } from './money.ts';
import { Order, type OrderLine } from './order.ts';

export interface MenuItem {
  id: string;
  name: string;
  price: Money;
  available: boolean;
}

export interface Menu {
  findItem(itemId: string): Promise<MenuItem | undefined>;
}

export interface OrderRepository {
  nextId(): Promise<string>;
  save(order: Order): Promise<void>;
}
```

The methods return a `Promise` because a real menu or database answers later, not instantly.
`import type` marks imports that are only used as types; Node removes them when it runs the file.

**Step 2. Describe the data that goes in and comes out.** Below the interfaces, add two plain types.
They hold only strings and numbers, no classes:

```typescript
// src/orders/place-order.ts (continued)
export interface PlaceOrderInput {
  customerName: string;
  items: { itemId: string; quantity: number }[];
}

export interface PlaceOrderResult {
  orderId: string;
  totalCents: number;
}
```

Lesson 7.3 explains why the result is a `totalCents` number and not the `Order` itself.

**Step 3. Load what the rules need.** Turning the requested item ids into order lines is the
first step of the workflow. A small function in the same file does it:

```typescript
// src/orders/place-order.ts (continued)
async function loadLines(menu: Menu, wanted: PlaceOrderInput['items']): Promise<OrderLine[]> {
  const lines: OrderLine[] = [];
  for (const { itemId, quantity } of wanted) {
    const item = await menu.findItem(itemId);
    if (!item) throw new Error(`Unknown menu item: ${itemId}`);
    if (!item.available) throw new Error(`${item.name} is sold out`);
    lines.push({ itemId: item.id, name: item.name, unitPrice: item.price, quantity });
  }
  return lines;
}
```

`PlaceOrderInput['items']` means "the type of the `items` field of `PlaceOrderInput`", so the two
can never drift apart.

**Step 4. Write the interactor.** It receives its two helpers in the constructor (dependency
injection, lesson 4.2) and has one public method, `execute()`, with the four steps from the table:

```typescript
// src/orders/place-order.ts (continued)
export class PlaceOrder {
  private readonly menu: Menu;
  private readonly orders: OrderRepository;

  constructor(menu: Menu, orders: OrderRepository) {
    this.menu = menu;
    this.orders = orders;
  }

  async execute(input: PlaceOrderInput): Promise<PlaceOrderResult> {
    const lines = await loadLines(this.menu, input.items);                          // 1. load
    const order = new Order(await this.orders.nextId(), input.customerName, lines); // 2. decide
    await this.orders.save(order);                                                  // 3. save
    return { orderId: order.id, totalCents: order.total().cents };                  // 4. report
  }
}
```

The fields are written out in full instead of `constructor(private menu: Menu)`. That shorter
TypeScript form is not supported when Node runs `.ts` files directly; it stops with a syntax error.

Look at what the interactor checks itself and what it leaves to `Order`. "Is the scone sold out?" is
a question about today's menu, so it belongs to this use case. "Can an order be empty?" is true for
every order the café will ever take, so `Order` answers it, and the interactor does not repeat it.

**Step 5. Test it without a database.** Because the interactor only knows two interfaces, a test can
hand it simple in-memory versions. Put them in two small helper files, then write the test:

```typescript
// test/fake-menu.ts
import { Money } from '../src/orders/money.ts';
import type { Menu, MenuItem } from '../src/orders/place-order.ts';

export class FakeMenu implements Menu {
  private readonly items: Map<string, MenuItem>;
  constructor(items: MenuItem[]) {
    this.items = new Map(items.map((item) => [item.id, item]));
  }
  async findItem(itemId: string) {
    return this.items.get(itemId);
  }
}

export const cafeMenu = new FakeMenu([
  { id: 'latte', name: 'Latte', price: Money.ofCents(450), available: true },
  { id: 'croissant', name: 'Croissant', price: Money.ofCents(300), available: true },
  { id: 'scone', name: 'Scone', price: Money.ofCents(275), available: false },
]);
```

```typescript
// test/in-memory-orders.ts
import type { Order } from '../src/orders/order.ts';
import type { OrderRepository } from '../src/orders/place-order.ts';

export class InMemoryOrders implements OrderRepository {
  readonly saved: Order[] = [];
  private counter = 0;
  async nextId() {
    this.counter += 1;
    return `order-${this.counter}`;
  }
  async save(order: Order) {
    this.saved.push(order);
  }
}
```

```typescript
// test/place-order.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { PlaceOrder } from '../src/orders/place-order.ts';
import { cafeMenu as menu } from './fake-menu.ts';
import { InMemoryOrders } from './in-memory-orders.ts';

test('places an order and reports its total', async () => {
  const orders = new InMemoryOrders();
  const result = await new PlaceOrder(menu, orders).execute({
    customerName: 'Mai',
    items: [{ itemId: 'latte', quantity: 2 }, { itemId: 'croissant', quantity: 1 }],
  });
  assert.deepEqual(result, { orderId: 'order-1', totalCents: 1200 });
  assert.equal(orders.saved.length, 1);
});

test('refuses a sold-out item and saves nothing', async () => {
  const orders = new InMemoryOrders();
  await assert.rejects(
    new PlaceOrder(menu, orders).execute({ customerName: 'Mai', items: [{ itemId: 'scone', quantity: 1 }] }),
    /Scone is sold out/,
  );
  assert.equal(orders.saved.length, 0);
});
```

Run every test file in the project:

```bash
node --test "**/*.test.ts"
```

The quotes matter: they let Node look for the files itself, the same way in every terminal. Without
a pattern, Node would also run every other file in the `test` folder, including the two helpers. The
output looks like this (the times differ on every run):

```text
✔ places an order and reports its total (1.7142ms)
✔ refuses a sold-out item and saves nothing (0.4942ms)
ℹ tests 2
ℹ suites 0
ℹ pass 2
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 160.5751
```

Two lattes at 450 cents and one croissant at 300 cents make 1200 cents, and the sold-out scone is
refused before anything is saved. No web server, no database, and the whole run takes a fraction of
a second. Chapter 11 builds on this way of testing.

## One interactor per use case

> **Key idea:** each use case gets its **own** class with one job.

When the café adds *cancel an order*, it gets a new `CancelOrder` interactor next to `PlaceOrder`,
not a new method on a big `OrderService`. Small interactors are easy to find (the file name is the
use case), easy to test, and a change to cancelling cannot break placing. This is the Single
Responsibility Principle from lesson 3.1: each interactor changes for one reason.

## Common mistakes

- **Putting business rules in the interactor.** If `PlaceOrder` adds up the prices itself, the next
  use case that needs a total will copy the sum. Rules that are always true go in the entity.
- **Importing a concrete class.** `import { SqliteOrders } from '../db/...'` inside the interactor
  breaks the Dependency Rule. Declare an interface instead, as in step 1.
- **Returning the entity.** Returning `order` lets outer code call `order.cancel()` or depend on the
  class's shape. Return plain data (lesson 7.3).
- **A "service" with every use case in it.** One class with `place()`, `cancel()`, `refund()` and
  `report()` grows into the tangle chapter 2 warned about.

## Recap

- An interactor is one class for one use case, with an `execute()` method.
- It follows four steps: load, let the entities decide, save, report.
- It talks to the outside only through interfaces it declares itself.
- Rules that are always true live in the entity; the interactor only coordinates.
- Because it has no database or web code, it can be tested with simple in-memory objects.

**You now know how to write a use case as an interactor.** Next, lesson 7.3 looks closely at the plain
data that goes in and comes out.
