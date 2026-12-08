# Migration Plan

## Goal

Extract reusable storytelling concepts from the existing successful bilingual, mobile-first application while preserving its working behavior. The result should provide a shared foundation for ANVURM, Smallies, PROTEUS, IQARMS, and eGreen without forcing their stories or identities into a single product shape.

This is a documentation-level sequence, not a committed implementation schedule. Owners, estimates, technical choices, and product acceptance criteria remain to be agreed.

## Principles for migration

- Establish observed behavior before abstracting it.
- Preserve the current application as a behavioral reference during extraction.
- Separate confirmed shared requirements from product-specific assumptions.
- Migrate one representative story and language path before broad conversion.
- Avoid changing content meaning, localization, or action outcomes as a side effect of restructuring.
- Keep the extraction reversible until the shared concepts have been validated by product teams.

## Phase 1: Inventory the reference experience

Document the current application's:

- story and screen/location structure;
- linear and branching navigation behavior;
- bilingual content and language-switching behavior;
- progress, resume, and completion rules;
- visual storytelling patterns and responsive behavior;
- CTA labels, destinations, and outcomes;
- sharing behavior and information exposed; and
- accessibility and interruption/error handling.

For each observed behavior, record whether it is proven shared, product-specific, or still uncertain. Do not treat implementation details as framework requirements merely because they exist in the reference application.

**Exit condition:** the baseline flow and its content, language, progress, action, and sharing behavior can be described and reviewed.

## Phase 2: Map concepts to the framework boundaries

Classify the inventory under the Story Engine, Story Content Layer, Theme Layer, CTA Layer, and cross-cutting capabilities. Identify duplicated responsibilities, hidden coupling, and assumptions that would prevent a second product from using the same concept.

Compare candidate shared concepts against ANVURM, Smallies, PROTEUS, IQARMS, and eGreen. Capture differences explicitly rather than adding speculative flexibility.

**Exit condition:** each proposed reusable concept has a clear responsibility and known product-specific exceptions.

## Phase 3: Define and validate content and product inputs

Agree on the conceptual story, location, content-block, locale, media-reference, progress, theme, and CTA information required for a representative story. Establish content validation rules, including navigation integrity, translation coverage, and accessible media alternatives.

Validate whether product variants can be expressed with configuration and content, or whether the framework needs a genuinely distinct capability.

**Exit condition:** product and content owners can describe a representative experience without relying on undocumented application behavior.

## Phase 4: Extract a representative vertical slice

In the eventual implementation, isolate a small end-to-end slice that exercises narrative presentation, language selection, navigation, progress, theming, and at least one CTA. Keep the existing application behavior available as a comparison point.

The slice should be representative enough to test the boundaries, but not so broad that unrelated features obscure whether the concepts are reusable.

**Exit condition:** the reference story can be experienced through the new boundaries with no unreviewed changes to its intended meaning or behavior.

## Phase 5: Validate across products and expand

Use product-specific examples from ANVURM, Smallies, PROTEUS, IQARMS, and eGreen to test the model. Record where shared behavior applies, where configuration is sufficient, and where a product requires an explicit extension. Expand story coverage only after those distinctions are understood.

Review language fallback, progress restoration, branching, external actions, sharing policy, accessibility, and responsive presentation across representative cases.

**Exit condition:** product representatives agree that the shared model supports their confirmed needs without accidental brand or content coupling.

## Phase 6: Cut over and retire redundant behavior

Plan adoption product by product. Define parity checks, rollout and rollback conditions, content ownership, and support for existing reader progress where applicable. Retire duplicated paths only after the new experience meets agreed acceptance criteria.

**Exit condition:** each adopting product has an accepted release and an explicit plan for ongoing content, theme, and action maintenance.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| The reference application's structure is mistaken for a universal requirement | Separate observed facts, shared requirements, and unresolved assumptions |
| The abstraction overfits to one product's content or visual identity | Validate concepts against all five named product contexts |
| Localization gaps appear during extraction | Validate locale coverage and define fallback behavior before publication |
| Progress is lost or maps to the wrong location | Agree on stable story/location identity and migration behavior before cutover |
| Branches or CTAs behave differently after restructuring | Compare destination and outcome behavior against the reference baseline |
| Sharing exposes more information than intended | Define approved share content and privacy policy per product |
| Accessibility degrades through presentation changes | Include reading order, media alternatives, contrast, and input-mode checks in acceptance |

## Decisions still required

This plan intentionally does not choose an implementation stack, content storage or authoring system, migration tooling, rollout date, analytics strategy, or data-retention policy. Those decisions depend on technical and product discovery.
