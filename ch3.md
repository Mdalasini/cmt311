# Chapter 3: Software Design and Architecture

Design bridges requirements and implementation. Good design makes software easier to build, test, maintain, and extend. Bad design creates technical debt that slows every future change.

## Modular Design Principles

Modularity means breaking systems into separate, self-contained parts. Well-designed modules have clear boundaries and minimal dependencies. This makes systems easier to understand, test, and modify.

**Coupling** measures how much modules depend on each other. Low coupling is desirable. When modules are tightly coupled, changes ripple through the system. A bug in one module affects many others.

Types of coupling from worst to best:
- Content coupling - one module directly accesses another's internals
- Common coupling - modules share global data
- External coupling - modules share external interfaces
- Control coupling - one module controls another's logic
- Stamp coupling - modules share composite data structures
- Data coupling - modules share only simple data

**Cohesion** measures how related the elements within a module are. High cohesion is desirable. A module should do one thing well. When cohesion is low, modules become grab-bags of unrelated functionality.

Types of cohesion from worst to best:
- Coincidental - elements grouped arbitrarily
- Logical - elements perform similar operations
- Temporal - elements execute at the same time
- Procedural - elements follow a specific sequence
- Communicational - elements operate on the same data
- Sequential - output of one element is input to another
- Functional - elements contribute to a single well-defined task

The goal: high cohesion within modules, low coupling between them.

## From Monolithic to Modular

Monolithic architectures put everything in one deployable unit. They are simple to develop initially but become hard to maintain as they grow. Changes require rebuilding and redeploying everything. Scaling means running multiple copies of the entire application.

Modular architectures break systems into independent components. This enables:
- **Independent deployment** - updating one module without touching others
- **Independent scaling** - allocating resources where needed
- **Technology diversity** - using the right tool for each job
- **Team autonomy** - different teams owning different modules

The transition from monolith to modules is rarely a big bang rewrite. Successful migrations happen incrementally:
1. Identify bounded contexts within the monolith
2. Extract one module at a time
3. Maintain strangling patterns that gradually replace functionality
4. Keep the monolith running while extracting services

This takes discipline. Teams must resist the urge to "just rewrite everything" and instead build extraction boundaries carefully.

## Programming Standards

Standards reduce cognitive load. When code follows consistent conventions, developers spend less time deciphering style and more time understanding logic. Standards cover:
- Naming conventions - how to name variables, functions, classes
- Formatting - indentation, line length, brace placement
- Documentation - what to comment and how
- Error handling - consistent approaches to failures
- Testing - minimum coverage and patterns

Standards are not about personal preference. They are about team productivity. A developer should be able to move between modules and understand the code immediately.

Code maintainability depends on more than standards. It requires:
- **Simplicity** - doing the simplest thing that works
- **Clarity** - code that explains itself
- **Testability** - design that enables testing
- **Refactoring** - continuous improvement of existing code

## Key Takeaways

Modular design with high cohesion and low coupling creates maintainable systems. Moving from monolithic to modular architectures requires incremental extraction rather than wholesale rewrites. Programming standards reduce friction and let teams focus on logic rather than style. Maintainable code is simple, clear, testable, and continuously improved.
