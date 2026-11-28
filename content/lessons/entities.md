---
slug: entities
title: "Entities"
topic: entities
kind: concept
summary: "The innermost layer: objects that hold the café's business rules, protect them from being broken, and import nothing from the outside world."
goal: "Write an entity that keeps its own rules, and test it with node:test without any database or server."
requires: [tangled-dependencies]
tags: [entities, business-rules, invariants, testing]
related: [value-objects, rich-and-anemic-models, use-cases]
---
## Why you need it

> **Key idea:** the café's most important rules need **one safe home**.

Track 1 kept pointing at "the café's rules" without giving them a proper place. In the one-file
script they were a loop inside a web handler; in chapter 2 they were loose functions. Nothing stopped
other code from building an order with no items, or cancelling an order the barista had already
started.

Track 2 rebuilds the café's order system from the inside out. The centre comes first: the
**entities**.

## Entities

> **Key idea:** an entity holds rules that would be true **even without this software**.

Martin describes **entities** as the objects that hold the critical business rules of the whole
enterprise: rules that would exist even if nobody had written a program, and that several
applications of the same business could share.

For Corner Café, three rules about orders pass that test:

- An order has at least one item, and each item is ordered at least once.
- The total is the sum of price times quantity for every line.
- An order can be cancelled only before the kitchen starts it.

The café followed these rules with paper tickets. They do not mention screens, JSON or SQL. That is
how you recognise entity rules: they are about the business, not about the computer.

> **You might think:** an entity is a database table, or a class that mirrors one.
>
> **Actually:** an entity is defined by its **rules**. How it is stored is a detail decided far away,
> in the gateway (lesson 9.3).

## The Order entity

> **Key idea:** the entity **refuses** to exist in a state that breaks its rules.

```typescript
// src/orders/order.ts
import { Money } from './money.ts';

export interface OrderLine {
  itemId: string;
  name: string;
  unitPrice: Money;
  quantity: number;
}

export type OrderStatus = 'placed' | 'preparing' | 'cancelled';
```

`Money` is a small class that keeps amounts in whole cents (lesson 6.2 builds it). The status type
lists the three states an order can be in. Now the class itself:

```typescript
// src/orders/order.ts (continued)
export class Order {
  readonly id: string;
  readonly customerName: string;
  readonly lines: readonly OrderLine[];
  private _status: OrderStatus = 'placed';

  constructor(id: string, customerName: string, lines: OrderLine[]) {
    if (lines.length === 0) throw new Error('An order needs at least one item');
    for (const line of lines) {
      if (!Number.isInteger(line.quantity) || line.quantity < 1) {
        throw new Error(`Invalid quantity for ${line.name}: ${line.quantity}`);
      }
    }
    this.id = id;
    this.customerName = customerName;
    this.lines = [...lines];
  }
}
```

A rule an object must always keep is called an **invariant**. The constructor checks the
invariants before the object exists, so *every* `Order` anywhere in the program has at least one
valid line. The fields are `readonly`, and `lines` is copied, so nobody can empty the list later.

The rest of the class adds behaviour, inside the same `class Order { ... }`:

```typescript
// src/orders/order.ts (continued, inside the class)
  get status(): OrderStatus {
    return this._status;
  }

  total(): Money {
    return this.lines.reduce((sum, line) => sum.add(line.unitPrice.times(line.quantity)), Money.zero());
  }

  canBeCancelled(): boolean {
    return this._status === 'placed';
  }

  startPreparing(): void {
    if (this._status !== 'placed') throw new Error(`Cannot prepare a ${this._status} order`);
    this._status = 'preparing';
  }

  cancel(): void {
    if (!this.canBeCancelled()) throw new Error(`Cannot cancel a ${this._status} order`);
    this._status = 'cancelled';
  }
```

The status is `private`; outside code can read it through the `status` getter but can only change
it through `startPreparing()` and `cancel()`, which check the rule first. There is no way to set an
order back to `placed`, because the café has no such rule.

## Entities import nothing

> **Key idea:** the only import in `order.ts` is **another entity**.

Look at the imports again: just `./money.ts`. No `node:sqlite`, no `node:http`, no use case. By the
Dependency Rule (lesson 5.1), entities are the innermost layer, so there is nothing further in for
them to depend on, apart from other entities and the language itself.

That has a practical payoff: the café's most important code can be loaded, read and tested on its
own, with nothing else running.

## Testing an entity

> **Key idea:** entity tests are the **fastest and simplest** tests you will write.

```typescript
// test/order.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { Money } from '../src/orders/money.ts';
import { Order } from '../src/orders/order.ts';

const latte = { itemId: 'latte', name: 'Latte', unitPrice: Money.ofCents(450), quantity: 2 };

test('an order adds up its lines', () => {
  assert.equal(new Order('order-1', 'Mai', [latte]).total().cents, 900);
});

test('an order needs at least one item', () => {
  assert.throws(() => new Order('order-1', 'Mai', []), /at least one item/);
});

test('an order can be cancelled only before the kitchen starts', () => {
  const order = new Order('order-1', 'Mai', [latte]);
  order.startPreparing();
  assert.equal(order.canBeCancelled(), false);
  assert.throws(() => order.cancel(), /Cannot cancel a preparing order/);
});
```

`node:test` and `node:assert` are built into Node. Run the tests with
`node --test "**/*.test.ts"`:

```text
✔ an order adds up its lines (0.8981ms)
✔ an order needs at least one item (0.3808ms)
✔ an order can be cancelled only before the kitchen starts (0.1926ms)
ℹ tests 3
ℹ suites 0
ℹ pass 3
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 139.3707
```

No database, no server: the café's core rules are checked in a fraction of a second.

## Common mistakes

- **Putting entity rules in the web handler.** Then the counter terminal has to copy them. A rule
  that is always true goes in the entity, once.
- **Public setters for everything.** `order.status = 'placed'` from anywhere means the cancel rule can
  be skipped. Change state only through methods that check the rules.
- **Importing a database or framework type into an entity.** Even one `import type` from an outer
  layer breaks the Dependency Rule.

## Recap

- Entities hold the business rules that would exist even without the software.
- An entity protects its invariants: the constructor and methods refuse states that break the rules.
- Entities sit in the innermost layer and import only other entities.
- Because they depend on nothing, entities are the easiest code to test.

**You now know what an entity is and how to write one.** Next, lesson 6.2 builds `Money`, a small
object that is defined by its value instead of by an identity.
