---
slug: database-and-web-as-details
title: "The database and the web as details"
topic: details
kind: concept
summary: "The data model matters; the database product is a detail. ORMs, Active Record, and why the web is just one more way in and out of the system."
goal: "Separate the café's data model from the database technology, and treat the web as one delivery mechanism among several."
requires: [frameworks-as-details]
tags: [database, orm, active-record, web, details]
related: [frameworks-as-details, gateways-and-repositories, screaming-architecture]
---
## Why you need it

> **Key idea:** "the database is a detail" does **not** mean "the database doesn't matter".

Clean Architecture is famous for calling the database and the web *details*. Read quickly, that sounds
as if they were unimportant. They are not: a slow database ruins a café's lunchtime, and a broken
website loses orders. The claim is narrower and more useful, and this lesson spells it out.

## The data model and the database

> **Key idea:** the **shape** of your data is part of the design; the **product** that stores it is not.

Two things are easy to mix up:

- The **data model**: what the café needs to remember and how it fits together. Orders have lines,
  lines have a menu item, a quantity and a price, orders have a status. This is part of the business
  and lives in the entities (`Order`, `OrderLine`, `Money`).
- The **database**: the technology that keeps the data on disk. SQLite today, perhaps PostgreSQL or a
  document database later, or plain files in a test.

Martin's claim is about the second one. Which product stores the rows, and how its tables are laid
out, should be decided in one place, the gateway, and should not shape the rest of the code. Lesson 9.3
showed it: the entity keeps its lines inside, the tables split them into `orders` and `order_lines`,
and only `sqlite-orders.ts` knows both.

> **You might think:** calling the database a detail means you can pick any database without
> thinking.
>
> **Actually:** you still choose carefully, for speed, reliability and cost. You just keep that choice
> **replaceable**, so it does not decide the shape of everything else.

## ORMs

> **Key idea:** an ORM is a **tool for gateways**, not a design for entities.

An **ORM** (object-relational mapper) is a library that maps database rows to objects and back, so you
write less SQL. Many teams use one, and it can be a fine tool *inside a gateway*.

The trouble starts when the ORM's model classes become the entities: entities then carry the ORM's
decorators or base classes, their fields follow the table columns, and loading an order may quietly
run extra queries. The business rules now depend on a library and on the table layout.

A safe arrangement: let the ORM's classes live in the gateway, and map them to the café's own
entities there, exactly as `SqliteOrders` maps rows by hand.

## Active Record

> **Key idea:** an object that **saves itself** carries the database into the core.

**Active Record** is a pattern (named by Martin Fowler) in which each object is one row of a table and
has methods such as `save()` and `delete()` that write to the database. Several popular frameworks
are built around it, and it is quick for simple data-entry apps.

In Clean Architecture terms, Active Record puts storage *into* the entity: `order.save()` means
`order.ts` depends on the database, which is the `OrderRecord` problem from lesson 3.1. For a system
whose value is in its business rules, keep entities free of storage and let a repository do the
saving. For a simple app with few rules, Active Record can be a reasonable trade (lesson 16.2).

## The web is a detail

> **Key idea:** the web is a **delivery mechanism**, one way in and out among several.

In *Screaming Architecture* (2011), Martin writes:

> "The Web is a delivery mechanism, and your application architecture should treat it as such."

The café shows why. The same use cases serve a JSON API and a counter terminal; adding a phone app or
a voice assistant would be one more controller and presenter each. Nothing in `orders/` would know.

Fashions in how the web is delivered keep swinging: rendering on the server, then in the browser, then
back towards the server, with new frameworks each time. A system whose business rules are tied to one
of those styles has to be rewritten at every swing. One whose web layer is an adapter only replaces the
adapter.

## Common mistakes

- **ORM models as entities.** The table layout and the library become dependencies of the business
  rules. Map them in the gateway.
- **Designing tables first and code second.** Start from the café's data model; the schema is the
  gateway's concern.
- **Using "detail" as an excuse.** Performance and reliability of the database and the web still need
  real care; they just live at the edge.

## Recap

- The data model is part of the design; the database product is a replaceable detail.
- ORMs belong in gateways; mapping to your own entities keeps the core free of them.
- Active Record puts storage into the entity: fine for simple apps, a cost for rule-heavy ones.
- The web is one delivery mechanism among several; keep it in an adapter.

**You now know what "detail" really means.** Next, chapter 16 weighs what all of this costs, and when
to use less of it.
