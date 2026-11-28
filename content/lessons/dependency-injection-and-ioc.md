---
slug: dependency-injection-and-ioc
title: "Dependency injection and inversion of control"
topic: dependency-inversion
kind: concept
summary: "Three ideas people mix up: dependency inversion, dependency injection and inversion of control. What each one is, and why each works without the others."
goal: "Tell dependency inversion, dependency injection and inversion of control apart, and pass dependencies in by hand."
requires: [dependency-inversion-principle]
tags: [dependency-injection, inversion-of-control, dip, testing]
related: [dependency-inversion-principle, main-component, di-containers]
---
## Why you need it

> **Key idea:** three different ideas share **almost the same name**.

Lesson 4.1 ended with an `OrderService` that receives its `KitchenDisplay` through its constructor.
Ask three developers what that is called and you may hear "dependency inversion", "dependency
injection" and "inversion of control", often as if they were the same thing.

They are not. Mixing them up leads to real mistakes, such as believing a project follows the
Dependency Rule because it uses an injection framework. This lesson separates the three.

## Three ideas

> **Key idea:** a **principle**, a **technique** and a **general pattern**.

| Name | What kind of thing | The question it answers |
|---|---|---|
| Dependency Inversion Principle (DIP) | A design principle | Which way should source-code dependencies point? |
| Dependency injection (DI) | A coding technique | Where does an object get the things it uses? |
| Inversion of control (IoC) | A general pattern | Who calls whom: your code, or a framework? |

## Dependency injection

> **Key idea:** an object **receives** what it needs instead of creating it.

**Dependency injection** means an object does not build its own collaborators; someone hands them
in. The name comes from Martin Fowler's 2004 article on the subject, where, after discussion with
other developers, he chose "Dependency Injection" as the name for the pattern.

There are three common ways to hand things in:

- **Constructor injection:** through the constructor, as in lesson 4.1. The object is complete
  from the moment it exists. This course uses it everywhere.
- **Setter injection:** through a method or property set after construction.
- **Parameter injection:** passed into the one method that needs it.

Doing it by hand needs no library. Somewhere at the edge of the program, one piece of code creates the
real objects and connects them:

```typescript
// src/main.ts
import { OrderService } from './order-service.ts';
import { KitchenPrinter } from './kitchen-printer.ts';

const orders = new OrderService(new KitchenPrinter());
orders.placeOrder(['2 x Latte', '1 x Croissant']);
```

Lesson 10.1 gives that file its proper name and role. Libraries called *DI containers* can do the
connecting for you; lesson 10.2 covers when they help.

## Injection makes testing easy

> **Key idea:** if you hand dependencies in, a test can hand in **fakes**.

Because `OrderService` takes any `KitchenDisplay`, a test can pass a tiny object that just
remembers what it was shown:

```typescript
// test/order-service.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { OrderService } from '../src/order-service.ts';

test('sends the kitchen a ticket', () => {
  const shown: string[] = [];
  const orders = new OrderService({ show: (ticket) => shown.push(ticket) });

  orders.placeOrder(['2 x Latte']);

  assert.deepEqual(shown, ['2 x Latte']);
});
```

No printer, no output on the screen, and the test runs in a few milliseconds with
`node --test "**/*.test.ts"`. Chapter 11 builds a whole testing approach on this.

## Inversion of control

> **Key idea:** with IoC, a **framework calls your code**, instead of your code calling it.

**Inversion of control** is much older and broader. In a plain script, your code is in charge: it
calls library functions when it wants. With a framework, the framework is in charge, and it calls the
functions you give it. It is often summed up as the *Hollywood Principle*: "Don't call us, we'll call
you." Fowler traces the term back to a 1988 paper by Ralph Johnson and Brian Foote.

You have already seen it in the café's script. `createServer((req, res) => { ... })` hands Node a
function; Node decides when to call it, once for each request. So does `test(...)` in the test above.
Neither has anything to do with which way imports point.

## You can have one without the others

> **Key idea:** the three are **independent**; doing one does not give you another.

- **DI without DIP.** `constructor(printer: KitchenPrinter)` injects a concrete class. The object
  receives its dependency, but `order-service.ts` still imports `KitchenPrinter`: the arrow still
  points at the detail.
- **DIP without DI.** The order code could depend only on `KitchenDisplay` and get an
  implementation from a factory function it is given, without constructor injection. The arrow is
  inverted all the same.
- **IoC without either.** A tiny web server with handlers that create their own database connections
  uses IoC (the server calls them) but neither DI nor DIP.

> **You might think:** using a DI framework means following the Dependency Inversion Principle.
>
> **Actually:** a container injects whatever types you ask for. If you ask for **concrete** classes,
> the arrows point the wrong way, however clever the container is.

## Common mistakes

- **Saying "DI" when you mean "DIP".** Name the principle (which way imports point) and the technique
  (how objects get their collaborators) separately.
- **Injecting concrete types into important code.** The dependency is injected but not inverted.
  Type the parameter as the interface.
- **Hiding `new` in a helper inside the important code.** `createPrinter()` called from
  `OrderService` is still `OrderService` choosing the printer.

## Recap

- The Dependency Inversion Principle is about which way source-code dependencies point.
- Dependency injection is a technique: an object receives its collaborators, usually through its
  constructor (name from Fowler, 2004).
- Inversion of control is a general pattern: a framework calls your code (the Hollywood Principle).
- They are independent; injecting concrete classes does not invert anything.

**You now know how to keep these three ideas apart.** Next, chapter 5 states the rule that uses all
of them: the Dependency Rule.
