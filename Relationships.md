# Relationships of Skills

Family **record**: Governance, decisions, skills, research. The Foundation's memory and the craft of the work.

## Depends on

| Repo | Kind | How | Family | Status |
|---|---|---|---|---|
| none | | | | |

## Consumed by

| Repo | Kind | How | Family | Status |
|---|---|---|---|---|
| `8gent-code` (Foundation, private) | runtime | loads the markdown skill definitions the harness runs | product | active |

## Siblings in the same family

- `8gent-bdh` (Foundation, private): Baby Dragon Hatchling orchestrator: trainer, gold set and PRD for a sovereign routing core inside the 8gent harness. Apache-2.0 fork of pathwaycom/bdh with MIT preserved.
- `8gi-governance` (Foundation, private): The Foundation's memory and operating system: constitution, decisions, boardroom minutes, member registry, the ecosystem manifest, and the public site at 8gi.org.
- `R-and-D` (Foundation, private): Exploratory research notes across frontier technologies.
- `iamlive-app` (Foundation, private): Call-prep notes for a community-digest app idea. No code. A personal-scope candidate rather than Foundation work.

## Neighbourhood graph

```mermaid
graph LR
  r_Skills["Skills"]
  r_8gent_code["8gent-code"]
  r_8gent_code --> r_Skills
  style r_Skills stroke-width:3px
```

Text form of the same edges:

- 8gent-code depends on 8gent-vessel (deploy): deploys its daemon to eight-vessel.fly.dev per DEPLOYMENT.md
- 8gent-code depends on Skills (runtime): loads the markdown skill definitions the harness runs
- 8gent-code depends on 8gi-governance (docs): governance, security and onboarding markdown originate there

