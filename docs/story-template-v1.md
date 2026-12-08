# Story Template v1

## Purpose and scope

This document defines three reusable story levels—Minimal, Standard, and Advanced—and illustrates how the same storytelling engine can present stories for ANVURM, Smallies, and PROTEUS by varying story content, theme, and CTA definitions.

The levels describe content and experience requirements, not fixed page layouts or implementation complexity. In this document, a **screen** is a logical story location or experience state. A presentation may combine multiple screen roles or render one role differently by viewport; content does not prescribe a literal device screen.

The repository does not yet contain product briefs, sample stories, approved brand systems, locale inventories, or analytics policies for these products. The worked examples are therefore structural illustrations only. They are not claims about existing product requirements, target audiences, or brand values.

## Shared template principles

- Every story has a stable identity, an entry location, explicit destinations, and defined terminal behavior.
- Narrative content, theme, and CTA definitions remain separate. Content describes meaning and structure; themes describe presentation; CTAs describe reader actions and outcomes.
- The engine interprets supported story structure and coordinates navigation, progress, language, presentation, sharing, and actions through product-neutral boundaries.
- A story template may enable only capabilities supported by the host product. No capability should be mandatory merely because a more complex template can use it.
- Localization requirements apply to reader-facing content, controls, choices, actions, and relevant accessibility text; fallback behavior must be explicit rather than silently switching languages.
- Sharing and analytics must follow the product's privacy, consent, and retention policies. Neither should expose private reader state by default.
- Product teams choose a template based on a story's needs, not based on the product name.

## Template comparison

| Requirement | Minimal Story | Standard Story | Advanced Story |
|---|---|---|---|
| Purpose | Deliver a focused, primarily linear narrative with few required interactions | Support a complete guided story with meaningful progression and optional interaction | Support stories with multiple paths, milestones, or richer state and media needs |
| Target audience | Readers seeking a concise, focused story; exact audience is product-defined | Readers who benefit from context, progression, and a clear conclusion; exact audience is product-defined | Readers whose validated use case benefits from branching, multiple outcomes, or sustained engagement; exact audience is product-defined |
| Required screens | Entry/context (may be combined with the first narrative location); at least one narrative location; completion/end | Entry/context; one or more narrative locations; a progression point (continue or choice); completion/end | Entry/context; narrative locations; explicit decision points for each branch; a defined outcome/end for every reachable path |
| Optional screens | Contents/overview; media-focused location; one contextual action or reflection | Contents/overview; chapter transition; choice/reflection; media-focused location; contextual action or follow-up | Re-entry/summary; milestone or reflection; additional media-focused locations; route-specific follow-up or recovery state |
| Progress model | Track current location and completion for the active session. Durable resume is optional; if enabled, define identity, save, and reset behavior | Track current location and meaningful completion milestones. Resume may restore the last valid location if product policy permits | Track location, selected path/decisions, and defined milestones. Specify resume and content-revision compatibility before relying on long-lived progress |
| Localization requirements | Localize title, narrative, completion text, controls, any CTA, and media alternatives. Declare supported locales and fallback behavior | Minimal requirements plus all choice labels, chapter/transition labels, and any story-specific accessibility text | Standard requirements for every reachable branch and outcome. Define locale-to-location mapping if structures differ; never strand a reader when switching language |
| CTA strategy | No CTA is required. If included, use at most a small number of clearly relevant, localized actions with explicit outcomes | Offer contextual actions only where they support the story goal; labels, availability, and destinations are explicit and localized | Actions may depend on story location or outcome only when the condition and unavailable state are explicit. Product/business behavior remains outside the engine |
| Sharing strategy | Optional and off unless product policy enables it. If enabled, share only approved story identity/title or a public story destination; never session progress | May share an approved story or location reference with a clear title/summary. Product defines permitted metadata and destinations | May share approved story or outcome context only after review. Do not expose reader identity, private choices, or progress by default; require explicit policy and consent where applicable |
| Media requirements | No media required. If present, include an appropriate alternative or caption and a defined missing-media treatment | Media is optional and may include images, audio, or video. Supply alternative text, captions/transcripts, attribution, and rights information as applicable | Media may be central or varied. Every essential meaning has an accessible equivalent; define loading/unavailable behavior, captions/transcripts, attribution, and rights |
| Analytics touchpoints | Suggested minimal events: story started, story completed, and CTA activated if present | Suggested events: story started, location viewed, choice selected if present, language changed, sharing initiated, CTA activated, story completed | Standard events plus branch selected, milestone reached, media interaction, and outcome reached where relevant. Collect only approved, necessary data |

Analytics touchpoints identify where a product may observe an experience; they do not mandate an analytics provider, tracking implementation, or reader identity. Use a host-provided capability only when one exists and the product's consent and privacy policy allows it. Event names and useful fields should be documented consistently, and payloads should not include narrative answers or personal information by default.

## Template definitions

### 1. Minimal Story

**Purpose:** make a single focused narrative available with as few required decisions and dependencies as possible. Use this level when a reader can reach a meaningful conclusion through a short sequence or a single location.

**Target audience:** product-defined readers who want a concise, self-contained story. The template does not assume age, expertise, or familiarity.

**Required screen roles:**

1. **Entry/context:** enough information to identify the story and begin. This may share a location with the first narrative content.
2. **Narrative:** at least one readable story location.
3. **Completion/end:** a clear conclusion or terminal state.

**Optional screen roles:** a short overview, one media-focused location, a reflection prompt, or a contextual CTA. Do not add a separate screen if it does not serve the story.

**Progress model:** the engine tracks the active location and whether the story has reached completion during the session. Long-term progress and resume are optional product decisions. If enabled, define whether progress is anonymous or associated with a reader and how it can be cleared.

**Localization requirements:** localize the story title, narrative, completion text, engine controls, and any included CTA. Localize alternative text, captions, or transcripts when those are language-dependent. Declare supported locales and what happens if a translation is missing; do not silently substitute another language.

**CTA strategy:** no action is required. A story may offer a relevant next step at the end. Any action must have a localized label, explicit intent and destination/outcome, and an unavailable/failure treatment.

**Sharing strategy:** sharing is optional. If enabled, share a public story reference and approved title/summary only. Do not include current location, reader identity, or saved progress unless a separate policy explicitly permits it.

**Media requirements:** no media is required. For included media, provide the appropriate descriptive alternative, caption, transcript, attribution, and rights information. Missing optional media must not prevent reading the narrative.

**Analytics touchpoints:** suggested events are `story_started`, `story_completed`, and `cta_activated` when applicable. Collect them only under product policy and without unnecessary reader or story-response data.

### 2. Standard Story

**Purpose:** provide a complete guided narrative with several locations and an explicit progression point. The progression may be a simple continuation or a reader choice; branching is not mandatory.

**Target audience:** product-defined readers who benefit from a clear beginning, progression, and conclusion. This is an experience description, not a demographic assumption.

**Required screen roles:**

1. **Entry/context:** story identity and a clear start.
2. **Narrative:** one or more story locations with explicit next destinations.
3. **Progression:** a clear continue action or localized choice, if the story includes a decision.
4. **Completion/end:** a defined conclusion or terminal state.

These roles can be represented in fewer visual screens if meaning and navigation remain clear.

**Optional screen roles:** a contents/overview location, chapter transition, reflection, media-focused location, or contextual CTA.

**Progress model:** track the current location and story-defined milestones. Resume is supported when the product permits persistence and stable location mapping. Define what is saved, when it is updated, and what happens if a story changes.

**Localization requirements:** localize all Minimal fields plus every choice, transition, progress label, and story-specific accessibility description. Each declared locale should cover the complete supported path or have explicit restrictions and fallback behavior. Switching language should preserve the logical position where an equivalent location exists.

**CTA strategy:** include actions only where they serve the story or product goal. Each CTA has a stable identity, localized label, explicit destination or outcome, availability, and clear behavior if unavailable. Product-specific business rules remain at the product boundary.

**Sharing strategy:** the product may allow sharing a public story or approved location reference. Define which metadata can be shared and whether a shared location opens the story at that location. Sharing never implies sharing personal progress.

**Media requirements:** media is optional. For each media reference, provide relevant alternatives, captions or transcripts, attribution, and rights. Ensure the narrative remains understandable if optional media cannot be loaded.

**Analytics touchpoints:** suggested events are `story_started`, `location_viewed`, `choice_selected` when applicable, `language_changed`, `share_initiated`, `cta_activated`, and `story_completed`. Apply product privacy and consent requirements; do not treat a screen view as proof of comprehension or conversion.

### 3. Advanced Story

**Purpose:** support validated needs for multiple branches, route-specific outcomes, richer media, or meaningful multi-session progress. Use only when a simpler template cannot express the story clearly.

**Target audience:** product-defined readers whose goals justify additional choice, navigation, or media complexity. No audience characteristics are inferred by this level.

**Required screen roles:**

1. **Entry/context:** explain the story premise and how progression works where needed.
2. **Narrative:** locations with stable identities and explicit destinations.
3. **Decision points:** localized choices with defined outcomes for every available option.
4. **Outcome/completion:** a clear ending for every reachable path, including any defined return or continuation route.

Optional recovery, summary, or re-entry states become required only if the story's validated behavior needs them.

**Optional screen roles:** story map/overview, milestone reflection, route summary, media-focused location, re-entry guidance, or a contextual CTA. Avoid adding conditional screens without a defined authoring and validation need.

**Progress model:** track the current location, decisions needed to restore the route, and explicitly defined milestones. Define persistence, reader/session association, reset behavior, and resume semantics. Establish how saved progress maps to revised story content before publishing changes that can invalidate locations or decisions.

**Localization requirements:** localize every reachable branch, choice, outcome, CTA, control, and accessibility description. Validate translation coverage across paths, not just individual locations. If locales have different graph structures, define stable mapping or a safe restart/continuation policy and communicate it to the reader.

**CTA strategy:** actions may be context- or outcome-specific only when their availability and conditions are explicit and testable. The action definition carries a localized label, intent, destination/outcome, and failure behavior. The engine does not encode product business rules or infer actions from narrative text.

**Sharing strategy:** allow only explicitly approved story or outcome information. Sharing a path or result requires product review and reader awareness; exclude identity, private choices, session state, and progress by default. Define allowlisted fields, destination behavior, and consent where required.

**Media requirements:** media may be central to the story, but essential meaning must have an accessible equivalent. Provide alternatives, captions/transcripts, attribution, and rights. Define loading, playback, and unavailable-media behavior so a media failure does not create an unreachable path.

**Analytics touchpoints:** in addition to Standard events, consider `branch_selected`, `milestone_reached`, `media_interaction`, and `outcome_reached`. Define event meanings and permitted fields before collection. Do not collect sensitive choices or infer personal attributes without an explicit, reviewed need and policy.

## Worked examples

The examples use a structural assignment of Minimal for Smallies, Standard for ANVURM, and Advanced for PROTEUS only to demonstrate variation. These assignments are not recommendations about the products' actual needs. The bracketed content and theme/action references below must be replaced with product-approved material.

### ANVURM — illustrative Standard Story

**Content layer**

- Story: `anvurm.sample-story`; title and summary supplied in each supported locale.
- Locations: `intro` → `topic-one` → `topic-two` → `ending`.
- Each location contains localized narrative blocks and explicit forward destinations.
- A media reference may be attached to a location; if used, it includes localized descriptive text and applicable caption/attribution.
- Progress records the current location and completion milestone under ANVURM's approved persistence policy.
- Analytics touchpoints use the Standard event set only where ANVURM's policy permits them.

**Theme layer:** ANVURM-owned semantic color, typography, layout, and motion values are selected for the same narrative patterns used by other products. No values are inferred here.

**CTA layer:** an optional `anvurm.next-step` action uses ANVURM-approved localized wording and destination. The engine sees an explicit action reference and dispatches through the common boundary; it does not contain ANVURM-specific behavior.

**Engine behavior:** resolve the linear locations, apply the selected locale/theme, update progress, present the optional action, and expose approved sharing if enabled.

### Smallies — illustrative Minimal Story

**Content layer**

- Story: `smallies.sample-story`; title and one focused narrative supplied in each supported locale.
- Locations: `entry-and-story` → `ending`; entry/context may be combined with the narrative.
- No choice or media is required. A product-approved media reference may be added without changing navigation semantics.
- Progress records the active location and completion for the session; durable resume remains a product decision.
- Analytics touchpoints use the Minimal event set only where policy permits them.

**Theme layer:** Smallies-owned semantic colors, typography, and presentation preferences are supplied without changing story meaning or engine behavior.

**CTA layer:** no CTA is required. If an approved follow-up is included, it is a localized action with a defined outcome, not a product-specific engine branch.

**Engine behavior:** present the entry/narrative and terminal state, track in-session completion, apply locale/theme, and support only the product-approved optional capabilities.

### PROTEUS — illustrative Advanced Story

**Content layer**

- Story: `proteus.sample-story`; all narrative text and labels are product-approved and localized.
- Locations: `intro` → `scene-one` → `decision-one`, then `route-a` or `route-b`, followed by the corresponding ending.
- Every choice has explicit destinations; every reachable route has a terminal outcome.
- Progress records location, selected route, and defined milestones subject to PROTEUS's approved persistence and revision policy.
- Media references and route-specific analytics markers are included only if the story requires them and the product permits them.

**Theme layer:** PROTEUS-owned semantic colors, typography, and layout/motion preferences style the same content patterns. The theme does not encode branch logic.

**CTA layer:** route-specific actions, if approved, are explicit localized CTA definitions with product-owned outcomes. The engine presents and dispatches them through the same CTA boundary.

**Engine behavior:** resolve the declared graph, restore supported progress, apply locale/theme, and coordinate approved actions/sharing. No PROTEUS-specific rules are embedded in the engine.

## Why one engine can support the examples

All three examples use the same conceptual inputs and engine responsibilities:

1. **Content changes:** story identity, locations, narrative, locale variants, media references, progress markers, and optional sharing/analytics metadata.
2. **Theme changes:** product-owned visual values and preferences applied to common semantic patterns.
3. **CTA changes:** product-owned action labels, availability, destinations, and outcomes expressed through the same CTA contract.

The Minimal, Standard, and Advanced distinctions are expressed through supported content structure and capability settings—not product-name branches. The engine uses the same navigation, progress, language, presentation, sharing, and CTA coordination rules for each story.

This demonstration assumes each product's host application can provide the same required public capabilities, such as persistence or share invocation, where a story enables them. If a product requires different engine-owned semantics or a host capability not covered by the shared contract, that is an explicit framework gap; the examples do not prove that the current engine implementation already exists or that every product requirement is known.
