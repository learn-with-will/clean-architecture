---
slug: flow-of-control
title: "Flow of control and source-code dependencies"
topic: dependency-rule
kind: concept
summary: "Why the order service can call the database at run time while its code never mentions the database: control flows outward, the source-code arrow points inward."
goal: "Tell a run-time call apart from a source-code dependency, and use an interface to make them point in opposite directions."
requires: [dependency-rule, dependency-inversion-principle]
tags: [dependency-rule, flow-of-control, interfaces, boundaries]
related: [dependency-rule, dependency-inversion-principle, tangled-dependencies]
---
## Why you need it

> **Key idea:** the Dependency Rule seems **impossible** until you separate two kinds of arrow.

The Dependency Rule from lesson 5.1 says the café's order rules must not know about the database.
But placing an order *has to* save it somewhere. The order code must make the save happen, so how can
it not know who does the saving?

Many people stop here and decide the rule is only a nice idea. It is not. The trick is that "A calls
B" and "A's code mentions B" are two different arrows, and they do not have to point the same way.
This lesson shows both arrows on real café code, then turns one of them around.

## Two kinds of arrow

> **Key idea:** a call happens at **run time**; a dependency is written in the **source code**.

- **Flow of control** is the order in which code runs. When `placeOrder()` runs and then the
  database's `insert()` runs, control has flowed from the order code to the database code. You only
  see this arrow while the program is running.
- **A source-code dependency** is a name written in a file: an `import`, a class name, a type. If
  `order-service.ts` contains the words `SqliteOrderStore`, it depends on that class. You can see this
  arrow without running anything, just by reading the file.

The Dependency Rule talks only about the second arrow. It says nothing about who calls whom.

> **You might think:** the inner code can never call outer code, so it can never save anything.
>
> **Actually:** inner code can **call** outer code all day. It just may not **name** it.

## The café before

> **Key idea:** in naive code both arrows point the **same way**: outward.

Here is the first version of the café's order code. The order service creates a SQLite store and
calls it:

```typescript
// src/orders/order-service.ts
import { SqliteOrderStore } from '../db/sqlite-order-store.ts';

export class OrderService {
  private readonly store = new SqliteOrderStore();

  placeOrder(id: string, customer: string, totalCents: number): void {
    // ...the café's rules: check the items, work out the total...
    this.store.insert(id, customer, totalCents);
  }
}
```

```typescript
// src/db/sqlite-order-store.ts
import { DatabaseSync } from 'node:sqlite';

export class SqliteOrderStore {
  private readonly db = new DatabaseSync(':memory:');

  constructor() {
    this.db.exec('CREATE TABLE orders (id TEXT PRIMARY KEY, customer TEXT, total_cents INTEGER)');
  }

  insert(id: string, customer: string, totalCents: number): void {
    this.db.prepare('INSERT INTO orders VALUES (?, ?, ?)').run(id, customer, totalCents);
  }
}
```

It works. But look at the first line of `order-service.ts`: the café's rules import the database
code. Both arrows point the same way, from the rules to the database:

- **Call at run time:** `placeOrder()` in the rules calls `insert()` in the database code.
- **Source-code dependency:** `order-service.ts` (the rules) imports `sqlite-order-store.ts` (the
  database code).

So any change to the database class (a new table layout, a different database, a test without a
database) means opening and changing the file with the café's rules. That is exactly the coupling
the Dependency Rule forbids.

## Turning one arrow around

> **Key idea:** the inner code declares an **interface**; the outer code implements it.

This is the Dependency Inversion Principle from lesson 4.1, used at a boundary. The order service
says what it needs, in its own file, and stops mentioning SQLite:

```typescript
// src/orders/order-service.ts
export interface OrderStore {
  insert(id: string, customer: string, totalCents: number): void;
}

export class OrderService {
  private readonly store: OrderStore;

  constructor(store: OrderStore) {
    this.store = store;
  }

  placeOrder(id: string, customer: string, totalCents: number): void {
    // ...the café's rules: check the items, work out the total...
    this.store.insert(id, customer, totalCents);
  }
}
```

```typescript
// src/db/sqlite-order-store.ts
import { DatabaseSync } from 'node:sqlite';
import type { OrderStore } from '../orders/order-service.ts';

export class SqliteOrderStore implements OrderStore {
  private readonly db = new DatabaseSync(':memory:');

  constructor() {
    this.db.exec('CREATE TABLE orders (id TEXT PRIMARY KEY, customer TEXT, total_cents INTEGER)');
  }

  insert(id: string, customer: string, totalCents: number): void {
    this.db.prepare('INSERT INTO orders VALUES (?, ?, ?)').run(id, customer, totalCents);
  }
}
```

Three things changed:

- `OrderStore` is an **interface**: a list of methods with no code behind them. It lives next to the
  café's rules, because the rules decide what they need.
- `OrderService` receives a store in its constructor instead of creating one (dependency injection,
  lesson 4.2).
- `SqliteOrderStore` now imports `OrderStore` and says `implements OrderStore`.

The `orders` folder no longer contains a single import of database code. The only arrow between the
two files now starts in the database file and points at the rules.

## Who plugs them together

> **Key idea:** one small outer file **creates** the real objects and connects them.

Someone still has to hand the SQLite store to the order service. That job goes to the outermost file
of the program:

```typescript
// src/main.ts
import { OrderService } from './orders/order-service.ts';
import { SqliteOrderStore } from './db/sqlite-order-store.ts';

const service = new OrderService(new SqliteOrderStore());
service.placeOrder('order-1', 'Mai', 1200);
console.log('saved');
```

Run it with `node src/main.ts` and it prints `saved`, exactly as before. Nothing changed for the
café; only the arrows did. Lesson 10.1 gives this file its proper name, the *Main component*.

## Both arrows together

> **Key idea:** control still flows **out**; the source-code arrows now point **in**.

Step through what happens when an order is placed:

```sequence
@steps
actor main: main.ts | creates both @neutral
actor service: Order rules | OrderService @primary
actor store: Database | SQLite store @amber
main -> store: new SqliteOrderStore()
= main.ts is the only file that knows the concrete database class. It creates it first.
main -> service: new OrderService(store)
= It passes the store in. The service only sees "something that is an OrderStore".
main -> service: placeOrder('order-1', 'Mai', 1200)
= The café asks for an order to be placed.
service -> store: insert('order-1', 'Mai', 1200)
= At run time, control flows outward: the rules call the database code...
store --> service: done
= ...even though order-service.ts never mentions SqliteOrderStore.
```

And here are the source-code dependencies of the same program, read straight from the `import`
lines:

| File | Imports |
|---|---|
| `main.ts` | `order-service.ts` and `sqlite-order-store.ts` |
| `sqlite-order-store.ts` | `order-service.ts` (for `OrderStore`) |
| `order-service.ts` | nothing |

No arrow leaves the café's rules; every arrow that touches them points at them. The call goes
outward; the dependency points inward. That
crossing is what makes the Dependency Rule possible, and you will see it at every boundary in the
rest of the course: for databases, for the web, for screens and for tests.

## Common mistakes

- **Putting the interface in the outer folder.** If `OrderStore` lives in `src/db/`, the rules must
  import from `db` to use it, and the arrow points outward again. The interface belongs to the side
  that *uses* it.
- **Reading call stacks as dependencies.** A debugger shows that the rules called SQLite code. That is
  flow of control; to check the Dependency Rule, read the `import` lines instead.
- **Letting the interface copy the database.** A method such as `runSql(query: string)` is an
  interface in name only: the rules still have to know about SQL. Name methods in the café's terms.

## Recap

- Flow of control is who calls whom at run time; a source-code dependency is a name written in a file.
- The Dependency Rule is about source-code dependencies only.
- An interface declared by the inner code, and implemented by the outer code, makes the two arrows
  point in opposite directions.
- One outer file, `main.ts`, creates the concrete objects and connects them.

**You now know how inner code can use outer code without naming it.** Next, lesson 5.3 untangles a
whole café script with this technique.
