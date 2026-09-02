# The Social Life of Numbers: contributor guidance

This repository contains the public scholarship and learning website accompanying *The Social Life of Numbers: A Guide to Learning Quantitative Research in Social Work and the Social Sciences*.

## Before making changes

- Read this file, `README.md`, and any more specific `AGENTS.md` in the area being edited.
- Preserve the Astro static-site architecture and GitHub Pages deployment unless the user explicitly asks to change them.
- Keep changes focused on the request. Do not build speculative features or publish unfinished sections.

## Editorial and scholarly principles

- Begin with questions rather than statistical procedures.
- Do not imply that quantitative inquiry is synonymous with positivism.
- Treat measurement as translation and sampling as a limit on defensible population claims.
- Do not equate statistical significance with substantive importance.
- Distinguish association, prediction, and causation.
- Foreground ethics, reflexivity, accountability, representation, uncertainty, and consequences.
- Never invent citations, research findings, student information, quotations, scholarly claims, events, or resources. Use clearly marked placeholders when verified material has not been supplied.
- Clearly identify fictional teaching examples and never present them as real research data.

## Design principles

- Aim for a calm, warm, spacious, scholarly, editorial, and human experience.
- Avoid corporate, dashboard-like, tech-oriented, or visually busy design.
- Reuse the design tokens in `src/styles/global.css` before introducing new colours, type scales, or spacing values.
- Prefer strong typography, generous whitespace, subtle rules, and restrained visual motifs.
- Use images intentionally. Supply meaningful alternative text; use empty alternative text only for decorative images.

## Accessibility and quality

- Accessibility is a requirement, not a finishing pass.
- Use semantic HTML, logical headings, visible keyboard focus, descriptive links, sufficient contrast, and touch-friendly targets.
- Respect reduced-motion preferences. Do not add autoplaying media or motion required to understand content.
- Make layouts work from small screens upward and avoid horizontal scrolling.
- Run `npm run build` after substantive changes. Check relevant pages locally with `npm run dev` when changing visual or interactive behaviour.

## Project structure

- `src/pages/`: URL routes.
- `src/layouts/`: shared page shells and metadata.
- `src/components/`: reusable interface pieces.
- `src/content/`: authored collections and content notes.
- `src/styles/`: global design tokens and shared styles.
- `public/images/`: static images.
- `public/downloads/`: public downloadable files.

Keep site-wide foundations in `src/styles/global.css` and component-specific styling close to the component when appropriate.
