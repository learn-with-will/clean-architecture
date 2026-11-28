---
slug: value-objects
title: "Value objects"
topic: entities
kind: task
summary: "Build Money, a small immutable object compared by its value, and see why the café should never add up prices as floating-point dollars."
goal: "Write an immutable value object with validation and equality, and tell it apart from an entity."
requires: [entities]
tags: [value-objects, money, immutability, entities]
related: [entities, rich-and-anemic-models]
---
## Why you need it

> **Key idea:** a plain `number` cannot **protect** a business rule.

The `Order` entity in lesson 6.1 used `Money` for prices. Why not just a `number` of dollars? Try
it in any terminal with Node:

```bash
node -e "console.log(2.95 * 3, 0.1 + 0.2)"
```

```text
8.850000000000001 0.30000000000000004
```

Three scones at $2.95 do not cost $8.850000000000001. JavaScript numbers are binary floating point,
which cannot store most decimal fractions exactly. Small errors like this end up on receipts and in
accounts. A bare number also accepts `-450` or `4.5` cents without complaint.

The fix is a tiny object that holds an amount the right way and refuses wrong ones: a **value
object**.

## Value objects

> **Key idea:** a value object is defined by its **value**, not by an identity.

Two kinds of objects live in the entities layer:

| | Entity | Value object |
|---|---|---|
| Identity | Has one (`order-1`) | None |
| Same thing when… | the id is the same, even if fields change | all its values are equal |
| Changes over time | Yes, through its methods | Never; you make a new one |
| Café example | `Order` | `Money`, a quantity, an opening time |

Order `order-1` is still the same order after it is cancelled. But $4.50 is simply $4.50: any two
$4.50 amounts are interchangeable, and "changing" $4.50 into $9.00 really means using a different
amount.

## Try it

You need Node 24 or later. Create `src/orders/money.ts`.

**Step 1. Store whole cents, and check them.** The constructor is `private`, so the only ways in are
static methods that validate first:

```typescript
// src/orders/money.ts
export class Money {
  readonly cents: number;

  private constructor(cents: number) {
    this.cents = cents;
  }

  static ofCents(cents: number): Money {
    if (!Number.isInteger(cents) || cents < 0) {
      throw new Error(`Not a valid amount: ${cents}`);
    }
    return new Money(cents);
  }

  static zero(): Money {
    return new Money(0);
  }
}
```

Whole numbers of cents are exact in JavaScript (up to far bigger amounts than a café will ever see),
so the rounding errors disappear.

**Step 2. Add behaviour that returns new objects.** Add these methods inside the class:

```typescript
// src/orders/money.ts (continued, inside the class)
  add(other: Money): Money {
    return new Money(this.cents + other.cents);
  }

  times(quantity: number): Money {
    return Money.ofCents(this.cents * quantity);
  }

  equals(other: Money): boolean {
    return this.cents === other.cents;
  }
```

`add()` and `times()` never change `this`; they return a new `Money`. An object whose state can
never change after it is created is called **immutable**. `times()` goes through `ofCents()` again,
so multiplying by `1.5` or `-1` is caught.

**Step 3. Check it.** Save this as `src/try-money.ts` and run `node src/try-money.ts`:

```typescript
// src/try-money.ts
import { Money } from './orders/money.ts';

const scone = Money.ofCents(295);
console.log(scone.times(3).cents);                       // 885
console.log(scone.add(scone).equals(Money.ofCents(590))); // true
console.log(scone === Money.ofCents(295));               // false: two objects
try {
  Money.ofCents(4.5);
} catch (error) {
  console.log((error as Error).message);
}
```

```text
885
true
false
Not a valid amount: 4.5
```

Three scones are exactly 885 cents. Note the third line: `===` compares whether two variables point
to the *same object*, which is never what you want for values. That is why `Money` has `equals()`.

## Why immutability matters

> **Key idea:** a shared value that can change is a **bug waiting** for two owners.

Every latte line in every order points at the same `Money` for $4.50 from the menu. If `Money` had
a method that changed its own `cents`, one order applying a discount could silently change the price
of every latte on the menu. Because `Money` is immutable, sharing it is completely safe.

> **You might think:** creating a new object for every sum is wasteful.
>
> **Actually:** these objects are tiny, and correctness is worth far more here than a few bytes.
> Measure before you optimise.

## Where formatting goes

> **Key idea:** `Money` knows **amounts**, not how a receipt shows them.

There is no `toString()` that returns `"$4.50"`. How money is shown (a dollar sign, a different
currency symbol, a JSON number) depends on the screen or document, and those are outer layers. The
presenters in lesson 9.2 turn cents into text.

## Common mistakes

- **Prices as floating-point dollars.** `2.95 * 3` is not `8.85` in JavaScript. Store whole cents.
- **Comparing values with `===`.** It compares object identity. Give value objects an `equals()`.
- **Mutating a value object.** A method that changes `this.cents` turns every shared price into a
  hidden link between unrelated orders.
- **Giving a value object an id.** If you need to track *which one*, it is an entity, not a value.

## Recap

- A value object is defined by its value; an entity by its identity.
- `Money` stores whole cents, validates them, and never changes after creation.
- Operations on a value object return new objects; `equals()` compares values.
- Formatting belongs to the outer layers, not to the value object.

**You now know how to build value objects.** Next, lesson 6.3 asks where business rules should live:
in the entities, or in the code that uses them.
