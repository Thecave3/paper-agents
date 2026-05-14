---
description: Final pre-submission audit. Runs figure-planner in review mode, style editor, and abstract-title consistency check across the whole paper.
---

The paper is drafted. Now run the pre-submission audit:

1. **@figure-planner in REVIEW mode.** Audit every figure in the paper for graphical integrity (Tufte's tests + telco-specific rules: latency-CDFs with deadlines marked, normalized confusion matrices, no rainbow colormaps, captions self-contained). Write/rewrite weak captions.

2. **@scientific-style-editor.** Pass over every `.tex` file in `sections/` (and `main.tex` if it has prose). Catch tense, voice, units, dangling participles, telco common-mistake list, and the framework-as-contribution drift. **Flag** the substantive issues — do not auto-rewrite the claims. Do not touch `\cite{...}` calls (the user manages citations manually).

3. **@abstract-title-writer.** Re-run the three-part consistency check on the abstract now that the body is final:
   - Every fact in the abstract is also in the body
   - Every important paper finding is in the abstract
   - Every keyword appears in title and/or abstract

4. **Produce `pre-submission-report.md`** consolidating the findings from all three agents. Format:

```markdown
# Pre-submission audit — <date>

## Figures and captions
<figure-planner review output>

## Style pass
<style-editor flags, organized by section>

## Abstract consistency
<three-part check result>

## Open `\cite{CITE-...}` placeholders to resolve
<list with file:line locations>

## TODOs detected in source
<grep for `% TODO`, `% FIXME`, `?` markers>

## Recommended action list (ranked by priority)
1. <highest-priority issue>
2. ...
```

Then tell me which items to address before submission. The user makes the final call.
