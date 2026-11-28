---
slug: main-component
title: "The Main component"
topic: composition-root
kind: task
summary: "Write main.ts, the one file that knows every concrete class. It creates the database, gateways, use cases and adapters, plugs them together and starts the café."
goal: "Write a composition root that wires the whole system by hand, and run the café through two different adapters."
requires: [gateways-and-repositories]
tags: [main, composition-root, wiring, dependency-injection]
related: [dependency-injection-and-ioc, di-containers, project-cafe-order-system]
---
## Why you need it

> **Key idea:** if nobody may call `new SqliteOrders()`, **somebody** still has to.

Chapters 6 to 9 produced a set of parts that never create each other. `PlaceOrder` receives a `Menu`
and an `OrderRepository`; `OrderController` receives the use cases; `createWebServer` receives the
controller. That is what keeps the dependencies pointing inwards. But a program needs real objects at
some point, created in the right order and handed to each other.

That job goes to one place, at the very edge of the system.

## The Main component

> **Key idea:** Main is the **lowest-level**, most concrete part of the system, and that is fine.

Martin calls this part the **Main component**. It creates all the concrete objects, connects them,
and then hands control to the system. Because it knows every detail (which database file, which port,
which presenter), it is the lowest-level code there is: further out than any adapter.

You will also see it called the **composition root**: the one place where the program is composed
from its parts. Martin's view is that Main is just another plugin: you could have one Main for the
real café, another for tests, and another for a demo, each wiring the same parts differently.

Because nothing imports Main, everything it knows stays out of the rest of the code. All of
the Dependency Rule's "dirt" (concrete classes, file names, settings) collects in this one file.

## Try it

You need the files from lessons 7.2 to 9.3. `CancelOrder` (*cancel an order*) follows the same pattern
as `PlaceOrder`; you can copy it from lesson 11.3, or remove the two lines that mention it.

**Step 1. Write `src/main.ts`.**

```typescript
// src/main.ts
import { createInterface } from 'node:readline/promises';
import { DatabaseSync } from 'node:sqlite';
import { PlaceOrder } from './orders/place-order.ts';
import { CancelOrder } from './orders/cancel-order.ts';
import { SqliteOrders } from './db/sqlite-orders.ts';
import { StaticMenu } from './db/static-menu.ts';
import { OrderController } from './web/order-controller.ts';
import { createWebServer } from './web/web-server.ts';
import { TerminalController } from './terminal/terminal-controller.ts';

const orders = new SqliteOrders(new DatabaseSync('cafe.db'));
const placeOrder = new PlaceOrder(new StaticMenu(), orders);
const cancelOrder = new CancelOrder(orders);

if (process.argv[2] === 'terminal') {
  const terminal = new TerminalController(placeOrder);
  const rl = createInterface({ input: process.stdin, output: process.stdout });
  for await (const line of rl) console.log(await terminal.handle(line));
} else {
  const server = createWebServer(new OrderController(placeOrder, cancelOrder));
  server.listen(3000, () => console.log('Café orders on http://localhost:3000'));
}
```

Read it from the bottom of the stack up: a database connection, the gateways, the use cases that need
them, then the adapters that need the use cases. Each `new` receives what it needs from the lines
above. Both adapters share the same `placeOrder`, so both see the same orders.

**Step 2. Run the counter terminal.** Start it with `node src/main.ts terminal` and type orders, or
pipe three lines in from bash:

```bash
printf 'Mai latte:2 croissant\nTom scone\nAnn latte:0\n' | node src/main.ts terminal
```

```text
Order cf15ae15 for Mai
2 x Latte              $9.00
1 x Croissant          $3.00
TOTAL                 $12.00
SOLD OUT: Scone
Type: NAME item[:quantity] ...  for example: Mai latte:2 croissant
```

The order id is random (the SQLite gateway makes it with `randomUUID()`), so yours will differ. A
`cafe.db` file now exists next to `src/`.

**Step 3. Run the web API.** Start `node src/main.ts` in one terminal; in a second bash terminal:

```bash
curl -X POST http://localhost:3000/orders -d '{"customer":"Mai","items":[{"itemId":"latte","quantity":2},{"itemId":"croissant"}]}'
curl -X POST http://localhost:3000/orders -d '{"customer":"Tom","items":[{"itemId":"scone"}]}'
```

```text
{"id":"39f75d15","total":"$12.00"}
{"error":"Sorry, Scone is sold out today."}
```

Same use case, same database, a completely different way in and out.

## Changing the wiring

> **Key idea:** to change a detail, change **one line** in Main.

- **Run without a database file:** replace `new SqliteOrders(new DatabaseSync('cafe.db'))` with
  `new InMemoryOrders()` (and import it). Nothing else changes, because both implement
  `OrderRepository`.
- **A different menu:** pass another `Menu` implementation to `PlaceOrder`.
- **Tests:** a test is its own small Main. It creates `PlaceOrder` with an in-memory gateway and a spy
  presenter (lesson 11.1).

If you forget an argument, TypeScript catches it before anything runs. Leaving out the repository
gives `error TS2554: Expected 2 arguments, but got 1.` Wiring by hand is checked by the compiler.

> **You might think:** wiring everything by hand will become unmanageable.
>
> **Actually:** for a system this size it is about a dozen lines and the compiler checks all of them.
> Lesson 10.2 looks at when a container starts to pay for itself.

## Settings belong here too

> **Key idea:** file names, ports and keys are details; Main **reads** them and passes them in.

`'cafe.db'` and `3000` are written in `main.ts` and nowhere else. A real deployment would read them
from environment variables in the same place, for example `process.env.PORT ?? 3000`, and pass the
values in. No use case or entity ever reads `process.env`.

## Common mistakes

- **`new` scattered through the code.** A use case that creates its own gateway has chosen a detail;
  the choice belongs to Main.
- **Business logic in Main.** Main connects parts and starts the program. An `if` about orders
  belongs in a use case.
- **Importing Main from elsewhere.** If another file imports `main.ts`, the dirtiest code becomes a
  dependency. Nothing should import Main.

## Recap

- The Main component (composition root) is the one place that creates concrete objects and connects
  them.
- It is the lowest-level code in the system; nothing imports it.
- Swapping a detail, such as SQLite for memory, is a one-line change in Main.
- Wiring by hand is checked by the TypeScript compiler.

**You now have a running café.** Next, lesson 10.2 looks at dependency injection containers, which
automate this wiring.
