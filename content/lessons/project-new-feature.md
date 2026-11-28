---
slug: project-new-feature
title: "Project: a new feature"
topic: trade-offs
kind: build
summary: "Add loyalty cards to the café: choose where the feature lives and how strong its boundary is, extend place an order cleanly, then enforce and test it."
goal: "Add a feature to a Clean Architecture system by choosing its boundary, extending through a port, and enforcing and testing the result."
requires: [choosing-how-much-architecture]
tags: [project, loyalty, open-closed, boundaries]
related: [project-cafe-order-system, partial-boundaries, enforcing-the-dependency-rule]
---
## What you'll build

> **Key idea:** the real test of an architecture is the **next feature**.

The café owner finally asks for the loyalty card from lesson 1.1: *buy nine lattes, get the tenth
free*. Customers give their card number when they order, and each latte earns a stamp.

You will add it to the café from lesson 11.3, making the same decisions this course has taught:

- **Where it lives:** a new `src/loyalty/` feature, next to `orders/` (lesson 13.1).
- **How it connects:** `orders/` must not know loyalty exists. *Place an order* gets one small
  **extension port** that other features can plug into (the Open-Closed Principle, lesson 3.2).
- **How strong the boundary is:** a source-level boundary with a one-sided interface (lesson 14.2).
  No new package or service: nothing calls for one yet (lesson 16.2).
- **How it stays that way:** a dependency-cruiser rule and tests (lessons 13.3 and 11.1).

## Steps

**Step 1. Give *place an order* an extension port.** In `src/orders/place-order.ts`, add an optional
card id to the input, and declare what other features may listen for:

```typescript
// src/orders/place-order.ts (changed and added declarations)
export interface PlaceOrderInput {
  customerName: string;
  items: { itemId: string; quantity: number }[];
  loyaltyCardId?: string;
}

// Extension port: other features may react once an order is placed.
export interface OrderPlacedEvent {
  orderId: string;
  loyaltyCardId?: string;
  items: { itemId: string; quantity: number }[];
}

export interface OrderPlacedListener {
  orderPlaced(event: OrderPlacedEvent): Promise<void>;
}
```

Then let `PlaceOrder` accept a list of listeners (empty by default, so every existing caller and test
still works) and tell them after saving:

```typescript
// src/orders/place-order.ts (inside the PlaceOrder class)
  private readonly listeners: OrderPlacedListener[];

  constructor(menu: Menu, orders: OrderRepository, listeners: OrderPlacedListener[] = []) {
    this.menu = menu;
    this.orders = orders;
    this.listeners = listeners;
  }

  // ...in execute(), right after `await this.orders.save(order);`:
    const event = { orderId: order.id, loyaltyCardId: input.loyaltyCardId, items: input.items };
    for (const listener of this.listeners) await listener.orderPlaced(event);
```

That is the only change to `orders/`, and it mentions nothing about loyalty. Any future feature
(a kitchen screen, statistics) can plug in the same way without editing `place-order.ts` again.

**Step 2. Write the loyalty card entity.** The stamp rule belongs to the loyalty scheme, so it is an
entity in `src/loyalty/`:

```typescript
// src/loyalty/loyalty-card.ts
// The café's rule: buy nine stamped drinks, get the tenth free.
export const STAMPS_PER_FREE_DRINK = 9;

export class LoyaltyCard {
  readonly id: string;
  private _stamps = 0;
  private _freeDrinks = 0;

  constructor(id: string) {
    this.id = id;
  }

  static restore(id: string, stamps: number, freeDrinks: number): LoyaltyCard {
    const card = new LoyaltyCard(id);
    card._stamps = stamps;
    card._freeDrinks = freeDrinks;
    return card;
  }
```

```typescript
// src/loyalty/loyalty-card.ts (continued, inside the class)
  get stamps(): number { return this._stamps; }
  get freeDrinks(): number { return this._freeDrinks; }

  addStamps(count: number): void {
    if (!Number.isInteger(count) || count < 0) throw new Error(`Invalid stamp count: ${count}`);
    this._stamps += count;
    while (this._stamps >= STAMPS_PER_FREE_DRINK) {
      this._stamps -= STAMPS_PER_FREE_DRINK;
      this._freeDrinks += 1;
    }
  }
}
```

**Step 3. Write the use case that listens.** `CollectStamps` implements the extension port from
Step 1, and declares its own port for storing cards:

```typescript
// src/loyalty/collect-stamps.ts
import type { OrderPlacedEvent, OrderPlacedListener } from '../orders/place-order.ts';
import { LoyaltyCard } from './loyalty-card.ts';

export interface LoyaltyCards {
  find(id: string): Promise<LoyaltyCard | undefined>;
  save(card: LoyaltyCard): Promise<void>;
}

// Which menu items earn a stamp is the loyalty scheme's decision, not the menu's.
const STAMPED_ITEMS = new Set(['latte']);
```

The class adds up the stamped items of each order and updates the card:

```typescript
// src/loyalty/collect-stamps.ts (continued)
export class CollectStamps implements OrderPlacedListener {
  private readonly cards: LoyaltyCards;

  constructor(cards: LoyaltyCards) {
    this.cards = cards;
  }

  async orderPlaced(event: OrderPlacedEvent): Promise<void> {
    if (!event.loyaltyCardId) return;
    const stamps = event.items
      .filter((i) => STAMPED_ITEMS.has(i.itemId))
      .reduce((sum, i) => sum + i.quantity, 0);
    const card = (await this.cards.find(event.loyaltyCardId)) ?? new LoyaltyCard(event.loyaltyCardId);
    card.addStamps(stamps);
    await this.cards.save(card);
  }
}
```

The dependency points from `loyalty/` to `orders/`, never back.

**Step 4. Add a gateway, and wire it.** An in-memory gateway is enough to start; a SQLite one would
follow lesson 9.3.

```typescript
// src/db/in-memory-cards.ts
import type { LoyaltyCard } from '../loyalty/loyalty-card.ts';
import type { LoyaltyCards } from '../loyalty/collect-stamps.ts';

export class InMemoryCards implements LoyaltyCards {
  private readonly cards = new Map<string, LoyaltyCard>();

  async find(id: string): Promise<LoyaltyCard | undefined> {
    return this.cards.get(id);
  }

  async save(card: LoyaltyCard): Promise<void> {
    this.cards.set(card.id, card);
  }
}
```

In `src/main.ts`, import `InMemoryCards` and `CollectStamps`, and change one line:

```typescript
// src/main.ts (one changed line)
const placeOrder = new PlaceOrder(new StaticMenu(), orders, [new CollectStamps(new InMemoryCards())]);
```

In `toPlaceOrderInput()` of `src/web/order-controller.ts`, add `loyaltyCard?: unknown` to the type of
`data`, and pass the card id on:

```typescript
// src/web/order-controller.ts (end of toPlaceOrderInput)
  const loyaltyCardId = typeof data.loyaltyCard === 'string' ? data.loyaltyCard : undefined;
  return { customerName: data.customer, items, loyaltyCardId };
```

**Step 5. Extend the rule.** Add a second rule to `.dependency-cruiser.json`, after the
`orders-stays-inside` rule from lesson 13.3:

```json
{
  "name": "loyalty-only-uses-orders-ports",
  "comment": "The loyalty feature may use its own files and the orders ports, nothing else.",
  "severity": "error",
  "from": { "path": "^src/loyalty/" },
  "to": { "pathNot": "^src/(loyalty/|orders/place-order\\.ts$)" }
}
```

The existing rule already stops `orders/` from importing `loyalty/`.

## Check your work

**The tests.** Add `test/loyalty.test.ts`. First the entity rule:

```typescript
// test/loyalty.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { LoyaltyCard } from '../src/loyalty/loyalty-card.ts';
import { CollectStamps } from '../src/loyalty/collect-stamps.ts';
import { PlaceOrder } from '../src/orders/place-order.ts';
import { InMemoryOrders } from '../src/db/in-memory-orders.ts';
import { InMemoryCards } from '../src/db/in-memory-cards.ts';
import { StaticMenu } from '../src/db/static-menu.ts';
import { SpyPlaceOrderOutput } from './spy-outputs.ts';

test('nine stamps earn one free drink', () => {
  const card = new LoyaltyCard('card-7');
  card.addStamps(10);
  assert.deepEqual([card.stamps, card.freeDrinks], [1, 1]);
});
```

Then the whole path, through *place an order*: three orders of three lattes and a croissant should
give exactly nine stamps, so one free drink and no stamps left over.

```typescript
// test/loyalty.test.ts (continued)
test('placing orders with a card collects stamps for lattes only', async () => {
  const cards = new InMemoryCards();
  const placeOrder = new PlaceOrder(new StaticMenu(), new InMemoryOrders(), [new CollectStamps(cards)]);
  const order = { customerName: 'Mai', loyaltyCardId: 'card-7', items: [{ itemId: 'latte', quantity: 3 }, { itemId: 'croissant', quantity: 1 }] };

  for (let i = 0; i < 3; i++) await placeOrder.execute(order, new SpyPlaceOrderOutput());

  const card = await cards.find('card-7');
  assert.deepEqual([card?.stamps, card?.freeDrinks], [0, 1]);
});
```

`node --test test/loyalty.test.ts` gives:

```text
✔ nine stamps earn one free drink (0.7687ms)
✔ placing orders with a card collects stamps for lattes only (0.4051ms)
ℹ tests 2
ℹ suites 0
ℹ pass 2
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 84.597
```

All the earlier tests still pass too: `node --test "**/*.test.ts"` reports 11 tests, 11 passed.
Nothing in them had to change, because the listener list is optional.

**The boundaries.** `npx depcruise src --config .dependency-cruiser.json` reports no violations
(21 modules, 42 dependencies). To see the new rule work, make `collect-stamps.ts` import
`../db/in-memory-cards.ts` and run it again:

```text
  error loyalty-only-uses-orders-ports: src/loyalty/collect-stamps.ts → src/db/in-memory-cards.ts

x 1 dependency violations (1 errors, 0 warnings). 21 modules, 43 dependencies cruised.
```

Then remove that import again.

**Going further.** Redeeming a free drink is a second loyalty use case: it needs the price rule in
*place an order* to know about a reward. Think about where that rule should live, and which port it
would need, before writing any code.

## Recap

- A new feature got its own folder, entity, use case, port and gateway, and `orders/` gained only one
  small extension port.
- The listener list is optional, so existing code and tests kept working (the Open-Closed Principle).
- The boundary is source-level with a one-sided interface: strong enough for now, cheap to strengthen.
- A dependency rule and tests keep the new boundary honest.

**You have finished the course.** You can now read a system's dependencies, place every rule in the
right layer, build and test a system around its use cases, and decide how much architecture it
needs.
