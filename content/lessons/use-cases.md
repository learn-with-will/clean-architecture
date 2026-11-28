---
slug: use-cases
title: "Use cases"
topic: use-cases
kind: concept
summary: "The second layer: what this application does, step by step. How use cases differ from entity rules, and what a use case may and may not know."
goal: "Describe a use case by its input, steps and output, and sort a rule into entity, use case or adapter."
requires: [rich-and-anemic-models]
tags: [use-cases, application-rules, layers]
related: [use-case-interactors, entities, request-and-response-models]
---
## Why you need it

> **Key idea:** entities say what is **always** true; something still has to say what **happens**.

The `Order` entity knows that an order needs an item and how to add up a total. It does not know
where the menu comes from, when to save, or what to tell the customer. Those steps are not rules of
the café as a business; they are how *this particular app* handles a request.

Clean Architecture gives those steps their own layer, the **use cases**, directly around the
entities.

## Use cases

> **Key idea:** a use case describes **one thing a user can do** with the system.

Martin calls the rules in this layer **application-specific business rules**: rules that exist
because of this application, not because of the business itself. Each **use case** describes one way
the system is used: what goes in, what steps happen, and what comes out.

The café's order system needs four use cases. Track 2 builds the first two; the others work the
same way:

| Use case | Who uses it | In one sentence |
|---|---|---|
| Place an order | Customer (web) or staff (terminal) | Check the items, create the order, save it, report the total. |
| Cancel an order | Customer or staff | Find the order, cancel it if allowed, report the result. |
| Start preparing | Kitchen | Mark an order as being made, so it can no longer be cancelled. |
| Show today's orders | Staff | List today's orders with their status. |

Each one later becomes one class with one `execute()` method (lesson 7.2 writes the first).

## Writing a use case down

> **Key idea:** describe a use case by **input, steps and output**, without any screen or database.

Before writing code, it helps to write the use case in plain words. Here is *cancel an order*:

| Part | Cancel an order |
|---|---|
| Input | The id of the order |
| Steps | 1. Find the order. 2. Ask the order whether it can still be cancelled. 3. Cancel it. 4. Save it. |
| Output | "Cancelled", or why not: no such order, or too late |

There is no button, no URL, no SQL in that description. The same use case works whether a customer
taps *Cancel* on the website or the barista types a command at the counter. That is the test of a
well-described use case: it reads the same for every way into the system.

Notice step 2. The use case does not decide *whether* an order may be cancelled; it asks the entity,
which owns that rule (lesson 6.3). The use case decides only the *order of steps*.

## Three kinds of rule

> **Key idea:** to place a rule, ask **who** would want it changed, and **why**.

Try sorting these café rules before reading the answers:

1. The total is the sum of the lines.
2. Look up each item on today's menu before creating the order.
3. A cancelled order's status is shown in grey on the website.
4. An order can be cancelled only before the kitchen starts it.
5. After saving, tell the customer the order id and total.
6. Totals are shown with a dollar sign and two decimals.

Answers: 1 and 4 are **entity** rules: true for the café's business with or without software.
2 and 5 are **use-case** rules: they describe this application's steps. 3 and 6 are about how
things look, which belongs to the **interface adapters** (presenters, lesson 9.2).

## What a use case may know

> **Key idea:** a use case knows the **entities** and the **interfaces it declares**; nothing else.

A use case may:

- create and call entities, such as `new Order(...)` and `order.cancel()`;
- call interfaces it declares itself, such as a menu to look items up in and a store to save orders in
  (lesson 4.1 showed why the interface belongs to its user);
- receive and return plain data.

A use case may not know:

- how data is stored (SQL, table names, files);
- how requests arrive (HTTP, JSON, command-line text);
- how results are shown (HTML, colours, dollar formatting).

> **You might think:** a use case is the same as a controller or a route handler.
>
> **Actually:** a controller turns an HTTP request into plain input and **calls** the use case.
> The use case itself has never heard of HTTP (lesson 9.1).

## Where use cases live

> **Key idea:** one use case, **one file**, named after what it does.

In the café, the use cases sit next to the entities they work with:

```text
src/orders/
  money.ts            entity (value object)
  order.ts            entity
  place-order.ts      use case
  cancel-order.ts     use case
  start-preparing.ts  use case (not built in this course)
```

Someone opening this folder can see what the system does from the file names alone. Lesson 13.1
calls this a *screaming architecture*. Each use-case file changes only when that one workflow
changes, which is the Single Responsibility Principle (lesson 3.1) applied to the application.

## Common mistakes

- **One big `OrderService` with every use case.** It changes for every reason at once. Give each use
  case its own class.
- **Deciding entity rules inside the use case.** Checking `order.status === 'placed'` in the use case
  copies a rule the entity owns. Ask `order.canBeCancelled()`.
- **Writing the use case in terms of the screen.** "When the user clicks the red button..." ties it to
  one UI. Describe input, steps and output instead.

## Recap

- Use cases hold application-specific rules: the steps this app takes for one request.
- Describe each one by its input, steps and output, with no screen or database in it.
- Entity rules are always true; use-case rules are this app's workflow; display rules belong to
  adapters.
- A use case knows entities and its own interfaces, and nothing about HTTP, SQL or HTML.

**You now know what a use case is.** Next, lesson 7.2 writes the café's first one, *place an order*,
as an interactor.
