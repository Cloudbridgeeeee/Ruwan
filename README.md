# Ruwan

**Flood warnings your community can act on.**

AI flood forecasting that uses rainfall, river-gauge and terrain data to produce street-level flood forecasts, with SMS alerts and dashboards that help emergency teams warn communities early enough to act.

Marketing website and interactive product demonstration for Ruwan.

- Industry: AI, Climate & Environment, Public Safety & Security
- Founder: Terver Agbu (Founder & CEO)
- Co-founder: Toluwani Adesina (Co-founder & CTO)
- Co-founder: Omolara Adegoke (Co-founder, Disaster Response)
- Contact: terver@ruwan.site
- Business model: Annual river-basin licences

## Stack

Vite · React 19 · TypeScript · Tailwind CSS v4 · React Router · Lucide React · Recharts.

No API keys or backend are needed. The workspace demo runs on seeded mock data kept in the browser (localStorage), and `npm test` runs the Vitest unit tests.

## Motion and interaction

- Custom cursor (`glow` style) that grows over links, shows labels on `data-cursor` elements and hides on touch devices
- First-visit preloader and a `curtain` route transition between pages
- Split-word headline reveals, scroll reveals, scroll parallax and pointer-following ambient light
- Magnetic buttons with a fill sweep, and 3D tilt cards with glare
- Everything falls back to static content for `prefers-reduced-motion`

## Getting started

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build into dist/
npm run preview    # serve the production build
npm test           # unit tests
```

Requires Node 20 or later.

## Routes

| Route | Page |
| --- | --- |
| `/` | Home — problem, solution, features, workflow, AWS, safeguards, customers, MVP, pricing, team, roadmap, FAQ |
| `/product` | Core features in detail |
| `/how-it-works` | Step-by-step workflow |
| `/use-cases` | Meteorological and hydrological agencies, State Emergency Management Agencies, Insurers, State ministries of environment |
| `/technology` | How Ruwan uses AWS (IoT Core, SageMaker AI, S3, Lambda, Pinpoint, DynamoDB, Bedrock) |
| `/security` | Safeguards and data handling |
| `/pricing` | Annual river-basin licences (illustrative) |
| `/about` | Story, principles and team |
| `/contact` | Contact and demo request (`?type=demo`) |
| `/privacy`, `/terms` | Legal drafts |
| `/workspace/*` | Interactive demo: Flood forecast workspace |

## Editing content

Everything — copy, founders, pricing, AWS services, theme colours and fonts, cursor and transition style, and the workspace data model — lives in `src/config/business.ts`. After changing the theme there, regenerate `src/theme.css` with the values shown in that file (or edit `src/theme.css` directly).

## Deploying

`npm run build` produces a static site in `dist/`. `vercel.json` (Vercel) and `public/_redirects` + `public/_headers` (Netlify / Cloudflare Pages) set the SPA fallback, security headers and caching.

The proposed AWS architecture is described in `docs/architecture.md`.

### Before launch

- Pricing, roadmap, FAQ, privacy notice and terms are drafts.
- The workspace uses fictional demo data; the organisation and people in it are not real.
