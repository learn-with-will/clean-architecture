---
slug: request-and-response-models
title: "Request and response models"
topic: use-cases
kind: concept
summary: "The plain data that goes into and comes out of a use case. Why an HTTP request never goes in, why an entity never comes out, and why the copying is worth it."
goal: "Design the input and output data of a use case so that no outer detail goes in and no entity comes out."
requires: [use-case-interactors]
tags: [request-model, response-model, boundaries, data]
related: [use-case-interactors, input-and-output-ports, presenters-and-view-models]
---
## Why you need it

> **Key idea:** what crosses a boundary decides what each side **depends on**.

Lesson 7.2 gave `PlaceOrder` two small types: `PlaceOrderInput` going in and `PlaceOrderResult`
coming out. It would have been quicker to pass the web request straight in and hand the `Order`
straight back. This lesson shows what goes wrong with each shortcut, and what the plain types buy
you.

## Request and response models

> **Key idea:** a **request model** carries input in; a **response model** carries results out.

Martin calls the data that crosses into a use case a **request model**, and the data that comes out a
**response model**. In the café they are the two types from lesson 7.2:

```typescript
// src/orders/place-order.ts (from lesson 7.2)
export interface PlaceOrderInput {
  customerName: string;
  items: { itemId: string; quantity: number }[];
}

export interface PlaceOrderResult {
  orderId: string;
  totalCents: number;
}
```

Both are **plain data**: strings, numbers, arrays and objects made of them. They have no methods, and
they mention nothing from any other layer. Martin's 2012 post describes them as simple data
structures, in whatever form is most convenient for the inner circle.

## Nothing from outside comes in

> **Key idea:** if the use case accepts a web request, it can **only** be used from the web.

Imagine `execute(req: IncomingMessage)`, taking Node's HTTP request object directly:

- The use case must parse JSON and read headers, which is web work.
- The counter terminal cannot call it: it has a line of text, not an HTTP request.
- A test must build a fake HTTP request just to place an order.
- `place-order.ts` now imports from `node:http`, which breaks the Dependency Rule.

With `PlaceOrderInput`, each way in does its own translation. The web controller turns JSON into
`PlaceOrderInput`; the terminal turns `Mai latte:2 croissant` into the same shape; a test writes the
object directly. The use case never knows the difference (lesson 9.1 writes both controllers).

## No entity goes out

> **Key idea:** returning the entity hands its **powers** and its **shape** to the outer layers.

Suppose `execute()` returned the `Order` itself, and the web code turned it into JSON. Here is what
`JSON.stringify` makes of an order:

```typescript
// src/try-json.ts
import { Money } from './orders/money.ts';
import { Order } from './orders/order.ts';

const order = new Order('order-1', 'Mai', [
  { itemId: 'latte', name: 'Latte', unitPrice: Money.ofCents(450), quantity: 2 },
]);
console.log(JSON.stringify(order));
```

```text
{"id":"order-1","customerName":"Mai","lines":[{"itemId":"latte","name":"Latte","unitPrice":{"cents":450},"quantity":2}],"_status":"placed"}
```

Three problems in one line:

- **The inside leaks.** The private field `_status` appears in the API, with its underscore. If you
  rename it inside `Order`, the website breaks.
- **Useful data is missing.** There is no total: `total()` is a method, and JSON only copies fields.
- **Behaviour leaks.** Any outer code holding the real `Order` can call `cancel()` or
  `startPreparing()`, bypassing the use cases.

A response model avoids all three. It contains exactly what the outside needs, in plain form, worked
out by the use case: `{ orderId: 'order-1', totalCents: 900 }`.

## Shaped for the use case, not the screen

> **Key idea:** response models hold **facts**; formatting is the presenter's job.

`PlaceOrderResult` has `totalCents: 1200`, not `total: "$12.00"`. The website wants dollars, the
receipt printer wants a padded column, a future app may want a number. Each of those is a different
outer adapter (lesson 9.2 calls them presenters), so the response model gives them the raw fact and
lets each format it.

The same goes for errors. "Scone is sold out" is a fact the use case knows; the exact sentence the
customer reads is presentation. Lesson 8.2 turns that into structured rejections such as
`{ reason: 'sold-out', itemName: 'Scone' }`.

## The copying is on purpose

> **Key idea:** similar-looking data that changes for **different reasons** is not real duplication.

`PlaceOrderResult`, `Order` and the database row all contain an order id. It is tempting to use one
type everywhere to "avoid duplication". But they change for different reasons: the entity when the
café's rules change, the response model when what callers need changes, the row when storage changes.
Martin calls this **accidental duplication**: things that look alike today but will drift apart.
Keeping them separate, with a small mapping function between them, is what lets each change alone.

> **You might think:** mapping between types is boilerplate to get rid of.
>
> **Actually:** the mapping function is the **boundary**. It is the one place that knows both sides.

## Common mistakes

- **Passing framework objects in.** An HTTP request, a form object or a framework's `ctx` in the
  use case's parameters ties it to that framework.
- **Returning entities or database rows out.** The outer layers start depending on the inner shape,
  and can call entity methods directly.
- **Formatting in the response model.** `"$12.00"` is presentation. Return `1200` and let each
  presenter decide.

## Recap

- Request models carry input into a use case; response models carry results out. Both are plain data.
- No outer detail (HTTP request, JSON text, rows) goes in, so every adapter and test can call the use
  case.
- No entity comes out, so outer code cannot depend on its shape or bypass its rules.
- Separate types that change for different reasons are not real duplication.

**You now know what crosses a use case's boundary.** Next, chapter 8 names the interfaces on both
sides of that boundary: ports.
