# Story Engine Proof of Concept

## Purpose and limits

This document describes a conceptual proof of concept for ANVURM, Smallies, and PROTEUS using one Story Engine and one shared navigation, progress, and sharing model. Product-specific differences are limited to the Story Content Layer, Theme Layer, and CTA Layer.

The repository does not include product briefs, real story content, approved brand systems, or confirmed product capabilities. The examples below are structural placeholders, not claims about the products' actual subject matter, audience, language inventory, actions, or policies. The architecture and engine are conceptual; this document does not claim that a runtime implementation already exists or has been validated.

## Shared engine contract

All three products use the same engine behavior and public capability boundaries. The examples vary the story graph, product theme, and CTA definitions, not the rules that interpret those inputs.

### Identical navigation model

The engine resolves navigation from stable story-location identifiers and explicit destinations supplied by story content:

1. Start at the declared entry location.
2. At a location with one valid next destination, continue to that destination.
3. At a choice location, present the localized choices and follow only the destination declared for the selected choice.
4. Record the visited location/choice sequence so the common back behavior can return to the preceding visited location.
5. Treat a location with no outgoing destinations as terminal; report completion according to the same completion rule.

This is the same rule for a linear story and a branching story. The content graph determines which locations and choices exist; the engine does not contain ANVURM-, Smallies-, or PROTEUS-specific navigation branches.

### Identical progress model

Each product uses the same logical progress record:

| Field | Meaning |
|---|---|
| `story_id` | Stable identity of the story |
| `current_location_id` | Stable identity of the last committed location |
| `choice_history` | Ordered choice identifiers selected so far; empty for a linear path |
| `visited_location_ids` | Locations reached during the session, used for consistent back/resume behavior |
| `completion_state` | Whether the story is in progress or complete |
| `milestone_ids` | Optional story-defined milestone identifiers reached so far |

The engine checkpoints after a successful location transition. If the host enables persistence, resuming restores the same location and recorded path using this record. The same fields and transition semantics apply to all three products; product content supplies stable identifiers and any milestone definitions. Storage provider, reader identity, retention, and synchronization are host/product concerns and are not changed by the examples.

This model assumes location and choice identifiers remain resolvable in the active story. Content revision compatibility is not defined in the existing framework. If a product requires preserving progress across incompatible story revisions, that behavior needs an explicit compatibility policy before claiming full parity.

### Identical sharing model

Each product uses the same share operation and privacy boundary:

- The reader may request a public link to the current location if that location is approved for sharing; otherwise, the engine shares the story entry.
- Shared metadata is limited to the approved localized story title, optional public summary, and public destination.
- The engine never includes reader identity, saved progress, visited-location history, selected choices, or private state in the share payload.
- The same host-provided share capability presents or forwards the payload. Product-owned public URLs and policy determine which destinations are eligible; they do not change the engine's sharing algorithm.

Sharing can be disabled by a product policy without requiring a different engine. If products need materially different payload rules or private, authenticated deep links, the shared model must be revisited.

## Product examples

### ANVURM

**Illustrative template:** Standard, linear. This assignment is for demonstrating reuse only.

**Screen inventory** — screen means a logical story location; a presentation may combine roles:

| Location | Role | Content-driven navigation |
|---|---|---|
| `anvurm-intro` | Entry/context | One next destination |
| `anvurm-topic-1` | Narrative | One next destination |
| `anvurm-topic-2` | Narrative | One next destination |
| `anvurm-ending` | Completion | No outgoing destination |

**Story flow:** `anvurm-intro → anvurm-topic-1 → anvurm-topic-2 → anvurm-ending`. Each transition uses the shared navigation rule. Progress uses the shared record with an empty `choice_history`; sharing follows the shared allowlist and fallback-to-entry rule.

**CTA strategy:** the content may reference an optional CTA such as `anvurm-follow-up`. Its localized label, intent, availability, and destination/outcome are supplied by the CTA Layer. The example does not assume what the action is or that ANVURM requires one.

**Theme strategy:** ANVURM supplies its approved semantic colors, typography, imagery, and presentation preferences through the Theme Layer. These values style common narrative and CTA patterns without changing the order or meaning of locations.

### Smallies

**Illustrative template:** Minimal, linear. This assignment is for demonstrating reuse only and makes no assumption about the product's audience.

**Screen inventory:**

| Location | Role | Content-driven navigation |
|---|---|---|
| `smallies-entry` | Entry/context and first narrative | One next destination |
| `smallies-story` | Narrative | One next destination |
| `smallies-end` | Completion | No outgoing destination |

**Story flow:** `smallies-entry → smallies-story → smallies-end`. The engine resolves the sequence exactly as it does ANVURM's linear path. The same progress record is used with an empty `choice_history`. Sharing uses the identical payload rules and host capability.

**CTA strategy:** no CTA is required. If product owners approve an action, `smallies-next-step` (illustrative identifier) is defined in the CTA Layer with a localized label and explicit outcome. The engine does not infer action behavior from the product name or label.

**Theme strategy:** Smallies supplies its own approved semantic theme values. The shared engine renders the same content roles and controls; no product-specific layout or navigation logic is introduced.

### PROTEUS

**Illustrative template:** Advanced, branching. This assignment is for demonstrating graph navigation only, not a claim about PROTEUS requirements.

**Screen inventory:**

| Location | Role | Content-driven navigation |
|---|---|---|
| `proteus-intro` | Entry/context | One next destination |
| `proteus-scene-1` | Narrative | One next destination |
| `proteus-choice-1` | Decision | Two localized choices with explicit destinations |
| `proteus-route-a` | Branch narrative | One next destination |
| `proteus-route-b` | Branch narrative | One next destination |
| `proteus-ending-a` | Route A completion | No outgoing destination |
| `proteus-ending-b` | Route B completion | No outgoing destination |

**Story flow:** `proteus-intro → proteus-scene-1 → proteus-choice-1`. Selecting `route-a-choice` leads to `proteus-route-a → proteus-ending-a`; selecting `route-b-choice` leads to `proteus-route-b → proteus-ending-b`. These are content-defined edges, not engine-specific routes.

**Progress model:** the exact shared record is used. `choice_history` contains the selected choice identifier, and `visited_location_ids` records the reached locations. No PROTEUS-specific progress field or engine behavior is added.

**Sharing model:** identical to the other products. A branch location can be shared only if it is public and approved; otherwise, the shared destination is the story entry. Choice history and reader progress are never serialized into the share.

**CTA strategy:** the CTA Layer may define route-specific actions such as `proteus-route-a-action`, if approved. Each action declares its own localized label and destination/outcome. The shared CTA presenter and dispatcher treat it like any other defined action.

**Theme strategy:** PROTEUS supplies its approved semantic colors, typography, and presentation preferences. The theme can emphasize a choice or transition visually, but cannot select a branch or alter the navigation graph.

## Comparison: what changes and what stays fixed

| Concern | Shared across all three | Product-specific input |
|---|---|---|
| Navigation | Entry resolution, valid-edge traversal, choice selection, back behavior, terminal completion | Location identifiers, sequence/graph, localized choice labels and destinations in story content |
| Progress | Record fields, checkpoint timing, resume interpretation, completion semantics | Story/location/choice identifiers and optional milestone definitions in story content |
| Sharing | Share request flow, privacy exclusions, metadata allowlist, fallback behavior | Public story/location references and approved title/summary in content; product eligibility policy |
| Presentation | Shared semantic narrative, choice, transition, and CTA roles | Colors, typography, imagery, and presentation preferences in the Theme Layer |
| Actions | Shared CTA presentation and dispatch boundary | Localized labels, intent, availability, destinations, and outcomes in the CTA Layer |

Thus, the engine remains unchanged while story structure and text, theme values, and action definitions change. The examples assume the products use the same engine contracts and have host integrations that satisfy the same persistence and share capabilities wherever those are enabled.

## Engine-change assessment

### No engine change required by these examples

Under the documented assumptions, none of the three example flows requires product-specific engine logic:

- The navigation model already describes both sequences and directed/branching story locations.
- The shared progress record can represent linear progress and selected branch history without product-specific fields.
- One privacy-preserving sharing policy can handle story and approved location links for all three products.
- Themes and CTAs vary through their respective layers; product-specific business outcomes remain outside the engine.

### Cases that would require review and may require engine or contract changes

The following requirements are **not** demonstrated by these examples and should be treated as potential engine changes, not silently added as product exceptions:

| Requirement | Why the shared model may not cover it |
|---|---|
| Navigation depends on hidden reader attributes, live data, or rules beyond explicit story edges | The documented model does not define a general runtime rules/condition evaluator |
| Different products require different back, retry, or completion semantics | The proof of concept deliberately applies one navigation and terminal-state rule |
| Progress must sync across readers/devices, migrate between incompatible story revisions, or include product-specific state | Persistence, identity, synchronization, and revision compatibility are unresolved in the framework |
| A share must include private branch state, require authentication, or follow a different payload/eligibility algorithm | This conflicts with the common public-link and privacy boundary and needs an explicit contract/policy review |
| A CTA requires the engine to implement product business logic rather than dispatch an explicit outcome | CTA ownership would cross into the engine boundary |
| A product requires a content or presentation pattern the current generic story-location model cannot express | A validated shared content/presentation contract extension may be needed |

An engine change is justified only after a concrete product requirement is confirmed and cannot be handled by the Story Content Layer, Theme Layer, CTA Layer, or an existing host capability. The documentation alone cannot prove that the absent engine implementation already satisfies these contracts; the examples demonstrate a reusable design, not runtime verification.
