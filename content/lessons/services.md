---
slug: services
title: "Services"
topic: boundaries
kind: concept
summary: "A service boundary is a deployment decision, not an architecture. Two fallacies about services, the kitty problem, and Clean Architecture inside each one."
goal: "Explain what services do and do not decouple, and keep the Dependency Rule both across and inside services."
requires: [partial-boundaries]
tags: [services, microservices, boundaries, deployment]
related: [boundary-strength, partial-boundaries, choosing-how-much-architecture]
---
## Why you need it

> **Key idea:** splitting into services is often sold as **architecture**; it is a **deployment** choice.

The café grows into a small chain. Someone proposes splitting the system into services: an orders
service, a kitchen service, a delivery service, each with its own database and its own team. That may
be a good idea. But services are often presented as if they automatically produce a clean, decoupled
system. They do not, and this lesson shows why.

## Services

> **Key idea:** a service is a part of the system that **runs on its own** and talks over a network.

A **service** is a program that runs separately and is reached over the network, usually with HTTP or
a message queue. **Microservices** are the same idea with many small services. Lesson 14.1 placed
services at the strong end of the boundary scale: separately deployed, separately scaled, and
expensive to cross.

In a 2014 blog post, Martin summed up his view in one line: "Micro-services are a deployment option,
not an architecture." The architecture is defined by the dependencies and boundaries *inside* the
system. Services are one way of deploying it.

## The decoupling fallacy

> **Key idea:** services share **data**, and shared data couples them.

It is true that two services cannot call each other's functions or share variables. But they still
exchange data, and both sides depend on its shape.

Suppose the orders service sends the kitchen service each new order as JSON. One day orders gets a
`notes` field ("no sugar"). The kitchen service must change to show it. If the shape is shared by
five services, all five change together. They are deployed separately, but **coupled through the
data**, just as two modules in one program can be.

## The independence fallacy

> **Key idea:** separate deployment does not mean separate **development**.

The second promise is that each team can develop and deploy its service independently. Sometimes
that holds. But whenever a change crosses services (a new field, a new rule that touches orders *and*
kitchen *and* delivery), the teams must coordinate their releases. Independence comes from where the
boundaries are drawn, not from the network between them. A monolith with good boundaries can be
developed independently too (lesson 13.2).

## The kitty problem

> **Key idea:** a new feature that cuts **across** every service hits all of them.

Martin's example is a taxi system split into services, which is asked to add kitten deliveries. Here
is the same problem in the café chain: the owner wants gift boxes, items that need special packing in
the kitchen, a different price rule, and a delivery slot booked in advance.

| Service | What changes for gift boxes |
|---|---|
| Orders | A new kind of item and its price rule |
| Kitchen | Packing instructions on the ticket |
| Delivery | Booking a slot ahead |

Every service changes and must be redeployed together. The services were split by *technical step*,
so a *business* feature that touches every step touches every service.

The fix is the same as in a single program: design for extension (the Open-Closed Principle, lesson
3.2) inside each service. If each service is built from components with ports, a new kind of item can
be added as new components that plug into existing ports, instead of edits all over.

## Clean Architecture inside each service

> **Key idea:** each service can, and usually should, have **its own** clean inside.

A service is a program like any other. The orders service of the café chain would look like the café
from Track 2: entities and use cases in the middle, a web adapter (now the service's API), a gateway
for its own database. The Dependency Rule applies inside it.

Across services, the same rule applies at a larger scale: services that hold business rules should not
depend on the details of services that are more volatile. The data that passes between them is the
request and response models of lesson 7.3, now sent over the network.

> **You might think:** microservices replace Clean Architecture.
>
> **Actually:** they are a way of **deploying** parts of a system. You still need good boundaries
> inside and between them.

## When services are worth it

> **Key idea:** split when there is a **real** need that a weaker boundary cannot meet.

Good reasons include a part that must scale very differently (online orders at lunchtime), a part
owned and released by a separate team, or a part that must keep working when another fails. Without
such a reason, the café's modular monolith with checked boundaries gives most of the benefits at a
fraction of the cost. And if the reason comes later, a well-separated module is the easiest thing to
pull out into a service.

## Common mistakes

- **Splitting by technical step.** Services such as "validation", "pricing" and "saving" make every
  feature cross every service.
- **Sharing a database between services.** The table layout becomes a shared detail that couples all
  of them, invisibly.
- **Skipping the inside.** A service with tangled code inside is a small tangled program, now behind a
  network.

## Recap

- A service runs on its own and is reached over the network; it is a deployment option, not an
  architecture.
- Services still couple through shared data, and cross-cutting changes still need coordinated
  releases.
- The kitty problem: a feature that cuts across services changes all of them; design for extension
  inside each.
- Use Clean Architecture inside each service, and split only when a real need calls for it.

**You now know what services do and do not buy you.** Next, chapter 15 looks at the details at the
edge: frameworks, databases and the web.
