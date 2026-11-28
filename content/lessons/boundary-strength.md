---
slug: boundary-strength
title: "Boundary strength"
topic: boundaries
kind: concept
summary: "From folders to packages to processes to services: what each kind of boundary costs and what it buys, with the café's own measured call costs."
goal: "Compare the kinds of boundary a system can have and choose the weakest one that does the job."
requires: [enforcing-the-dependency-rule]
tags: [boundaries, deployment, services, monolith]
related: [partial-boundaries, services, packaging-strategies]
---
## Why you need it

> **Key idea:** "draw a boundary" can mean **five very different things**.

So far every boundary in the café has been a line in the source code: an interface, a folder, a rule
that `orders/` imports nothing outside itself. But teams also draw boundaries between npm packages,
between programs, and between services on different machines. Each kind is stronger than the last,
and each costs more.

Picking the wrong strength is expensive in both directions: too weak and parts tangle, too strong and
every small change needs network calls, versioning and deployments.

## The kinds of boundary

> **Key idea:** boundaries differ in **how separately** the two sides can be built, deployed and run.

Martin describes the forms a boundary can take, from weakest to strongest:

| Boundary | The two sides are… | In the café |
|---|---|---|
| Source code | Files and folders in one program | `orders/` vs `web/` today |
| Deployment unit | Separately built packages, loaded into one program | `@cafe/orders` as an npm package |
| Local process | Separate programs on one machine, talking through sockets or pipes | A kitchen screen program next to the till |
| Service | Programs talking over a network | An online-ordering service in the cloud |

Martin also mentions threads, and points out they are not boundaries at all: a thread is a way to
run code, not a way to separate it.

All of them can obey the Dependency Rule. A boundary's strength is about *deployment and running*,
not about whether the arrows point the right way.

## Modes of decoupling

> **Key idea:** you can decouple at the **source**, **deployment** or **service** level.

Martin groups the same idea into three modes of decoupling:

- **Source level:** one program; parts are separated by interfaces and imports. Changing one part
  still means rebuilding and redeploying the whole program.
- **Deployment level:** parts are separate units (packages, libraries) that can be built and
  versioned on their own, but still run in one process.
- **Service level:** parts run separately and talk only over the network, through data.

The café is decoupled at the source level. That is the default Martin suggests: start there, and move
a boundary to a stronger mode only when there is a real need, such as a part that must scale or be
deployed on its own.

## What crossing costs

> **Key idea:** a stronger boundary turns cheap **calls** into expensive **messages**.

Crossing a source-level boundary is a function call. Crossing a service boundary means turning data
into JSON, sending it, waiting, and turning it back. To see the difference, this script places 1,000
orders through the same `PlaceOrder` use case, once by calling it directly and once through the café's
own web API on the same computer:

```typescript
// tools/boundary-cost.ts
import type { AddressInfo } from 'node:net';
import { PlaceOrder } from '../src/orders/place-order.ts';
import { CancelOrder } from '../src/orders/cancel-order.ts';
import { InMemoryOrders } from '../src/db/in-memory-orders.ts';
import { StaticMenu } from '../src/db/static-menu.ts';
import { OrderController } from '../src/web/order-controller.ts';
import { createWebServer } from '../src/web/web-server.ts';

const orders = new InMemoryOrders();
const placeOrder = new PlaceOrder(new StaticMenu(), orders);
const input = { customerName: 'Mai', items: [{ itemId: 'latte', quantity: 2 }] };
const output = { placed() {}, rejected() {} };
const runs = 1000;

let start = performance.now();
for (let i = 0; i < runs; i++) await placeOrder.execute(input, output);
const inProcess = (performance.now() - start) / runs;
```

```typescript
// tools/boundary-cost.ts (continued)
const server = createWebServer(new OrderController(placeOrder, new CancelOrder(orders))).listen(0);
const { port } = server.address() as AddressInfo;
const body = JSON.stringify({ customer: 'Mai', items: [{ itemId: 'latte', quantity: 2 }] });
start = performance.now();
for (let i = 0; i < runs; i++) await (await fetch(`http://localhost:${port}/orders`, { method: 'POST', body })).text();
const overHttp = (performance.now() - start) / runs;
server.close();

console.log(`function call:      ${(inProcess * 1000).toFixed(1)} µs per order`);
console.log(`HTTP on localhost:  ${(overHttp * 1000).toFixed(1)} µs per order`);
console.log(`ratio:              about ${Math.round(overHttp / inProcess)}x`);
```

One run of `node tools/boundary-cost.ts` on the computer used for this course:

```text
function call:      2.1 µs per order
HTTP on localhost:  2370.9 µs per order
ratio:              about 1121x
```

Three runs gave ratios between about 1,100 and 1,200. Your numbers will differ, but the size of the
gap is the point: even without a real network, the HTTP round trip is three orders of magnitude
slower. Across a real network it is slower still, and it can also *fail*, which a function call
practically never does.

> **You might think:** a stronger boundary is always a cleaner design.
>
> **Actually:** strength adds cost and new kinds of failure. Cleanliness comes from the **direction**
> of dependencies, which you can get at any strength.

## What each step buys

> **Key idea:** choose the **weakest** boundary that gives you what you need.

| You need… | Weakest boundary that gives it |
|---|---|
| Parts that can change independently in the code | Source code (interfaces, folders, checks) |
| Parts other projects can reuse and version | Deployment unit (a package) |
| A part that keeps running if another crashes | Local process |
| A part that scales, deploys or is owned separately | Service |

## Common mistakes

- **Jumping straight to services.** The café does not need a network between taking an order and
  saving it. Every service boundary must earn its cost.
- **Chatty boundaries.** An interface that is fine as a function call (many small calls) becomes
  painfully slow as a service. Design messages for the strength of the boundary.
- **Thinking a strong boundary fixes bad dependencies.** Two services that know each other's
  internals are as coupled as two tangled files, just slower.

## Recap

- Boundaries range from source code to deployment units, local processes and services.
- Martin's three modes of decoupling: source, deployment and service level. Start at the source level.
- Crossing gets much more expensive as boundaries get stronger; measured on the café, HTTP on
  localhost was over a thousand times slower than a function call.
- Choose the weakest boundary that gives you what you need.

**You now know how strong a boundary can be.** Next, lesson 14.2 shows partial boundaries: ways to
prepare a boundary without paying for all of it.
