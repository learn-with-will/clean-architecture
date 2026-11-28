---
slug: screaming-architecture
title: "Screaming architecture"
topic: code-organization
kind: concept
summary: "A project's top-level folders should tell you what the system does, not which framework it uses. Package by layer versus package by feature, shown on the café."
goal: "Organize a project so its structure shows its use cases, and explain what that does and does not say about frameworks."
requires: [component-coupling]
tags: [screaming-architecture, packaging, folders, use-cases]
related: [packaging-strategies, use-cases, frameworks-as-details]
---
## Why you need it

> **Key idea:** a new developer's **first look** at the folders is a lesson about the system.

Open a project you have never seen. If the top-level folders are `controllers`, `models`, `services`
and `views`, you have learned which framework it uses, and nothing about what it does. Is it a café?
A bank? A game? You have to open files to find out.

Martin wrote about this in a 2011 blog post titled *Screaming Architecture*. Its question: what does
the architecture of your application scream?

## What should it scream?

> **Key idea:** the structure should scream the **use cases**, not the framework.

Martin's comparison is the plans of a building. Look at the plans of a house and you see bedrooms, a
kitchen and a living room before you see what the bricks are made of. The plans scream "home". In
the same way, a café's order system should scream *orders*, *menu*, *loyalty*, not *Express* or
*controllers*.

When the use cases are visible in the structure, a developer can find the code for "cancel an order"
without knowing the framework, and the framework can change without the structure changing.

> "Frameworks are tools to be used, not architectures to be conformed to."
>
> Robert C. Martin, *Screaming Architecture* (2011)

## Package by layer

> **Key idea:** grouping by **technical role** hides what the system does.

Here is the café arranged the common way, by layer:

```text
src/
  controllers/   order-controller.ts, terminal-controller.ts, menu-controller.ts
  services/      place-order.ts, cancel-order.ts, update-menu.ts, add-stamp.ts
  models/        order.ts, money.ts, menu-item.ts, loyalty-card.ts
  repositories/  sqlite-orders.ts, sqlite-menu.ts, sqlite-cards.ts
  presenters/    json-presenters.ts, receipt-presenter.ts
```

It is tidy, and every layer is easy to find. But adding a loyalty card means editing four folders
at once, and the folder names say nothing about cafés. Each folder also mixes several features that
change for different reasons, which is low cohesion (lesson 2.2) at the folder level.

## Package by feature

> **Key idea:** grouping by **feature** puts what changes together in one place.

The same code, grouped by what the café does:

```text
src/
  orders/    order.ts, money.ts, place-order.ts, cancel-order.ts, sqlite-orders.ts, ...
  menu/      menu-item.ts, update-menu.ts, sqlite-menu.ts, ...
  loyalty/   loyalty-card.ts, add-stamp.ts, sqlite-cards.ts, ...
  web/       web-server.ts
  main.ts
```

Now the top level screams *orders, menu, loyalty*. Adding loyalty cards is mostly one new folder. This
is the Common Closure Principle (lesson 12.1) applied to folders.

But look inside `orders/`: the entity and the SQLite gateway now sit side by side. Nothing in the
structure stops `order.ts` from importing `sqlite-orders.ts`. Package by feature makes the purpose
visible, but on its own it does not protect the Dependency Rule. Lesson 13.2 shows designs that do
both, and lesson 13.3 shows how to check it.

## The café as it is

> **Key idea:** the café's code already screams, and keeps the **rule** visible too.

The structure from lesson 11.3 is a mix of the two:

```text
src/
  orders/     entities, use cases and ports (the inside)
  db/         gateways
  web/        web adapter
  terminal/   counter adapter
  main.ts
```

`orders/` screams the business and holds only the inside; each adapter has its own folder. When the
café adds loyalty cards, a `loyalty/` folder next to `orders/` keeps the scream clear. The adapter
folders say which ways in and out exist, which is also worth knowing at a glance.

## It does not mean "no framework"

> **Key idea:** screaming architecture is about **where** the framework lives, not whether you use one.

Using Express, NestJS or Angular is fine. What the post argues against is letting the framework's
structure *become* your architecture, so that every part of the code is shaped by its conventions.
Keep the framework in the outer folders (`web/`) and let the inner folders be about the business. The
same post makes the point about the web itself: it is a delivery mechanism, and the architecture
should treat it as one (lesson 15.2).

## Common mistakes

- **Copying the framework's starter folders.** `controllers/models/views` from a generator describes
  the framework. Rename and regroup around use cases.
- **Feature folders that hide the layers completely.** If any file may import any other inside a
  feature, the Dependency Rule erodes. Keep the inside and the adapters apart.
- **`utils/` and `common/` at the top.** They scream nothing and collect everything. Move each piece to
  the feature that uses it.

## Recap

- The top-level structure should show what the system does: its use cases and features.
- Package by layer groups by technical role and hides the purpose; package by feature shows it.
- Package by feature alone does not protect the Dependency Rule; keep the inside separate.
- Frameworks are tools: keep them in the outer folders instead of letting them shape the whole
  structure.

**You now know what a structure should scream.** Next, lesson 13.2 compares four ways of packaging
code, including Simon Brown's *package by component*.
