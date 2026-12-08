# Component Inventory

This inventory describes capabilities, not a prescribed set of software components. A future implementation may combine or split responsibilities while preserving these boundaries.

## Story experience

| Capability | Responsibility | Primary inputs | Key considerations |
|---|---|---|---|
| Story catalog or entry point | Makes available stories discoverable in a product context | Story summaries, availability, product configuration | A catalog is optional; some products may open directly into a story |
| Story session coordinator | Starts, resumes, and ends a reading session | Story identity, entry location, reader context | Keep session behavior independent of visual layout |
| Story location resolver | Resolves the current narrative unit and its valid next locations | Story graph or sequence, current location, reader choice | Must handle linear and branching structures |
| Narrative presenter | Presents localized text in a readable order | Narrative content, language, theme | Preserve meaning, hierarchy, and accessible reading order |
| Choice presenter | Presents reader choices and returns the selected destination | Choice definitions and labels | Choice labels should be localized; destinations should be explicit |
| Media presenter | Presents referenced images, audio, video, or other supported media | Media reference, alternatives, theme | Support captions, transcripts, or descriptive alternatives where applicable |
| Transition pattern | Communicates a change of location, chapter, or story state | Transition content or navigation event | Avoid making essential meaning dependent on animation |

## Shared experience capabilities

| Capability | Responsibility | Primary inputs | Key considerations |
|---|---|---|---|
| Navigation coordinator | Handles forward, backward, branching, and return movement | Current location, available destinations, reader action | Respect story-defined rules and explain available controls |
| Progress manager | Tracks the current position and meaningful milestones | Story/session identity, location, completion rules | Define what is saved, when, and for how long at product level |
| Language selector | Applies the chosen content and interface language | Available locales, reader preference, fallback policy | Changing language should not unexpectedly reset location or progress |
| Theme resolver | Selects the product's presentation configuration | Product context, theme configuration | Theme choice must not rewrite narrative content |
| CTA presenter and dispatcher | Presents an action and routes the reader's intent | CTA definition, current story context | Validate destination and outcome; represent unavailable actions clearly |
| Sharing coordinator | Builds a shareable representation and invokes an available share destination | Story/location context, sharing policy | Share only approved information; behavior may depend on platform capabilities |

## Cross-cutting quality responsibilities

These responsibilities apply across capabilities rather than belonging exclusively to one presentation pattern:

- **Accessibility:** semantic structure, keyboard or assistive navigation, contrast, text scaling, and media alternatives.
- **Responsive behavior:** readable text, usable touch targets, and media presentation at different viewport sizes.
- **Error and empty states:** understandable handling of missing content, unavailable destinations, and unsupported media.
- **Content validation:** checks for required identifiers, localized fields, valid destinations, and referenced assets.
- **Privacy and consent:** clear treatment of saved progress, analytics, and information included in shares.

## Product configuration versus shared behavior

The following are normally product-specific inputs:

- available stories and locales;
- editorial tone and audience assumptions;
- brand assets and theme values;
- CTA labels, destinations, and outcomes;
- optional capabilities and sharing policy.

The following are candidates for shared engine behavior:

- resolving story locations and transitions;
- maintaining session position;
- selecting localized variants;
- presenting common narrative patterns;
- coordinating action and sharing requests.

This distinction is a starting point for extraction, not a claim that every product has identical requirements. Validate each candidate against ANVURM, Smallies, PROTEUS, IQARMS, and eGreen before treating it as universal.
