# Bootstrap and install guide

## Where to put the .claude/ directory

Claude Code looks for project-level configuration in `.claude/` at the **root of the project Claude Code opens**. For this workflow, that's the **paper repo**.

```
your-paper-repo/                 ← Claude Code opens this repo
├── .claude/
│   ├── agents/                  ← the 10 paper agents
│   │   ├── repo-scanner.md
│   │   ├── paper-architect.md
│   │   ├── figure-planner.md
│   │   ├── introduction-writer.md
│   │   ├── related-work-writer.md
│   │   ├── methods-writer.md
│   │   ├── results-writer.md
│   │   ├── discussion-writer.md
│   │   ├── abstract-title-writer.md
│   │   └── scientific-style-editor.md
│   └── commands/                ← the 5 slash commands
│       ├── start-paper.md
│       ├── draft.md
│       ├── section.md
│       ├── rescan.md
│       └── pre-submission.md
├── main.tex                     ← your venue-correct LaTeX skeleton
├── refs.bib                     ← you manage the bibliography
├── sections/                    ← writer agents output here
├── BOOTSTRAP.md                 ← this file
├── README.md
├── CLAUDE.md                    ← produced by @repo-scanner on first run
├── paper-context.md             ← produced by @repo-scanner on first run
├── paper-plan.md                ← produced by @paper-architect on first run
├── figures-plan.md              ← produced by @figure-planner
└── (other paper artifacts)

../code-repo/                    ← companion code, sibling directory in the workspace
```

In VS Code, open the paper repo as the workspace root and add the code repo as a sibling folder (`File → Add Folder to Workspace…`). Claude Code, opened from the paper repo, then picks up the agents and commands.

### Why project-level, not user-level

You asked where to put these on your machine. Two valid locations:

- **Project-level `.claude/`** (recommended for this workflow). Commits with the paper repo. Versioned alongside the manuscript. If you collaborate on the paper, your coauthors get the same agents.
- **User-level `~/.claude/`** (only if you want the agents available across every project on your machine). The agents and commands live at `~/.claude/agents/` and `~/.claude/commands/`. Useful for *generic* agents you reuse everywhere. Less useful for these — they're shaped for one paper per project, and tuning them per-paper (open-source policy, concepts, venue) is easier when they're project-local.

**My recommendation:** drop `.claude/` directly inside your paper repo. Commit it. Tweak per-paper. If you start a new paper, copy the directory into the new paper repo and re-tweak. The marginal cost is one `cp -r` per paper; the benefit is per-paper customization without polluting your global config.

If you do want a global install: copy the contents of `.claude/agents/` to `~/.claude/agents/` and `.claude/commands/` to `~/.claude/commands/`.

## Slash commands (use these instead of long prompts)

After installation, in a Claude Code session opened in the paper repo:

| Command | What it does |
|---|---|
| `/start-paper ../<code-repo-path>` | Bootstraps the project: scans the code repo, sets up CLAUDE.md and paper-context.md, then starts paper-architect's multi-turn elicitation. Optional flags `--venue=` and `--policy=`. |
| `/section methods` (or `intro`, `results`, etc.) | Drafts or revises one specific section, routing to the right writer agent. |
| `/draft` | Drafts the body sections in the recommended order (Methods → Results → Discussion → Related → Intro → Abstract). Pauses between sections for review. |
| `/rescan` | Re-scans the code repo after substantive changes and reports what's new + whether the change affects the plan. |
| `/pre-submission` | Final audit: figure review, style pass, abstract consistency check. Produces `pre-submission-report.md`. |

## The single command that starts everything

In a fresh Claude Code session in your paper repo:

```
/start-paper ../dApp-library
```

(or whatever your code repo path is, relative to the paper repo)

That's the whole bootstrap. From there it's a conversation: paper-architect asks you what concepts you're selling, you answer, the plan takes shape over 3–5 rounds.

## Long-form prompts (if you'd rather not use slash commands)

### Prompt 1 — Full bootstrap

> I'm starting a new paper in this repo. The companion code is in `../<code-repo-name>`. The LaTeX skeleton is at `<path-to-main.tex>` and is already in the correct venue format — do not touch the formatting.
>
> Run `@repo-scanner` first to scan the code repo and produce `CLAUDE.md` and `paper-context.md`.
>
> Then run `@paper-architect`. It should enter its multi-turn elicitation — ask me what concepts I'm selling, what the venue and length budget are, and what the open-source policy is. Iterate the plan with me until I sign off. Don't draft any prose.

### Prompt 2 — Re-scanning after code changes

> The code repo has changed substantially since the last scan. Re-run `@repo-scanner`, diff against the previous CLAUDE.md and paper-context.md, and tell me what's new. Then tell me whether the change affects `paper-plan.md`.

### Prompt 3 — Writing a section

> The skeleton, plan, and context are in place. Draft the `<section name>` section. Read `paper-plan.md` for concepts and `paper-context.md` for framework details. Write directly into the LaTeX file at `<path>`. Use `\cite{CITE-...}` placeholders for refs I haven't added to the .bib yet — I'll resolve them manually.

### Prompt 4 — Related Work specifically

> Draft (or refine) the Related Work section. Read my draft notes at `<path-to-notes>` (or as comments / paragraph stubs in the LaTeX file at `<path>`). Use ONLY the citations I've placed — do not search for new references or add citations I didn't include. Make the prose uniform, add a positioning sentence per thread, and surface any gaps you notice without filling them in.

### Prompt 5 — Final pre-submission audit

> Run the final audit: `@figure-planner` in review mode, `@scientific-style-editor`, and `@abstract-title-writer`'s three-part consistency check. Produce `pre-submission-report.md` with all findings consolidated. I'll address them before submitting.

## Suggested open-source policy phrasings

When `@paper-architect` asks you for the open-source policy, pick one of these (or write your own):

- **Default (mention with footnote):** "Drop a footnote on first reference to the framework: `\footnote{Available at \url{https://github.com/<org>/<repo>}.}`"
- **Double-blind:** "Anonymize for double-blind review. Footnote: `\footnote{The framework will be released under an open-source license upon publication; repository link withheld for double-blind review.}`. Add a `% TODO camera-ready: restore URL` comment."
- **Pledged release:** "Framework not yet public. Footnote: `\footnote{The framework will be released as open-source upon publication of this paper.}`"
- **Private (no mention):** "Do not mention the repository. Treat the framework only as a software artifact described in the methods."

## What each agent expects in place when you invoke it

| Agent | Prerequisites |
|---|---|
| `@repo-scanner` | A path to the code repo. |
| `@paper-architect` | `CLAUDE.md` and `paper-context.md`. The user-provided LaTeX skeleton. Iterates over multiple rounds with you. |
| `@figure-planner` | `paper-plan.md`. Plottables inventory in `paper-context.md`. |
| `@introduction-writer` | `paper-plan.md`. Existing `\section{Introduction}` in the skeleton. |
| `@related-work-writer` | `paper-plan.md`. **The user's own draft notes for the related-work section** (file or LaTeX comments). |
| `@methods-writer` | `paper-plan.md`, `paper-context.md`, the code repo. |
| `@results-writer` | The drafted methods section. `figures-plan.md`. Data files in the code repo. |
| `@discussion-writer` | Drafted intro (or intro-skeleton), methods, results. |
| `@abstract-title-writer` | All body sections substantially drafted (refuses otherwise). |
| `@scientific-style-editor` | Drafted prose in `.tex` files. `paper-plan.md`. |
