---
slug: presenters-and-view-models
title: "Presenters and view models"
topic: interface-adapters
kind: task
summary: "Two presenters for one use case: a JSON response for the website and a printed receipt for the counter, and why the display code stays humble."
goal: "Write presenters that turn a response model into a view model, and keep the display code too simple to need tests."
requires: [controllers]
tags: [presenters, view-models, humble-object, adapters]
related: [controllers, input-and-output-ports, request-and-response-models]
---
## Why you need it

> **Key idea:** the same answer must **look different** in different places.

When an order is placed, the website needs `{"id": "...", "total": "$12.00"}` with status 201. The
counter terminal needs a receipt with lines and a padded total. When a scone is sold out, the website
needs a 422 status and a friendly sentence, while the receipt just says `SOLD OUT: Scone`.

The use case knows none of this: it reports `placed(order)` or `rejected(reason)` through its output
port (lesson 8.2). The code that turns those facts into something to show is a **presenter**.

## Presenters and view models

> **Key idea:** a presenter turns a **response model** into a **view model**.

- The **response model** is what the use case reports: facts, in the use case's terms
  (`totalCents: 1200`, `reason: 'sold-out'`).
- The **view model** is what a screen or device needs, already formatted: status codes, strings such
  as `"$12.00"`, lines of text.
- The **presenter** implements the output port and builds the view model from the response model.

Every formatting decision lives in the presenter: currency symbols, wording, padding, which HTTP status
means what.

## Try it

**Step 1. Write the JSON presenter.** It implements `PlaceOrderOutput` and stores a view model the
web server can send as it is:

```typescript
// src/web/json-presenters.ts
import type { PlacedOrder, PlaceOrderOutput, PlaceOrderRejection } from '../orders/place-order.ts';

export interface HttpViewModel {
  status: number;
  body: Record<string, unknown>;
}

const dollars = (cents: number) => `$${(cents / 100).toFixed(2)}`;

export class JsonPlaceOrderPresenter implements PlaceOrderOutput {
  viewModel: HttpViewModel = { status: 500, body: { error: 'No result' } };

  placed(order: PlacedOrder): void {
    this.viewModel = { status: 201, body: { id: order.orderId, total: dollars(order.totalCents) } };
  }

  rejected(rejection: PlaceOrderRejection): void {
    const error =
      rejection.reason === 'empty-order' ? 'Please choose at least one item.'
      : rejection.reason === 'unknown-item' ? `We don't sell "${rejection.itemId}".`
      : `Sorry, ${rejection.itemName} is sold out today.`;
    this.viewModel = { status: 422, body: { error } };
  }
}
```

The starting view model (500, "No result") only shows up if the use case never answered, which would
be a bug. Inside `rejected()`, TypeScript knows that after checking `reason`, `rejection.itemId` or
`rejection.itemName` exists. The same file also holds `JsonCancelOrderPresenter` for *cancel an
order*, built the same way.

**Step 2. Write the receipt presenter.** Same output port, different view model, here plain text:

```typescript
// src/terminal/receipt-presenter.ts
import type { PlacedOrder, PlaceOrderOutput, PlaceOrderRejection } from '../orders/place-order.ts';

const money = (cents: number) => `$${(cents / 100).toFixed(2)}`.padStart(8);

export class ReceiptPresenter implements PlaceOrderOutput {
  text = '';

  placed(order: PlacedOrder): void {
    const rows = order.lines.map((l) => `${`${l.quantity} x ${l.name}`.padEnd(20)}${money(l.lineTotalCents)}`);
    this.text = [
      `Order ${order.orderId} for ${order.customerName}`,
      ...rows,
      `${'TOTAL'.padEnd(20)}${money(order.totalCents)}`,
    ].join('\n');
  }

  rejected(rejection: PlaceOrderRejection): void {
    this.text =
      rejection.reason === 'empty-order' ? 'Nothing ordered.'
      : rejection.reason === 'unknown-item' ? `Not on the menu: ${rejection.itemId}`
      : `SOLD OUT: ${rejection.itemName}`;
  }
}
```

**Step 3. Feed both the same facts.** Save as `src/try-presenters.ts` and run it:

```typescript
// src/try-presenters.ts
import type { PlacedOrder } from './orders/place-order.ts';
import { JsonPlaceOrderPresenter } from './web/json-presenters.ts';
import { ReceiptPresenter } from './terminal/receipt-presenter.ts';

const order: PlacedOrder = {
  orderId: 'order-1',
  customerName: 'Mai',
  lines: [{ name: 'Latte', quantity: 2, lineTotalCents: 900 }, { name: 'Croissant', quantity: 1, lineTotalCents: 300 }],
  totalCents: 1200,
};

const json = new JsonPlaceOrderPresenter();
json.placed(order);
console.log(json.viewModel);

const receipt = new ReceiptPresenter();
receipt.placed(order);
console.log(receipt.text);

receipt.rejected({ reason: 'sold-out', itemName: 'Scone' });
json.rejected({ reason: 'sold-out', itemName: 'Scone' });
console.log(receipt.text, '|', json.viewModel);
```

```text
{ status: 201, body: { id: 'order-1', total: '$12.00' } }
Order order-1 for Mai
2 x Latte              $9.00
1 x Croissant          $3.00
TOTAL                 $12.00
SOLD OUT: Scone | { status: 422, body: { error: 'Sorry, Scone is sold out today.' } }
```

One response model, two very different views, and the use case did not change at all. A phone app or
an email receipt would be one more presenter.

## The Humble Object

> **Key idea:** split hard-to-test code into a **testable** part and a **humble** part with no logic.

Code that writes to a real socket, screen or printer is awkward to test. Gerard Meszaros described a
pattern for this in *xUnit Test Patterns* (2007), and Martin uses it for presenters: the **Humble
Object**. Split the code in two:

- The **presenter** makes every decision (status, wording, format) and stores the result in a view
  model. It is plain code, easy to test, as Step 3 just showed.
- The **humble object** only copies the view model to the device, without any decisions.

In the café, the humble objects are the last lines of `web-server.ts`
(`res.writeHead(view.status, ...)` and `res.end(...)`) and the `console.log` in `main.ts` that prints
the receipt. There is nothing in them worth testing, which is the point.

> **You might think:** the presenter should write directly to the HTTP response.
>
> **Actually:** then every presenter test needs a fake HTTP response. Storing a view model keeps the
> presenter plain and the writing code humble.

## Common mistakes

- **Formatting in the use case.** `"$12.00"` in the response model ties every view to one format.
  Formatting belongs here.
- **Logic in the humble part.** An `if` in `web-server.ts` that picks an error message is untested
  presentation logic. Move it into the presenter.
- **One presenter for every screen.** The JSON API and the receipt change for different people
  (lesson 3.1). Give each its own presenter.

## Recap

- A presenter implements the output port and turns the response model into a view model.
- All formatting and wording decisions live in presenters; the use case reports only facts.
- Several presenters can show the same use case's answers in different ways.
- The Humble Object pattern keeps the code that touches the device free of logic, so presenters stay
  easy to test.

**You now know how answers get out of the system.** Next, lesson 9.3 writes the adapters on the
driven side: gateways that store orders.
