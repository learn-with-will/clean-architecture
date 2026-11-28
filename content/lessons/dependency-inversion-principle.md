---
slug: dependency-inversion-principle
title: "The Dependency Inversion Principle"
topic: dependency-inversion
kind: concept
summary: "Depend on interfaces, not on concrete classes that change often. What exactly gets inverted, and why the interface belongs to the code that uses it."
goal: "Invert a dependency so that important code no longer imports a changeable detail, and decide who owns the interface."
requires: [liskov-and-interface-segregation]
tags: [solid, dip, interfaces, abstraction]
related: [dependency-injection-and-ioc, flow-of-control, open-closed-principle]
---
## Why you need it

> **Key idea:** in naive code, important code **imports** the details it uses.

When an order is placed, the café's kitchen needs a ticket. The first version prints it on a kitchen
printer. Next month the café tries a tablet on the kitchen wall instead. Then a test wants to place an
order without any printer at all.

If the order code imports the printer class, every one of those changes edits the order code. The
Dependency Inversion Principle, the D of SOLID, is the way out. It is the principle Clean
Architecture relies on most.

## The principle

> **Key idea:** depend on **abstractions**, not on concrete classes that change.

Robert C. Martin published the principle in 1996. In two parts:

1. **High-level modules should not depend on low-level modules. Both should depend on
   abstractions.**
2. **Abstractions should not depend on details. Details should depend on abstractions.**

The words need unpacking:

- A **high-level module** holds policy: the café's decisions, such as "when an order is placed,
  the kitchen gets a ticket".
- A **low-level module** holds mechanism: how a ticket physically reaches a printer.
- An **abstraction** is something that says *what* without saying *how*. In TypeScript that is
  usually an interface.
- A **concrete class** is one with real code in it, such as `KitchenPrinter`.

## Before: policy imports mechanism

> **Key idea:** without inversion, the dependency follows the **call**.

```typescript
// src/kitchen-printer.ts
export class KitchenPrinter {
  print(ticket: string): void {
    console.log(`[kitchen printer]\n${ticket}`);
  }
}
```

```typescript
// src/order-service.ts
import { KitchenPrinter } from './kitchen-printer.ts';

export class OrderService {
  private readonly printer = new KitchenPrinter();

  placeOrder(lines: string[]): void {
    // ...the café's order rules...
    this.printer.print(lines.join('\n'));
  }
}
```

`OrderService` calls `KitchenPrinter`, and it also imports it and creates it. The important code
depends on the detail. Swapping the printer for a tablet, or leaving it out in a test, means editing
`order-service.ts`.

## After: both depend on an interface

> **Key idea:** the high-level module **declares** what it needs; the detail implements it.

```typescript
// src/order-service.ts
export interface KitchenDisplay {
  show(ticket: string): void;
}

export class OrderService {
  private readonly kitchen: KitchenDisplay;

  constructor(kitchen: KitchenDisplay) {
    this.kitchen = kitchen;
  }

  placeOrder(lines: string[]): void {
    // ...the café's order rules...
    this.kitchen.show(lines.join('\n'));
  }
}
```

```typescript
// src/kitchen-printer.ts
import type { KitchenDisplay } from './order-service.ts';

export class KitchenPrinter implements KitchenDisplay {
  show(ticket: string): void {
    console.log(`[kitchen printer]\n${ticket}`);
  }
}
```

`order-service.ts` no longer mentions any printer. `kitchen-printer.ts` now imports from the order
code, to say it implements `KitchenDisplay`. A kitchen tablet would be one more class implementing the
same interface. Who passes the printer in through the constructor is the subject of lesson 4.2.

## What gets inverted

> **Key idea:** the **source-code arrow** turns around; the call does not.

Compare the two versions:

- **Who calls whom at run time:** before and after, `OrderService` calls the printer. Unchanged.
- **Who imports whom:** before, `order-service.ts` imported `kitchen-printer.ts`. After,
  `kitchen-printer.ts` imports `order-service.ts`. Reversed.

The order still calls the printer, exactly as before. What changed direction is the import: the
detail now depends on the policy. That reversal is the "inversion". Lesson 5.2 looks closely at these
two kinds of arrow.

## Who owns the interface

> **Key idea:** the interface belongs to the code that **uses** it, not the code that implements it.

`KitchenDisplay` sits in `order-service.ts`, and its name and method are in the café's words: *show
the kitchen a ticket*. It does not say "printer", "paper" or "USB".

If the printer's author had written the interface instead (`PrinterDevice` with `feedPaper()`,
`cutPaper()`, `print()`), and the order code depended on that, the arrow would point at the
printer's world again. Every printer upgrade could still change what the order code sees. Owning the
interface is what lets the high-level module decide what it needs and stay unaffected by how it is
done.

> **You might think:** DIP means "put an interface in front of every class".
>
> **Actually:** it means the **important** code should not depend on **volatile** details. An
> interface written by the detail, for the detail, does not help.

## What not to invert

> **Key idea:** depending on **stable** concrete things is fine.

Martin notes that you cannot, and need not, avoid all concrete dependencies. `string`, `Array`,
`Map` and `Math` are concrete, but they practically never change in ways that break your code.
Depending on them directly is fine.

The rule is aimed at **volatile** concrete classes: your own code that is still changing, and tools
that might be swapped. Martin turns this into a few practical habits:

- Don't import volatile concrete classes from important code; import an interface.
- Don't extend volatile concrete classes; extending is the strongest dependency there is.
- Don't create volatile objects inside important code with `new`; receive them instead (lesson 4.2).

## Common mistakes

- **Letting the detail define the interface.** `PrinterDevice` with printer methods keeps the
  dependency pointing at the printer. Name the interface in the user's terms.
- **Inverting the interface but still calling `new`.** `private kitchen: KitchenDisplay = new
  KitchenPrinter()` still imports the printer. Pass it in.
- **Wrapping stable things.** An interface around `Math.round` adds files and no safety.

## Recap

- High-level policy should not depend on low-level detail; both depend on an abstraction.
- The source-code dependency is inverted; the run-time call stays the same.
- The interface belongs to the code that uses it, in that code's words.
- Depending on stable concrete things (`string`, `Map`) is fine; the rule targets volatile ones.

**You now know the principle Clean Architecture leans on most.** Next, lesson 4.2 separates it from
two ideas it is often confused with: dependency injection and inversion of control.
