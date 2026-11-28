---
slug: open-closed-principle
title: "The Open-Closed Principle"
topic: solid
kind: concept
summary: "Add new behaviour by adding new code instead of editing code that works, and protect the important parts of a system from changes in the others."
goal: "Recognise code that must be edited for every new variant, and restructure it so new variants are added as new modules."
requires: [single-responsibility-principle]
tags: [solid, ocp, extension, interfaces]
related: [single-responsibility-principle, dependency-inversion-principle, presenters-and-view-models]
---
## Why you need it

> **Key idea:** every edit to working code is a **chance to break** it.

The café prints receipts at the counter. Then it wants emailed receipts. Then a short text-message
version. Each time, a developer opens the receipt function, adds a branch, and re-tests every format,
because each edit could have broken the formats that already worked.

The Open-Closed Principle is about designing so that the next format is a new file, and the working
code stays untouched.

## The principle

> **Key idea:** a module should be **open** for extension but **closed** for modification.

Bertrand Meyer coined the principle in his book *Object-Oriented Software Construction* (1988). In
the 1990s Robert C. Martin restated it in terms of interfaces, which is the form used today:

- **Open for extension:** you can make the module do new things.
- **Closed for modification:** you can do that *without editing its source code*.

That sounds contradictory until you see the trick: the module depends on an interface, and new
behaviour arrives as new classes that implement it.

## A receipt that keeps growing

> **Key idea:** a `switch` over kinds is a sign that **every new kind** will need an edit.

Here is the receipt module with two formats. It uses `OrderData` from lesson 3.1:

```typescript
// src/receipt.ts
import type { OrderData } from './order-data.ts';

export function receipt(order: OrderData, format: 'text' | 'html'): string {
  const total = order.lines.reduce((sum, l) => sum + l.priceCents * l.quantity, 0);
  const money = (cents: number) => `$${(cents / 100).toFixed(2)}`;
  switch (format) {
    case 'text':
      return order.lines.map((l) => `${l.quantity} x ${l.name}`).join('\n') + `\nTotal ${money(total)}`;
    case 'html':
      return `<ul>${order.lines.map((l) => `<li>${l.quantity} × ${l.name}</li>`).join('')}</ul>`
        + `<p>Total <b>${money(total)}</b></p>`;
  }
}
```

Adding a text-message format means editing this function: a new value in the type, a new `case`, a
new risk to the two formats that worked. The function is closed to extension and open to
modification: the opposite of what we want.

## Extension through an interface

> **Key idea:** the stable part **calls an interface**; each variant is a separate implementation.

Split the receipt into the part that never changes (working out the lines and the total) and the part
that varies (how it looks):

```typescript
// src/receipt.ts
import type { OrderData } from './order-data.ts';

export interface ReceiptLine { text: string; quantity: number }

export interface ReceiptFormat {
  render(lines: ReceiptLine[], totalCents: number): string;
}

export function receipt(order: OrderData, format: ReceiptFormat): string {
  const lines = order.lines.map((l) => ({ text: l.name, quantity: l.quantity }));
  const total = order.lines.reduce((sum, l) => sum + l.priceCents * l.quantity, 0);
  return format.render(lines, total);
}
```

```typescript
// src/formats/text-format.ts
import type { ReceiptFormat, ReceiptLine } from '../receipt.ts';

export class TextFormat implements ReceiptFormat {
  render(lines: ReceiptLine[], totalCents: number): string {
    const rows = lines.map((l) => `${l.quantity} x ${l.text}`);
    return [...rows, `Total $${(totalCents / 100).toFixed(2)}`].join('\n');
  }
}
```

```typescript
// src/formats/sms-format.ts
import type { ReceiptFormat, ReceiptLine } from '../receipt.ts';

export class SmsFormat implements ReceiptFormat {
  render(lines: ReceiptLine[], totalCents: number): string {
    const items = lines.reduce((n, l) => n + l.quantity, 0);
    return `Corner Café: ${items} items, $${(totalCents / 100).toFixed(2)}. Thanks!`;
  }
}
```

Calling it with a two-latte, one-croissant order:

```typescript
// src/try-receipt.ts
import { receipt } from './receipt.ts';
import { TextFormat } from './formats/text-format.ts';
import { SmsFormat } from './formats/sms-format.ts';

const order = { id: 1, lines: [
  { name: 'Latte', quantity: 2, priceCents: 450 },
  { name: 'Croissant', quantity: 1, priceCents: 300 },
] };
console.log(receipt(order, new TextFormat()));
console.log(receipt(order, new SmsFormat()));
```

```text
2 x Latte
1 x Croissant
Total $12.00
Corner Café: 3 items, $12.00. Thanks!
```

The SMS format was added as a new file. `receipt.ts` was not touched, and nothing that worked before
had to be re-tested because of it. The HTML format becomes one more class next to these.

## Protecting what matters

> **Key idea:** at the scale of a system, OCP decides **which way** the dependencies point.

Notice the arrows: `text-format.ts` and `sms-format.ts` import `receipt.ts`, and `receipt.ts` imports
neither. The receipt logic is protected from changes in the formats, but the formats are not
protected from changes in the receipt logic.

That is deliberate. Martin applies OCP to whole architectures in exactly this way. Arrange the parts
so that the most important code is protected from changes in the less important code. Here, the
receipt logic is protected from the formats; later, the café's business rules are protected from
screens and databases. Lessons 4.1 and
5.1 turn this into the central rule of the course.

> **You might think:** OCP means you must never edit a file again.
>
> **Actually:** you still fix bugs and change rules. OCP is about making the **expected** kind of
> change (a new format, a new payment type) possible without editing the stable parts.

## Common mistakes

- **Adding interfaces for changes that never come.** If the café will only ever print one receipt,
  the `switch` is simpler. Add the interface when a second or third variant appears.
- **Leaking the variant into the stable code.** If `receipt.ts` still checks
  `format instanceof SmsFormat`, it is not closed; every new format would edit it again.
- **Putting the interface next to the implementations.** `ReceiptFormat` belongs with `receipt.ts`,
  the code that uses it, so the arrows point at the stable part.

## Recap

- A module should be open for extension and closed for modification (Meyer, 1988; restated by
  Martin with interfaces).
- A `switch` over kinds that grows with every new kind is the classic sign of a closed-to-extension
  design.
- The stable part calls an interface; new variants arrive as new implementations.
- At system scale, OCP means arranging dependencies so important code is protected from changes in
  less important code.

**You now know how to add behaviour by adding code.** Next, lesson 3.3 covers two principles that
keep those interfaces honest: Liskov substitution and interface segregation.
