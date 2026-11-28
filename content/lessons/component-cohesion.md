---
slug: component-cohesion
title: "Component cohesion"
topic: components
kind: concept
summary: "Which classes belong together in one component: the reuse/release, common closure and common reuse principles, and the tension between them."
goal: "Decide which modules belong in the same component, using the three component cohesion principles and their trade-offs."
requires: [project-cafe-order-system]
tags: [components, cohesion, rep, ccp, crp]
related: [component-coupling, coupling-and-cohesion, packaging-strategies]
---
## Why you need it

> **Key idea:** SOLID groups code into **classes**; something must group classes into **bigger parts**.

The café's code now has about fifteen files in four folders. A bigger system has hundreds. At some
point files are grouped into larger units: separate npm packages, libraries other teams use, or
parts deployed on their own. Which files go together?

Martin gives three principles for this, in the same spirit as SOLID but one level up. They tell you
what a component should *contain*; lesson 12.2 covers how components may *depend* on each other.

## Components

> **Key idea:** a component is the smallest part of a system that can be **deployed** on its own.

Martin defines a **component** as a unit of deployment: something that can be built, versioned and
shipped separately. In Java that is a jar file, in .NET a DLL, and in the TypeScript world usually an
**npm package**.

The café runs as one program today, but its folders already behave like candidate components:
`orders` (entities and use cases), `db` (gateways), `web`, `terminal`, and `main`. If the café ever
splits them into packages, the three principles below decide the split.

## Reuse/Release Equivalence (REP)

> **Key idea:** what people reuse together must be **released** together.

If another team wants to reuse the café's order rules, say for a delivery app, they need a real
release: a package with a version number, release notes, and a promise about what changed. So the
**Reuse/Release Equivalence Principle** says the unit of reuse is the unit of release. Classes in
one component should make sense to release together, under one version, for one purpose.

A package that bundles the order rules *and* the receipt printer's code would force the delivery app
to take printer updates with every release, for no reason.

## Common Closure (CCP)

> **Key idea:** gather what **changes together**; separate what changes for different reasons.

The **Common Closure Principle** is the Single Responsibility Principle (lesson 3.1) for components:
put classes that change for the same reasons, at the same times, in the same component, and keep
classes that change for different reasons apart.

In the café, `order-controller.ts`, `json-presenters.ts` and `web-server.ts` all change when the web
API changes: a new route, a new JSON field. They belong in one `web` component. The receipt presenter
changes when the counter printer changes, so it belongs with the terminal. A change to the web API then
touches one component and leaves the others alone.

## Common Reuse (CRP)

> **Key idea:** don't make users of a component **depend on things they don't need**.

The **Common Reuse Principle** is the Interface Segregation Principle (lesson 3.3) for components:
classes that are used together belong together, and classes that are not used together should not
share a component.

Suppose the café puts the SQLite gateway into the `orders` package "for convenience". The delivery
app, which stores orders somewhere else, now depends on SQLite code it never calls, and gets a new
release of `orders` every time the SQLite gateway changes.

## The tension

> **Key idea:** the three principles **pull against each other**; you choose a balance.

- **REP and CCP make components bigger:** bundle things that are reused together, and things that
  change together.
- **CRP makes components smaller:** split anything a user might not need.

Martin draws this as a triangle with the three principles at the corners. Focusing on two of them
always costs you the third:

| You focus on | What you get | What you give up (third principle) |
|---|---|---|
| CCP and CRP | Each change touches few components; users don't get extras | REP: hard to reuse, too many tiny releases |
| REP and CRP | Easy reuse, users take only what they need | CCP: one change touches many components |
| REP and CCP | Few, well-released components | CRP: users depend on code they don't use |

Martin's advice: early in a project, favour **CCP**, because being able to change and develop easily
matters more than reuse. As a system matures and other teams start reusing parts, move toward REP.

> **You might think:** there is one right component structure for a system.
>
> **Actually:** the best grouping **changes** as the project grows. Expect to regroup.

## Common mistakes

- **Grouping by technical type.** A `models` package with every data class mixes the reasons for
  change of every feature. Group by what changes together.
- **A "common" or "shared" package.** It collects everything and forces every user to take
  everything: a CRP violation that grows forever.
- **Splitting too early.** Ten packages in week one means ten releases for every change. Start with
  CCP and split when reuse is real.

## Recap

- A component is a unit of deployment, such as an npm package.
- REP: what is reused together is released together. CCP: what changes together lives together.
  CRP: don't make users depend on what they don't need.
- The principles pull against each other; pick a balance for where the project is now.
- Early on, favour CCP; move towards reuse (REP) as the system matures.

**You now know what belongs inside a component.** Next, lesson 12.2 covers how components may depend
on each other.
