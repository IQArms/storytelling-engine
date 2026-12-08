# Architecture

## Purpose

The storytelling framework turns the capabilities of a successful bilingual, mobile-first storytelling application into reusable concepts. It supports ANVURM, Smallies, PROTEUS, IQARMS, and eGreen while allowing each product to retain its own audience, content, visual identity, and goals.

The architecture is organized around distinct responsibilities. It is a conceptual model: the layers may map to packages, services, data sources, or other structures in a future implementation.

## Conceptual layers

### Story Engine

The Story Engine coordinates a reader's experience of a story. It is responsible for:

- starting and resuming a story session;
- resolving the current story location and available navigation;
- coordinating progress updates;
- applying the active language and theme;
- presenting content through visual storytelling patterns;
- exposing relevant calls to action; and
- coordinating sharing and other cross-cutting capabilities.

The engine should not own product-specific narrative, branded visual decisions, or the meaning of a product's business actions. It orchestrates capabilities using explicit story and product inputs.

### Story Content Layer

The Story Content Layer describes what a story says and how its narrative is organized. It includes story identity, ordered or linked narrative units, localized text, media references, choices, and optional action references.

Content remains separate from rendering. A content author should be able to describe a narrative without prescribing a particular screen layout or embedding executable behavior.

### Theme Layer

The Theme Layer describes how an experience looks and how reusable presentation patterns are styled. It carries product identity—such as color, typography, imagery, and presentation emphasis—without changing the meaning or sequence of story content.

### CTA Layer

The CTA Layer describes actions a reader may take. A CTA has a clear intent, a reader-facing label, and a defined destination or outcome. The engine presents and coordinates the action; product or application boundaries determine what the action ultimately does.

### Cross-cutting capabilities

Navigation, progress tracking, language support, and sharing operate across the layers:

- **Navigation** moves between story locations and handles branching or return paths.
- **Progress tracking** records meaningful reading state and enables resume or completion behavior.
- **Language support** selects localized content and interface text with a clear fallback policy.
- **Sharing** creates an intentional, privacy-aware representation of a story or location for an external destination.

These capabilities should be coordinated by the engine without being tightly coupled to a particular content format, visual theme, or external provider.

## Typical experience flow

1. A product context supplies the available story, language options, theme, and action definitions.
2. The engine starts or resumes a session and determines the reader's current story location.
3. The content layer provides the localized narrative and references for that location.
4. The theme layer informs the presentation of narrative, media, choices, and controls.
5. Navigation and progress are updated as the reader moves through the story.
6. Relevant CTAs and sharing options are made available at appropriate points.
7. The session ends, completes, or remains resumable according to the story's defined behavior.

This flow does not imply a required network model or persistence mechanism.

## Boundaries and contracts

| Boundary | Provides | Must not take ownership of |
|---|---|---|
| Engine ↔ content | Story structure, localized narrative, media and action references | Branding, application-specific business behavior |
| Engine ↔ theme | Product presentation choices and reusable pattern styling | Narrative meaning or navigation state |
| Engine ↔ CTA | Action intent, label, and destination/outcome description | Unspecified side effects or hidden behavior |
| Engine ↔ progress | Session position and meaningful milestones | A mandated storage or analytics provider |
| Engine ↔ sharing | Shareable story context and permitted metadata | A required social provider or disclosure of private state |

Contracts should be explicit enough to validate and evolve. When products differ, variation should be represented as optional capabilities or product configuration where appropriate; it should not be hidden in product-name checks throughout the shared engine.

## Quality attributes

- **Reusable:** common behavior is shared without requiring identical product experiences.
- **Localized:** content and interface language are represented separately and deliberately.
- **Resilient:** interrupted reading can be resumed where the product and story permit.
- **Accessible:** reading order, controls, media alternatives, and language changes remain understandable.
- **Responsive:** mobile-first presentation can adapt to different screen sizes and input modes.
- **Evolvable:** content, theme, and action definitions can change without rewriting unrelated layers.
- **Privacy-aware:** progress and sharing only retain or expose information required by an explicit product decision.

## Out of scope for this architecture

This document does not select frameworks, protocols, databases, analytics services, localization libraries, or sharing providers. Those choices require implementation and product constraints not established by this conceptual architecture.
