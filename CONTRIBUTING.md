# Contributing to Ambisphere

This file applies to every repository in the `ambisphere` organization. Per-repo `CONTRIBUTING.md` files override it where they exist.

## TL;DR

1. Read [`specs/VISION.md`](https://github.com/ambisphere/runtime/blob/main/specs/VISION.md) and [`RFP.md`](https://github.com/ambisphere/runtime/blob/main/RFP.md) in the repo you're contributing to.
2. Open an issue describing the problem before writing a spec or code.
3. Let the factory pipeline route the issue (intake → research → product → planning → review).
4. Branch, work, PR. No direct pushes to `main`.
5. Cite your prior art.

## How work flows

Each repo runs a small, label-driven factory pipeline (see `.loswf/` in the repo root). The pipeline routes issues through phases. You don't need to know the internals to contribute — but you should know the gates your work will pass through.

| Phase | What happens | What's expected from you |
|---|---|---|
| `intake` | Classification: type (feature, bug, spike, research, docs, chore), routing decision. | A clear issue body. State the problem and the proposed approach, not just the symptom. |
| `researching` *(when applicable)* | A research agent or contributor produces a Research Brief and Findings. | If you opened the issue: be available for clarifying questions. |
| `product` *(when applicable)* | Synthesis into a Product Brief or PRD. | Same. |
| `planning` | A numbered, file-anchored plan is posted as a comment. | Read the plan; raise objections in the comment thread before it's approved. |
| `plan-review` | Adversarial review by a separate reviewer. | Address any blocking findings. |
| `building` | Implementation lands in a branch. | If you're the builder: keep PRs small, follow the plan, write tests where applicable. |
| `review` | PR review. | Respond to feedback; don't force-push to address minor issues — add commits instead. |
| `ship` | Merge gate. | Confirm CI is green and the plan is satisfied. |

If your work doesn't fit this shape — say so in the issue. The pipeline can route around when justified.

## Issue conventions

- **One issue per atomic concern.** If you're tempted to write "and also fix…" you have two issues.
- **State the problem, then the approach.** Don't lead with the implementation.
- **Reference specs.** If your issue touches a spec, link to it. If it should produce a new spec, say so.
- **Apply the right type.** Use `factory:type:*` labels if you know them; intake will fix it if you don't.

## Pull request conventions

- **One concern per PR.** Mixed PRs get split.
- **Reference the issue.** `Closes #NNN` or `Refs #NNN` in the body.
- **Pass the validate gates.** Each repo's `.loswf/config.yaml` declares the gates; they must exit clean. Today these are `spec-presence`, `markdownlint`, and `lychee` (link check).
- **No `--no-verify`.** Pre-commit hooks exist for a reason.
- **No direct pushes to `main`.** Ever.
- **Co-authored commits welcome.** If you paired (with a human or an agent), add `Co-Authored-By:` lines.

## Spec conventions

- **Markdown only.** Sentence-case headings. Fenced, language-tagged code blocks.
- **Drafts live in `specs/drafts/`.** Promoted specs live in `specs/`. The promotion happens via PR with sign-off from a maintainer.
- **Open questions are explicit.** Use a `## Open questions` section. Don't bury uncertainty in prose.
- **Cite inspiration.** External projects, papers, and conversations that shaped the spec get linked. Especially what you *adopt* and what you *reject* — see [`specs/drafts/persona-prior-art.md`](https://github.com/ambisphere/runtime/blob/main/specs/drafts/persona-prior-art.md) for the pattern.

## Code conventions *(once code lands)*

The stack is intentionally undecided. The first code to land must justify its stack choice in a spec. Until that happens:

- **No framework, renderer, AI-provider, or transport lock-in.** Experiments that introduce hard dependencies must justify them and propose abstractions.
- **Local-first by default.** Cloud dependencies are opt-in and called out explicitly.
- **Tests ship with code.** Spec, doc, and research files are exempt; new source files are not.

## What to avoid

- Proposals that drift toward a single rendering standard, transport protocol, or AI stack (see RFP non-goals).
- Spec edits that resolve open questions without discussion. Resolve in a comment first, then edit.
- Force-pushes to shared branches.
- Bypassing hooks with `--no-verify`.
- Pulling in a heavy dependency to solve a small problem.

## Code of conduct

See [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md). Short version: be respectful, be specific, and assume good faith.

## Security

Report vulnerabilities privately per [`SECURITY.md`](./SECURITY.md). Do not open public issues for security concerns.

## Questions

Open an issue with `factory:type:question` or `factory:type:docs` in the relevant repo. There's no private channel yet — concept-stage work benefits from open discussion.
