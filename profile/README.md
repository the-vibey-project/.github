# The vibey project

**vibey is a free and open-source (MIT) AI principal software engineer: a copilot for your
Claude Code or Codex session that takes work from the first question to reviewed code, with
engineering discipline instead of AI slop.**

AI coding agents write code fast. Shipping it well still takes an engineer. Someone has to pin down
the requirement, check the result, and pick the work back up after a crash. **vibey does that part.**

It asks you questions until the specification can be tested. Then it plans the work, builds each piece
separately, runs the checks and repairs what fails. It brings the result back for your decision.

**[Try it](#try-it)** · [Browse a real record](https://the-vibey-project.github.io/vibey/main/explorer/) ·
[Read the paper](https://the-vibey-project.github.io/vibey/main/paper/) ·
[Ask a question](https://github.com/the-vibey-project/vibey/discussions/categories/q-a)

[![Latest vibey-engine release on PyPI](https://img.shields.io/pypi/v/vibey-engine?label=vibey-engine)](https://pypi.org/project/vibey-engine/)
[![Python versions supported by vibey-engine](https://img.shields.io/pypi/pyversions/vibey-engine)](https://pypi.org/project/vibey-engine/)
[![Result of the latest CI run on vibey's develop branch](https://github.com/the-vibey-project/vibey/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/the-vibey-project/vibey/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](https://github.com/the-vibey-project/vibey/blob/develop/LICENSE)

## Try it

You need macOS or Linux. Install the Claude Code CLI and log in first, because vibey builds with it by
default. macOS also needs Homebrew.

1. **Install.** One command sets up the rest, including PostgreSQL and a local model:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/the-vibey-project/vibey/main/scripts/install.sh | sh -s -- --full
   ```

   The [install guide](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/install.md)
   says what it installs and how to skip parts.
2. **Say where projects live.** Add these lines to your own `vibey.toml`, or create it:

   ```toml
   [hub]
   projects_root = "~/vibey-projects"
   ```

   On macOS the file is `~/Library/Application Support/vibey/vibey.toml`. On Linux it is
   `~/.config/vibey/vibey.toml`.
3. **Connect your session.** The hub is the local service that your session talks to:

   ```bash
   vibey hub start
   vibey connect --client claude_code --yes
   ```

   For another assistant, use `codex`, `cursor`, `vscode`, `gemini_cli` or `claude_desktop`.
4. **Ask.** Type: *use vibey to build me a mobile app for ordering pizza online.*

> [!WARNING]
> There is no spending cap until you set one. Set it before you accept the design, because building
> starts after that. Run `vibey projects` to get the project's ID, then
> `vibey budget set PROJECT_ID --max-cycle-dollars 5`
> ([how the cap works](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/cap-agent-spending.md)).

[Say it in one sentence](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/say-it-in-one-sentence.md)
shows every step.

**Know this first:** the full pipeline ran live on an earlier set of engines, and that run has not been
repeated on today's. The README lists [every limit](https://github.com/the-vibey-project/vibey#limits).

## How does it work?

Work moves through these phases. The ones in **bold** talk to you:

1. **Design:** vibey interviews you and writes the specification. You accept it before anything is built.
2. Build: it builds each piece in its own git worktree, a separate copy of your files.
3. **Review:** it shows you the result. You accept it or send it back to be built again.

If you choose to deploy, three more follow: **Deploy design**, Deploy execute and **Deploy review**.
Declining is a successful finish. You can also add a visual-design stage before the build.

Finished work lands on an integration branch. vibey does not merge it into your main branch.

## Why trust it with your repository?

Each claim links to its proof. An ADR is a record of one design decision.

**Nothing is built until "done" is written down.** You accept a specification with criteria that can be
tested. Commands then judge each piece, because an agent saying it is finished is not enough.
([phase protocols](https://github.com/the-vibey-project/vibey/blob/develop/docs/plans/phase-protocols.md),
[the verify step](https://github.com/the-vibey-project/vibey/blob/develop/src/vibey/application/engine/services/build_verify_handler.py))

**Work survives a crash or an empty credit balance.** It lives in a PostgreSQL record called the
ledger, outside any vendor's chat. Before another engine takes over, a check confirms that no open
question, decision, assumption or finding was dropped. That check is plain code and calls no model.
([ADR-0004](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0004-no-loss-gate-on-handoff.md),
[its tests](https://github.com/the-vibey-project/vibey/blob/develop/tests/domain/test_noloss.py),
[the chaos test](https://github.com/the-vibey-project/vibey/blob/develop/tests/infrastructure/db/test_chaos.py),
[a crash, step by step](https://github.com/the-vibey-project/vibey/blob/develop/docs/case-studies/how-vibey-survives-a-crashed-agent.md),
[the paper](https://the-vibey-project.github.io/vibey/main/paper/#the-no-loss-handoff-gate))

**The record cannot be quietly rewritten.** The database refuses every update and delete, even from its
owner. A chain of SHA-256 hashes lets you check an exported copy link by link.
([ADR-0055](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0055-the-ledger-is-append-only-by-the-database.md),
[the chain's tests](https://github.com/the-vibey-project/vibey/blob/develop/tests/domain/test_ledger_chain.py),
[the paper](https://the-vibey-project.github.io/vibey/main/paper/#the-ledger-invariant))

**A person approves what cannot be undone.** A question for you parks the job and frees the worker.
Deployment needs your consent, and the ledger keeps it. On Azure, vibey creates no client secrets, and it
asks you before it assigns any new role.
([ADR-0009](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0009-human-gates-are-parked-jobs.md),
[ADR-0014](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0014-optional-visual-design-and-deployment-opt-in.md),
[the safety model](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0013-deployment-is-a-three-phase-stage-set.md#safety-model))

**It can run on your own machine.** Claude Code is the default, and it sends code to a cloud model. If you
switch on the local model, vibey tries it before any paid engine. There is no vibey cloud service either way.
([ADR-0107](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0107-claude-code-cli-is-the-default-engine.md),
[ADR-0038](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0038-local-engines-are-preferred-first.md),
[how to set it up](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/run-agents-on-your-own-hardware.md))

**vibey is held to the same standard.**

- Every code layer except the terminal interface needs 100% branch coverage
  ([ADR-0023](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0023-four-layers-four-floors.md)).
- Every commit says how it was made, and CI checks that
  ([ADR-0028](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0028-vibey-gh-owns-release-and-provenance.md)).
- Releases reach PyPI with no stored upload token
  ([the workflow](https://github.com/the-vibey-project/vibey/blob/develop/.github/workflows/vibey-engine.yml)).
- An engine never sees the database address or another service's secrets
  ([the paper](https://the-vibey-project.github.io/vibey/main/paper/#what-an-engine-may-see)).

## Who is vibey for?

These six groups come in the project's
[own order](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0087-the-six-audiences-in-order.md):

1. **Open-source developers** who use Claude Code, Codex or a local model. [Try it](#try-it).
2. **Freelancers and their clients** who need fixed-scope delivery and a
   [cap on what agents spend](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/cap-agent-spending.md).
3. **Universities and academia** that want a design to
   [study](https://the-vibey-project.github.io/vibey/main/paper/) and [cite](#how-do-i-cite-vibey).
4. **Governments and their militaries** that need
   [a record nobody can quietly rewrite](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/keep-a-tamper-evident-record.md).
   See the [demo](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/demos/government.md) and
   [what an assessor will ask](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/take-vibey-into-a-regulated-environment.md).
   It is not a certification.
5. **Non-profits** and other small mission-driven teams that want to
   [run agents on their own hardware](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/run-agents-on-your-own-hardware.md).
   The [demo](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/demos/non-profit.md) also says
   where it stops.
6. **Industry teams** that want [several workers on one queue](#can-a-team-run-it).

## Questions people ask

### Is vibey an AI coding agent?

It is the engineer around one. The coding agents write the code. vibey owns the interview, the plan, the
checks, the repairs, the review and the record of what happened.

### Does vibey replace Claude Code or Codex?

No. You direct vibey from your session, and vibey builds with the Claude Code CLI or Codex. It adds a queue
that survives crashes, a shared record, questions that wait for you, spending caps, and a switch to
another engine when one runs out.

### Does my code leave my machine?

With the defaults, yes, because Claude Code sends code to a cloud model. To keep every model call on your
machine, switch on the local engine, `gptossloop`, and allow only that one:

```bash
VIBEY_FEATURE_GPTOSSLOOP=1 vibey worker \
  --provider gptossloop --engines gptossloop
```

The network is still used, because design research searches the web. The local model needs 24 GB of memory
([system requirements](https://github.com/the-vibey-project/vibey/blob/develop/docs/reference/system-requirements.md)).

### Which coding agents and editors does it work with?

- **You can direct it from** Claude Code, Claude Desktop, Codex, Cursor, VS Code, Gemini CLI, Zed and other
  editors that speak the Agent Client Protocol
  ([every client](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/drive-from-an-llm.md)).
- **It builds with** Claude Code by default, or with OpenAI Codex, or with a local model on Ollama that you
  switch on.

### Can a team run it?

Yes. Several workers can share one PostgreSQL ledger. On Kubernetes, an operator runs each project and adds
workers as they are needed
([guide](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/kubernetes.md),
[ADR-0025](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0025-kubernetes-operator-crd-keda.md)).

### What does it cost?

The software is free, and the local model costs nothing per token. Paid engines bill your own account with
that vendor. Each project can have a cap in dollars and in turns, but there is none until you set it. When a
cap trips, the work is parked, and vibey shows you the command to allow more.

### Why PostgreSQL and not SQLite?

Several workers claim jobs at the same time, which needs row-level locking. The ledger is also guarded by
database roles that the application cannot step outside. SQLite has neither
([ADR-0002](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0002-postgres-not-sqlite.md)).

### How do I cite vibey?

Use "Cite this repository" on [vibey](https://github.com/the-vibey-project/vibey), which reads
[CITATION.cff](https://github.com/the-vibey-project/vibey/blob/develop/CITATION.cff). Cite the paper for the
design and the repository for the software.

### Where do I report a security issue?

Report it privately, through **Security → Report a vulnerability** on the affected repository. Never use a
public issue. [SECURITY.md](https://github.com/the-vibey-project/vibey/blob/develop/SECURITY.md) has the details.

### Can I change vibey itself?

Yes, it is MIT-licensed. The [contributing guide](https://github.com/the-vibey-project/vibey/blob/develop/CONTRIBUTING.md)
goes from clone to pull request, and [AGENTS.md](https://github.com/the-vibey-project/vibey/blob/develop/AGENTS.md)
tells a coding agent the same rules. Questions are welcome in
[Discussions](https://github.com/the-vibey-project/vibey/discussions/categories/q-a) and on
[Discord](https://discord.gg/Qvu8aYnVS).

### Who maintains vibey, and can I hire the maintainer?

Adam Matthew Steinberger, an independent AI platform engineer in Greenville, South Carolina, who works
US-remote. Separately from the project, Adam takes fixed-scope contracts:

- AI codebase and security reviews
- RAG chatbots, which answer from your own documents
- LLM cost and policy gateways
- Okta and Entra ID governance
- SOC 2 and OWASP LLM Top 10 readiness for AI features

[SERVICES.md](https://github.com/adammatthewsteinberger/resume/blob/develop/SERVICES.md) describes each one and
the work behind it. A contract starts with a
[written intake](https://github.com/adammatthewsteinberger/resume/blob/develop/freelance/intake.md). Calls are
welcome but never required. The scope and an acceptance checklist are agreed in writing before work begins.

Paid work never buys a place in the project's roadmap or review queue. The same gates review every
contribution, whoever sends it.

## What comes in the package

One install, `vibey-engine`, carries the engine and every tool. All of it lives in one repository.

- **[vibey](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey):** the phases, the queue, the
  ledger, the hub, the command line and the terminal interface
- **[claudeloop](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey/domain/claudeloop):** runs
  Claude Code sessions, and is the default engine
- **[codexloop](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey/domain/codexloop):** the same
  design on OpenAI Codex
- **[gptossloop and qwenloop](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey/domain/qwenloop):**
  the same design on a local model, GPT-OSS 20B or Qwen, which you switch on
- **[vibey-gh](https://github.com/the-vibey-project/vibey/tree/develop/docs/gh):** checks, merges, promotes and
  releases pull requests, and records how each commit was made
- **[vibey-skills](https://github.com/the-vibey-project/vibey/tree/develop/plugins):** a marketplace of Claude
  Code plugins that cite their sources
- **[vibey-bootstrap](https://github.com/the-vibey-project/vibey/tree/develop/docs/bootstrap):** optional
  building blocks for Azure, telemetry, configuration and messaging

## Read deeper

- **The [documentation](https://the-vibey-project.github.io/vibey/main/).** You can also read it as one book:
  [PDF](https://the-vibey-project.github.io/vibey/main/book.pdf),
  [EPUB](https://the-vibey-project.github.io/vibey/main/book.epub) or
  [a printable page](https://the-vibey-project.github.io/vibey/main/book-print.html).
- **The research paper**, *Ledger-Mediated Orchestration: Vendor-Independent Autonomous Software Delivery over a
  Pool of Coding Agents*: [web page](https://the-vibey-project.github.io/vibey/main/paper/) or
  [PDF](https://the-vibey-project.github.io/vibey/main/paper.pdf).
- **The [decision records](https://github.com/the-vibey-project/vibey/tree/develop/docs/architecture/decisions)**,
  which say why each hard call was made.

---

MIT-licensed. Built in the open and maintained by
[Adam Matthew Steinberger](https://vibewithadam.matthewsteinberger.com/)
([résumé](https://github.com/adammatthewsteinberger/resume#readme) ·
[contract work](https://github.com/adammatthewsteinberger/resume/blob/develop/SERVICES.md)).
