---
slug: frameworks-as-details
title: "Frameworks as details"
topic: details
kind: concept
summary: "Why a framework is a tool, not the centre of your design: the one-sided commitment it asks for, keeping it at the edge, and coupling to it on purpose."
goal: "Keep a framework in the outer layers, and decide consciously where coupling to it is worth the cost."
requires: [services]
tags: [frameworks, details, coupling, adapters]
related: [database-and-web-as-details, controllers, di-containers]
---
## Why you need it

> **Key idea:** frameworks save time today and can **own your code** tomorrow.

The café's web adapter uses Node's plain `node:http`. Most real projects use a framework instead:
Express, Fastify or NestJS on the server, Angular or React in the browser. Frameworks solve real
problems quickly, and this course has nothing against them.

But a framework also asks for things: extend its classes, add its decorators, put files where it
wants them, follow its upgrade schedule. If those demands reach the café's entities and use cases,
the framework stops being a tool and becomes the architecture.

## A one-sided commitment

> **Key idea:** you commit **a lot** to the framework; it commits **nothing** to you.

Martin compares adopting a framework to a marriage with an asymmetric deal. You commit deeply: you
shape your code around it, inherit from its classes and follow its conventions. The framework's
authors, who have never heard of your café, promise nothing: they write it to solve *their* problems,
may change its API in the next major version, and may stop maintaining it.

That deal is often worth making. The point is to make it **deliberately**, and to limit how much of
your code it reaches.

## Keep it at the edge

> **Key idea:** the framework belongs in the **outer** layers: adapters and Main.

Lesson 9.1 already split the café's web adapter in two:

- `web-server.ts`: listening on a port, reading the body, routing by URL. **Framework work.**
- `order-controller.ts`: turning JSON into a request model and calling the use case. **Translation.**

If the café moved to a web framework, `web-server.ts` would be rewritten around that framework's
routing. `order-controller.ts` would barely change, because it only takes parsed JSON and returns a
view model. `orders/` would not change at all, because it never mentioned HTTP.

The same applies to other kinds of framework:

| Framework feature | Where it may appear in the café |
|---|---|
| Routing, request and response objects | `web/` only |
| A framework's DI container and its decorators | Main and adapters (lesson 10.2) |
| A framework's base classes for models | Nowhere in `orders/`; at most in a gateway |
| A UI framework's components | The front end, which talks to the API like any other client |

> **You might think:** keeping the framework at the edge means writing everything twice.
>
> **Actually:** it mostly means **where** code goes. The controller you write anyway; it just
> doesn't leak into the use case.

## Coupling on purpose

> **Key idea:** some coupling is **worth it**; choose it knowingly, and keep it out of the core.

Not every use of a framework has to be wrapped. Using the framework's request validation inside a
controller, its logging in the adapters, or its test helpers in tests is fine: those parts are
already in the outer layers, and the cost of replacing them later is small.

The question to ask for each use is: *if this framework were replaced, which files would change?* If
the answer is "the web adapter", fine. If the answer includes `order.ts` or `place-order.ts`, the
framework has reached the core, and that is a decision worth stopping for.

A useful habit is a thin layer of your own between the core and a framework feature it truly needs,
just as `OrderRepository` sits between the use cases and SQLite. The core depends on your interface;
only one adapter depends on the framework.

## When the framework wants the centre

> **Key idea:** watch for frameworks that ask your **entities** to depend on them.

Warning signs:

- Entities must extend a framework base class to be saved or validated.
- Use cases need framework decorators to be created.
- Business rules are written in the framework's configuration format.
- Upgrading the framework means editing business rules.

Each one pulls the framework into the inner circles. Martin's advice is to treat the framework as a
detail, keep it at arm's length, and not let it into the business rules, even if that means a little
more code in the adapters.

## Common mistakes

- **Starting from the framework's project template.** It puts the framework at the centre from day
  one. Start from the use cases and add the framework as an adapter.
- **Framework types in use cases.** A request object, an ORM model or a framework error class in
  `orders/` is an outward dependency.
- **Wrapping everything out of fear.** Logging or test helpers in the outer layers do not need
  wrappers. Spend the effort where the core is at risk.

## Recap

- A framework is a tool; adopting one is a one-sided commitment you should make deliberately.
- Keep framework code in the outer layers: adapters, Main and tests.
- Ask which files would change if the framework were replaced; the core should never be on the list.
- Couple knowingly where it is cheap to undo, and put your own interface in front of what the core
  needs.

**You now know how to keep a framework in its place.** Next, lesson 15.2 does the same for the
database and the web.
