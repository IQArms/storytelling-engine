# Story Engine Extraction Plan v1

## Purpose and scope

This plan sequences the extraction of reusable storytelling capabilities from the reference bilingual, mobile-first application for potential use by ANVURM, Smallies, PROTEUS, IQARMS, and eGreen.

This is a documentation-only plan. It does not create implementation files, select a technology stack, or assert that product requirements have been validated. The existing framework review and gap analysis find all five products plausible, but compatibility without engine changes remains unproven until representative product stories and capability profiles are reviewed.

The plan preserves the framework's separation of:

- **Story Engine:** reusable session, navigation, progress, language, and presentation coordination;
- **Story Content Layer:** stories, narrative locations, localized content, and media references;
- **Theme Layer:** product identity and reusable visual treatment; and
- **CTA Layer:** reader-facing actions and their explicit destinations or outcomes.

## Rating guide

Priorities indicate recommended extraction order, not product importance:

- **P0 — Foundation:** define or validate before dependent capabilities are extracted.
- **P1 — Early shared capability:** needed for a representative end-to-end story.
- **P2 — Follow-on capability:** useful after core contracts are validated, or only for products that require it.
- **P3 — Defer pending evidence:** comparatively specialized or dependent on unvalidated product policy.

Complexity and migration risk are relative planning estimates, not measured implementation estimates:

- **Low:** limited scope with few dependencies.
- **Medium:** several contracts or product decisions need alignment.
- **High:** substantial behavior variation, data migration, external integration, or policy uncertainty.

## Component extraction inventory

### Engine components

| Component | Priority | Complexity | Dependencies | Migration risk |
|---|---|---|---|---|
| Navigation | P1 | High | Stable story/location identities; explicit destinations; choice semantics; back and return behavior | High: differences in linear, branching, and return behavior can change reader journeys or strand existing progress |
| Progress tracking | P1 | Medium–High | Session lifecycle; location identity; completion milestones; persistence and retention policy | High: changed identifiers or completion rules can lose, misattribute, or incorrectly complete saved progress |
| Language switching | P1 | Medium–High | Locale availability; localized story and interface content; fallback policy; locale-to-location mapping | High: missing or structurally different translations can show unexpected language or move the reader to the wrong location |
| Sharing | P2 | Medium | Shareable story context; approved metadata; product privacy policy; host/platform destination | Medium–High: external behavior and exposed information vary by product and platform |
| Transitions | P2 | Low–Medium | Navigation events; optional transition content; theme treatment; reduced-motion behavior | Low–Medium: visual differences are usually contained, but motion must not carry essential meaning or impair accessibility |

### Content components

In this plan, **screens** means authored story locations or narrative segments, not fixed device viewports or mandatory one-screen-per-location layouts. This preserves the content model's separation between narrative structure and presentation.

| Component | Priority | Complexity | Dependencies | Migration risk |
|---|---|---|---|---|
| Stories | P0 | Medium | Product context; stable story identity; entry location; location graph; supported locales | High: implicit assumptions in existing stories may be lost when making structure explicit |
| Screens / story locations | P0 | Medium–High | Story identity; stable location identity; content-block semantics; valid destinations and terminal behavior | High: translating existing screens into semantic locations can alter ordering, branching, or progress mapping |
| Localized content | P0 | Medium–High | Locale inventory; story/location mapping; localized choices and interface text; fallback and coverage rules | High: incomplete or structurally non-equivalent variants can cause omissions or incorrect fallbacks |
| Media references | P1 | Medium–High | Asset inventory; stable references; captions, transcripts or alternatives where applicable; attribution and rights | Medium–High: broken references, missing accessibility information, or unclear usage rights can block publication |

### Theme components

| Component | Priority | Complexity | Dependencies | Migration risk |
|---|---|---|---|---|
| Colors | P1 | Low–Medium | Semantic color roles; product identity; contrast and interaction-state review | Medium: visual identity may be lost or become inaccessible if raw values are copied without semantic roles |
| Typography | P1 | Medium | Text hierarchy; locale and script coverage; resizing and readability requirements | Medium–High: font metrics and language-specific text behavior can change wrapping, hierarchy, and legibility |
| Layouts | P2 | High | Semantic content patterns; responsive rules; accessibility and interaction requirements | High: layout-specific assumptions can recouple content to one product or viewport; keep the first set small and semantic |
| Animation styles | P3 | Medium | Transition events; theme preferences; reduced-motion behavior; meaning independent of motion | Medium: timing or motion can change perceived sequence and create accessibility issues |

### CTA components

| Component | Priority | Complexity | Dependencies | Migration risk |
|---|---|---|---|---|
| Links | P1 | Medium | Stable action identity; localized label; explicit internal or external destination; unavailable/failure behavior | Medium–High: destination changes or ambiguous labels can redirect readers or change the action's meaning |
| Referrals | P2 | Medium–High | Product-defined referral intent and destination; disclosure requirements; host integration where needed | High: products may use “referral” differently; do not standardize a business outcome until its meaning is confirmed |
| Contact actions | P2 | Medium | Contact intent; localized label; product-owned contact destination or host capability; disclosure where needed | Medium–High: destination availability, privacy, and user expectations vary by product |
| Conversions | P3 | High | Explicit product outcome; action eligibility; consent and privacy policy; measurement policy if applicable | High: conversion behavior is product/business-specific and may add policy or measurement obligations; defer until validated |

The priority of a component may be raised or lowered by a product's confirmed needs. A low-priority or unused capability should not be made mandatory in the shared engine.

## Phased extraction strategy

### Phase 1: Reusable documentation

**Goal:** establish a shared vocabulary, responsibilities, boundaries, and migration evidence before implementation decisions.

**Activities:**

- Review the architecture, component inventory, content, theme, CTA, and migration documents alongside the framework gap analysis.
- Inventory the reference application's observed story flows, languages, navigation, progress, visual patterns, sharing, and actions.
- For each of the five products, collect a representative story and a capability profile; mark unknowns rather than infer requirements.
- Record which behaviors are confirmed shared, product-specific, or unresolved.
- Agree on terms such as story, story location/screen, session, locale, media reference, choice, CTA, and theme.

**Exit criteria:**

- A reviewed baseline describes at least one complete reference story flow.
- Each named product has either a representative example or an explicit evidence gap.
- Unresolved product and host-integration requirements are recorded.
- Proposed shared boundaries do not rely on product-name checks.

**Dependencies and risk controls:** this phase precedes schema and implementation decisions. The principal risk is treating the reference application's current structure as a universal requirement; record observed facts separately from proposed abstractions.

### Phase 2: Story content model

**Goal:** define the smallest validated content contract needed to represent representative stories and their locales.

**Activities:**

- Define story identity, story locations, semantic content blocks, entry and terminal behavior, choices, and destinations.
- Define locale coverage and fallback rules, including how reader location maps when locale structures differ.
- Define media references and required descriptive, accessibility, attribution, and rights information.
- Specify content validation for missing translations, broken destinations, unreachable locations, duplicate identities, and missing assets.
- Describe content revision compatibility where saved progress may refer to published content.

**Exit criteria:**

- A reference story and contrasting product examples can be represented without encoding brand styles or executable business behavior in narrative content.
- Validation catches the known structural and localization errors.
- Differences that cannot be represented are classified as product configuration, host behavior, or a proposed shared capability before expanding the model.

**Dependencies and risk controls:** depends on Phase 1 evidence. The main risks are over-generalizing the schema, treating a UI screen as a content unit, and introducing arbitrary conditional story logic. Start with proven content patterns and extend only for concrete cases.

### Phase 3: Engine implementation

**Goal:** implement the validated shared runtime responsibilities against the agreed content and product boundaries.

**Recommended order:**

1. Story session and location resolution with basic navigation.
2. Language selection and explicit localized-content fallback.
3. Progress and resume using stable story/location identities.
4. Theme application to a limited set of semantic presentation patterns.
5. CTA dispatch through product-owned destinations or host capabilities.
6. Sharing and transitions when required by validated product profiles.

**Exit criteria:**

- The representative story completes through the shared engine with behavior matching its reviewed baseline.
- Content, theme, and product outcomes remain separate from engine orchestration.
- Navigation, locale switching, progress restoration, unavailable actions, and accessibility behavior meet agreed acceptance criteria.
- Extension needs are recorded and reviewed rather than implemented as implicit product-specific branches.

**Dependencies and risk controls:** depends on Phase 2 contracts and product boundary decisions. The main risks are changing saved progress, coupling runtime behavior to a single product, and implementing all optional capabilities before need is proven. Implement behind a reversible adoption path where practical and keep explicit parity checks.

### Phase 4: Template stories

**Goal:** demonstrate that authored content can use the model consistently and that the engine supports reusable narrative patterns.

**Activities:**

- Prepare a small set of representative template stories, such as a linear story, a branching story if validated, and a story exercising localized media.
- Include CTA and sharing examples only where product requirements establish their behavior.
- Validate content independently of product theme, then review the same semantic content under more than one product theme where appropriate.
- Use templates to test authoring clarity, content validation, locale coverage, and accessibility metadata.

**Exit criteria:**

- Templates cover the confirmed common patterns without prescribing product-specific prose or brand styling.
- Product and content reviewers can identify what is configurable and what is engine behavior.
- Unsupported patterns and known constraints are documented.

**Dependencies and risk controls:** depends on a stable content model and a usable engine path. The risk is mistaking a handful of templates for proof of universal coverage; templates should represent contrasting, real requirements and remain examples rather than mandatory story formats.

### Phase 5: Product migrations

**Goal:** adopt the validated engine product by product while preserving reader journeys and product identity.

**Activities:**

- Select migration order based on product readiness and representative-story coverage, not assumed similarities between product names.
- Map each product's stories, locales, theme, CTAs, sharing rules, and progress requirements to the agreed contracts.
- Compare old and new behavior for navigation, language selection, progress, action outcomes, and accessibility.
- Define rollout, rollback, content ownership, and progress compatibility for each adopting product.
- Record any contract gaps and determine whether they are product-owned integrations, configuration, or justified shared-engine changes.

**Exit criteria:**

- Each migrated product passes its own agreed acceptance checks.
- Differences are explicit and supported without accidental coupling to other products.
- Existing progress and external action behavior are handled according to product policy.
- Remaining products have a documented readiness assessment and migration decision.

**Dependencies and risk controls:** depends on validated Phase 3 behavior and Phase 4 examples. The principal risks are bulk migration before proving parity, losing progress, and imposing the reference product's theme or content conventions on another product. Migrate incrementally and retain a product-level rollback decision.

## Cross-phase decision gates

Before promoting a capability into shared engine scope, confirm:

1. At least one concrete product use case requires it; a shared abstraction should have evidence of reuse across contrasting contexts.
2. Its owner is clear: content, theme, engine, CTA/product boundary, or host application.
3. Its contract can be validated without knowing the product name.
4. Its language, accessibility, privacy, and failure behavior are understood where relevant.
5. Its migration effect on existing content and saved progress is documented.

If these conditions are not met, keep the item as an open product decision rather than adding speculative flexibility to the engine.

## Assumptions and open decisions

- Product-specific requirements and representative stories have not yet been provided in the reviewed documentation.
- “Screen” is treated as an authored narrative location, not a fixed visual viewport.
- Complexity and migration-risk ratings are initial qualitative estimates and should be revised after reference-application inventory.
- Persistence, synchronization, offline support, hosting, analytics, authoring tools, and deployment architecture remain out of scope until product and technical requirements establish a need.
- The “without modifying the engine” goal is conditional: validated new shared behavior may justify a deliberate engine change; product-specific business behavior should remain at the product boundary.
