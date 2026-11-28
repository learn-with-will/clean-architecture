---
slug: cost-of-clean-architecture
title: "The cost of Clean Architecture"
topic: trade-offs
kind: concept
summary: "What you really pay for the café's clean design (more files, indirection, mapping) and the two ways teams overpay: over-abstraction and dogma."
goal: "Name the real costs of Clean Architecture and recognise over-abstraction and dogma in a design."
requires: [database-and-web-as-details]
tags: [trade-offs, cost, over-engineering, judgment]
related: [choosing-how-much-architecture, partial-boundaries, software-architecture]
---
## Why you need it

> **Key idea:** every design is a **trade**; know what you are paying.

This course has argued for Clean Architecture for fifteen chapters. An honest course also says what
it costs. Teams that adopt it without knowing the price either give up halfway ("too much
boilerplate") or overpay, building layers and interfaces that never earn their keep.

## The café, counted

> **Key idea:** the clean café is about **twenty times** the code of the first script.

Here are the two versions of the café's order system, counted:

| | One-file script (lesson 1.1) | Clean café (lesson 11.3) |
|---|---|---|
| Source files | 1 | 14 |
| Lines of code | 21 | 485 |
| Test files | 0 | 7 (174 lines) |

The comparison is not fair to the clean version: it also cancels orders, has a counter terminal,
refuses bad input and unknown items, reports clear rejections, and is tested. A one-file script with
all of that would be longer than 21 lines too. But a good part of the difference is the architecture
itself: ports, request and response models, presenters, mappers, a composition root.

## What you pay

> **Key idea:** the costs are **files**, **indirection**, **mapping** and **learning**.

- **More files and types.** Each boundary adds interfaces and data types. *Place an order* alone has
  `PlaceOrderInput`, `PlaceOrderUseCase`, `PlacedOrder`, `PlaceOrderRejection` and `PlaceOrderOutput`.
- **Indirection.** Following one request means jumping through a server, a controller, a use case,
  two ports, an entity, a gateway and a presenter (lesson 11.3 traced all eight steps). A reader needs
  to know the pattern to find their way.
- **Mapping.** Data is copied at every boundary: JSON to request model, entity to response model,
  response model to view model, entity to rows and back. Each copy is simple, but each is code to
  write and keep in step.
- **Learning.** Newcomers must learn ports, presenters and the Dependency Rule before they can add a
  field confidently.

These costs are real every day. The benefits (cheap change, easy testing, replaceable details) pay
back only when the system actually changes and grows.

## Over-abstraction

> **Key idea:** an interface that will only ever have **one** implementation may be pure cost.

The most common way to overpay is to abstract everything "just in case":

- an interface in front of every class, including ones nothing will ever replace;
- a port for a tool the team will never swap;
- five layers in a feature that only shows a list from a table;
- a generic framework of base classes "for future use cases".

Each piece looks responsible, and each adds files, indirection and mapping. Some people call this
**architecture astronautics**: designing at such a height that nothing practical gets built.

Lesson 4.1 already gave the test: depend on abstractions to protect important code from **volatile**
details. If neither side is important or volatile, the abstraction protects nothing.

> **You might think:** more layers and interfaces always mean a cleaner design.
>
> **Actually:** clean means dependencies point the right way **where it matters**. Extra layers where
> nothing changes are just extra code.

## Rules without judgment

> **Key idea:** the principles are **reasons**, not a checklist.

The second way to overpay is dogma: applying every rule everywhere, because "that is Clean
Architecture". Signs of it:

- refusing any framework type even in an adapter, and wrapping everything;
- a full presenter and view model for a health-check endpoint that returns `ok`;
- arguing about which ring a file belongs in instead of asking what changes together;
- four folders named after the rings, with imports going in every direction anyway.

Martin himself treats architecture as a series of judgments about costs: partial boundaries
(lesson 14.2), the number of rings (lesson 1.2), and when to add a boundary at all. Every rule in
this course came with a *why*. When the why does not apply, neither does the rule.

## Leaking the wrong way

> **Key idea:** the opposite mistake: **cutting corners** that bring back the original tangle.

Saving effort the wrong way undoes the benefits while keeping the costs. The usual shortcuts, all seen
earlier in the course:

- returning entities from use cases to skip the mapping (lesson 7.3);
- moving business rules into controllers or use cases instead of entities (lessons 6.3 and 9.1);
- one `import type` from an adapter into the core "just for the type" (lesson 12.2).

If you pay for layers, keep them honest; if they are not worth keeping honest, choose fewer layers
(lesson 16.2).

## Common mistakes

- **Judging the design by its first week.** The cost comes first and the benefit later; measure it
  over the life of the system.
- **Abstracting what never varies.** Ask what would replace the thing behind an interface, and when.
- **Treating the rings as a law.** They are an example; the Dependency Rule is the point.

## Recap

- The clean café is about 485 lines in 14 files, against 21 lines in one file for the first script.
- The costs are more files and types, indirection, mapping at every boundary, and learning.
- Over-abstraction adds interfaces and layers that protect nothing; dogma applies rules where their
  reasons do not hold.
- Cutting corners in a layered design keeps the costs and loses the benefits.

**You now know the price.** Next, lesson 16.2 helps you decide how much of Clean Architecture a
given system needs.
