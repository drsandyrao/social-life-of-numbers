# The Social Life of Numbers

A small, accessible Astro site forming the digital foundation for *The Social Life of Numbers: A Guide to Learning Quantitative Research in Social Work and the Social Sciences*.

This first version is deliberately limited: it establishes the visual language, project structure, and deployment path without inventing or prematurely publishing book, symposium, student, learning-tool, or resource content.

## Preview the site locally

Install [Node.js 22](https://nodejs.org/) or a current supported Node.js release, then run:

```sh
npm install
npm run dev
```

Open the local address Astro prints (normally `http://localhost:4321`). Stop the preview with `Ctrl+C`.

Before publishing a change, confirm the production site still builds:

```sh
npm run build
```

The static site is written to `dist/`. To inspect that production build locally, run `npm run preview` after building.

## Project map

```text
.
├── .github/workflows/deploy.yml  GitHub Pages deployment
├── public/
│   ├── downloads/                Public downloadable files
│   └── images/                   Public static images
├── src/
│   ├── components/               Reusable interface pieces
│   ├── content/                  Future authored collections
│   ├── layouts/                  Shared page shells and metadata
│   ├── pages/                    Site routes
│   └── styles/                   Site-wide design tokens
├── AGENTS.md                     Synced project-mirror safeguards
├── src/AGENTS.md                 Guidance for future site-source work
└── astro.config.mjs              Static output and Pages path settings
```

## Make common updates

- **Home page:** edit `src/pages/index.astro`.
- **Shared header or footer:** edit the matching file in `src/components/`.
- **New page:** create an `.astro` file in `src/pages/` and wrap it in `BaseLayout`. For example, `src/pages/about.astro` becomes `/about/`.
- **Visual system:** edit the named values at the top of `src/styles/global.css`; reuse them instead of adding near-duplicates.
- **Images and downloads:** place optimized images in `public/images/` and approved files in `public/downloads/`. Use `import.meta.env.BASE_URL` when constructing asset links in Astro so they work on project-based Pages sites.
- **Structured content:** reserve `src/content/` for future collections. Add a validated Astro content schema only when the real fields and editorial workflow are known.

## Deploy with GitHub Pages

The workflow in `.github/workflows/deploy.yml` builds and deploys every push to `main`. It obtains the correct origin and repository path from GitHub Pages, supporting both account sites and project sites.

In the GitHub repository:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Push to `main`, or run the workflow manually from **Actions**.

If the default branch is not `main`, update the branch near the top of the workflow.

## Working principles

Read both `AGENTS.md` and `src/AGENTS.md` before contributing. Accessibility is required; design should remain calm and editorial; quantitative research must be framed with ethics, reflexivity, uncertainty, and consequence; and no citation, research finding, student information, or scholarly claim may be invented.
