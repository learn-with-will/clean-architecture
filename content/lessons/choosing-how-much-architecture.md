---
slug: choosing-how-much-architecture
title: "Choosing how much architecture"
topic: trade-offs
kind: concept
summary: "When to use the full design, a lighter version, or none of it: the signals that a system needs strong boundaries, and a decision guide for a new project."
goal: "Decide how much of Clean Architecture a system needs from its rules, its ways in and out, and its expected life."
requires: [cost-of-clean-architecture]
tags: [trade-offs, decision, architecture, judgment]
related: [cost-of-clean-architecture, partial-boundaries, software-architecture]
---
## Why you need it

> **Key idea:** the right amount of architecture is **different** for every system.

Lesson 16.1 showed that Clean Architecture costs real code and attention. Lesson 1.1 showed that a
tangle costs more and more over time. Somewhere between "one file" and "every boundary everywhere" is
the right amount for a given system. This lesson gives you a way to find it, instead of choosing by
habit or fashion.

## The signals

> **Key idea:** look at the **rules**, the **ways in and out**, and the **lifetime**.

Strong boundaries pay off when several of these are true:

- **Many business rules that change.** Prices, discounts, loyalty, cancellation windows, approval
  steps. The more rules and the more often they change, the more you gain from entities and use cases
  that are easy to test and change.
- **Several ways in or out.** A web API *and* a counter terminal *and* a phone app; or several
  storage systems. Each extra adapter makes the ports more valuable.
- **A long expected life.** Systems that will be changed for years repay the up-front cost many times.
- **Several teams or people.** Boundaries let people work on different parts without stepping on each
  other.
- **Details likely to change.** A database or framework that may be replaced, or an outside service
  that changes its API.

When almost none are true, a simpler design is usually better.

## When not to use all of it

> **Key idea:** some systems are better as **simple** code.

- **Prototypes and experiments** that may be thrown away next week. Speed of learning matters more
  than ease of change.
- **Small scripts and one-off tools.** A script that imports a CSV file once a month does not need
  ports.
- **Thin data-entry apps (CRUD).** If the app mostly shows and edits rows with few rules, an
  Active Record or framework-centred design (lesson 15.2) can be honest and productive. The "business
  rules" would be empty layers.

Even then, two cheap habits pay off almost always: keep business rules out of HTTP handlers and SQL
strings, and keep the code that talks to outside systems in its own module. They cost little, and
they leave the door open to more structure later.

> **You might think:** using less than the full design means doing it wrong.
>
> **Actually:** choosing **less** where it fits is the judgment the architecture asks for.

## A decision guide

> **Key idea:** start light, **watch** for the signals, and add structure where they appear.

| If the system… | Start with |
|---|---|
| Is a prototype or a one-off script | One module; keep rules in plain functions |
| Is mostly forms over a database, with few rules | A framework-centred design, rules out of the handlers |
| Has real business rules and one way in | Entities and use cases, with gateways behind ports |
| Has many rules, several ways in and a long life | The full design, as in the café, with checked boundaries |

Then keep watching. When a second way in appears, add a port. When rules start to tangle, give them
entities. When a part needs its own deployment, strengthen that boundary (lesson 14.1). Partial
boundaries (lesson 14.2) let you prepare cheaply for the steps you can see coming.

## The café's own path

> **Key idea:** the café **grew into** its architecture.

Look back at the course as a story:

1. A one-file script (lesson 1.1): right for a first afternoon.
2. Split into modules (lesson 2.1) when the muffin bug showed there was no place for rules.
3. Entities and use cases (chapters 6 and 7) when rules and a second way in appeared.
4. Ports, adapters and Main (chapters 8 to 10) when the terminal and SQLite arrived.
5. Checks and components (chapters 12 and 13) to keep it that way as it grows.

Each step was taken when a real need showed up. That is the goal Martin sets for architecture
(lesson 1.1): keep the effort per change low for the whole life of the system, not to build the
biggest design on day one.

## Common mistakes

- **Choosing by fashion.** "Everyone uses clean architecture" or "it's overkill" are not reasons. Look
  at the signals.
- **Choosing once.** Systems change; revisit the decision when the signals change.
- **No structure at all for a long-lived system.** "We'll clean it up later" rarely happens once
  features depend on the tangle.

## Recap

- Strong boundaries pay off with many changing rules, several ways in or out, a long life, several
  teams, and details likely to change.
- Prototypes, scripts and thin data-entry apps are often better with a simpler design.
- Start light, keep rules out of handlers and SQL, and add structure where the signals appear.
- The café grew into its architecture one need at a time.

**You now know how to choose.** Next, lesson 16.3 is the final project: adding loyalty cards to the
café, with every decision this course has taught.
