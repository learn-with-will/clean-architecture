---
slug: packaging-strategies
title: "Packaging strategies"
topic: code-organization
kind: concept
summary: "Four ways to package the same code (by layer, by feature, ports and adapters, by component), what each one protects, and the modular monolith."
goal: "Compare the four packaging strategies and choose one that keeps the café's boundaries visible and checkable."
requires: [screaming-architecture]
tags: [packaging, modular-monolith, components, boundaries]
related: [screaming-architecture, enforcing-the-dependency-rule, boundary-strength]
---
## Why you need it

> **Key idea:** the best design on a whiteboard is lost if the **code layout** lets anyone ignore it.

Clean Architecture is drawn as neat rings, but code lives in folders and packages. How you group it
decides two things: whether people can *see* the design, and whether anything *stops* them from
breaking it. *Clean Architecture* (2017) ends with a chapter by Simon Brown, titled *The Missing
Chapter*, about exactly this.

## Four options

> **Key idea:** the same café can be packaged in **four** different ways.

Simon Brown compares four strategies. Here they are for the café's *place an order* feature:

| Strategy | How code is grouped |
|---|---|
| Package by layer | `web/`, `services/`, `data/`: one folder per technical layer |
| Package by feature | `orders/`: everything about orders, web to SQL, in one place |
| Ports and adapters | `orders/` (inside) apart from `adapters/web/`, `adapters/db/` (outside) |
| Package by component | `orders/` holds the business logic *and* its storage behind one public interface; only the web is apart |

Lesson 13.1 covered the first two. The other two add protection.

## Ports and adapters

> **Key idea:** separate the **inside** from the **outside**, as the hexagon does.

This is the café's current layout (lesson 11.3): `orders/` contains entities, use cases and ports,
and nothing from the outside world; `db/`, `web/` and `terminal/` contain adapters. The Dependency
Rule becomes a rule about folders: nothing in `orders/` may import from the others. It maps directly
onto lesson 8.1, and it is easy to check automatically (lesson 13.3).

## Package by component

> **Key idea:** bundle a feature's logic and data access behind **one public interface**.

Brown's own suggestion, **package by component**, groups everything for one coarse-grained part of
the system (here: orders, with its use cases *and* its SQLite code) into one package. Only the web
layer stays separate. The rest of the system may use only the component's public interface; its
gateways are private.

The benefit is a stronger promise: the web code *cannot* reach the SQLite gateway directly and skip
the use cases, because the gateway is not visible outside the component. The cost: the inside and its
storage now live together, so you rely on discipline within the component.

## Visibility is the real issue

> **Key idea:** if everything can be imported, the layout is **only a suggestion**.

Brown's main warning: in a language where every class is public, all four strategies collapse into
the same thing in practice, because any file can import any other. In Java he leans on
package-private classes to hide the insides of a component.

TypeScript has no package-private modules. Every `export` can be imported from anywhere in the
project. So a TypeScript codebase needs a different way to make its boundaries real:

- **Separate packages with an `exports` field**, which hides every file not listed (lesson 13.3).
- **An automated check** that fails the build on a forbidden import (lesson 13.3).
- **Code review**, the weakest option, which is all that is left without the first two.

## The modular monolith

> **Key idea:** you can have strong **module** boundaries inside **one** deployable program.

A **monolith** is a system deployed as one unit. A **modular monolith** is a monolith whose inside is
split into well-separated modules (components), each with a clear public interface and private
internals, checked by tooling. Brown discusses it as a strong option for many teams: it keeps one
simple deployment while the code stays as cleanly separated as separate services would force it to
be.

The café is a small modular monolith: one program, with `orders`, `db`, `web` and `terminal` as
modules. Should a part ever need to run on its own (chapter 14), well-separated modules are much
easier to pull out than a tangled codebase.

> **You might think:** clean boundaries require separate services.
>
> **Actually:** boundaries are a property of the **code**. A monolith can have strong ones, and a set of
> services can still be a tangle (lesson 14.3).

## Common mistakes

- **Choosing a layout and never checking it.** Without visibility rules or a tool, any layout drifts.
- **Exporting everything from a component's index.** A public interface that re-exports every
  internal class hides nothing.
- **Splitting into services to get boundaries.** Get the boundaries right in the monolith first.

## Recap

- Four strategies: package by layer, by feature, ports and adapters, and by component (Simon Brown).
- Ports and adapters separates the inside from the adapters; package by component hides a feature's
  storage behind its public interface.
- When everything can be imported, every layout is only a suggestion; TypeScript needs package
  `exports` or an automated check.
- A modular monolith keeps one deployment with strong module boundaries inside.

**You now know the main ways to package code.** Next, lesson 13.3 makes the café's Dependency Rule
fail the build when someone breaks it.
