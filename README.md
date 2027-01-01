# Bharat Material Grid

**[Soham Vartak](https://github.com/SohamVartak)** · [Project portfolio](https://github.com/SohamVartak/Lunar/blob/main/docs/PORTFOLIO.md)

**TypeScript · Next.js · Supabase** · [Matching logic](lib/materialHarmonization.ts) · [Semantic search](app/api/semantic-search/route.js)

A catalog matching and review system for industrial procurement. Different suppliers can describe the same part in different ways. The application helps reviewers compare those records, inspect disagreements and decide whether they should share a material code.

**[Browse source by feature](docs/SOURCE.md)** · [Dashboard](app/dashboard/page.tsx) · [Matching algorithm](lib/materialHarmonization.ts) · [API routes](app/api)

## Matching workflow

Reviewers can use field scores and semantic similarity to investigate a proposed match. The diagram summarizes the two approaches.

```mermaid
flowchart TD
  A["Supplier records"] --> B["Normalize fields"]
  B --> C["Weighted comparison"]
  B --> D["Semantic retrieval"]
  C --> E["Review candidates"]
  D --> E
  E --> F["Approve or reject"]
```

## Follow a material through the application

| Stage | User interface | Server implementation |
| --- | --- | --- |
| Import a datasheet | [Upload workflow](src/components/views/UploadWorkflowView.tsx) | [CSV analysis](app/api/analyze-csv/route.ts) · [Normalization](app/api/normalize-materials/route.ts) |
| Compare candidates | [Match center](src/components/views/AIMatchCenterView.tsx) | [Material matching](app/api/match-materials/route.js) · [Semantic search](app/api/semantic-search/route.js) |
| Review proposed matches | [Review queue](src/components/views/ReviewQueueView.tsx) | [Requests](app/api/standardization-requests/route.js) · [Decisions](app/api/standardization-action/route.js) |
| Inspect standardized records | [Common master](src/components/views/CommonMasterView.tsx) | [Code assignment](app/api/assign-bmg/route.js) · [Active materials](app/api/materials/active/route.js) |
| Trace changes | [Audit center](src/components/views/AuditCenterView.tsx) | [Audit log](app/api/audit-log/route.js) |

## How the weighted comparison works

The [harmonization helper](lib/materialHarmonization.ts) combines description similarity (45%), specification similarity (45%) and category agreement (10%), then rounds the result. For example, scores of 90, 80 and 100 yield 87 after rounding. This is a ranking score. It does not measure the probability that two parts are interchangeable.

The [embedding generation](app/api/generate-embeddings/route.js) and [semantic search](app/api/semantic-search/route.js) routes are separate places to inspect vector-based retrieval.

## Architecture

The [Next.js dashboard](app/dashboard/page.tsx) mounts the [React application](src/App.tsx) inside its [state provider](src/context/AppContext.tsx). Start with [package.json](package.json) for the active development scripts. The repository also contains Vite and server entry files.

## Local development

Use a compatible Node.js installation, npm and a test Supabase project provisioned with the tables and functions expected by the routes. Installing dependencies alone does not create the database.

1. Install dependencies with `npm ci`.
2. Review [.env.example](.env.example) and the [browser client](lib/supabase.ts). In `.env.local`, set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (or the supported anon key fallback).
3. Configure `SUPABASE_SERVICE_ROLE_KEY` for server routes that require it and `GEMINI_API_KEY` for model-backed features. Keep both server-side and out of version control.
4. Run `npm run dev` and open [localhost:3000](http://localhost:3000). Use a test account and synthetic catalog data.
5. Run `npm run build` to check the production build.

## Suggested walkthrough

Compare two sample records for the same component with different wording, then change one critical specification. Inspect the differences in the review queue before approving any proposed code. Check the audit view for the resulting decision.
