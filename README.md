# Telco Paper Agents for Claude Code (v3)

Ten Claude Code subagents + five slash commands, specialized for writing papers in **cellular networks, Open RAN, AI-for-RAN, and Telco-LLM** research with the typical WiNES-lab workflow: a code/framework repo on one side, a LaTeX paper repo on the other.

Built around three core ideas:

1. **The framework is evidence; the concept is the contribution.** Every writer agent is drilled against framework-as-contribution drift.
2. **The LaTeX skeleton is sacred.** The user provides it in the correct venue format. No agent reformats it; they write into its existing sections.
3. **The code repo is the ground truth** for methods and results. `repo-scanner` reads it once and produces context files every other agent consults.

## What's new in v3

- **`paper-architect` is multi-turn.** It runs as a series of rounds — asks 1–3 focused questions per round, refines the plan, asks more, refines, until the user signs off. Patterns are calibrated against four published WiNES-lineage papers (Polese et al. COMST 2023, Lacava et al. TMC 2024, Lacava et al. Computer Networks 2025, Kaltenberger et al. arXiv 2412.13295).
- **`related-work-writer` reads user-provided notes.** It does NOT search the literature. It takes draft notes (paragraph stubs + manually-placed `\cite{}` calls) and produces uniform prose with positioning sentences per thread, respecting every citation the user placed and adding none.
- **`citation-checker` is gone.** The user handles the .bib manually. Writer agents still drop `\cite{CITE-...}` placeholders and list them in their summaries for the user to resolve.
- **Five slash commands** wrap the workflow: `/start-paper`, `/section`, `/draft`, `/rescan`, `/pre-submission`.
- **Pattern banks calibrated against published papers.** Introduction-writer and paper-architect contain explicit pattern examples from Andrea Lacava's lineage of O-RAN and AI-for-RAN papers — so the agents propose openings, contribution lists, and positioning sentences that match house style.
- **Candidate-citation list** in `paper-context.md` (produced by repo-scanner) now includes the WiNES-lineage references most likely to belong in any O-RAN paper.

## The agents

| Agent | Role |
|---|---|
| `repo-scanner` | Reads the companion code repo, detects O-RAN/OAI/dApp/Telco-LLM signals, writes `CLAUDE.md` + `paper-context.md` with plottables inventory and candidate citations. |
| `paper-architect` | **Multi-turn.** Reads the LaTeX skeleton + context, asks focused questions, iterates the plan over 3–5 rounds until the user signs off. Produces `paper-plan.md`. |
| `figure-planner` | Brainstorm mode: proposes figures from the plottables + concept plan. Review mode: audits existing figures with telco-specific integrity rules. |
| `introduction-writer` | Drafts the Introduction with Swales three-move structure. Pattern bank from published WiNES papers. Drops the open-source footnote per policy. |
| `related-work-writer` | **Reads user-provided notes** with manually-placed `\cite{}` calls. Produces uniform prose. Adds positioning sentence per thread. Does NOT search the web. Does NOT add citations the user didn't place. |
| `methods-writer` | Drafts System/Architecture/Implementation/Methodology. Reads the actual source in the code repo. Justifies design choices. |
| `results-writer` | Narrates trends from real data files. Telco-specific reporting: P50/P95/P99 latencies, confusion matrices, deadline-meeting fractions. |
| `discussion-writer` | Interprets, integrates with prior work, reasserts the concept. Adapts to skeleton structure (separate Discussion + Conclusion vs combined). |
| `abstract-title-writer` | Runs LAST. Structured-abstract method, title from abstract, keywords, three-part consistency check. |
| `scientific-style-editor` | Language pass on `.tex` files. Telco common-mistake list. Flags framework-as-contribution drift but does NOT auto-rewrite claims. Does NOT touch citations. |

## The slash commands

| Command | What it does |
|---|---|
| `/start-paper <code-repo-path>` | Bootstraps everything from one prompt. |
| `/section <name>` | Drafts or revises one section, routing to the right writer. |
| `/draft` | Drafts body sections in the recommended order, pausing between for review. |
| `/rescan` | After code changes, re-scans and reports plan impact. |
| `/pre-submission` | Final audit: figures + style + abstract consistency. |

## Installation — short version

Drop `.claude/` into the root of your **paper repo**. See `BOOTSTRAP.md` for the long version including the user-level vs project-level discussion.

```
your-paper-repo/
├── .claude/
│   ├── agents/      ← 10 agent .md files
│   └── commands/    ← 5 slash-command .md files
├── main.tex         ← your venue-correct LaTeX skeleton
├── refs.bib         ← you manage this
└── ...
```

Open the paper repo in VS Code, add the code repo as a sibling workspace folder, and Claude Code (started from the paper repo) loads everything automatically.

## The recommended workflow

### Round 1 — Bootstrap

In a fresh Claude Code session in the paper repo:

```
/start-paper ../dApp-library
```

`repo-scanner` runs first; `paper-architect` then enters its multi-turn elicitation. Round 1 asks you for concepts, venue, and open-source policy. You answer; it writes `paper-plan.md` and proposes Round 2 questions.

### Rounds 2–5 — Plan iteration

`paper-architect` walks you through:
- Mapping concepts to sections (Round 2)
- Title hypotheses + contribution list + related-work threads (Round 3)
- Refinement as needed (Rounds 4+)

You sign off when the plan checklist is complete.

### Round 6 — Figures

```
@figure-planner: Brainstorm figures based on paper-plan.md and the plottables inventory.
```

`figure-planner` proposes figures with chart type, axes, data source, and draft captions. Each tied to a concept.

### Round 7 — Section drafting

```
/draft
```

Or section-by-section:

```
/section methods
/section results
/section discussion
# Add your draft notes for related-work first, then:
/section related
/section intro
/section abstract
```

Writer agents leave `\cite{CITE-...}` placeholders. You resolve them manually as you draft the .bib.

### Round 8 — Related Work (special)

Before invoking `@related-work-writer`, put your draft notes in `sections/related-notes.md` or as paragraph stubs in the LaTeX file. Format examples in `related-work-writer.md`. Include `\cite{}` calls with the exact bib keys you want used. The agent reads your notes, writes uniform prose, and adds the positioning sentences — but only with the citations you placed.

### Round 9 — Pre-submission

```
/pre-submission
```

Audits everything; produces `pre-submission-report.md`. Address findings, then submit.

## What the agents will NOT do

- Generate figures from raw data. (`figure-planner` proposes designs and writes captions; you produce the plots.)
- Add citations the user didn't place. (`related-work-writer` is especially strict about this.)
- Manage the `.bib` file. The user does this.
- Fabricate citations or data.
- Write the abstract before the body exists.
- Override the LaTeX skeleton's section structure or formatting.
- Decide what your contribution is. You decide; they help you express it.

## Pattern-bank papers (reference points the agents are calibrated against)

The agents' style and structure recommendations are calibrated against these published papers:

- **Polese et al.** "Understanding O-RAN: Architecture, Interfaces, Algorithms, Security, and Research Challenges." *IEEE Communications Surveys & Tutorials*, 25(2):1376–1411, 2023. (DOI: 10.1109/COMST.2023.3239220) — canonical tutorial.
- **Lacava et al.** "Programmable and Customized Intelligence for Traffic Steering in 5G Networks Using Open RAN Architectures." *IEEE TMC*, 23(4):2882–2897, 2024. (DOI: 10.1109/TMC.2023.3266642) — AI-driven xApp paper.
- **Lacava et al.** "dApps: Enabling Real-Time AI-Based Open RAN Control." *Computer Networks*, vol. 269, 111342, 2025. (DOI: 10.1016/j.comnet.2025.111342) — systems / architecture paper.
- **Kaltenberger et al.** "Driving Innovation in 6G Wireless Technologies: The OpenAirInterface Approach." arXiv 2412.13295, 2024 — position / overview paper.

When `@paper-architect` proposes title hypotheses or contribution-list patterns, it draws from the shape of these four papers, adjusted to the user's specific contribution.

## License and provenance

The agents' prompts are derived from public scientific-writing guidance (Mack, *How to Write a Good Scientific Paper*; IEEE/ACM author templates; biology lab writing guidelines) plus published WiNES-lineage telco papers. Adapt freely.
