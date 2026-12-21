<h1 align="center">GitSight AI</h1>

<p align="center">Explore a GitHub profile, understand its strengths, and find practical ways to improve it.</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-111827?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" />
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-4285F4?style=flat-square&amp;logo=googlegemini&amp;logoColor=white" />
  <img alt="Genkit" src="https://img.shields.io/badge/Genkit-475569?style=flat-square&amp;logo=firebase&amp;logoColor=white" />
</p>

<p align="center">
  <a href="https://git-sight-ai-analyzer.vercel.app/">Live demo</a> · <a href="#getting-started">Getting started</a> · <a href="https://github.com/RohanShrivastava08/GitSight-AI-Analyzer/issues">Report an issue</a>
</p>

![GitSight AI application preview](https://github.com/user-attachments/assets/30af78d6-5565-40dd-a085-b58322ae10d5)

## Overview

GitSight is a developer-focused analysis dashboard that combines public GitHub data with AI-generated insights. Enter a username to explore repository activity, language distribution, pinned projects and personalized suggestions without requiring a visitor login.

## Key features

- Public GitHub profile and repository overview.
- Contribution calendar and pinned repositories via GitHub GraphQL.
- AI-generated profile insights, pinned-repository evaluations and personalized recommendations.
- Score-based dashboard and language-distribution visualization.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Application | Next.js 15 · React 18 · TypeScript |
| UI | Tailwind CSS · shadcn/ui · Recharts |
| AI | Genkit · Google Gemini · Zod |
| Data | GitHub REST and GraphQL APIs |

## Architecture

```text
GitHub username → REST profile/repository data + server-side GraphQL routes → Genkit AI flows → dashboard
```

## Getting started

### 1. Clone and install

Use a compatible Node.js version (Node.js 22.12+ recommended) and npm. The repository includes a package lockfile.

```bash
git clone https://github.com/RohanShrivastava08/GitSight-AI-Analyzer.git
cd GitSight-AI-Analyzer
npm ci
```

### 2. Configure the application

Create `.env.local` in the repository root:

```dotenv
GOOGLE_API_KEY=your_google_ai_api_key
GITHUB_TOKEN=your_github_token
```

Obtain a Google AI API key and a GitHub token with the least access needed to query public profile information. Keep both on the server; never prefix them with `NEXT_PUBLIC_` or commit them. The configured model is Gemini 3.8 Flash; if it is unavailable to your account, review `src/ai/genkit.ts` and select a supported model before running the AI features.

### 3. Start the development server

```bash
npm run dev
```

Open `http://localhost:9002` (or the URL printed by the development server).

Optional: run the Genkit developer UI in a separate terminal using `npm run genkit:dev` or `npm run genkit:watch`.

## Usage

1. Enter a public GitHub username and start the analysis.
2. Review profile scores, languages, contributions and pinned projects.
3. Use the generated recommendations as suggestions, not a definitive code-quality or hiring assessment.

## Project structure

```text
src/app/                      # App Router and GitHub API routes
src/components/core/          # Analyzer, dashboard and charts
src/components/sections/      # Landing page sections
src/ai/flows/                  # Profile insights, personal tips, pinned repo analysis
src/ai/genkit.ts               # Gemini configuration
src/types/                     # Shared types
docs/                          # Project blueprint
```

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | `next dev --turbopack -p 9002` |
| `npm run genkit:dev` | `genkit start -- tsx src/ai/dev.ts` |
| `npm run genkit:watch` | `genkit start -- tsx --watch src/ai/dev.ts` |
| `npm run build` | `next build` |
| `npm run start` | `next start` |
| `npm run lint` | `next lint` |
| `npm run typecheck` | `tsc --noEmit` |

## Additional screenshots

<details>
<summary>View 3 additional project screenshots</summary>

![GitSight AI screenshot 2](https://github.com/user-attachments/assets/e70e6316-ca60-4354-b19d-d4f8cb992d13)

![GitSight AI screenshot 3](https://github.com/user-attachments/assets/2213b2b7-15f3-4454-bb3e-4302807ed613)

![GitSight AI screenshot 4](https://github.com/user-attachments/assets/dd60c98b-ea16-4f80-9376-d9040a9fdd8c)

</details>

## Notes and limitations

If Gemini 3.8 Flash reports a service-unavailable error, the application makes one attempt with Gemini 3.5 Flash-Lite. Availability and quota still depend on the provider.

The REST request currently reads up to 100 repositories per profile. API rate limits, available model access and incomplete public data can affect results. AI scores are heuristic; they are not a substitute for a source-code audit.

## Contributing

Issues and pull requests with a clear description are welcome. For larger changes, please discuss the proposal first.

## License

Distributed under the [MIT License](LICENSE).

## Author

**Rohan Shrivastava** · [GitHub](https://github.com/RohanShrivastava08) · [Portfolio](https://minimal-portfolio-ten-chi.vercel.app/) · [Peerlist](https://peerlist.io/rohansh08)
