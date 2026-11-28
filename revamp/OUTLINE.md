# Clean Architecture course outline

Generated from `revamp/outline.json` by `revamp/build.py`. Status: ⬜ to write, ✅ written and checked.

## Track: Foundations (beginner)

_Why structure matters, the vocabulary of dependencies, SOLID, and the one rule behind Clean Architecture._

### 1. Software architecture

_What architecture is, why the cost of change matters, and the big picture of Clean Architecture._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 1.1 | **Software architecture** | `software-architecture` | Concept | What architecture is; behaviour vs. structure; "software is meant to be soft"; why the cost of change is what kills projects; the café's order script as the starting point. | L2 `why-architecture-matters`, L1 `what-is-clean-architecture` | ✅ |
| 1.2 | **Clean Architecture** | `clean-architecture` | Concept | The big picture: business rules independent of UI, database and frameworks; the layers as an example, not a law; the Dependency Rule in one sentence; Clean vs. Hexagonal vs. Onion, attributed correctly. | L1 `what-is-clean-architecture` | ✅ |

### 2. Dependencies

_What a dependency is, which way it points, and how tangled code becomes hard to change._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 2.1 | **Dependencies** | `dependencies` | Concept | What a dependency is (an import, a name mentioned); drawing arrows; incoming and outgoing; stable vs. likely-to-change modules; why direction matters most. | L3 `coupling-cohesion-and-dependencies` | ✅ |
| 2.2 | **Coupling and cohesion** | `coupling-and-cohesion` | Concept | Tight vs. loose coupling, high vs. low cohesion, shown on the café script. | L3 `coupling-cohesion-and-dependencies` | ✅ |

### 3. SOLID principles

_Five design principles for classes and modules that Clean Architecture builds on._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 3.1 | **The Single Responsibility Principle** | `single-responsibility-principle` | Concept | "One reason to change" = one group of people who ask for changes; the "do one thing" misreading. | L4 `solid-principles-overview` | ✅ |
| 3.2 | **The Open-Closed Principle** | `open-closed-principle` | Concept | Adding behaviour without editing working code; protecting important code from changes in less important code. | L4 `solid-principles-overview` | ✅ |
| 3.3 | **Liskov substitution and interface segregation** | `liskov-and-interface-segregation` | Concept | Subtypes that keep their promises; small interfaces so code doesn't depend on what it doesn't use. | L4 `solid-principles-overview` | ✅ |

### 4. Dependency inversion

_Making important code depend on an interface instead of on the details it uses._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 4.1 | **The Dependency Inversion Principle** | `dependency-inversion-principle` | Concept | Depend on an interface, not on a concrete class; what exactly gets "inverted"; the important side owns the interface. | L5 `dependency-inversion-principle` | ✅ |
| 4.2 | **Dependency injection and inversion of control** | `dependency-injection-and-ioc` | Concept | Three different ideas that people mix up; passing dependencies in by hand; what you don't need to invert (Date, Math, the language's own types). | L5 `dependency-inversion-principle`, L13 `dependency-injection-and-wiring` | ✅ |

### 5. The Dependency Rule

_The one rule that defines Clean Architecture, and how control can flow outward while code points inward._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 5.1 | **The Dependency Rule** | `dependency-rule` | Concept | The rule, precisely; the four layers in detail; legal and illegal imports; ordering code by level. | L6 `the-dependency-rule`, L1 `what-is-clean-architecture` | ✅ |
| 5.2 | **Flow of control and source-code dependencies** | `flow-of-control` | Concept | Control flows out to the database while the source arrow points in; how an interface makes that possible (stepped diagram). | L6 `the-dependency-rule`, L10 `crossing-boundaries` | ✅ |
| 5.3 | **Tangled dependencies** | `tangled-dependencies` | Fix it | The café script breaks when the database changes: find the illegal arrows, then invert one with an interface. | *(new)* | ✅ |

## Track: The layers (intermediate)

_Rebuild the café's order system from the inside out: entities, use cases, ports, adapters, wiring and tests._

### 6. Entities

_The business rules at the centre: objects that would exist even without the app._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 6.1 | **Entities** | `entities` | Concept | Rules that would exist even without the app (an order's total, the loyalty stamp rule); protecting invariants; why entities import nothing. First node --test check. | L7 `entities-and-use-cases`, L12 `entities-and-domain-model` | ✅ |
| 6.2 | **Value objects** | `value-objects` | How-to | Money in cents: immutable, compared by value; entity vs. value object. | L12 `entities-and-domain-model` | ✅ |
| 6.3 | **Rich and anemic domain models** | `rich-and-anemic-models` | Concept | Where business rules should live; the anemic model and rules that leak into use cases; how this relates to Domain-Driven Design (briefly, attributed). | L12 `entities-and-domain-model`, L23 `pitfalls-and-tradeoffs` | ✅ |

### 7. Use cases

_What the application does with the entities, written as one class per job._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 7.1 | **Use cases** | `use-cases` | Concept | Application rules (place an order) vs. business rules; what a use case may and may not know; sorting rules into the two. | L7 `entities-and-use-cases` | ✅ |
| 7.2 | **Use-case interactors** | `use-case-interactors` | How-to | Writing PlaceOrder: input → load → let the entities decide → save → report. The interactor coordinates, the entities decide. | L11 `use-case-interactors` | ✅ |
| 7.3 | **Request and response models** | `request-and-response-models` | Concept | The plain data that crosses a boundary; why entities never go out and HTTP requests never come in. | L10 `crossing-boundaries`, L6 `the-dependency-rule`, L23 `pitfalls-and-tradeoffs` | ✅ |

### 8. Ports and boundaries

_The interfaces at the edge of the core, and how a request crosses them._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 8.1 | **Ports and adapters** | `ports-and-adapters` | Concept | Cockburn's Hexagonal architecture; driving and driven sides; how it maps onto Clean Architecture's layers. | L9 `ports-and-adapters-hexagonal` | ✅ |
| 8.2 | **Input and output ports** | `input-and-output-ports` | How-to | The use case's input interface, the output (presenter) interface, gateway interfaces, and who owns each; one request crossing step by step. | L10 `crossing-boundaries` | ✅ |

### 9. Interface adapters

_The translators between the core and the outside world: controllers, presenters and gateways._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 9.1 | **Controllers** | `controllers` | How-to | Turning a web request (node:http) and a counter-terminal command into the same request model; keeping controllers thin. | L8 `interface-adapters-and-frameworks` | ✅ |
| 9.2 | **Presenters and view models** | `presenters-and-view-models` | How-to | Response model → view model; the Humble Object pattern; a JSON presenter and a printed-receipt presenter for one use case. | L15 `presenters-and-the-ui` | ✅ |
| 9.3 | **Gateways and repositories** | `gateways-and-repositories` | How-to | OrderRepository owned by the use case; an in-memory and a SQLite version; mapping rows to entities inside the gateway; swapping the database without touching the use case. | L14 `gateways-and-persistence` | ✅ |

### 10. The composition root

_The one place that creates the concrete classes and plugs them together._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 10.1 | **The Main component** | `main-component` | How-to | main.ts as the one place that knows every concrete class; wiring by hand; a test setup and a café setup. | L13 `dependency-injection-and-wiring`, L8 `interface-adapters-and-frameworks` | ✅ |
| 10.2 | **Dependency injection containers** | `di-containers` | Concept | Injection styles; when a container helps and what it hides; frameworks' DI (Angular, NestJS) seen as a detail. | L13 `dependency-injection-and-wiring` | ✅ |

### 11. Testing

_Fast tests through the use case's boundary, and the whole order system put together._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 11.1 | **Testing through the boundary** | `testing-through-the-boundary` | How-to | Testing PlaceOrder with an in-memory gateway and a spy presenter, using node:test; testability as a result, not the goal. | L16 `testing-across-boundaries` | ✅ |
| 11.2 | **Test doubles and the test pyramid** | `test-doubles-and-test-pyramid` | Concept | Dummy, stub, spy, mock, fake; many fast tests in the middle, few slow ones at the edges; the fragile-test problem. | L16 `testing-across-boundaries` | ✅ |
| 11.3 | **Project: the café order system** | `project-cafe-order-system` | Project | Put Track 2 together: place and cancel an order, web API and counter terminal, SQLite, tests; trace one request through every file. | L24 `capstone-end-to-end` | ✅ |

## Track: Architecture at scale (advanced)

_Components, code organization, boundaries, details and trade-offs, picked as you need them._

### 12. Components

_Which classes belong in one component, and how components may depend on each other._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 12.1 | **Component cohesion** | `component-cohesion` | Concept | What goes together in one component: REP, CCP, CRP and the tension between them. | L18 `component-principles` | ✅ |
| 12.2 | **Component coupling** | `component-coupling` | Concept | No cycles (ADP) and breaking one; depending toward stability (SDP, the instability number); stable = abstract (SAP); the Main Sequence. | L18 `component-principles` | ✅ |

### 13. Code organization

_Folders and packages that show what the system does, and checks that keep the rule from breaking._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 13.1 | **Screaming architecture** | `screaming-architecture` | Concept | Folders that say "café orders", not "controllers / services"; package by layer vs. by feature; it does not mean "no framework". | L17 `screaming-architecture` | ✅ |
| 13.2 | **Packaging strategies** | `packaging-strategies` | Concept | By layer, by feature, ports and adapters, by component (Simon Brown's chapter in the book); the modular monolith. | L19 `organizing-modules-and-boundaries` | ✅ |
| 13.3 | **Enforcing the Dependency Rule** | `enforcing-the-dependency-rule` | How-to | Making an illegal import fail: package exports, separate packages in a workspace, and a dependency check in CI. | L19 `organizing-modules-and-boundaries` | ✅ |

### 14. Boundaries

_How strong a boundary should be, cheaper partial boundaries, and what services really change._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 14.1 | **Boundary strength** | `boundary-strength` | Concept | From folders to packages to processes to services: what each kind of boundary costs and buys. | L19 `organizing-modules-and-boundaries`, L21 `microservices-and-boundaries` | ✅ |
| 14.2 | **Partial boundaries** | `partial-boundaries` | Concept | When a full boundary costs too much: skip the last step, a one-sided boundary, a facade; boundaries as options you take later. | L20 `partial-and-evolving-boundaries` | ✅ |
| 14.3 | **Services** | `services` | Concept | A service boundary is a deployment decision, not an architecture; the "services decouple everything" fallacy; Clean Architecture inside each service. | L21 `microservices-and-boundaries` | ✅ |

### 15. Details

_Frameworks, databases and the web as tools at the edge, not the centre of the design._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 15.1 | **Frameworks as details** | `frameworks-as-details` | Concept | The one-sided "marriage" with a framework; keeping it at the edge; coupling on purpose when it's worth it. | L22 `frameworks-and-details`, L8 `interface-adapters-and-frameworks` | ⬜ |
| 15.2 | **The database and the web as details** | `database-and-web-as-details` | Concept | The data model vs. the database product; ORMs and Active Record; the web as just another way in. | L22 `frameworks-and-details`, L14 `gateways-and-persistence` | ⬜ |

### 16. Trade-offs

_What Clean Architecture costs, when not to use all of it, and a final feature end to end._

| # | Lesson | Slug | Kind | Content | From (old lessons) | Status |
|---|---|---|---|---|---|---|
| 16.1 | **The cost of Clean Architecture** | `cost-of-clean-architecture` | Concept | What you really pay (more files, indirection, mapping); over-abstraction; rules followed without judgment. | L23 `pitfalls-and-tradeoffs` | ⬜ |
| 16.2 | **Choosing how much architecture** | `choosing-how-much-architecture` | Concept | When not to use the full version (small CRUD apps, prototypes, scripts); the signals that you need it; a decision guide. | L23 `pitfalls-and-tradeoffs`, L1 `what-is-clean-architecture` | ⬜ |
| 16.3 | **Project: a new feature** | `project-new-feature` | Project | Add loyalty-card rewards to the café system: decide what boundaries it needs, enforce them, test it. | L24 `capstone-end-to-end` | ⬜ |

**41 lessons**, 36 written.
