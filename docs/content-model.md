# Content Model

## Purpose

The content model captures story meaning and structure independently of application code and visual theme. It should be usable by authors and product teams to describe linear or branching interactive stories, including bilingual content, without prescribing a storage format.

## Conceptual entities

### Product context

Identifies the product experience in which content is offered—for example, ANVURM, Smallies, PROTEUS, IQARMS, or eGreen. It may determine available stories, languages, themes, and actions. Product identity should not be inferred from a story's prose.

### Story

A story is a cohesive narrative experience. Conceptually, it has:

- a stable identity;
- product association or availability;
- a localized title and optional summary;
- an entry location;
- a set of narrative locations;
- supported locales and fallback rules;
- optional completion or progress milestones; and
- optional CTA and sharing references.

### Story location

A location is a meaningful unit of progression, such as a scene, chapter, card, or step. It has a stable identity and contains one or more content blocks. A story may order locations sequentially or connect them as a graph.

### Content block

A content block is a semantic unit in a location. Possible conceptual kinds include:

- heading or narrative text;
- image or illustration;
- audio or video;
- quotation, fact, or highlighted passage;
- reader choice; and
- transition or contextual prompt.

These kinds describe meaning, not required widgets. A product may define a constrained set of block kinds appropriate to its authoring and accessibility needs.

### Locale variant

A locale variant supplies language-dependent text and, where needed, culturally appropriate media or presentation metadata. The locale is explicit; it should not be inferred from the reader's device alone.

### Choice and destination

A choice expresses a reader decision with a localized label and one or more explicit destinations. Destinations refer to story locations or a defined exit/action. A choice should not rely on parsing its visible text to determine behavior.

### Media reference

A media reference identifies an asset and the information needed to present it responsibly, such as alternative text, caption, transcript, attribution, or descriptive context where applicable. Asset delivery and storage are implementation concerns outside this model.

### CTA reference

A location or content block may refer to a CTA definition. The content may establish context for why the action is relevant, while the CTA model defines its label and outcome.

## Localization

Localized narrative and localized interface text are related but distinct:

- **Story localization** covers titles, summaries, narrative blocks, choices, and content-specific accessibility text.
- **Interface localization** covers controls, progress descriptions, error messages, navigation labels, and other engine-provided text.

The product should define available locales and a predictable fallback policy. If a location lacks a translation, the experience should not silently present text in an unexpected language. A fallback, unavailability message, or content restriction should be explicit and consistent with product policy.

Language changes should preserve the reader's logical location and progress whenever the equivalent location exists in the selected locale. If content variants differ structurally, the product must define how the reader's position maps between them.

## Sequence, branching, and completion

A story may be linear, branching, or a combination. The model should make valid next destinations explicit and allow a location to have:

- one or more possible next locations;
- a completion state or terminal destination; and
- optional conditions or choice outcomes, if supported by validated product needs.

Avoid introducing arbitrary conditional logic into prose or presentation settings. Complex branching rules should be modeled explicitly and validated for unreachable locations, missing destinations, and unintended loops.

Progress milestones may include location reached, chapter completed, or story completed. Their meaning belongs to the story/product contract and should not be guessed from screen views alone.

## Content quality and validation

Before publication, validate at least:

- stable and unique story/location/block identifiers;
- a valid entry location and valid navigation destinations;
- required localized fields for each declared locale;
- deliberate handling of missing translations;
- references to existing media and CTA definitions;
- accessible alternatives for relevant media;
- reachable locations and defined terminal behavior; and
- consistent completion and progress rules.

## Content-model boundaries

The content model does not prescribe a serialization format, authoring tool, CMS, file layout, media host, or rendering technology. These decisions can be made later without changing the conceptual separation between narrative meaning, presentation, and behavior.
