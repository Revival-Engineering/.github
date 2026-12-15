# Revival Engineering

**Controlled, evidence-led revival of legacy software with AI assistance and human architectural authority.**

We investigate, preserve, recover, and carefully evolve valuable software whose original context, toolchain, or maintainership may have been lost. AI systems support research and engineering; humans retain authority over scope, architecture, implementation permissions, and releases.

## Project catalogue

### Rubrics

| **Project** | **Domain focus** | **Description** | **Current candidates** | **Status** |
|---|---|---|---|---|
| **KDE & Desktop Legacy** | Desktop applications / KDE ecosystem | Reviving unmaintained or archived KDE applications while preserving user data, workflows, and C++/Qt lineage. | (KRecipes — recipe management)[https://github.com/Revival-Labs/krecipes] | `MIGRATE` |
| **Science & Education (Sci-Tech)** | Research, engineering, teaching tools | Evidence-led revival of scientific software where reproducibility, model documentation, and validation matter. | None yet | — |
| **Games & Game Engines** | Game engines, retro games, modding tools | Reimplementation or revival of classic engines, games, and content-creation tools, including educational simulators. | None yet | — |
| **Media & Creative Tools** | Audio, video, graphics, content creation | Reviving abandoned editors, converters, and encoding tools with active user communities. | None yet | — |
| **System Utilities & Security** | System management, backup, monitoring, security | Tools where stability, predictable behavior, and provenance are critical. | None yet | — |
| **Communication & Collaboration** | Messengers, IRC/XMPP clients, shared editing | Reviving clients and collaboration tools that suffer from outdated protocols or lost maintainership. | None yet | — |
| **Web & Cloud** | Web frameworks, CMS, forum/wiki engines | Legacy web software that needs security review and compatibility with modern browsers. | None yet | — |
| **Data & Databases** | Visualization, ETL, database clients | Tools for working with data in scientific and corporate environments. | None yet | — |
| **Methodology & Infrastructure** | Templates, governance, knowledge base | Internal Revival-Labs assets: project templates, documentation generators, candidate scoring, CI/CD. | (revival-methodology)[https://github.com/Revival-Labs/revival-methodology] |

> **Note:** A project is listed under a rubric only after it has been entered into the catalogue as a candidate. The rubric describes the domain, not the approval status. Approval and lifecycle stage are tracked separately (see “How projects are handled” below).

### Preserved projects

_No projects have completed the preservation stage yet._

### Archived projects

_No projects have been archived by Revival Engineering._

## How projects are handled

- One target software project per repository.
- Original source lineage, copyright notices, licenses, and historical behavior are preserved and documented.
- Evidence-backed As-Is Architecture Records (AAR) precede architectural redesign.
- Architecture Decision Records (ADR) document approved changes to the target architecture.
- AI-generated findings and patches remain proposals until reviewed and authorized by a human.
- No project is modernized merely because its technology is old.

## Repository map

| Repository | Purpose |
|---|---|
| `.github` | This organization profile and curated project catalogue |
| `revival-methodology` | Shared methodology, governance, standards, and templates |
| One repository per project | Project source, provenance, research, AARs, ADRs, tests, and releases |

## Contact and participation

Project status, scope, and contribution rules are defined in each project's repository. Do not assume that a candidate is accepting contributions before its project repository and contribution policy are published.
