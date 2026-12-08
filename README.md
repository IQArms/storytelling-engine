# Reusable Storytelling Engine

A product-agnostic foundation for building interactive, bilingual, mobile-first storytelling applications. The engine separates reusable storytelling behavior from content, visual identity, and calls to action so that multiple products can share a coherent framework without sharing their branding or editorial voice.

The framework is intended to support:

- ANVURM
- Smallies
- PROTEUS
- IQARMS
- eGreen

These are supported product contexts, not assumptions that every product has the same audience, story format, language set, visual identity, or conversion goals. Each product should be expressed through its own content and configuration.

## Documentation

- [Architecture](docs/architecture.md) — framework boundaries and how the layers work together.
- [Component inventory](docs/component-inventory.md) — reusable storytelling capabilities and their responsibilities.
- [Content model](docs/content-model.md) — the structure and lifecycle of stories and localized content.
- [Theme model](docs/theme-model.md) — visual identity and presentation rules.
- [CTA model](docs/cta-model.md) — calls to action, destinations, and outcomes.
- [Migration plan](docs/migration-plan.md) — a staged path from the existing successful application to a reusable framework.

## Core concepts

- **Story Engine:** coordinates a story session, navigation, progress, language selection, and shared services.
- **Story Content Layer:** supplies structured, localized narrative content without embedding product presentation logic in the content.
- **Theme Layer:** applies product-specific visual identity to reusable storytelling patterns.
- **CTA Layer:** describes and presents actions associated with a story, while keeping action intent separate from story content.
- **Visual storytelling components:** reusable patterns for presenting narrative text, media, choices, and transitions.

The framework describes responsibilities and contracts, not a particular programming language, UI toolkit, storage technology, or deployment model.

## Design principles

1. Keep narrative content independent of the engine and theme.
2. Keep product identity and presentation configurable rather than hard-coded into shared concepts.
3. Treat language as a first-class property of story content and user experience.
4. Make navigation and progress understandable, predictable, and resilient to interruption.
5. Make actions explicit about their intent and destination; do not make a visual button label carry hidden behavior.
6. Design for narrow screens and touch interaction, while allowing presentation to adapt to other contexts.
7. Preserve meaningful product differences instead of forcing every story into one identical flow.

## Scope

This documentation establishes a shared vocabulary and an initial architecture. It does not prescribe an implementation, define a wire format, select a technology stack, or assert product requirements that have not yet been validated.
