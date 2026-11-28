---
slug: clean-architecture
title: "Clean Architecture"
topic: software-architecture
kind: concept
summary: "The big picture: business rules that don't depend on the UI, the database or frameworks, the four layers, and the one rule that holds them together."
goal: "Describe what Clean Architecture aims for, name its four layers, and tell it apart from Hexagonal and Onion architecture."
requires: [software-architecture]
tags: [clean-architecture, layers, dependency-rule, overview]
related: [software-architecture, dependency-rule, ports-and-adapters]
---
## Why you need it

> **Key idea:** before learning the techniques, see the **whole picture** once.

Lesson 1.1 ended with a wish: keep the café's real knowledge (prices, totals, which items exist) safe
from the tools around it (the web server, JSON, SQLite). Clean Architecture is one well-known design
that does exactly that.

This lesson is a map. It names the parts you will build in the rest of the course, so that when you
meet each one, you already know where it fits. Don't worry if some words stay vague for now; each one
gets its own lesson.

## The goal: independent business rules

> **Key idea:** the code that makes money for the café should depend on **nothing** that changes often.

**Business rules** are the rules that make the software worth having: an order needs at least one
item, prices are added up per line, the tenth drink is free. The café followed these rules with pen
and paper before it had any software.

Robert C. Martin described Clean Architecture in a blog post in August 2012, and later in his book
*Clean Architecture* (2017). The post lists what such a system should be:

- **Independent of frameworks.** A framework is a tool you use, not the centre of your design.
- **Testable.** The business rules can be tested without the UI, the database or a web server.
- **Independent of the UI.** A website, a counter terminal or a phone app can all use the same rules.
- **Independent of the database.** SQLite today, something else tomorrow, with the rules untouched.
- **Independent of any external agency.** The rules know nothing about the outside world.

## The four layers

> **Key idea:** the code is arranged in **rings**, from the most important in the centre to the most
> replaceable at the edge.

Clean Architecture is usually drawn as circles inside circles. Here are the four rings from the inside
out, with what each one holds in the café:

| Layer | What it holds | In the café |
|---|---|---|
| **Entities** | Business rules that are true for the whole business | An order and its total, the loyalty card |
| **Use cases** | What this application does, step by step | *Place an order*, *cancel an order* |
| **Interface adapters** | Translators between the use cases and the outside | The web request handler, the SQL queries |
| **Frameworks and drivers** | The tools themselves | `node:http`, SQLite, the browser |

The further in, the more important and the more stable the code is. Entities change only when the
café's business changes. The outer ring changes whenever a tool is upgraded or swapped.

Martin is clear that four is just an example: a system can have more rings or fewer. What does not
change is the rule that connects them.

## The Dependency Rule

> **Key idea:** code may only depend on rings **further in**, never further out.

The whole design rests on one rule, which the 2012 post states like this:

> "This rule says that source code dependencies can only point inwards."

A **source-code dependency** is simply one file naming another: an `import`, a class name, a type.
So the café's order code may not import the SQL code, and the entities may not mention the web
server. The outer rings know about the inner ones, never the other way round.

That sounds impossible at first (the order code has to save orders somewhere), and lesson 5.2 shows the
trick that makes it work. Chapters 2 to 5 build up the vocabulary you need to read the rule
precisely.

> **You might think:** Clean Architecture means four folders called `entities`, `use-cases`,
> `adapters` and `frameworks`.
>
> **Actually:** the folders are optional. The architecture is the **direction** of the imports.

## Clean, Hexagonal and Onion

> **Key idea:** Clean Architecture belongs to a **family** of designs with the same core idea.

You will often see these three names together. They share one idea (business code in the middle,
dependencies pointing towards it) but they come from different people:

- **Ports and Adapters**, better known as **Hexagonal architecture**, by Alistair Cockburn (written
  up in 2005). The application sits in the middle; *ports* are the interfaces it offers and needs, and
  *adapters* plug the outside world into them. Chapter 8 covers it.
- **Onion architecture**, by Jeffrey Palermo (2008). Layers like an onion, with the domain model in
  the centre.
- **Clean Architecture**, by Robert C. Martin (2012). His post names the earlier designs, among them
  Hexagonal and Onion, and presents Clean Architecture as a way to combine their ideas into one rule.

They are not three names for the same thing, and none of them is "wrong". This course follows Clean
Architecture and borrows Cockburn's ports and adapters where they explain things best.

## The path through this course

> **Key idea:** you will **rebuild** the café's script into these layers, one step at a time.

| Track | What you do |
|---|---|
| 1. Foundations | Learn the vocabulary: dependencies, SOLID, dependency inversion, the Dependency Rule. |
| 2. The layers | Rebuild the café's orders from the inside out: entities, use cases, ports, adapters, wiring and tests. |
| 3. At scale | Components, folder layout, boundaries, services, and when *not* to use all of this. |

All code is TypeScript that runs on Node 24 with nothing to install. You should be comfortable with
TypeScript classes, interfaces and `import`; the course explains everything else.

## Common mistakes

- **Copying the diagram instead of the rule.** Four folders with imports going in every direction
  are not Clean Architecture. Check the imports, not the folder names.
- **Treating the layers as a law.** A small system may need only two rings; a big one may need more.
- **Calling every layered design "hexagonal".** The designs are related, but name the one you mean,
  and credit its author.

## Recap

- Clean Architecture keeps business rules independent of frameworks, the UI, the database and the
  outside world, and makes them testable on their own.
- Its usual picture has four rings: entities, use cases, interface adapters, frameworks and drivers.
- The Dependency Rule says source-code dependencies only point inwards.
- Hexagonal (Cockburn) and Onion (Palermo) architecture share the idea but are separate designs.

**You now have the map.** Next, chapter 2 looks closely at the thing the whole map is about:
dependencies.
