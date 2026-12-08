# Theme Model

## Purpose

The Theme Layer expresses a product's visual identity through reusable presentation rules. It allows ANVURM, Smallies, PROTEUS, IQARMS, and eGreen to share storytelling behavior without requiring them to look alike.

## Responsibilities

A theme may describe:

- brand colors and semantic color roles;
- typography roles and text hierarchy;
- spacing, shape, borders, and emphasis;
- iconography and product identity assets;
- treatment of narrative, choices, media, and transitions;
- responsive presentation preferences; and
- motion preferences, including reduced-motion behavior.

These are conceptual categories rather than a required token schema.

## Separation of concerns

- **Content says what the story means.** It may identify a semantic block type or media asset.
- **The theme says how that kind of content is presented.** It can style a quote or choice pattern without changing its words or destination.
- **The engine says how the experience behaves.** It determines navigation, language selection, progress, and action coordination.

Theme configuration should not contain story-specific prose, executable navigation rules, or product business outcomes. Story content should not contain hard-coded brand colors or layout measurements.

## Semantic presentation roles

Themes should prefer semantic roles over scattered, context-free values. For example, a presentation can ask for a primary action treatment, a subdued surface, or a readable narrative text style without requiring the content to know the product's exact color or typeface.

Semantic roles make themes easier to review for contrast and accessibility, and allow product identity to evolve without altering story structure.

## Responsive and accessible behavior

Themes are presentation guidance, not permission to compromise usability. A theme should remain compatible with:

- narrow mobile screens and larger viewports;
- readable text resizing and reflow;
- sufficient contrast and visible focus;
- clear distinction between interactive and non-interactive elements;
- accessible media alternatives; and
- reduced-motion preferences.

When visual styling conflicts with readable or accessible presentation, the experience should preserve meaning and usability.

## Theme selection and fallback

The product context selects the applicable theme. A missing optional theme value should resolve through a documented, neutral default rather than an accidental platform-dependent style. Required brand assets or values should be validated before the experience is published.

Theme changes should not change story identity, location, locale, progress, or CTA meaning.

## Boundaries

This model does not prescribe a design-token format, component library, styling system, or asset pipeline. Product teams define their visual values; the shared framework defines the semantic points at which those values are applied.
