# AI Cost Autopilot

**UCS503: Software Engineering — Project (2026–27 Odd)**
Thapar Institute of Engineering and Technology, Patiala

[:material-github: **View the project on GitHub**](https://github.com/agamlotey/ucs503p-202627-ai-cost-autopilot){ .md-button .md-button--primary }

A proxy that sits between AI coding agents (Cursor, Claude Code, Codex) and the
LLM they call, and cuts **token cost** and **code exposure** on every request —
automatically, with no change to how developers work.

[Open the live savings dashboard](https://ai-cost-autopilot-demo.onrender.com/){ .md-button }

The public demo uses a mock provider. Send the same prompt twice to see the second request served from cache.

Our [early proof of concept](architecture.md#proof-of-concept-honest-status) used off-the-shelf tools and cut cost per run by about 17%, while our own gateway reduced forwarded input from 6,696 to 2,237 tokens across two identical requests in a mock benchmark.

## In one line

*Same brain, smaller bills* — the autopilot for your AI spend.

## Explore

- [The Problem](problem.md) — why AI coding gets expensive
- [Architecture](architecture.md) — the gateway and how it works
- [Design](design.md): use case, DFD, ER and activity diagrams
- Components:
    - [Compiler-Aware Trimmer](components/trimmer.md) *(Agam)*
    - [Semantic Cache](components/cache.md) *(Devansh)*
    - [Autopilot](components/autopilot.md) *(Furmaan)*
- [Usage](usage.md) — run it locally
- [Roadmap](roadmap.md) — milestones and Gantt chart
- [Team](team.md) — who's who
- [Deliverables](deliverables.md): every evaluated item, with links

## Repository

<https://github.com/agamlotey/ucs503p-202627-ai-cost-autopilot>

| Folder | Contents |
|---|---|
| `code/` | The gateway and the three components |
| `docs/` | This site, plus the diagrams (`docs/Diagrams/`), Gantt chart and presentation as PDF |
| `journals/` | One `journal.md` per member with every weekly entry |
| `project-proposal/` | Proposal report (LaTeX source and PDF) |
| `project-report-prototype-stage/` | Prototype report (LaTeX source and PDF) |

Clone it with:

``` shell
git clone https://github.com/agamlotey/ucs503p-202627-ai-cost-autopilot.git
```
