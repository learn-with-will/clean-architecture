---
slug: component-coupling
title: "Component coupling"
topic: components
kind: concept
summary: "How components may depend on each other: no cycles, depend on what is stable, keep stable parts abstract. With the café's stability measured."
goal: "Find and break a dependency cycle, compute a component's instability, and check that dependencies point towards stability."
requires: [component-cohesion]
tags: [components, coupling, adp, sdp, sap, stability]
related: [component-cohesion, dependencies, dependency-inversion-principle]
---
## Why you need it

> **Key idea:** the arrows **between** components decide who can release without breaking whom.

Lesson 12.1 decided what goes in a component. Once there are several, their dependencies matter even
more than between files: a change in one package forces new releases of every package that depends on
it. Martin gives three principles for these arrows. They turn the ideas of chapter 2 (direction,
stability) into rules you can measure.

## Acyclic Dependencies (ADP)

> **Key idea:** allow **no cycles** in the component dependency graph.

A **cycle** is a loop of dependencies: A depends on B and B, directly or through others, depends on A.
Then A and B can only be built, tested and released *together*; in effect they become one big
component.

It takes one line. Suppose someone, wanting the web's status type, adds this to `place-order.ts`:

```typescript
// src/orders/place-order.ts (one added line)
import type { HttpViewModel } from '../web/json-presenters.ts';
```

`web` already depends on `orders`. Now `orders` depends on `web`. Every change to the web API can now
force a new release of the café's core.

There are two standard ways to break a cycle:

1. **Apply the Dependency Inversion Principle** (lesson 4.1): declare what the inner code needs as an
   interface in its own component, and let the outer one implement it.
2. **Move the shared part into a new component** that both depend on.

Here the fix is simpler still: the use case never needed an HTTP type, so the import is deleted and
the presenter keeps the HTTP details to itself.

## Measuring stability

> **Key idea:** **instability** is the share of a component's dependencies that point outwards.

Lesson 2.1 called a module *stable* when many others depend on it. Martin turns this into a number
for components:

- **Fan-in:** how many classes outside the component depend on classes inside it.
- **Fan-out:** how many classes inside the component depend on classes outside it.
- **Instability:** `I = Fan-out / (Fan-in + Fan-out)`, from 0 (maximally stable) to 1 (maximally
  unstable).

A short script can measure the café, treating each top-level folder of `src/` as a component and
each file as a class:

```typescript
// tools/stability.ts
import { readdirSync, readFileSync } from 'node:fs';
import { dirname, join, normalize, relative } from 'node:path';

// Every top-level folder of src/ is one component; src/main.ts is the "main" component.
const files = readdirSync('src', { recursive: true, encoding: 'utf8' })
  .filter((f) => f.endsWith('.ts') && (/[\\/]/.test(f) || f === 'main.ts'))
  .map((f) => join('src', f));
const componentOf = (file: string) => relative('src', file).split(/[\\/]/).slice(0, -1)[0] ?? 'main';

const fanIn = new Map<string, Set<string>>();   // files outside that import this component
const fanOut = new Map<string, Set<string>>();  // files inside that import another component
for (const file of files) {
  for (const [, spec] of readFileSync(file, 'utf8').matchAll(/from '(\.[^']+)'/g)) {
    const from = componentOf(file);
    const to = componentOf(normalize(join(dirname(file), spec)));
    if (from === to) continue;
    if (!fanOut.has(from)) fanOut.set(from, new Set());
    if (!fanIn.has(to)) fanIn.set(to, new Set());
    fanOut.get(from)!.add(file);
    fanIn.get(to)!.add(file);
  }
}
```

```typescript
// tools/stability.ts (continued)
for (const c of new Set(files.map(componentOf))) {
  const i = fanIn.get(c)?.size ?? 0;
  const o = fanOut.get(c)?.size ?? 0;
  console.log(`${c.padEnd(9)} fan-in ${i}  fan-out ${o}  I = ${(o / (i + o || 1)).toFixed(2)}`);
}
```

Run `node tools/stability.ts` in the café project from lesson 11.3:

```text
main      fan-in 0  fan-out 1  I = 1.00
db        fan-in 1  fan-out 3  I = 0.75
orders    fan-in 8  fan-out 0  I = 0.00
terminal  fan-in 1  fan-out 2  I = 0.67
web       fan-in 1  fan-out 2  I = 0.67
```

`orders` is completely stable (I = 0): eight files depend on it, and it depends on nothing.
`main` is completely unstable (I = 1): nothing depends on it. With the cycle-making import from above
added, `orders` would show `fan-out 1  I = 0.11`: no longer free of the web.

## Stable Dependencies (SDP)

> **Key idea:** **depend in the direction of stability**.

The **Stable Dependencies Principle** says a component should only depend on components that are
more stable than itself: arrows should point from higher I to lower I. In the café every arrow does:
`main` (1.00) → `web`, `terminal`, `db` (0.67–0.75) → `orders` (0.00).

Why it matters: a component you expect to change often (high I) must not be depended on by one that
is hard to change (low I), or every change in the volatile one becomes a hard, wide change.

## Stable Abstractions (SAP)

> **Key idea:** a stable component should also be **abstract**, so it can still be extended.

A stable component is hard to change. If it were full of concrete code, it would be hard to change
*and* hard to extend, a dead end. The **Stable Abstractions Principle** says a component should be as
abstract as it is stable.

Martin measures **abstractness** as `A = Na / Nc`: the number of abstract classes and interfaces
divided by the number of classes. The `orders` folder is mostly interfaces and types (the ports, the
request and response models) plus a few concrete classes, so it is quite abstract. That is exactly
what lets new adapters plug in without changing it (the Open-Closed Principle, lesson 3.2).

## The Main Sequence

> **Key idea:** good components sit near the line where **A + I = 1**.

Plot each component with I on one axis and A on the other. Martin calls the line from (I = 0, A = 1)
to (I = 1, A = 0) the **Main Sequence**, and the distance from it `D = |A + I − 1|`. Components far
from it fall into one of two zones:

- **Zone of Pain** (stable and concrete, near I = 0, A = 0): hard to change, and hard to extend. A
  database schema used everywhere is a typical example. Very stable things that rarely need to change,
  such as a standard library, are fine there.
- **Zone of Uselessness** (unstable and abstract, near I = 1, A = 1): interfaces nobody implements or
  uses. Usually leftovers.

## Common mistakes

- **"Just one import" across components.** A single type import can close a cycle. Check imports
  between components, not just inside them.
- **Volatile code in a stable component.** Putting something that changes weekly where everything
  depends on it makes every change expensive.
- **Treating the numbers as goals.** The metrics point at problems; they do not design the system.

## Recap

- ADP: no cycles between components; break them with dependency inversion or a new shared component.
- Instability `I = Fan-out / (Fan-in + Fan-out)`; the café's core has I = 0 and Main has I = 1.
- SDP: depend towards stability. SAP: stable components should be abstract.
- The Main Sequence (`A + I = 1`) marks a healthy balance; far from it lie the Zone of Pain and the
  Zone of Uselessness.

**You now know how components should depend on each other.** Next, chapter 13 shows how to organize
folders and packages so the system's purpose is obvious.
