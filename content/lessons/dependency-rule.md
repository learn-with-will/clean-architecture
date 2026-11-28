---
slug: dependency-rule
title: "The Dependency Rule"
topic: dependency-rule
kind: concept
summary: "The rule that defines Clean Architecture, stated precisely: what counts as a dependency, how the layers are ordered, and which imports are allowed."
goal: "Place code in the right layer and decide whether any import between two layers is allowed."
requires: [dependency-injection-and-ioc]
tags: [dependency-rule, layers, levels, imports]
related: [clean-architecture, flow-of-control, enforcing-the-dependency-rule]
---
## Why you need it

> **Key idea:** every technique in this course exists to obey **one rule**.

Lesson 1.2 gave the Dependency Rule in one sentence. Since then you have learned to read dependencies
(chapter 2), to keep modules focused (chapter 3), and to turn a dependency around (chapter 4). Now
the rule can be stated precisely.

If you can look at any `import` in the café's code and say "allowed" or "not allowed", you can find
your way around the whole architecture.

## The rule

> **Key idea:** source-code dependencies point **only inwards**, towards higher-level policy.

Martin's 2012 post adds what that means in practice: the code in an inner circle must not mention
the name of anything declared in an outer circle. "Mention" covers more than `import` lines:

- **Names:** classes, functions, variables and types from an outer layer.
- **Data formats:** the shape of a database row, an HTTP request object, a framework's types. If an
  entity takes a `req: IncomingMessage` from `node:http`, it depends on the web, even without
  importing a web module of your own.

An outer layer may mention anything in an inner layer. An inner layer may mention nothing in an outer
one.

## The four layers, precisely

> **Key idea:** each layer is defined by **what kind of decision** its code makes.

Here are the layers again, with the café's code you have seen so far placed in them:

| Layer | Holds | Café examples |
|---|---|---|
| Entities | Rules true for the whole business | `Order` and its total, `Money` |
| Use cases | What this app does | *place an order*, the kitchen interface |
| Interface adapters | Translation to and from tools | request handler, SQL, receipt formats |
| Frameworks and drivers | The tools, and `main.ts` | `node:http`, SQLite, the printer |

Each layer may import the layers above it in this table, and nothing below it.

Two details matter:

- **Interfaces live with their users.** `KitchenDisplay` is used by the *place an order* use case, so it
  sits in the use-case layer, even though a printer implements it.
- **Tools are in the outermost layer**, together with `main.ts`, the file that creates real objects
  and connects them (lessons 4.2 and 10.1).

## Levels

> **Key idea:** a policy's **level** is how far it is from the system's inputs and outputs.

Why are entities "higher" than SQL? Martin defines level by distance: the further code is from the
inputs and outputs of the system (keyboards, screens, networks, databases), the higher its level.

Follow an order through the café: an HTTP request arrives (lowest level), a handler reads the JSON, the
use case decides what happens, the `Order` entity applies the rules (highest level), and on the way
out the SQL code and the printer are low level again. High-level code changes for business reasons;
low-level code changes for technical reasons. The Dependency Rule makes technical changes stop at the
outer layers.

## Legal and illegal imports

> **Key idea:** to check an import, ask **which layer** each file is in.

Try these before reading the answers:

1. `entities/order.ts` imports `entities/money.ts`.
2. `use-cases/place-order.ts` imports `entities/order.ts`.
3. `entities/order.ts` imports `use-cases/place-order.ts`.
4. `use-cases/place-order.ts` imports `node:sqlite`.
5. `adapters/sqlite-orders.ts` imports `use-cases/place-order.ts`, to implement its interface.
6. `use-cases/place-order.ts` imports a type from `adapters/order-json.ts`.

Answers: 1 is allowed (same layer) and 2 is allowed (inwards). 3 is **not** (outwards). 4 is **not**
(a tool in the outermost layer). 5 is allowed (inwards). 6 is **not**: a type is a mention too.

Number 6 is the one people miss. Using `import type` to borrow an outer layer's type still makes the
inner code depend on it: when the adapter's type changes, the use case must change.

The folder names here are only a convenience. The rule is about which layer each piece of code
belongs to, wherever the file sits. Lesson 13.3 shows how to make a forbidden import fail the build
automatically.

> **You might think:** the rule forbids inner code from ever **using** outer code.
>
> **Actually:** inner code uses outer code all the time, through interfaces it owns. It only may
> not **name** it. Lesson 5.2 shows how.

## Data that crosses

> **Key idea:** what passes between layers is **plain data** in the inner layer's shape.

When the web handler calls *place an order*, it must not pass the raw HTTP request; the use case
would then depend on the web. It passes a plain object in the shape the use case declares. In the
other direction, the use case returns plain data, not the `Order` entity or a database row. Martin's
post says the data should always be in the form most convenient for the inner circle. Lesson 7.3
works this out in code.

## Common mistakes

- **Checking only `import` lines of your own files.** Framework types and data formats count too.
- **Putting an interface in the layer that implements it.** The interface then lives outside its
  user, and the user's import points outwards.
- **Treating the layer count as fixed.** The rule works with three layers or six; the direction is
  what matters.

## Recap

- Source-code dependencies point only inwards; inner code must not mention anything declared further
  out.
- "Mention" includes names, types and data formats, not just `import` lines.
- Entities, use cases, interface adapters and frameworks are ordered by level: distance from inputs
  and outputs.
- Interfaces live with the code that uses them; plain data crosses the boundaries.

**You now know the rule precisely.** Next, lesson 5.2 shows how inner code can call outer code
without naming it.
