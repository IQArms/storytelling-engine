# CTA Model

## Purpose

A call to action (CTA) gives the reader a clear, optional next action in or beyond a story. The CTA Layer separates the action's meaning and destination from both its visual treatment and the narrative text that introduces it.

## Conceptual definition

A CTA may include:

- **Stable identity:** a reference usable by story content and product configuration.
- **Localized label:** concise, reader-facing text in each supported locale.
- **Intent:** a human-understandable description of what the reader is choosing to do.
- **Destination or outcome:** an explicit target, such as another story location, a product-defined route, or an external destination.
- **Availability:** whether the action can be offered in the current context.
- **Optional context:** supporting explanation, disclosure, or placement guidance.

The exact representation is implementation-agnostic. A label alone is not a sufficient definition of behavior.

## Action categories

Possible categories include:

- continue or navigate within the story;
- open another story or product destination;
- share story content;
- contact or learn more through a product-defined destination; and
- complete or leave the story.

These categories are illustrative. A product should only expose actions it supports and explain their outcomes clearly.

## Presentation and behavior

The CTA Layer describes what action is available. The Theme Layer determines how it is styled. The Story Engine determines when it is relevant and coordinates the request. The product boundary resolves product-specific outcomes.

An action should:

- use a localized label that matches its actual outcome;
- communicate external navigation or consequential behavior where needed;
- remain optional unless a story explicitly requires a choice to proceed;
- provide a clear unavailable or failure state if its destination cannot be reached; and
- avoid duplicate or ambiguous primary actions in the same context.

## Relationship to choices and navigation

A reader choice is a narrative decision that selects a story destination. A CTA is an action offered to the reader and may lead to a narrative destination or an outcome outside the story. Some choices may be presented with the same visual pattern as CTAs, but their semantics should remain distinguishable.

Navigation controls such as back or next are engine behavior, not automatically CTAs. A product may choose to represent a meaningful next step as an action, but it should not conflate ordinary navigation with a promotional or external action.

## Localization and accessibility

CTA labels and supporting explanations should be localized. The action's meaning must not depend solely on color, icon, or position. Labels should make the destination or outcome understandable, particularly when an action leaves the story or application context.

## Governance and validation

Before a CTA is made available, verify that:

- its identity is stable and references resolve;
- required labels exist in supported locales;
- the destination or outcome is defined;
- the label accurately describes the action;
- the action is permitted in its product and story context; and
- external destinations and disclosures comply with product policy.

The framework does not prescribe analytics, conversion tracking, URL formats, or any particular navigation/provider integration.
