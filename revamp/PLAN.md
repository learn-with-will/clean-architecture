# Clean Architecture course: revamp plan

Draft, 2026-11-28. Goal: rebuild the Clean Architecture course in the same **guided** format as the
Angular revamp (live since 2026-11-27), Web Performance and Claude (both live since 2026-11-28):
an ordered path in tracks and chapters, chapters and lessons named by nouns, lessons that are easy
to read, code that has actually been run, and nothing invented.

**Approved 2026-11-28** with the defaults in §7: 41 lessons as outlined, Corner Café, Node
built-ins only, `dependency-cruiser` may be downloaded for lesson 13.3, and the local `bites` stub
is left alone until publish time. Work happens in the worktree `clean-architecture-revamp`,
branch `revamp/topics`.

---

## 1. Where the course is today

| | Today (live, `origin/main` = `1bd1b83`) | After the revamp |
|---|---|---|
| App | its **own React app** (`src/`, Vite, React Router), not the shared course shell | content-only repo on the shared shell (`course.json` + `content/` + `quiz/`), like Angular |
| Format | 24 long lessons in 3 levels | `guided`: 3 tracks, 16 chapters |
| Lessons | 24 lessons of about 1,700–2,250 words (47k words) | 41 lessons of about 900–1,200 words |
| Lesson frame | the same 17 fixed sections in every lesson (*Learning Objectives, Why It Matters, Concept Explanation, Key Terminology, Options and Trade-offs, Real World Analogy, Examples, Worked Example, Common Mistakes, Best Practices, Exercises* ×3, *Flash Cards, Further Reading, Summary*) | *Why you need it* → noun sections → *Common mistakes* → *Recap* |
| Quiz | 144 questions (6 per lesson), never checked again | about 100–120, 2–3 per lesson, each one checked again |
| Glossary | none (terms repeated in every lesson's *Key Terminology*) | `content/glossary.json`, about 45 terms (used by the validator to flag terms used before they are defined; not shown as a page) |
| Examples | a different domain almost every lesson | one running example: Corner Café's order system (see §3) |
| Code | 32 TypeScript blocks in 24 lessons, no sign they were ever compiled | every snippet type-checked and run (see §5) |
| Diagrams | 39 ASCII-art boxes in ```text blocks | stepped diagrams and tables where they help |
| Shell features | none of the shared ones | sign-in and progress sync, search, tracks, file tabs, myth/fact quotes |

**Problems found (the same kind Angular had):**

- **Wording.** Beginner lessons lean on words they never explain: "precious policy", "volatile
  detail", "concretions", "higher-level policy". Lessons read like a reference book, not a teacher.
- **The same idea taught three times.** The four circles and the Dependency Rule are explained in
  lesson 1, again in lesson 6 (which even opens with "You've met the Dependency Rule twice now"),
  again in 7–8, and again across 9–15. Entities are taught in lesson 7 *and* lesson 12; frameworks
  in 8 *and* 22; packaging in 17 *and* 19.
- **Too much per lesson.** Each lesson is ~2,000 words, but about a third is the fixed frame
  (objectives, flash cards, three exercise levels, further reading, summary) repeating the body.
- **No running example.** Orders (lessons 3, 6, 7, 10, 14), a user sign-up (11), bank transfers
  (15, 16), loan approval (23), a library's book loans (the capstone, 24). The learner never sees
  one system grow layer by layer.
- **Little real code.** About one code block per lesson in a course about structuring code; the
  layers are mostly shown as ASCII boxes. Nothing shows a request travelling through real files.
- **Not on the shell.** The course is the only kind of course left with its own copy of an old React
  app, so it misses everything the shell gained since (sign-in sync, glossary, guided path).

A conversion to bites was started in the local checkout (branch `bites`, uncommitted: old app
deleted, `course.json`, one lesson stub, `deploy.yml` switched to the shell workflow) and then
stopped. This plan does not build on it and does not touch it (see §7, decision 5).

---

## 2. Rules for every lesson (copied from the Angular revamp)

- **Chapter and lesson titles are nouns** (*Entities*, *The Dependency Rule*, *Presenters and view
  models*), never commands or "Pitfall: ..." titles.
- **One lesson covers one small topic in full.** Old lessons are split across the new ones; each
  old lesson is mapped in `content/legacy.json` so old links and learners' progress keep working.
- **Length:** 900–1,200 words (6–8 minutes). If a topic needs more, split it; never pad.
- **Frame:** *Why you need it* (a real problem in the café's order system) → sections named by
  nouns, each starting with `> **Key idea:** ... **one bold word** ...` → *Common mistakes* (1–5)
  → *Recap* (3–6 points) → closing line "**You now know ...** Next, ...".
- **Plain language:** every term is explained in normal words the first time it appears; no lesson
  uses a term that a later lesson teaches. `> **You might think:** / > **Actually:**` for the
  classic myths (DIP = dependency injection, "SRP means do one thing", "Clean Architecture means
  four folders", "the database is a detail means you don't need one").
- **Visuals only where they help:** stepped diagrams (`@steps`, at most 3 actors) for a request
  crossing a boundary, flow of control vs. source dependencies, and the composition root; a simple
  layer table instead of ASCII circles.
- **Code blocks** start with the file path (`// src/orders/place-order.ts`) so the shell shows file
  tabs; a group of files that belong together becomes one tabbed block.

---

## 3. The running example: Corner Café's order system

The same café as the Angular, Web Performance and Claude courses, seen from the back end: **the
code that takes and runs the café's orders.**

- **Business rules (entities):** an order has lines from the menu; prices are kept in cents
  (`Money`); a loyalty card gets one stamp per drink and the tenth drink is free; an order can be
  cancelled only before the kitchen starts it.
- **Use cases:** *place an order*, *cancel an order*, *show today's orders*.
- **Two ways in:** a small web API (used by the café's website) and a counter terminal (a command
  line the staff type into). Same use cases, two controllers, two presenters.
- **Two databases:** in memory (for tests) and SQLite (for the "real" café). Same use cases, two
  gateways.

Two channels and two databases are exactly the pressure that makes the architecture worth it, so
each technique solves a problem the learner has just seen. Track 1 starts from a single
"everything in one file" order script; Track 2 rebuilds it layer by layer; Track 3 grows it.

The café code uses **no framework and no npm package**: Node's built-in `node:http`, `node:sqlite`
and `node:test`. That keeps the core visibly free of details, and every snippet runs with nothing
to install. Frameworks are discussed (Express, NestJS, Angular's DI) but only as details at the edge.

---

## 4. Outline: 3 tracks, 16 chapters, 41 lessons

Kinds are the Angular course's kinds: Concept, How-to, Project, Fix it.
"From" = the old lessons (L1–L24, list in §4.4) whose content moves into the new lesson.

### Track 1: Foundations (beginner)
*Why structure matters, the vocabulary of dependencies, SOLID, and the one rule that defines Clean Architecture.*

#### 1. Software architecture
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 1.1 | **Software architecture** | Concept | What architecture is; behaviour vs. structure; "software is meant to be soft"; why the cost of change is what kills projects; the café's order script as the starting point. | L2, L1 |
| 1.2 | **Clean Architecture** | Concept | The big picture: business rules independent of UI, database and frameworks; the layers as an example, not a law; the Dependency Rule in one sentence; Clean vs. Hexagonal vs. Onion, attributed correctly. A map of the course. | L1 |

#### 2. Dependencies
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 2.1 | **Dependencies** | Concept | What a dependency is (an `import`, a name mentioned); drawing arrows; incoming and outgoing; stable vs. likely-to-change modules; why direction matters most. | L3 |
| 2.2 | **Coupling and cohesion** | Concept | Tight vs. loose coupling, high vs. low cohesion, shown on the café script. | L3 |

#### 3. SOLID principles
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 3.1 | **The Single Responsibility Principle** | Concept | "One reason to change" = one group of people who ask for changes; the "do one thing" misreading. | L4 |
| 3.2 | **The Open-Closed Principle** | Concept | Adding behaviour without editing working code; protecting important code from changes in less important code. | L4 |
| 3.3 | **Liskov substitution and interface segregation** | Concept | Subtypes that keep their promises; small interfaces so code doesn't depend on what it doesn't use. | L4 |

#### 4. Dependency inversion
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 4.1 | **The Dependency Inversion Principle** | Concept | Depend on an interface, not on a concrete class; what exactly gets "inverted"; the important side owns the interface. | L5 |
| 4.2 | **Dependency injection and inversion of control** | Concept | Three different ideas that people mix up; passing dependencies in by hand; what you don't need to invert (`Date`, `Math`, the language's own types). | L5, L13 |

#### 5. The Dependency Rule
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 5.1 | **The Dependency Rule** | Concept | The rule, precisely; the four layers in detail; legal and illegal imports; ordering code by level. | L6, L1 |
| 5.2 | **Flow of control and source-code dependencies** | Concept | Control flows out to the database while the source arrow points in; how an interface makes that possible (stepped diagram). | L6, L10 |
| 5.3 | **Tangled dependencies** | Fix it | The café script breaks when the database changes: find the illegal arrows, then invert one with an interface. | *(new)* |

### Track 2: The layers (intermediate)
*Rebuild the café's order system from the inside out: entities, use cases, ports, adapters, wiring and tests.*

#### 6. Entities
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 6.1 | **Entities** | Concept | Rules that would exist even without the app (an order's total, the loyalty stamp rule); protecting invariants; why entities import nothing. First `node --test` check. | L7, L12 |
| 6.2 | **Value objects** | How-to | `Money` in cents: immutable, compared by value; entity vs. value object. | L12 |
| 6.3 | **Rich and anemic domain models** | Concept | Where business rules should live; the anemic model and rules that leak into use cases; how this relates to Domain-Driven Design (briefly, attributed). | L12, L23 |

#### 7. Use cases
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 7.1 | **Use cases** | Concept | Application rules (*place an order*) vs. business rules; what a use case may and may not know; sorting rules into the two. | L7 |
| 7.2 | **Use-case interactors** | How-to | Writing `PlaceOrder`: input → load → let the entities decide → save → report. The interactor coordinates, the entities decide. | L11 |
| 7.3 | **Request and response models** | Concept | The plain data that crosses a boundary; why entities never go out and HTTP requests never come in. | L10, L6, L23 |

#### 8. Ports and boundaries
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 8.1 | **Ports and adapters** | Concept | Cockburn's Hexagonal architecture; driving and driven sides; how it maps onto Clean Architecture's layers. | L9 |
| 8.2 | **Input and output ports** | How-to | The use case's input interface, the output (presenter) interface, gateway interfaces, and who owns each; one request crossing step by step. | L10 |

#### 9. Interface adapters
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 9.1 | **Controllers** | How-to | Turning a web request (`node:http`) and a counter-terminal command into the same request model; keeping controllers thin. | L8 |
| 9.2 | **Presenters and view models** | How-to | Response model → view model; the Humble Object pattern; a JSON presenter and a printed-receipt presenter for one use case. | L15 |
| 9.3 | **Gateways and repositories** | How-to | `OrderRepository` owned by the use case; an in-memory and a SQLite version; mapping rows to entities inside the gateway; swapping the database without touching the use case. | L14 |

#### 10. The composition root
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 10.1 | **The Main component** | How-to | `main.ts` as the one place that knows every concrete class; wiring by hand; a test setup and a café setup. | L13, L8 |
| 10.2 | **Dependency injection containers** | Concept | Injection styles; when a container helps and what it hides; frameworks' DI (Angular, NestJS) seen as a detail. | L13 |

#### 11. Testing
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 11.1 | **Testing through the boundary** | How-to | Testing `PlaceOrder` with an in-memory gateway and a spy presenter, using `node:test`; testability as a result, not the goal. | L16 |
| 11.2 | **Test doubles and the test pyramid** | Concept | Dummy, stub, spy, mock, fake; many fast tests in the middle, few slow ones at the edges; the fragile-test problem. | L16 |
| 11.3 | **Project: the café order system** | Project | Put Track 2 together: *place* and *cancel an order*, web API and counter terminal, SQLite, tests; trace one request through every file. | L24 |

### Track 3: Architecture at scale (advanced)
*Components, code organization, boundaries, details and trade-offs. Chapters 12–15 can be taken in any order; chapter 16 comes last.*

#### 12. Components
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 12.1 | **Component cohesion** | Concept | What goes together in one component: REP, CCP, CRP and the tension between them. | L18 |
| 12.2 | **Component coupling** | Concept | No cycles (ADP) and breaking one; depending toward stability (SDP, the instability number); stable = abstract (SAP); the Main Sequence. | L18 |

#### 13. Code organization
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 13.1 | **Screaming architecture** | Concept | Folders that say "café orders", not "controllers / services"; package by layer vs. by feature; it does not mean "no framework". | L17 |
| 13.2 | **Packaging strategies** | Concept | By layer, by feature, ports and adapters, by component (Simon Brown's chapter in the book); the modular monolith. | L19 |
| 13.3 | **Enforcing the Dependency Rule** | How-to | Making an illegal import fail: package `exports`, separate packages in a workspace, and a dependency check in CI. | L19 |

#### 14. Boundaries
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 14.1 | **Boundary strength** | Concept | From folders to packages to processes to services: what each kind of boundary costs and buys. | L19, L21 |
| 14.2 | **Partial boundaries** | Concept | When a full boundary costs too much: skip the last step, a one-sided boundary, a facade; boundaries as options you take later. | L20 |
| 14.3 | **Services** | Concept | A service boundary is a deployment decision, not an architecture; the "services decouple everything" fallacy; Clean Architecture inside each service. | L21 |

#### 15. Details
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 15.1 | **Frameworks as details** | Concept | The one-sided "marriage" with a framework; keeping it at the edge; coupling on purpose when it's worth it. | L22, L8 |
| 15.2 | **The database and the web as details** | Concept | The data model vs. the database product; ORMs and Active Record; the web as just another way in. | L22, L14 |

#### 16. Trade-offs
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 16.1 | **The cost of Clean Architecture** | Concept | What you really pay (more files, indirection, mapping); over-abstraction; rules followed without judgment. | L23 |
| 16.2 | **Choosing how much architecture** | Concept | When not to use the full version (small CRUD apps, prototypes, scripts); the signals that you need it; a decision guide. | L23, L1 |
| 16.3 | **Project: a new feature** | Project | Add loyalty-card rewards to the café system: decide what boundaries it needs, enforce them, test it. | L24 |

**Totals:**

| Track | Chapters | Lessons |
|---|---|---|
| 1. Foundations | 1–5 | 12 |
| 2. The layers | 6–11 | 16 |
| 3. Architecture at scale | 12–16 | 13 |
| **Total** | **16** | **41** (about 5–6 hours) |

Every old lesson is used at least once (checked with a script when the outline is generated). One
lesson is new (5.3); everything else is rewritten from the old lessons.

### 4.4 Old lessons and where they go (`content/legacy.json`)

"→ New" lists only the lessons that take over most of the old lesson, so a learner who finished
an old lesson is not marked as having read a lesson that only borrows one paragraph from it.

| Old | Slug | → New |
|---|---|---|
| L1 | `what-is-clean-architecture` | 1.2, 5.1 |
| L2 | `why-architecture-matters` | 1.1 |
| L3 | `coupling-cohesion-and-dependencies` | 2.1, 2.2 |
| L4 | `solid-principles-overview` | 3.1, 3.2, 3.3 |
| L5 | `dependency-inversion-principle` | 4.1, 4.2 |
| L6 | `the-dependency-rule` | 5.1, 5.2 |
| L7 | `entities-and-use-cases` | 6.1, 7.1 |
| L8 | `interface-adapters-and-frameworks` | 9.1, 10.1 |
| L9 | `ports-and-adapters-hexagonal` | 8.1 |
| L10 | `crossing-boundaries` | 7.3, 8.2 |
| L11 | `use-case-interactors` | 7.2 |
| L12 | `entities-and-domain-model` | 6.2, 6.3 |
| L13 | `dependency-injection-and-wiring` | 10.1, 10.2 |
| L14 | `gateways-and-persistence` | 9.3 |
| L15 | `presenters-and-the-ui` | 9.2 |
| L16 | `testing-across-boundaries` | 11.1, 11.2 |
| L17 | `screaming-architecture` | 13.1 |
| L18 | `component-principles` | 12.1, 12.2 |
| L19 | `organizing-modules-and-boundaries` | 13.2, 13.3, 14.1 |
| L20 | `partial-and-evolving-boundaries` | 14.2 |
| L21 | `microservices-and-boundaries` | 14.1, 14.3 |
| L22 | `frameworks-and-details` | 15.1, 15.2 |
| L23 | `pitfalls-and-tradeoffs` | 16.1, 16.2 |
| L24 | `capstone-end-to-end` | 11.3, 16.3 |

What the shell already does with this file (read in `course-shell` on 2026-11-28):
`/lesson/<old-slug>` opens the lesson list filtered to the new lessons; `/lesson/<old-slug>/quiz`
opens the quiz for that chapter; lessons a learner completed or bookmarked in the old app (saved
under `clean-architecture-learning-progress`) are marked on the new lessons. Old quiz scores have no
equivalent and are dropped.

---

## 5. How facts and code are checked (the "no-hallucination" contract)

- **Sources:** primary ones only: Robert C. Martin, *Clean Architecture* (2017) and his 2012 blog
  post *The Clean Architecture*; Alistair Cockburn's *Hexagonal Architecture* article; Jeffrey
  Palermo's *Onion Architecture* posts (2008); Gerard Meszaros, *xUnit Test Patterns* (test doubles,
  Humble Object); Martin Fowler's site (anemic domain model, DI containers, test pyramid); Eric
  Evans, *Domain-Driven Design* (only to name it correctly). Each attribution and date is checked;
  a claim that cannot be checked is left out.
- **Quotes:** at most one short quote per lesson, and only when the exact wording matters (e.g.
  Martin's definition of the goal of architecture). Everything else is explained in our own words.
- **Code:** all café code lives in a scratch project in the session scratchpad (not shipped):
  - type-checked with `tsc --strict --noEmit --erasableSyntaxOnly` (TypeScript 5.9.3 is already in
    `course-shell/node_modules`);
  - run directly with Node 24 (`node src/main.ts`), which strips types itself. Checked today: Node
    24.22 rejects TypeScript *parameter properties* (`constructor(private repo: ...)`), so lessons
    declare fields explicitly. That is also easier for beginners to read;
  - tests run with `node --test`; the SQLite gateway runs against `node:sqlite` (loads in Node
    24.22; exact stability status checked before lesson 9.3 says anything about it);
  - the web API is called with `curl` and the counter terminal is run, so "what you'll see" blocks
    show real output.
- **The enforcement lesson (13.3)** shows an illegal import really failing (see §7, decision 4).
- **Quiz:** the 144 old questions are a starting pool only; each kept question is checked against
  the new lesson text, and wrong or vague ones are rewritten or dropped.
- Each lesson passes `npm run validate -- ../clean-architecture-revamp --strict` and is checked at
  375 px width.

---

## Status (2026-11-29)

- Steps 0–7 done on `revamp/topics` (not pushed). 41 lessons, 146 quiz questions, 106 glossary terms;
  `validate --strict` passes; every lesson checked at 375 px.
- Step 7 checks: all 24 old `/lesson/<slug>` URLs redirect (21 to `/lessons?from=<slug>`, 3 whose slug
  still exists straight to the lesson), all 24 `/lesson/<slug>/quiz` URLs open the right chapter quiz,
  and progress saved by the old app (`clean-architecture-learning-progress`, ids `lesson-NN`) is
  imported into the new lessons and bookmarks.
- Shell wording seen during the check (shared by all courses, not fixed here): the `/lessons?from=`
  banner says the old lesson "is now a set of short lessons… one idea each".
- Step 8 (publish) waits for approval.

## 6. Steps (⏸ = stop for your review)

| Step | What | Result |
|---|---|---|
| 0 | Worktree `clean-architecture-revamp`, branch `revamp/topics` from `origin/main` (`1bd1b83`). The live course and the local `clean-architecture/` checkout are not touched. Move this plan into it. | Clean working copy |
| 1 ⏸ | Turn the repo into a content-only shell course: remove the React app (`src/`, `index.html`, `package*.json`, Vite/TS configs, `public/`, `scripts/`); add `course.json` (`format: "guided"`, `tracks`, `kinds`, brand blue `#2563EB` as today); `deploy.yml` calls the shell's reusable workflow; generate `content/topics.json`, `content/legacy.json` and `revamp/OUTLINE.md` from §4. | You approve the outline |
| 2 ⏸ | Build the café scratch project; write **2 sample lessons**: 5.2 *Flow of control and source-code dependencies* (a concept with a stepped diagram) and 7.2 *Use-case interactors* (a how-to with tested code). | You approve tone, length, visuals |
| 3 | Write Track 1 (chapters 1–5), with quiz and glossary terms per chapter; commit per chapter. | 12 lessons |
| 4 ⏸ | Short check-in after Track 1. | Feedback applied |
| 5 | Write Track 2 (chapters 6–11), then Track 3 (chapters 12–16); commit per chapter. | 29 more lessons |
| 6 | Quiz pass (2–3 per lesson), `glossary.json`, home copy in `course.json` (badge, headline, featured lesson and code, quiz preview), README, and a new authoring prompt in `prompts/` for the guided format (the current one describes the old React app). | `validate --strict` passes |
| 7 ⏸ | Full check: every page at 375 px; all 24 old lesson URLs and their `/quiz` URLs redirect; old progress from the React app's storage key is carried over. | Ready to publish |
| 8 ⏸ | Publish: push to `origin/main` (first deploy through the shell workflow), check the live site; update the portal card (lesson count, about 6 hours instead of 40, description); remove the scratch project and any launch entries. | Live |

No course-shell changes are expected: guided format, tracks, glossary, legacy redirects, stepped
diagrams, file tabs and myth/fact quotes already exist on shell `main` (`c9ce0d7`). If something
turns out to be missing, it goes to the shell on its own branch first.

---

## 7. Decisions for you

1. **Outline:** 16 chapters / 41 lessons as above, or merge further (fewer, longer lessons)?
2. **Running example:** Corner Café's order system (matches the other revamped courses), or
   something else (e.g. a library or an online shop)?
3. **Code style:** framework-free TypeScript on Node built-ins (`node:http`, `node:sqlite`,
   `node:test`), so nothing has to be installed; or use Express and a real database in the
   adapter lessons?
4. **Enforcement lesson (13.3):** OK to download `dependency-cruiser` from npm into the scratch
   project to prove the CI check works, or teach only what needs no extra tool (package `exports`
   and workspaces)?
5. **The abandoned bites stub** in the local `clean-architecture/` checkout (branch `bites`,
   uncommitted): leave it alone now and decide at publish time (pulling `main` would conflict with
   it), or throw it away now?
