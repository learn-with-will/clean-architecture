---
slug: controllers
title: "Controllers"
topic: interface-adapters
kind: task
summary: "Two driving adapters: a web controller that turns JSON into a request model, and a counter-terminal controller that turns typed text into the same one."
goal: "Write thin controllers that translate outside input into a use case's request model and call its input port."
requires: [input-and-output-ports]
tags: [controllers, adapters, web, terminal]
related: [input-and-output-ports, presenters-and-view-models, main-component]
---
## Why you need it

> **Key idea:** every way into the system needs a **translator**.

Customers order on the website by sending JSON. Staff at the counter type a quick line such as
`Mai latte:2 croissant`. Both should end up calling the same `PlaceOrder` use case with the same
`PlaceOrderInput`. The code that does that translation is a **controller**, the first of the three
kinds of interface adapter in this chapter.

## Controllers

> **Key idea:** a controller **translates input** and **calls an input port**. Nothing more.

A **controller** sits in the interface-adapters layer, on the driving side. Its job has three steps:

1. Read the input in the outside world's format (JSON, a line of text, a form).
2. Check its *shape* and build the use case's request model from it.
3. Call the use case through its input port, with a presenter for the answer.

It does not decide anything about orders. "Is a scone sold out?" is the use case's question; "is
`quantity` a whole number?" is the controller's, because a badly formed request should never reach
the use case at all.

## Try it

This lesson uses the ports from lesson 8.2 and two presenters from lesson 9.2. Create the files as
shown; lesson 9.2 explains the presenters in detail.

**Step 1. Write the web controller.** It receives already-parsed JSON (`unknown`, because it comes
from outside and could be anything) and returns what to send back:

```typescript
// src/web/order-controller.ts
import type { PlaceOrderInput, PlaceOrderUseCase } from '../orders/place-order.ts';
import type { CancelOrderUseCase } from '../orders/cancel-order.ts';
import { JsonCancelOrderPresenter, JsonPlaceOrderPresenter, type HttpViewModel } from './json-presenters.ts';

const badRequest: HttpViewModel = { status: 400, body: { error: 'Send {"customer": "...", "items": [...]}' } };

export class OrderController {
  private readonly placeOrder: PlaceOrderUseCase;
  private readonly cancelOrder: CancelOrderUseCase;

  constructor(placeOrder: PlaceOrderUseCase, cancelOrder: CancelOrderUseCase) {
    this.placeOrder = placeOrder;
    this.cancelOrder = cancelOrder;
  }

  async place(json: unknown): Promise<HttpViewModel> {
    const input = toPlaceOrderInput(json);
    if (!input) return badRequest;
    const presenter = new JsonPlaceOrderPresenter();
    await this.placeOrder.execute(input, presenter);
    return presenter.viewModel;
  }
}
```

`CancelOrderUseCase` is *cancel an order*, built the same way as `PlaceOrder` (you will see it in
lesson 11.3). The controller's `cancel(orderId)` method follows the same pattern as `place()`.

**Step 2. Translate the JSON.** Add the shape check below the class:

```typescript
// src/web/order-controller.ts (continued)
function toPlaceOrderInput(json: unknown): PlaceOrderInput | undefined {
  const data = json as { customer?: unknown; items?: unknown };
  if (typeof data?.customer !== 'string' || !Array.isArray(data.items)) return undefined;
  const items = data.items.map((i: { itemId?: unknown; quantity?: unknown }) => ({
    itemId: String(i?.itemId),
    quantity: Number(i?.quantity ?? 1),
  }));
  if (items.some((i) => !Number.isInteger(i.quantity) || i.quantity < 1)) return undefined;
  return { customerName: data.customer, items };
}
```

The web's JSON says `customer`; the use case says `customerName`. A missing quantity means one. This
mapping is exactly the kind of outside detail the use case should never see.

**Step 3. Write the terminal controller.** Same use case, different translation:

```typescript
// src/terminal/terminal-controller.ts
import type { PlaceOrderUseCase } from '../orders/place-order.ts';
import { ReceiptPresenter } from './receipt-presenter.ts';

export class TerminalController {
  private readonly placeOrder: PlaceOrderUseCase;

  constructor(placeOrder: PlaceOrderUseCase) {
    this.placeOrder = placeOrder;
  }

  async handle(line: string): Promise<string> {
    const [customerName, ...words] = line.trim().split(/\s+/);
    const items = words.map((word) => {
      const [itemId, quantity] = word.split(':');
      return { itemId, quantity: Number(quantity ?? 1) };
    });
    if (items.some((i) => !Number.isInteger(i.quantity) || i.quantity < 1)) {
      return 'Type: NAME item[:quantity] ...  for example: Mai latte:2 croissant';
    }
    const presenter = new ReceiptPresenter();
    await this.placeOrder.execute({ customerName, items }, presenter);
    return presenter.text;
  }
}
```

**Step 4. Drive both with a stand-in use case.** Controllers depend only on the input port, so you
can check them before any database exists. Save this as `src/try-controllers.ts`:

```typescript
// src/try-controllers.ts
import type { PlaceOrderUseCase } from './orders/place-order.ts';
import type { CancelOrderUseCase } from './orders/cancel-order.ts';
import { OrderController } from './web/order-controller.ts';
import { TerminalController } from './terminal/terminal-controller.ts';

// Stand-ins for the use cases: they log what they receive and always succeed.
const placeOrder: PlaceOrderUseCase = {
  async execute(input, output) {
    console.log('use case got:', JSON.stringify(input));
    output.placed({ orderId: 'order-1', customerName: input.customerName, lines: [], totalCents: 1200 });
  },
};
const cancelOrder: CancelOrderUseCase = { async execute(input, output) { output.cancelled(input.orderId); } };

const web = new OrderController(placeOrder, cancelOrder);
console.log(await web.place({ customer: 'Mai', items: [{ itemId: 'latte', quantity: 2 }, { itemId: 'croissant' }] }));
console.log(await web.place({ customer: 'Mai' }));
await new TerminalController(placeOrder).handle('Mai latte:2 croissant');
```

Run `node src/try-controllers.ts`:

```text
use case got: {"customerName":"Mai","items":[{"itemId":"latte","quantity":2},{"itemId":"croissant","quantity":1}]}
{ status: 201, body: { id: 'order-1', total: '$12.00' } }
{
  status: 400,
  body: { error: 'Send {"customer": "...", "items": [...]}' }
}
use case got: {"customerName":"Mai","items":[{"itemId":"latte","quantity":2},{"itemId":"croissant","quantity":1}]}
```

Look at the first and last lines: JSON from the web and text from the terminal became exactly the
same request model. The badly formed request never reached the use case.

## The web server is not the controller

> **Key idea:** routing and sockets are **framework** work; translation is **adapter** work.

Something still has to listen on a port, read the request body and pick `place()` or `cancel()` from
the URL. That is a separate, thin file in the outermost layer:

```typescript
// src/web/web-server.ts
import { createServer, type Server } from 'node:http';
import type { OrderController } from './order-controller.ts';
import type { HttpViewModel } from './json-presenters.ts';

export function createWebServer(controller: OrderController): Server {
  return createServer(async (req, res) => {
    let body = '';
    for await (const chunk of req) body += chunk;
    let view: HttpViewModel = { status: 404, body: { error: 'Not found' } };
    const cancel = req.url?.match(/^\/orders\/([\w-]+)\/cancel$/);
    try {
      if (req.method === 'POST' && req.url === '/orders') view = await controller.place(JSON.parse(body));
      else if (req.method === 'POST' && cancel) view = await controller.cancel(cancel[1]);
    } catch {
      view = { status: 400, body: { error: 'Bad request' } };
    }
    res.writeHead(view.status, { 'content-type': 'application/json' });
    res.end(JSON.stringify(view.body));
  });
}
```

Only this file imports `node:http`. If the café moved to a web framework, this file would be
replaced and `OrderController` would barely change (lesson 15.1).

## Common mistakes

- **Business rules in the controller.** Checking whether an item is available belongs to the use
  case. Controllers check only the *shape* of the input.
- **Passing the request object through.** `placeOrder.execute(req)` leaks HTTP into the use case.
  Build the request model in the controller.
- **Depending on the concrete interactor.** Type the constructor parameter as the input port
  (`PlaceOrderUseCase`), so tests and stand-ins can be passed in.

## Recap

- A controller reads outside input, checks its shape, builds the request model, and calls the input
  port with a presenter.
- Two controllers (web, terminal) can feed the same use case with the same request model.
- Controllers decide nothing about the business; badly formed input never reaches the use case.
- Listening and routing live in a separate framework file such as `web-server.ts`.

**You now know how input gets into the system.** Next, lesson 9.2 writes the presenters that turn
the use case's answers into JSON and receipts.
