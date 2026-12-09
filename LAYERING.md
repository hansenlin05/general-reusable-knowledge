# Three-Layer Knowledge Contract

Single source of truth for how `general-reusable-knowledge` (methods), `agent-shared-knowledge` (agent conventions), and `web-research` (evidence) divide the knowledge work. Other READMEs describe this split in one line and link here; they do not restate it.

## The three layers

| Layer | Repository | Answers the question | Holds |
|---|---|---|---|
| **Methods** | `general-reusable-knowledge` (`topics/`) | "What do I do now?" | Executable steps, checklists, rules — usable by a human without an agent |
| **Agent conventions** | `agent-shared-knowledge` (root files) | "What must an AI session follow?" | User preferences, session ritual, pitfalls, GitHub and credential practice, agent precision |
| **Evidence** | `web-research` | "What is this claim based on?" | Research findings with sources, access dates, credibility tiers, and "not adopted" records with reasons |

## Routing rule

Before writing a note, answer two questions in order:

1. Is this about **how a session works** (preferences, ritual, credentials, agent behaviour)? → `agent-shared-knowledge`.
2. Is this a **reusable method** (steps a person could follow on any project)? → `general-reusable-knowledge/topics/` — append to the existing file for that topic.
3. Is this a **research finding with sources** (what a source said, when, how credible)? → `web-research`.

A finding can produce two writes: the method text goes to the methods repository, and the evidence trail (sources, dates, tiers) stays in `web-research`. Each side carries a one-line cross-reference header pointing at the other. Never copy full text across layers.

## Hardening path

When a `web-research` entry has proven stable and general:

1. Distil the actionable part into the matching `topics/` file (or a new topic file if no home exists).
2. Add the cross-reference header to both files.
3. In the `web-research` entry, keep the evidence and add one line: "Hardened into `topics/<name>.md` (date)."
4. The `web-research` file is never deleted after hardening — it remains the evidence trail.

## Same-name topics

`human-review-signals` and `audit-methodology` exist in both the methods and evidence repositories with the same filename. They are **not** duplicates:

- The methods version is the operating manual (what to check, what to do).
- The evidence version is the source dossier (who found what, from which URL, at what credibility tier).

Each file's first two lines state its layer and its counterpart. When updating one, check whether the counterpart's claim needs the same update.

## Maintenance hooks

- Superseded entries: when a newer entry replaces an older one in the same file, compress the old entry to one pointer line ("superseded by section N, date"). Two full versions of the same rule must not coexist in one file.
- Distillation trigger: any `topics/` file above 30 KB or above ten dated sections gets a merge pass in the next session — dated content is distilled into the topic's own subsections, and the dates collapse into a one-line revision history at the file end.
- Escalation path: when the same pitfall is recorded a second time in `agent-shared-knowledge/PITFALLS.md`, promote it in the same turn into a preventive rule in `PREFERENCES.md` with the date it was set, and compress the pitfall entry to a pointer. Recording a mistake twice without changing the rule means the loop is closed only on paper.
- Applicability markers: every `topics/` entry states its scope and the condition under which it stops being valid (for example, a detector hit rate that decays as models change). Check both lines before applying a method, and combine with the distillation trigger above when a dated section is superseded.
- Repository descriptions are part of the contract: a visibility or scope change rewrites the GitHub description in the same turn.
