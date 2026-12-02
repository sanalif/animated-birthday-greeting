# Animated birthday greeting

A personalized birthday greeting page with sequential animated messages, balloons, canvas fireworks, and optional background music.

## Implemented in the source

- GSAP-based scene timeline and replay control.
- A canvas particle effect that resizes with the viewport.
- A SweetAlert2 prompt offering background music.
- Local portrait, decoration, and audio assets, with mobile CSS adjustments.

This is a client-side greeting, not a messaging service. The apparent chat and Send button are part of the animation.

## Project structure

- `index.html`: greeting content, audio element, fireworks, and CDN references.
- `script/main.js`: music prompt and animation timeline.
- `style/main.css`: scene styling and media queries.
- `img/` and `music/`: local assets.

## Dependencies

GSAP 3.11.5, SweetAlert2 11, and Google Fonts Poppins are loaded from external services. There is no package-manager manifest for this page.

## Installation and run status

No installation or run procedure has been verified for this snapshot. Executable setup commands are intentionally withheld from this draft. Review the requirements and known limitations first; an isolated build or preview is needed before publishing a tested procedure.

## Known limitations

The generated character spans contain malformed closing markup. Audio autoplay and the later music prompt can conflict, and playback rejection is not handled. CDN failure can prevent the main greeting from appearing because the container initially stays hidden. A reduced-motion alternative and keyboard-accessible replay control would improve accessibility.

Replace personal messages and photographs with consented or neutral content before republishing. The audit does not establish rights to the supplied music or images.

## Attribution and audit scope

This repository is published under sanalif. This README does not replace existing source, template, or third-party attribution and does not claim sole authorship of bundled assets or framework scaffolding. Preserve those notices when reusing the project. No standalone project license was found in the inspected snapshot; dependency licenses or manifest metadata alone should not be treated as a grant for all repository content.

This documentation is based on static inspection of the collected default branch only. Other branches and Git history were not scanned. Runtime behavior was not tested, and no deployment readiness is claimed.
## Repository provenance

Original repository: `sanalif/Happy-Birthday`. Preserve the original educational context, source credits, and contribution history.

## Repository identity

Current repository: `sanalif/animated-birthday-greeting`. Original repository identifier: `Happy-Birthday`. The original coursework context and contribution history are retained.
