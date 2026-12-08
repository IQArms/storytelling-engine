# Framework Gap Analysis

## Executive summary

The current framework is a useful conceptual starting point, but it does not yet establish that ANVURM, Smallies, PROTEUS, IQARMS, and eGreen can all be supported without engine changes. The documentation identifies a reusable engine, content, theme, and CTA separation, and names navigation, progress, language, sharing, and visual storytelling as shared capabilities. It does not document representative product requirements, concrete content examples, or the boundaries by which product-specific behavior is supplied.

**Assessment:** all five products are plausible consumers of the proposed framework, but compatibility is unverified for each. The claim that the engine can support all five without modification should remain conditional until each product is represented by a validated story and capability inventory.

No product-specific requirements are assumed in this analysis. Product names alone do not establish audience, safety, workflow, content, or integration requirements.

## Review basis

This analysis reviews the repository's existing [README](../README.md), [architecture](architecture.md), [component inventory](component-inventory.md), [content model](content-model.md), [theme model](theme-model.md), [CTA model](cta-model.md), and [migration plan](migration-plan.md).

The documents consistently describe these boundaries:

- The **Story Engine** coordinates sessions, story location, navigation, progress, language, presentation, CTAs, and sharing.
- The **Story Content Layer** describes narrative structure, localized content, media references, choices, and optional action references.
- The **Theme Layer** applies product visual identity to reusable patterns.
- The **CTA Layer** describes reader-facing actions and explicit destinations or outcomes.
- **Navigation, progress tracking, language support, sharing, and visual storytelling** are cross-cutting capabilities.

These are responsibilities and principles, not yet validated contracts. There are no product requirements or representative product stories in the repository against which to test them.

## Findings

### Missing concepts

The following topics are absent or only identified as future decisions. Their absence does not prove that the engine must own them; it means their ownership and product impact are not yet established.

| Topic | Current coverage | Gap to resolve |
|---|---|---|
| Product capability declaration | Product context may select stories, locales, themes, and actions | No explicit way to document which capabilities a product requires, permits, or does not use |
| Host-application integration | Product boundaries resolve action outcomes | No general boundary for authentication, permissions, external destinations, or other host-provided services if a product needs them |
| Session and reader identity | Session coordinator starts and resumes; progress manager records position | No distinction between anonymous and identified sessions, multiple readers, devices, or session ownership |
| Persistence and synchronization | Storage is deliberately implementation-agnostic | No product-level rules for save timing, conflicts, offline use, retention, or recovery |
| Content and contract evolution | Content is validated and stable identifiers are recommended | No versioning, compatibility, deprecation, or migration policy for published stories and saved progress |
| Content lifecycle and governance | Validation before publication is described | No authoring, review, approval, publication, rollback, or ownership model |
| Rich and variant content | Content blocks can include text, media, choices, and transitions | No validated approach for optional blocks, reusable fragments, audience/context variants, or structured data that is not narrative prose |
| Accessibility acceptance | Accessibility topics are named across documents | No explicit acceptance criteria or ownership for testing and resolving accessibility failures |
| Operational behavior | Error and empty states are mentioned in the component inventory | No cross-cutting contract for unavailable content, partial failure, observability, or service degradation |
| Privacy and consent | Progress and sharing should be privacy-aware | No product-specific data classification, consent, retention, or deletion requirements |

These questions should first be answered at the product and content boundaries. They should become engine responsibilities only when multiple validated use cases require shared behavior that cannot be expressed through existing contracts.

### Missing abstractions

1. **Product capability profile.** “Product context” is used broadly but has no defined conceptual profile that records supported locales, story patterns, session behavior, sharing policy, and required host capabilities. Without one, teams may encode differences as product-name conditionals.
2. **Extension boundary.** The docs advise representing variation as configuration or optional capabilities, but do not distinguish configuration from a new capability or explain where a product-specific adapter belongs. This leaves “without modifying the engine” difficult to test.
3. **Story-level progression contract.** The content model supports sequences and graphs, but does not define the minimum semantics for branching, backtracking, re-entry, prerequisites, or mapping a reader's position between differently structured locales.
4. **Typed outcomes for choices and actions.** Choices and CTAs have explicit destinations, but the boundary between internal story navigation and host/application outcomes is not described as a general contract. This distinction matters if products have different destinations or integrations.
5. **Session lifecycle contract.** Starting, resuming, ending, and completing a session are named, but the transitions and relationship between a session, reader, story version, and saved progress are not.
6. **Content version compatibility.** Stable identifiers are recommended, but there is no conceptual rule for what happens when published content changes while a reader has saved progress.

These are candidate abstractions, not a recommendation to add them all to the engine. A product capability profile and a minimal extension boundary are the most useful next concepts to validate because they directly determine whether product differences require core changes.

### Over-engineering risks

- **Premature generalization across five unexamined products.** Designing optional capabilities, configuration matrices, or extension points before collecting examples can produce abstractions that fit none of the real workflows well.
- **Treating every content possibility as a core block type.** The content inventory lists illustrative kinds. Making each a mandatory engine concept would increase validation and presentation complexity without evidence that every product needs it.
- **Building a generalized conditional story language.** The content model appropriately cautions against arbitrary conditional logic. Expanding it before real branching requirements are known risks turning authored stories into a difficult-to-debug rules system.
- **Turning implementation choices into architectural layers.** The documents explicitly avoid prescribing packages, services, storage, or providers. Splitting conceptual responsibilities into separate deployable systems or services would add operational cost without a demonstrated need.
- **Universal progress, analytics, and sharing policy.** These concerns differ by product context and may not apply to every story. Making them mandatory engine workflows would force unused behavior and may create privacy obligations.
- **Excessive theme variability.** A theme should express semantic visual roles, but an unconstrained token system or per-block layout override could make products hard to keep accessible and consistent.

Mitigation: keep the current vocabulary small; add a shared contract only after at least two concrete product cases demonstrate the same need and a representative case demonstrates that the contract remains understandable.

### Reusability risks

- **The reference application is not described in enough detail.** The migration plan asks teams to inventory it, but the repository contains no actual baseline story or observed behavior. The framework may therefore reflect assumptions rather than extracted, proven reuse.
- **Product configuration is underspecified.** “Use configuration rather than product-name checks” is a sound principle, but there is no defined rule for which differences are data, theme, optional capability, or product-owned behavior.
- **Content and experience may be coupled indirectly.** The same story-location structure is expected to serve different presentation and navigation needs, but there are no representative examples proving that the proposed semantic blocks are sufficiently expressive.
- **Localization structure may not be equivalent.** The model notes that locale variants can differ structurally, but leaves location mapping undefined. A framework that assumes matching structures could lose reader position or constrain translation.
- **CTA and sharing definitions may conceal host assumptions.** External navigation and share invocation are acknowledged, but the responsibility and contract with the host product are not specified.
- **Bilingual does not prove multilingual readiness.** The design treats locales explicitly, but the repository does not validate text expansion, directionality, locale-specific formatting, or unequal translation coverage.

Mitigation: define reusable concepts from contrasting product examples rather than extrapolating from one bilingual application. Keep narrative semantics independent from layout and define product-owned boundaries explicitly.

### Scalability risks

“Scalability” here includes growth in products, stories, locales, authors, and operational needs; the docs do not specify an expected scale or technical deployment model.

- **Product count and configuration growth:** without a bounded capability model, product-specific exceptions can become implicit branches and make the shared engine harder to reason about.
- **Story-graph growth:** graph validation is mentioned, but complexity controls, loop semantics, large-story navigation, and partial publication are not addressed.
- **Locale growth:** fallback behavior is described conceptually, but there is no coverage policy or way to identify incomplete translations across a growing catalog.
- **Content lifecycle and revision growth:** stable IDs alone do not establish compatibility for changed stories or saved reader positions.
- **Operational scale:** the framework deliberately does not choose storage, delivery, caching, or observability approaches. No traffic, availability, offline, or latency requirements are available, so technical scalability cannot be assessed.

Mitigation: validate growth assumptions before introducing infrastructure abstractions. Add operational requirements only when product deployments establish measurable constraints.

## Product support assessment

The repository names these products but provides no product briefs, sample stories, locale lists, required integrations, or acceptance criteria. As a result, “fits the documented concepts” can be assessed, but “works without engine modification” cannot be confirmed.

| Product | Conceptual fit based on current docs | Evidence needed to confirm no engine changes |
|---|---|---|
| ANVURM | Plausible: stories, localized content, themes, CTAs, navigation, and progress can be represented by the documented model | A representative story and locale set; required choices, progress/resume, sharing, and host actions; gaps not expressible as content or product configuration |
| Smallies | Plausible on the same limited evidence; the name alone does not establish special audience or safety requirements | A representative story and audience/context requirements; presentation and accessibility expectations; any additional session or action behavior |
| PROTEUS | Plausible on the same limited evidence | A representative story and content structure; required branching, media, locales, progress, and integration outcomes |
| IQARMS | Plausible on the same limited evidence | A representative story and user journey; content variants, required actions, progress rules, and product-owned capabilities |
| eGreen | Plausible on the same limited evidence | A representative story and user journey; required media, locale, branching, sharing, and external outcomes |

The evidence requested is intentionally framed as discovery, not presumed requirements. A product may not need some listed capabilities.

## Can all five be supported without modifying the engine?

**Current answer: not demonstrated.** The architecture is deliberately generic and the documentation identifies reasonable seams for content, theme, CTAs, navigation, progress, language, and sharing. This makes multi-product reuse plausible. However, the documentation does not include enough product evidence to show that all five products fit those seams, nor does it define an extension contract that would let teams distinguish a product adapter from an engine change.

The “without modifying the engine” goal is credible if all confirmed differences can be expressed through:

1. story content and supported locale variants;
2. product-selected themes and capability settings;
3. explicit CTA destinations and outcomes handled at product boundaries; and
4. host-provided capabilities invoked through stable, product-neutral contracts.

If a validated product requires new shared navigation semantics, session behavior, content interpretation, or an engine-owned capability that cannot be expressed through those contracts, the framework will need an engine change or a deliberate extension. The goal should not prohibit such changes; it should prevent product-specific logic from leaking into shared core behavior without evidence.

## Recommended validation sequence

1. Gather one representative story and a short capability profile for each product. Record evidence and unknowns rather than inferring requirements from product names.
2. Map each story to the current content, theme, CTA, navigation, progress, language, and sharing concepts. Mark every element that does not fit.
3. Classify each gap as content, theme/configuration, product-owned integration, shared engine behavior, or unresolved. Require a concrete use case before adding a new shared abstraction.
4. Compare at least two materially different products through the same conceptual contracts. Confirm that neither needs product-name conditionals in shared behavior.
5. Test story revision, incomplete localization, resume, branching, unavailable actions, and sharing only where the product profiles require those cases.
6. Update the architecture and model documents with the accepted contracts and product-specific exceptions. Then revise the migration plan to reflect actual dependencies and acceptance criteria.

## Conclusion

The framework has a coherent separation of narrative, visual identity, action intent, and orchestration. Its main gap is not a missing implementation technology; it is missing evidence and explicit contracts at product and host boundaries. Keep the architecture conceptual and avoid adding speculative generality until representative requirements from ANVURM, Smallies, PROTEUS, IQARMS, and eGreen can confirm which concepts are genuinely shared.
