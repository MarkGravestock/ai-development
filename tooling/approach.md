# The approach

## Control taxonomy

Böckeler's model, used throughout this repo. Every control is either:

- **computational** (machine-run, deterministic — compilers, linters, tests) or
  **inferential** (prompts, agent reviewers), and
- **feedforward** (steers before or during generation) or **feedback**
  (verifies after).

Computational controls are free at inference time and hold regardless of how
much context has accumulated. Inferential controls consume the model's
attention budget and decay as context grows. Default to computational; where
only inferential will do, keep it to the smallest high-signal set.

- <https://martinfowler.com/articles/harness-engineering.html>
- <https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html>

## Why not a software factory

Prompt-heavy frameworks sit almost entirely in inferential feedforward, the
weakest quadrant.

A paired comparison across five production repos found the full multi-phase
spec workflow scored +0.05 on a 5-point composite over a plain baseline, at
roughly 70% more wall-clock time. Adding deterministic discovery and validation
hooks bought about three times that gain for a fraction of the cost, and
validation hooks outperformed discovery hooks. Blinded human reviewers did not
reproduce the LLM judge's ranking.

- <https://arxiv.org/abs/2604.05278> — the paired comparison
- <https://arxiv.org/abs/2607.02389> — lightweight CLI plus substrate
  constraints outperforming richer agentic scaffolding
- Chroma's context-rot work — instruction adherence degrades with input length
  on every frontier model tested

Known limits of that evidence: small n, heavy reliance on LLM-as-judge, and
measured on models that will be superseded within months. The direction is
consistent across studies; the magnitude is not settled. Treat vendor-published
multiples with the scepticism their commercial framing deserves.

## Dark factories: the argument the evidence misses

The evidence above measures cost and output quality. Adam Tornhill makes a second
argument that would hold even if a factory's output were perfect. Building software
has always delivered two things: working code, and the team's understanding of it.
The understanding is what shapes the next design decision. A dark factory, where no
human goes near the code, keeps the first and throws away the second. Applied to
novel work it ships legacy code faster: code nobody on the team understands, a bus
factor of zero by design. Brooks's split explains why. Agents remove accidental
complexity (expressing an idea in code), not essential complexity (understanding the
problem).

He is not against factories. Task uncertainty decides how much autonomy an agent gets:

| Uncertainty | Example | Autonomy |
|---|---|---|
| Low | Dependency bumps, routine bug fixes, framework migrations | Dark factory. Demand evidence for each fix, and feed its root-cause analysis back into the factory |
| Moderate | Extending a well-understood feature | Factory with the lights on: verify assumptions, tighten the spec, validate the outcome |
| High | A new product capability | A human tight in the loop |

The low row is worth taking seriously. Unplanned work like this can eat 40-50% of a
week, and automating it frees capacity and cuts the context switches. A dark
dependency bump is only safe behind the gates in
[dependencies.md](../practices/dependencies.md), though: cooldown, lockfile-only
installs, scanning. [vulnerability-factory.md](../practices/vulnerability-factory.md)
takes the same row end to end, through deployment and observation.

- <https://adamtornhill.substack.com/p/dark-software-factories-before-you> (December 2026)

## The spec belongs in code

Dave Farley's line names the problem with prompt-heavy frameworks: spec-driven
development got the diagnosis right and the medium wrong. Natural language is too
ambiguous to be the thing an agent builds against. Tornhill's workflow moves the spec
into code instead. A short prose statement gives purpose and constraints, then a human
writes high-level end-to-end tests and keeps them inspectable. Agents do everything
below that line: the test DSL, the implementation, the unit tests. In this repo's terms
the spec moves from inferential feedforward to computational feedback. Those tests are
evidence, "worth more than any capital letters or bold IMPORTANT sections in a prompt."

The prose doesn't go away. It carries what a test can't: why the behaviour matters, and
constraints like "the existing endpoint must stay stable". It is also the outer loop, so
an edge case found while writing the tests sends you back to refine it. The tests have
the final word on behaviour; the prose holds intent.

Executable-specification tools go one step further and keep both in one document.
Concordion and FitNesse interleave explanatory prose with example tables that run, so the
reason for a rule travels with its examples and cannot drift away from them. That is
specification by example's living documentation, and it splits cleanly with an agent:
the human owns the specification, the agent writes the fixtures and the code beneath it.
Take the principle rather than the tools, though. They never gained wide adoption, and
an agent knows them poorly (the argument in [dependencies.md](../practices/dependencies.md)),
so mainstream test frameworks with example tables and descriptive names are usually the
better route.

One gap remains, which is why the human stays on the acceptance tests. Coverage gates,
mutation testing and automated review all guarantee something about the code that
exists. None of them can tell you a case is missing.

- <https://adamtornhill.substack.com/p/ai-first-workflows-code-as-a-strategic> (November 2026)

## Where ceremony does earn its keep

- Greenfield work with no conventions for the agent to ground against
- Contexts where the artefact trail is itself a deliverable (audit, compliance)
- Multi-session state, though a `docs/` directory and a good agent instructions
  file recover most of this
- Teams with inconsistent prompting discipline, where structure levels output

Worth adopting regardless of position on the rest: pre-phase repo grounding
before touching unfamiliar code. Prefer grounding generated from the code over prose that drifts
([guardrails-catalogue.md](../practices/guardrails-catalogue.md#architecture-docs-generate-the-what-write-the-why)).

## Consequences for this repo

- Tiny always-loaded instruction file; everything else loaded on demand
- Skills open by running the gauntlet, then spend model attention only on what
  tools cannot judge — design intent, naming, missing cases, security reasoning
- Every new rule gets one question first: can a tool enforce this instead? How to answer it as problems recur: [growing-guardrails.md](../practices/growing-guardrails.md).
