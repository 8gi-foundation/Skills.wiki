# Skills in the 8GI ecosystem

> Markdown-defined capabilities for the 8GI harness, one file per job, extracted from 8gent-code and 8gentjr. Public.

| | |
|---|---|
| Family | **record**: Governance, decisions, skills, research. The Foundation's memory and the craft of the work. |
| Status | **active** |
| Through-lines | `tl:self-evolving` Gets better every session; `tl:adopted` Escapes n=1 |
| ISI series | chapter 2 |

## Why this is its own repository

Skills are the unit of self-evolution and must be forkable without the kernel. Public on purpose.

## Depends on

- nothing inside the org

## Consumed by

- `8gent-code` (Foundation, private), runtime: loads the markdown skill definitions the harness runs

## Roadmap

Epics are GitHub issues labelled `epic` plus one of `P0` `P1` `P2` `P3`. Live view: [Roadmap wiki page](https://github.com/8gi-foundation/Skills/wiki/Roadmap), [open epics](https://github.com/8gi-foundation/Skills/issues?q=is%3Aissue+is%3Aopen+label%3Aepic).

## Neighbourhood

```mermaid
graph LR
  r_Skills["Skills"]
  r_8gent_code["8gent-code"]
  r_8gent_code --> r_Skills
  style r_Skills stroke-width:3px
```

Solid arrows are runtime, build, deploy, contract, install or template couplings. Dashed arrows are documentation or planned links.

This page is generated from the 8GI Foundation's ecosystem manifest (updated 2026-09-01). Wiki: [Skills](https://github.com/8gi-foundation/Skills/wiki).

| Live on GitHub | |
|---|---|
| Visibility | public |
| Licence on GitHub | none |
| Default branch | main |
| Last push | 2026-08-31 |
| Open issues / PRs | 3 / 0 |
| Open epics | 1 |

_Rendered 2026-09-02._
