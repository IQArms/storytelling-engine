# Recommended Repository Structure v1

## Purpose and constraints

This document proposes a repository layout for one reusable storytelling engine shared by ANVURM, Smallies, PROTEUS, IQARMS, and eGreen. The products should configure and supply their own stories, themes, CTAs, and host integrations around the same engine rather than copy or fork engine code.

The layout is an implementation-agnostic ownership and dependency guide, not a requirement to use a particular language, package manager, UI framework, or build system. Product-specific requirements have not been established in the reviewed documentation, so the structure does not assume that every product needs every capability.

## Recommended layout

```text
repository/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── component-inventory.md
│   ├── content-model.md
│   ├── theme-model.md
│   ├── cta-model.md
│   ├── migration-plan.md
│   ├── framework-gap-analysis.md
│   ├── extraction-plan-v1.md
│   └── repository-structure-v1.md
├── contracts/
│   ├── story-content/
│   ├── theme/
│   ├── cta/
│   └── host-capabilities/
├── engine/
│   ├── sessions/
│   ├── navigation/
│   ├── progress/
│   ├── language/
│   ├── sharing/
│   └── transitions/
├── content/
│   ├── model/
│   └── validation/
├── themes/
│   ├── model/
│   └── shared-patterns/
├── ctas/
│   ├── model/
│   └── shared-actions/
└── products/
    ├── anvurm/
    │   ├── profile/
    │   ├── stories/
    │   ├── themes/
    │   ├── ctas/
    │   └── integrations/
    ├── smallies/
    │   ├── profile/
    │   ├── stories/
    │   ├── themes/
    │   ├── ctas/
    │   └── integrations/
    ├── proteus/
    │   ├── profile/
    │   ├── stories/
    │   ├── themes/
    │   ├── ctas/
    │   └── integrations/
    ├── iqarms/
    │   ├── profile/
    │   ├── stories/
    │   ├── themes/
    │   ├── ctas/
    │   └── integrations/
    └── egreen/
        ├── profile/
        ├── stories/
        ├── themes/
        ├── ctas/
        └── integrations/
```

The tree names conceptual ownership areas; it does not prescribe that each directory become a package or separately deployed unit. Empty or unused product folders and capabilities need not be created until they have an owner and validated content.

## Folder responsibilities and allowed dependencies

| Folder | Purpose | Ownership | Allowed dependencies |
|---|---|---|---|
| `docs/` | Architecture, models, decisions, and migration guidance | Shared framework maintainers, with product-owner review for product-specific claims | May describe any layer; no runtime dependency |
| `contracts/` | Stable, product-neutral boundaries for story content, themes, CTAs, and host-provided capabilities | Shared framework maintainers; changes require review from affected layer owners | Should remain independent of engine internals and all product folders. Contracts may refer to neutral identifiers and concepts, not product-specific behavior |
| `engine/` | Shared session coordination, navigation, progress, language switching, sharing, and transitions | Shared engine maintainers | May depend on `contracts/`. Must not depend on `products/`, branded themes, authored stories, or product-specific CTA implementations |
| `engine/sessions/` | Session start, resume, and completion coordination | Shared engine maintainers | Engine contracts and the story-content contract; persistence details remain behind a host capability |
| `engine/navigation/` | Story-location resolution and movement through valid destinations | Shared engine maintainers | Engine contracts and the story-content contract; no product-specific destination rules |
| `engine/progress/` | Reader position and story milestone coordination | Shared engine maintainers | Engine contracts, story identity/location contracts, and host-provided progress capability; no product-owned storage assumptions |
| `engine/language/` | Language selection and coordination of localized story and interface content | Shared engine maintainers | Locale and story-content contracts; localized values are supplied by content/product context |
| `engine/sharing/` | Preparation and coordination of approved share context | Shared engine maintainers | Sharing and host-capability contracts; product policy and platform destinations are supplied externally |
| `engine/transitions/` | Coordination of narrative transitions without owning their brand styling | Shared engine maintainers | Story/navigation and theme contracts; transition meaning must not rely on animation |
| `content/` | Shared story/content model and validation guidance or rules | Content-model maintainers and editorial representatives | May depend on `contracts/story-content/`. Must not depend on engine internals, product themes, or product business actions |
| `content/model/` | Shared concepts for stories, locations, localized content, choices, and media references | Content-model maintainers | Story-content contract only; presentation remains outside the model |
| `content/validation/` | Checks for structural integrity, localization coverage, and valid story references | Content-model maintainers | Content model and story-content contract; may check that CTA/media references resolve, but must not execute actions or require a product runtime |
| `themes/` | Shared theme semantics and reusable visual-pattern guidance | Shared design-system maintainers | May depend on `contracts/theme/`; must not depend on authored story prose, engine state, or CTA outcomes |
| `themes/model/` | Semantic theme roles and common presentation expectations | Shared design-system maintainers | Theme contract; no dependency on product-specific theme values |
| `themes/shared-patterns/` | Reusable presentation guidance or neutral defaults, if validated | Shared design-system maintainers | Theme model and theme contract; product branding belongs in each product folder |
| `ctas/` | Shared action concepts and any genuinely product-neutral action patterns | Shared action/experience maintainers | May depend on `contracts/cta/`; must not contain product destinations, commercial rules, or product-specific outcomes |
| `ctas/model/` | Shared CTA intent, localized-label expectations, availability, and outcome concepts | Shared action/experience maintainers | CTA contract only; no dependency on engine internals or product definitions |
| `ctas/shared-actions/` | Optional reusable action definitions only when semantics and behavior are genuinely common | Shared action/experience maintainers | CTA contract and neutral host-capability contract; product-owned destinations remain external |
| `products/` | Organizes independently owned product configurations that consume the shared engine | Shared framework maintainers for directory conventions; each product owner for its subtree | May contain product folders; product folders must not depend on sibling products |
| `products/<product>/` | Composition point for one product's content, theme, CTAs, profile, and bindings | The named product's owners | May depend on public engine and contract boundaries plus its own product subfolders. Must not depend on another product folder |
| `products/<product>/profile/` | Product capability choices, supported locales, and references to its own assets | Product owner | Shared contracts and the product's own stories, themes, CTAs, and integrations; should declare choices rather than introduce product-name branches into the engine |
| `products/<product>/stories/` | Product-owned story definitions, localized content, and media references | Product content/editorial owner | Shared content model and story-content contract; may reference that product's CTA identities; no engine or theme implementation dependency |
| `products/<product>/themes/` | Product colors, typography, layout preferences, and motion styles | Product design owner | Shared theme model and theme contract; no dependency on engine implementation or other product themes |
| `products/<product>/ctas/` | Product-specific links, referrals, contact actions, and conversion outcomes where required | Product owner for the action and its policy | CTA contract and that product's profile/integration boundary; no dependency on another product or engine internals |
| `products/<product>/integrations/` | Product-specific bindings to host application services and destinations | Product/application integration owner | Host-capability and CTA contracts plus the product's own host services; must not modify or import engine internals |

The owners above are logical responsibilities, not prescribed job titles or team structures. One team may own multiple areas, but ownership boundaries should remain explicit.

## Layer boundaries

### Engine layer

The engine owns reusable story-session behavior: navigation, progress coordination, language switching, sharing coordination, and transition behavior. It consumes product-neutral contracts and receives story, theme, action, and host capabilities through those boundaries.

The engine does not own:

- product story text, media files, or editorial decisions;
- brand colors, typography, or product-specific layouts;
- product-specific CTA destinations or business rules;
- a mandated persistence, authentication, analytics, or sharing provider.

An engine module may depend on another engine capability only through an intentional shared engine boundary. Avoid circular dependencies between navigation, progress, language, sharing, and transitions.

### Content layer

The shared content model defines the meaning and structure of stories, locations, choices, localized content, and media references. Each product owns its authored stories and media references. Content may identify a semantic content kind and refer to an action, but it does not prescribe screen layout or implement action behavior.

### Theme layer

The shared theme model defines semantic presentation roles and reusable pattern expectations. Each product owns its brand values and presentation preferences. A theme may style a narrative or action pattern but cannot change story order, progress, locale, or CTA outcome.

### CTA layer

The shared CTA model defines how action intent, labels, availability, and outcomes are described. A product owns any product-specific referral, contact destination, conversion rule, disclosure, or other business behavior. The engine can present and dispatch an action through a contract but must not infer behavior from its label or product identity.

## Shared dependencies

Consumers depend inward on the contracts; contracts do not depend on consumers:

```text
engine/ ────────┐
content/ ───────┤
themes/ ────────┼──> contracts/
ctas/ ──────────┤
products/ ──────┘
```

In practical terms:

- `contracts/` is the stable boundary; it must not import engine or product modules.
- `engine/` depends on the contracts it consumes, not on product folders.
- `content/`, `themes/`, and `ctas/` depend on their respective contracts, not on engine implementation.
- Product folders supply data and bindings that conform to shared contracts.
- Product assemblies may use the engine's public boundary and contracts; they must not reach into engine internals.
- A host application provides persistence, external navigation, and platform-specific services through declared host capabilities where required.
- Validation can inspect product data against shared models, but runtime engine behavior must not depend on validation tooling.

This is a conceptual import/dependency rule. It does not prescribe the repository's package format or runtime loading mechanism.

## Product-specific dependencies

Each product follows the same composition pattern. The table intentionally does not claim that every product needs every capability.

| Product folder | Owns | May depend on | Must not depend on |
|---|---|---|---|
| `products/anvurm/` | ANVURM profile, stories, themes, CTAs, and required host bindings | Shared contracts and engine public boundary; its own subfolders and host application | Other product folders or engine internals |
| `products/smallies/` | Smallies profile, stories, themes, CTAs, and required host bindings | Shared contracts and engine public boundary; its own subfolders and host application | Other product folders or engine internals |
| `products/proteus/` | PROTEUS profile, stories, themes, CTAs, and required host bindings | Shared contracts and engine public boundary; its own subfolders and host application | Other product folders or engine internals |
| `products/iqarms/` | IQARMS profile, stories, themes, CTAs, and required host bindings | Shared contracts and engine public boundary; its own subfolders and host application | Other product folders or engine internals |
| `products/egreen/` | eGreen profile, stories, themes, CTAs, and required host bindings | Shared contracts and engine public boundary; its own subfolders and host application | Other product folders or engine internals |

A product-specific need should first be handled by its content, theme, profile, or integration boundary when that is semantically correct. If a capability is truly shared but cannot be expressed through the current contracts, document the gap and review an intentional shared contract or engine change. Do not copy the engine into a product folder to work around a missing boundary.

## Repository-wide dependency rules

1. Product identity must not be used as a conditional inside shared engine behavior.
2. Content, theme, and CTA layers must not import engine internals.
3. Product folders must not import or inherit another product's configuration.
4. Shared contracts must remain product-neutral and have clear owners.
5. Optional capabilities should remain optional; unused folders or providers should not be required for every product.
6. Avoid splitting conceptual folders into separate deployable services or packages without operational evidence.
7. Treat a new shared abstraction as a reviewed contract change, supported by concrete product use cases and migration impact.

## Adoption note

This layout is recommended for a shared repository or monorepo. If products ultimately live in separate repositories, preserve the same ownership and dependency boundaries: publish or otherwise share the engine and contracts once, while keeping each product's story, theme, CTA definitions, and host bindings product-owned. The repository placement may change; the rule against product-specific dependencies inside the shared engine should not.
