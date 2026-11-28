---
slug: gateways-and-repositories
title: "Gateways and repositories"
topic: interface-adapters
kind: task
summary: "Write the adapters behind the OrderRepository port, in memory for tests and in SQLite for the café, with all row mapping inside the gateway."
goal: "Implement a repository port twice, keep SQL and row mapping inside the gateway, and swap storage without touching the use cases."
requires: [presenters-and-view-models]
tags: [gateways, repositories, sqlite, persistence]
related: [input-and-output-ports, database-and-web-as-details, testing-through-the-boundary]
---
## Why you need it

> **Key idea:** the use cases need orders **saved**; they must not know **how**.

`PlaceOrder` and `CancelOrder` call `OrderRepository` (lesson 8.2) to get an id, save an order and
load it again. Somebody has to implement that port: in memory while testing, in a real database
for the café. That somebody is a **gateway**, the driven-side adapter.

## Gateways and repositories

> **Key idea:** a gateway **implements a port** the use case declared, using one storage technology.

Martin calls these adapters **database gateways**. Many codebases call the same thing a
**repository**: an object that looks like a collection of entities ("find order 7", "save this
order") and hides where they actually live. In the café the port is named `OrderRepository`, and
each class that implements it is a gateway.

| Gateway | Stores orders in | Used by |
|---|---|---|
| `InMemoryOrders` | A `Map` in memory | Tests, demos |
| `SqliteOrders` | A SQLite database file | The real café |

Both implement the same three methods, so the use cases work with either.

## Try it

**Step 1. Let the entity be rebuilt.** A gateway that loads an order must create an `Order` that is
already `preparing` or `cancelled`. Add this static method inside the `Order` class from lesson 6.1:

```typescript
// src/orders/order.ts (inside the class)
  static restore(id: string, customerName: string, lines: OrderLine[], status: OrderStatus): Order {
    const order = new Order(id, customerName, lines);
    order._status = status;
    return order;
  }
```

It still goes through the constructor, so a stored order with no lines is refused like any other.

**Step 2. Write the in-memory gateway.**

```typescript
// src/db/in-memory-orders.ts
import type { Order } from '../orders/order.ts';
import type { OrderRepository } from '../orders/order-repository.ts';

export class InMemoryOrders implements OrderRepository {
  private readonly orders = new Map<string, Order>();
  private counter = 0;

  async nextId(): Promise<string> {
    this.counter += 1;
    return `order-${this.counter}`;
  }

  async save(order: Order): Promise<void> {
    this.orders.set(order.id, order);
  }

  async findById(id: string): Promise<Order | undefined> {
    return this.orders.get(id);
  }
}
```

**Step 3. Write the SQLite gateway: setup and saving.** It uses `node:sqlite`, Node's built-in SQLite
module (its documentation for Node 24 marks it as a *release candidate*, not yet fully stable). The
database connection is passed in, so `main.ts` decides which file to use:

```typescript
// src/db/sqlite-orders.ts
import { randomUUID } from 'node:crypto';
import type { DatabaseSync } from 'node:sqlite';
import { Money } from '../orders/money.ts';
import { Order, type OrderStatus } from '../orders/order.ts';
import type { OrderRepository } from '../orders/order-repository.ts';

interface OrderRow { id: string; customer: string; status: string }
interface LineRow { item_id: string; name: string; unit_price_cents: number; quantity: number }

export class SqliteOrders implements OrderRepository {
  private readonly db: DatabaseSync;

  constructor(db: DatabaseSync) {
    this.db = db;
    db.exec(`CREATE TABLE IF NOT EXISTS orders (id TEXT PRIMARY KEY, customer TEXT, status TEXT);
      CREATE TABLE IF NOT EXISTS order_lines (order_id TEXT, item_id TEXT, name TEXT,
        unit_price_cents INTEGER, quantity INTEGER)`);
  }

  async nextId(): Promise<string> {
    return randomUUID().slice(0, 8);
  }
```

Continue the same class with `save()`. An order is spread over two tables, so saving happens in a
**transaction**: either every row is written, or none is.

```typescript
// src/db/sqlite-orders.ts (continued, inside the class)
  async save(order: Order): Promise<void> {
    this.db.exec('BEGIN');
    try {
      this.db.prepare('INSERT OR REPLACE INTO orders VALUES (?, ?, ?)')
        .run(order.id, order.customerName, order.status);
      this.db.prepare('DELETE FROM order_lines WHERE order_id = ?').run(order.id);
      const insert = this.db.prepare('INSERT INTO order_lines VALUES (?, ?, ?, ?, ?)');
      for (const l of order.lines) {
        insert.run(order.id, l.itemId, l.name, l.unitPrice.cents, l.quantity);
      }
      this.db.exec('COMMIT');
    } catch (error) {
      this.db.exec('ROLLBACK');
      throw error;
    }
  }
```

**Step 4. Load and map back.** Rows use database names (`unit_price_cents`); the entity uses the
café's (`unitPrice`, a `Money`). The gateway is the only place that knows both:

```typescript
// src/db/sqlite-orders.ts (continued, inside the class)
  async findById(id: string): Promise<Order | undefined> {
    const row = this.db.prepare('SELECT * FROM orders WHERE id = ?').get(id) as OrderRow | undefined;
    if (!row) return undefined;
    const lines = this.db.prepare('SELECT * FROM order_lines WHERE order_id = ?').all(id) as unknown as LineRow[];
    return Order.restore(row.id, row.customer, lines.map((l) => ({
      itemId: l.item_id,
      name: l.name,
      unitPrice: Money.ofCents(l.unit_price_cents),
      quantity: l.quantity,
    })), row.status as OrderStatus);
  }
}
```

The `as` casts tell TypeScript the shape of the rows; SQLite itself does not know TypeScript types.
That trust is safe here because the same class created the tables.

**Step 5. Prove the round trip.** A test against an in-memory SQLite database (`':memory:'`, no
file):

```typescript
// test/sqlite-orders.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { DatabaseSync } from 'node:sqlite';
import { Money } from '../src/orders/money.ts';
import { Order } from '../src/orders/order.ts';
import { SqliteOrders } from '../src/db/sqlite-orders.ts';

test('an order survives a round trip through SQLite', async () => {
  const orders = new SqliteOrders(new DatabaseSync(':memory:'));
  const order = new Order('order-1', 'Mai', [
    { itemId: 'latte', name: 'Latte', unitPrice: Money.ofCents(450), quantity: 2 },
  ]);
  order.cancel();

  await orders.save(order);
  const loaded = await orders.findById('order-1');

  assert.equal(loaded?.status, 'cancelled');
  assert.equal(loaded?.total().cents, 900);
  assert.equal(loaded?.lines[0].unitPrice.equals(Money.ofCents(450)), true);
});
```

```text
✔ an order survives a round trip through SQLite (1.7493ms)
ℹ tests 1
ℹ suites 0
ℹ pass 1
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 140.9087
```

## The schema does not drive the domain

> **Key idea:** design the entity for the **business**; let the gateway deal with the tables.

The tables split an order into `orders` and `order_lines`, because that is how relational databases
like it. The `Order` entity keeps its lines inside, because that is how the café thinks about an
order. Neither had to bend for the other: the gateway's mapping absorbs the difference. If the café
later stored orders as JSON documents, only this file would change.

The menu is a driven port too. For now a small `StaticMenu` gateway in `src/db/static-menu.ts` keeps
the café's three items in a `Map`; a database-backed menu would implement the same `Menu` interface.

## Common mistakes

- **SQL outside the gateway.** One query in a use case and the database is no longer swappable.
- **Returning rows instead of entities.** `{ unit_price_cents: 450 }` leaking out of the gateway
  makes the use cases depend on the table layout.
- **Skipping transactions.** Saving the order row and then failing on a line leaves half an order in
  the database.

## Recap

- A gateway implements a repository port with one storage technology; use cases only see the port.
- The in-memory gateway serves tests; the SQLite gateway serves the café. Both fit the same interface.
- All mapping between rows and entities lives in the gateway, so the schema never shapes the domain.
- `Order.restore()` lets a gateway rebuild an entity without skipping its rules.

**You now have every adapter the café needs.** Next, chapter 10 writes the one place that creates
them all and plugs them together.
