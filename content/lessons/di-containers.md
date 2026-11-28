---
slug: di-containers
title: "Dependency injection containers"
topic: composition-root
kind: concept
summary: "What a DI container does, shown with a 20-line one, what it costs compared with wiring by hand, and how to keep a framework's container out of the inner layers."
goal: "Explain what a DI container automates and what it hides, and keep container code in the outermost layer."
requires: [main-component]
tags: [di-container, dependency-injection, frameworks, composition-root]
related: [main-component, dependency-injection-and-ioc, frameworks-as-details]
---
## Why you need it

> **Key idea:** containers are **everywhere**, and they are easy to misuse.

Lesson 10.1 wired the café by hand in about a dozen lines. Many frameworks offer to do that wiring
for you with a **dependency injection container**: Angular, NestJS, ASP.NET Core and Spring all
have one. You will meet them in real projects.

To use one well, you need to know what it actually does, what it costs, and where its code may go.

## What a container does

> **Key idea:** a container **registers** how to make things and **resolves** them on request.

A **DI container** is an object that keeps a list of "how to create X" and, when asked for X, creates
it together with everything X needs. Real containers have many features, but the core fits in twenty
lines:

```typescript
// src/container.ts
type Factory<T> = (c: Container) => T;

export class Container {
  private readonly factories = new Map<string, Factory<unknown>>();
  private readonly instances = new Map<string, unknown>();

  register<T>(name: string, factory: Factory<T>): void {
    this.factories.set(name, factory);
  }

  resolve<T>(name: string): T {
    if (!this.instances.has(name)) {
      const factory = this.factories.get(name);
      if (!factory) throw new Error(`Nothing registered as "${name}"`);
      this.instances.set(name, factory(this));
    }
    return this.instances.get(name) as T;
  }
}
```

`register()` stores a recipe. `resolve()` follows it once, keeps the object, and returns the same
object every time after. Objects that exist only once per container like this are often called
**singletons**.

## Wiring the café with it

> **Key idea:** with a container, the wiring becomes a **list of recipes**.

```typescript
// src/main-container.ts
import { DatabaseSync } from 'node:sqlite';
import { Container } from './container.ts';
import { PlaceOrder, type Menu } from './orders/place-order.ts';
import type { OrderRepository } from './orders/order-repository.ts';
import { SqliteOrders } from './db/sqlite-orders.ts';
import { StaticMenu } from './db/static-menu.ts';
import { TerminalController } from './terminal/terminal-controller.ts';

const c = new Container();
c.register('orders', () => new SqliteOrders(new DatabaseSync(':memory:')));
c.register('menu', () => new StaticMenu());
c.register('placeOrder', (c) => new PlaceOrder(c.resolve<Menu>('menu'), c.resolve<OrderRepository>('orders')));
c.register('terminal', (c) => new TerminalController(c.resolve<PlaceOrder>('placeOrder')));

const terminal = c.resolve<TerminalController>('terminal');
console.log(await terminal.handle('Mai latte'));
console.log(c.resolve('placeOrder') === c.resolve('placeOrder'));
c.resolve('kitchen');
```

Running `node src/main-container.ts` prints (shortened at the end):

```text
Order 6c7e5681 for Mai
1 x Latte              $4.50
TOTAL                  $4.50
true
...
Error: Nothing registered as "kitchen"
```

The order works, and `true` shows the same `PlaceOrder` comes back each time. The last line shows the
container's main weakness.

## What it costs

> **Key idea:** a container trades **compile-time** checks for **run-time** ones.

| Wiring by hand | With a container |
|---|---|
| A missing argument is a compile error (`TS2554`) | A missing registration is an error **when the program runs** |
| You read the wiring top to bottom in one file | The wiring is spread over registrations, sometimes across files |
| Grows by one line per object | Grows by one registration per object, but saves passing things along |

The `kitchen` error above compiled without a complaint: TypeScript cannot know which names will be
registered. Real containers reduce this with typed tokens or decorators, and catch some mistakes at
startup, but the trade-off remains.

A container starts to pay off when a system has many objects with long chains of dependencies,
different lifetimes (one per request, one per app), or a framework that already uses one.

## Frameworks' containers

> **Key idea:** a framework's container is a **detail**; keep it at the edge.

Frameworks usually expect you to mark classes for their container, often with a **decorator** (a
`@Something()` line above a class). If the café's `PlaceOrder` carried a framework decorator, the
use case would import the framework: an outward dependency in the middle of the architecture.

Ways to keep the core clean:

- Leave use cases and entities as plain classes, and register them from outer code, as
  `main-container.ts` does with `register()` and a recipe.
- If the framework insists on its own annotations, put them on thin adapter classes in the outer
  layer that create or wrap the plain use cases.

A practical note for this course's setup: Node's built-in TypeScript support does not run
decorators at all, so the café's code avoids them anyway.

> **You might think:** using the framework's container is what "doing dependency injection" means.
>
> **Actually:** dependency injection is just passing things in (lesson 4.2). A container is one
> optional tool for it, and it belongs in the outermost layer like any other tool.

## Common mistakes

- **Resolving from the container inside use cases.** `container.resolve('orders')` inside
  `PlaceOrder` hides its dependencies and ties it to the container. Receive them in the constructor.
- **Framework decorators on entities.** The innermost layer then depends on a framework.
- **Adding a container to a small system.** For a dozen objects, hand wiring is shorter, clearer and
  checked by the compiler.

## Recap

- A DI container registers recipes for creating objects and resolves them, with their dependencies, on
  request.
- It saves wiring code, but turns some compile-time errors into run-time errors.
- A framework's container is a detail: keep its code and annotations out of entities and use cases.
- Hand wiring in Main is the default; reach for a container when the wiring becomes genuinely large.

**You now know both ways to wire a system.** Next, chapter 11 tests the café through its boundaries.
