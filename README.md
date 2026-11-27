# Firstlight

**A design-system page and a first-run onboarding, built from one token block.**

The first screen a person sees is the product's first light. Most AI-made onboardings look generic because the agent invents everything at once: colours, states, copy, layout. Firstlight gives the agent two finished page templates that already share one set of CSS tokens, so the agent only has to change what is yours: the tokens, the mark and the words. The result is a style guide page and a three-screen onboarding that always agree, in light and dark, in every state.

## What you get
- **`style-guide.template.html`**: tokens (neutral, accent, brand; light and dark), type scale, spacing, radii, elevation, every component in default / hover / pressed / focus / disabled, the mark in its variants from 128 down to 16 px, the icon at its derived sizes, motion notes.
- **`onboarding.template.html`**: a 960 x 640 page with three screens (a hero moment with a finite animation, a real choice with a live preview and an accent picker, proof cards with an optional import step in every state). Skip everywhere, Back/Next, Left/Right/Enter/Esc, light and dark, reduced motion.
- **Review flags in the URL hash** reach every state (`#2-dark`, `#2-spaces-on`, `#3-error`, `#1-still`...), so each state can be rendered and checked.
- **A skill** that tells the agent how to use them: gather the product's real tokens, start from the templates, apply the design system to every matching screen, review the renders, show the owner, then write the plan.

## Principles it enforces
- Neutral UI uses the **product's own tokens**; brand colour stays on the hero and the artwork.
- Everything on the page maps to what the implementation toolkit can really draw (a table says how).
- Animation is finite and has a settled frame; nothing runs at idle.
- Copy uses only true facts; placeholders are bracketed so none ships by accident.

## Install
Copy `skills/firstlight/` into your agent's skills directory (for Claude Code: `~/.claude/skills/`).

## Use
*"My app has this token file and this icon. Finish the onboarding and the style guide, light and dark, every state."*

Works well after [`tenfold`](https://github.com/KJ-AIML/tenfold) picks the concept.

## Requirements
macOS for the bundled renderer (`skills/firstlight/scripts/shot.swift`: swiftc and WebKit); elsewhere any headless browser screenshot with the same arguments works (not bundled).

## Licence
MIT, see [LICENSE](LICENSE).
