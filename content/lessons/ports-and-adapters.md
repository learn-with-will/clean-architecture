---
slug: ports-and-adapters
title: "Ports and adapters"
topic: ports
kind: concept
summary: "Alistair Cockburn's Hexagonal architecture: an application talks to the world only through ports, and adapters plug users, tests and databases into them."
goal: "Name the ports and adapters of a system, tell the driving side from the driven side, and map them onto Clean Architecture's layers."
requires: [request-and-response-models]
tags: [hexagonal, ports, adapters, boundaries]
related: [clean-architecture, input-and-output-ports, controllers]
---
## Why you need it

> **Key idea:** the café's order code should not care **who** is asking or **where** data is kept.

The café's orders will arrive from the website, from the counter terminal, and from tests. They will
be saved in SQLite, or in memory during tests. Chapters 6 and 7 built the inside: entities and use
cases. Now you need a clear way to describe the edges, where the inside meets all those outside
things.

Lesson 1.2 mentioned a design that does exactly that, older than Clean Architecture and still widely
used: **Ports and Adapters**, better known as **Hexagonal architecture**.

## The idea

> **Key idea:** the application sits **inside**; everything else plugs in from **outside**.

Alistair Cockburn wrote up the pattern in 2005. Its stated aim is to let an application be driven
equally by users, programs, automated tests or batch scripts, and to be developed and tested without
its eventual devices and databases.

The picture is a hexagon with the application inside. Everything that is not the application (people,
other programs, databases, files) is outside. The two only meet at defined points. Cockburn is clear
that the number six means nothing: the shape just leaves room on the drawing for as many ports as
you need.

## Ports

> **Key idea:** a port is a **purposeful conversation** the application offers or needs.

A **port** is an interface at the edge of the application, named after its purpose, not after a
technology. Cockburn describes it as identifying "a purposeful conversation", and its form is a
programming interface.

In the café, that gives ports such as:

- *place an order* and *cancel an order*: conversations the outside world can start;
- *find a menu item* and *store orders*: conversations the application needs to have with something
  outside it.

You have already written some of them: `Menu` and `OrderRepository` from lesson 7.2 are ports.

## Adapters

> **Key idea:** an adapter **translates** between one outside technology and one port.

An **adapter** converts between a port's interface and the signals of one particular device or
technology. Several adapters can plug into the same port:

| Port | Adapters in the café |
|---|---|
| Place an order | Web adapter (JSON over HTTP), counter-terminal adapter, a test |
| Store orders | SQLite adapter, in-memory adapter for tests |
| Find a menu item | A fixed menu in code; later, perhaps a menu database |

Cockburn's own examples are close to these: a GUI, a test harness and a batch driver for the same
user-side port; an SQL adapter, a flat-file adapter and an in-memory "mock" database for the same
database port.

## Driving and driven

> **Key idea:** some adapters **call into** the application; for others, the application **calls out**.

The two sides of the hexagon behave differently:

- **Driving side** (Cockburn also says *primary*, usually drawn on the left): actors that start a
  conversation. The website, the terminal and tests call *place an order*.
- **Driven side** (*secondary*, on the right): things the application uses. *Place an order* calls
  the order store, and the SQLite adapter answers.

```sequence
@steps
actor web: Web adapter | driving @blue
actor app: Application | inside the hexagon @primary
actor db: SQLite adapter | driven @amber
web -> app: place an order (driving port)
= A driving adapter calls a port the application offers.
app -> db: save the order (driven port)
= The application calls a port it needs; a driven adapter implements it.
db --> app: saved
= The SQLite adapter answers in the port's terms, not in SQL terms.
app --> web: placed, total 1200 cents
= The result goes back through the driving port as plain data.
```

On both sides the dependencies point inwards: the web adapter calls an interface the application
offers, and the SQLite adapter implements an interface the application declares. Lesson 5.2 showed
the trick for the driven side.

> **You might think:** the hexagon has six sides because a system has six kinds of connection.
>
> **Actually:** Cockburn says the number six is **not** important. A system may have two ports or ten.

## Hexagonal and Clean, side by side

> **Key idea:** both designs draw the **same boundary** with different words.

| Ports and Adapters | Clean Architecture |
|---|---|
| The application (inside) | Entities and use cases |
| Ports | Interfaces at the use-case boundary (lesson 8.2) |
| Adapters | Interface adapters plus frameworks and drivers |

Clean Architecture adds more structure *inside* the hexagon: it splits the inside into entities and
use cases, and gives names to the parts of an adapter (controllers, presenters, gateways). The
boundary itself, and the rule that dependencies point inwards, is the same idea.

## Common mistakes

- **Naming ports after technology.** `SqlPort` or `HttpPort` tells you about the adapter, not the
  purpose. Name ports after the conversation: `OrderRepository`, *place an order*.
- **Letting an adapter talk to another adapter.** The web adapter calling the SQLite adapter directly
  skips the application and its rules.
- **One huge port.** A single `CafePort` with every method is the interface-segregation problem from
  lesson 3.3. Give each conversation its own port.

## Recap

- Ports and Adapters (Hexagonal architecture) is Alistair Cockburn's 2005 pattern: the application
  inside, everything else outside.
- A port is an interface for one purposeful conversation; an adapter translates one technology to a
  port.
- Driving adapters call the application; driven adapters are called by it. Dependencies point inwards
  on both sides.
- Clean Architecture draws the same boundary and adds layers inside it.

**You now know the vocabulary of ports and adapters.** Next, lesson 8.2 writes the café's input and
output ports and follows one request across the boundary.
