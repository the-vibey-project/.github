# The vibey project

**vibey is a free and open-source (MIT) AI principal software engineer: a copilot for your
Claude Code or Codex session that takes work from the first question to reviewed code, with
engineering discipline instead of AI slop.**

[![Latest vibey-engine release on PyPI](https://img.shields.io/pypi/v/vibey-engine?label=vibey-engine)](https://pypi.org/project/vibey-engine/)
[![Python versions supported by vibey-engine](https://img.shields.io/pypi/pyversions/vibey-engine)](https://pypi.org/project/vibey-engine/)
[![Result of the latest CI run on vibey's develop branch](https://github.com/the-vibey-project/vibey/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/the-vibey-project/vibey/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](https://github.com/the-vibey-project/vibey/blob/develop/LICENSE)

AI coding agents write code fast. Shipping it well still takes an engineer: someone to pin
down the requirement, check the result, and pick the work back up after a crash or when one
vendor's credits run out at 2am. **vibey does that part.** It questions you until the
specification is testable, plans the work, builds each piece in its own git worktree, runs
the checks, repairs what fails, and brings the result back for your decision.

It works beside Claude Code and Codex and drives them. It does not replace them.

**[Try it](#try-it)** · [Start contributing](#start-contributing) ·
[Read the paper](https://the-vibey-project.github.io/vibey/main/paper/) ·
[Ask a question](https://github.com/the-vibey-project/vibey/discussions/categories/q-a)

## How does it work?

You say what you want from the session you already use, or from the command line. vibey
takes it through six phases, and the ones in bold talk to you:

**① Design** → ② Build ⇄ **③ Review** → then, only if you opt in, **④ Deploy design** →
⑤ Deploy execute → **⑥ Deploy review**

An optional visual-design stage can sit between design and build. Declining deployment
is a successful finish, not a failure. Build and deploy-execute run unattended. Finished
work lands on an integration branch; vibey does not merge it into your main branch.

## Why trust it with your repository?

**Nothing is built until "done" is written down.** The design interview ends in a
specification with testable acceptance criteria, and you accept it before any code is
written. Each work item is then judged by the commands that verify it, not by an agent
saying it is finished, and the checks run again once the pieces are integrated.
<br>Evidence: [phase protocols](https://github.com/the-vibey-project/vibey/blob/develop/docs/plans/phase-protocols.md)
· [the verify step](https://github.com/the-vibey-project/vibey/blob/develop/src/vibey/application/engine/services/build_verify_handler.py)

**Nothing is lost when an agent dies or runs dry.** Work lives in a durable queue and a
PostgreSQL ledger, never inside one vendor's chat session. When an engine runs out of
credits, the next one is seeded only after a no-loss gate confirms that no open
question, decision, assumption or finding was dropped. That gate is deterministic code
with no model call. A chaos test abandons worker claims at random mid-job and passes
only if no job is lost or committed twice.
<br>Evidence: [ADR-0004](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0004-no-loss-gate-on-handoff.md)
· [the gate's tests](https://github.com/the-vibey-project/vibey/blob/develop/tests/domain/test_noloss.py)
· [the chaos test](https://github.com/the-vibey-project/vibey/blob/develop/tests/infrastructure/db/test_chaos.py)
· [case study: how vibey survives a crashed agent](https://github.com/the-vibey-project/vibey/blob/develop/docs/case-studies/how-vibey-survives-a-crashed-agent.md)
· [paper: the no-loss handoff gate](https://the-vibey-project.github.io/vibey/main/paper/#the-no-loss-handoff-gate)

**The record cannot be quietly rewritten.** Database triggers refuse every update,
delete and truncate of the ledger, even by its owner, and the application connects as a
role that can only read and append. A SHA-256 hash chain, derived over every event, lets
an exported ledger be checked link by link.
<br>Evidence: [ADR-0055](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0055-the-ledger-is-append-only-by-the-database.md)
· [the chain's tests](https://github.com/the-vibey-project/vibey/blob/develop/tests/domain/test_ledger_chain.py)
· [paper: the ledger invariant](https://the-vibey-project.github.io/vibey/main/paper/#the-ledger-invariant)

**A person approves what cannot be undone.** A question for you parks the job and frees
the worker; nothing sits waiting on a terminal. Deployment needs your explicit consent,
recorded in the ledger. The Azure stage set signs in with workload identity (OIDC),
creates no client secrets, and treats any new role assignment as a human gate.
<br>Evidence: [ADR-0009](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0009-human-gates-are-parked-jobs.md)
· [ADR-0014](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0014-optional-visual-design-and-deployment-opt-in.md)
· [ADR-0013's safety model](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0013-deployment-is-a-three-phase-stage-set.md#safety-model)

**It can run on your own machine.** The default engine is the Claude Code CLI, which sends
code to a cloud model. Switch on the local engine, GPT-OSS 20B served by Ollama, and every
model call can stay on your hardware; vibey then tries it before any paid engine. There is
no cloud control plane to trust with your working tree either way.
<br>Evidence: [ADR-0107](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0107-claude-code-cli-is-the-default-engine.md)
· [ADR-0038](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0038-local-engines-are-preferred-first.md)
· [run agents on your own hardware](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/run-agents-on-your-own-hardware.md)

**Its gates are checks, not promises.** Every architectural layer except the terminal
interface holds a 100% branch-coverage floor as its own CI gate. Every commit carries a
provenance trailer that CI verifies. Releases reach PyPI through trusted publishing, so no upload token is
stored anywhere. Each engine process starts from an allow-listed environment, so the
database DSN and other services' secrets never reach it.
<br>Evidence: [ADR-0023](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0023-four-layers-four-floors.md)
· [ADR-0028](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0028-vibey-gh-owns-release-and-provenance.md)
· [the release workflow](https://github.com/the-vibey-project/vibey/blob/develop/.github/workflows/vibey-engine.yml)
· [paper: what an engine may see](https://the-vibey-project.github.io/vibey/main/paper/#what-an-engine-may-see)

## Who is vibey for?

Six kinds of reader, in this order, set down as
[sub-doctrine 2.c](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0087-the-six-audiences-in-order.md).
A later audience adds to what an earlier one has and never displaces it.

1. **Open-source developers** who already use Claude Code, Codex or a local model, and might
   then help build vibey. Start at [Start contributing](#start-contributing).
2. **Freelancers and freelance clients**, who need fixed-scope delivery and can
   [cap what agents spend](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/cap-agent-spending.md).
3. **Universities and academia**, who can study and cite the design: the
   [paper](https://the-vibey-project.github.io/vibey/main/paper/) and
   [how to cite it](#how-do-i-cite-vibey).
4. **Governments, with their militaries**, who can
   [keep a record that cannot be quietly rewritten](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/keep-a-tamper-evident-record.md)
   and check [what an assessor will ask](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/take-vibey-into-a-regulated-environment.md).
   The [government demo](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/demos/government.md) walks it through.
   It is not a certification.
5. **Non-profits** and other small mission-driven teams, who can
   [run agents on their own hardware](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/run-agents-on-your-own-hardware.md).
   The [non-profit demo](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/demos/non-profit.md)
   walks it through, and says where it stops.
6. **Industry teams**: see [Can a team run it?](#can-a-team-run-it)

## Try it

You need macOS or Linux, and a coding engine: by default the Claude Code CLI, installed and
logged in. One command sets up the rest, including PostgreSQL and a local model
([what it installs, and how to skip parts](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/install.md)):

```bash
curl -fsSL https://raw.githubusercontent.com/the-vibey-project/vibey/main/scripts/install.sh | sh -s -- --full
```

Then connect the session you already work in:

```bash
vibey hub start                               # the local service your session talks to
vibey connect --client claude_code --yes      # or codex, cursor, vscode, gemini_cli, claude_desktop
```

Set [`projects_root`](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/say-it-in-one-sentence.md) once, so vibey knows where new
projects go. Then ask: *use vibey to build me a mobile app for ordering pizza online.*

Spend is uncapped until you set a cap, so set one: `vibey new --max-cycle-dollars 5` does it
for a project you start from the terminal.
[Say it in one sentence](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/say-it-in-one-sentence.md) shows every step, and the
[README](https://github.com/the-vibey-project/vibey#limits) lists what vibey does not do yet.

## Start contributing

A first pull request should take an afternoon, not a week. Here is the shortest path.

1. **Say hello.** Ask anything in
   [Discussions](https://github.com/the-vibey-project/vibey/discussions/categories/q-a),
   or join the [Discord](https://discord.gg/Qvu8aYnVS). "Where should I start?" is a
   good first message.
2. **Pick something small.** Look for
   [good first issue](https://github.com/the-vibey-project/vibey/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
   and [help wanted](https://github.com/the-vibey-project/vibey/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22).
   If both lists are empty, the documentation is always open: anything unclear there
   counts as a bug.
3. **Set up.** Fork the repository, then clone your fork. The default test suite needs
   PostgreSQL but no paid accounts and no engine binaries.

   ```bash
   git clone https://github.com/<you>/vibey.git && cd vibey
   uv run --extra dev vibey-gh setup
   ```

   [Your first hour](https://github.com/the-vibey-project/vibey/blob/develop/CONTRIBUTING.md#your-first-hour)
   walks it command by command.

4. **Open a pull request against `develop`.** Use a
   [Conventional Commits](https://www.conventionalcommits.org/) subject; the hook adds the
   provenance trailer for you. The gates do the reviewing, so run them before you push.

[CONTRIBUTING.md](https://github.com/the-vibey-project/vibey/blob/develop/CONTRIBUTING.md)
has every command and gate. Working with a coding agent? Point it at
[AGENTS.md](https://github.com/the-vibey-project/vibey/blob/develop/AGENTS.md).

## Read deeper

- **The research paper**, *Ledger-Mediated Orchestration: Vendor-Independent Autonomous
  Software Delivery over a Pool of Coding Agents*:
  [HTML](https://the-vibey-project.github.io/vibey/main/paper/) ·
  [PDF](https://the-vibey-project.github.io/vibey/main/paper.pdf)
- **The book**, every page of the documentation in reading order:
  [PDF](https://the-vibey-project.github.io/vibey/main/book.pdf) ·
  [EPUB](https://the-vibey-project.github.io/vibey/main/book.epub) ·
  [print HTML](https://the-vibey-project.github.io/vibey/main/book-print.html)
- **The documentation site**: [the-vibey-project.github.io/vibey](https://the-vibey-project.github.io/vibey/main/)
- **The decision records**, why each hard call was made:
  [docs/architecture/decisions](https://github.com/the-vibey-project/vibey/tree/develop/docs/architecture/decisions)

## What ships in the packages

One install, `vibey-engine`, carries the engine and every tool. The source is one repository
and one Python package.

| Component | Source | What it does |
| --- | --- | --- |
| vibey | [`src/vibey`](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey) | The six-phase machine, queue, ledger, hub, CLI and terminal interface |
| `claudeloop` | [`src/vibey/domain/claudeloop`](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey/domain/claudeloop) | Runs Claude Code sessions; the default engine |
| `codexloop` | [`src/vibey/domain/codexloop`](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey/domain/codexloop) | The same design on OpenAI Codex |
| `gptossloop`, `qwenloop` | [`src/vibey/domain/qwenloop`](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey/domain/qwenloop) | The same design on a local model, GPT-OSS 20B or Qwen; both opt-in |
| `vibey-gh` | [`docs/gh`](https://github.com/the-vibey-project/vibey/tree/develop/docs/gh) | Provenance, exact-head checks, merge train, promotion and release |
| `vibey-skills` | [`plugins`](https://github.com/the-vibey-project/vibey/tree/develop/plugins) | A Claude Code plugin marketplace of evidence-grounded skills |
| `vibey-bootstrap` | [`docs/bootstrap`](https://github.com/the-vibey-project/vibey/tree/develop/docs/bootstrap) | Optional Azure, telemetry, configuration and messaging foundations |

## Questions people ask

### Is vibey an AI coding agent?

It is the engineer around one. The coding agents write the code; vibey owns the spec
interview, the plan, the checks, the repairs, the handoffs between engines, the review and
the record of what happened.

### Does vibey replace Claude Code or Codex?

No. Your session directs vibey, and vibey builds with the Claude Code CLI or Codex. It adds
what a single session does not have: a durable queue, a shared ledger, gates that wait for
you, budget caps and rotation between engines.

### Does my code leave my machine?

With the defaults, yes: the default engine is Claude Code, which sends code to a cloud model.
To keep every model call on your machine, switch the local engine on and allow only it:

```bash
VIBEY_FEATURE_GPTOSSLOOP=1 vibey worker --provider gptossloop --engines gptossloop
```

That is not the same as no network: design research still searches the web. The local model
needs a machine with 24 GB of memory
([system requirements](https://github.com/the-vibey-project/vibey/blob/develop/docs/reference/system-requirements.md)).

### Which coding agents and editors does it work with?

You can direct it from Claude Code, Claude Desktop, Codex, Cursor, VS Code or Gemini CLI over
MCP, and from Zed and other Agent Client Protocol editors
([every client](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/drive-from-an-llm.md)). It builds with Claude Code by default,
or with OpenAI Codex, or with a local model on Ollama that you switch on.

### Can a team run it?

Yes. Several workers can claim jobs at once against one PostgreSQL ledger, and a
Kubernetes operator runs projects as a `VibeyProject` resource with Helm and KEDA
autoscaling. The
[Kubernetes guide](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/kubernetes.md)
and [ADR-0025](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0025-kubernetes-operator-crd-keda.md)
cover it.

### What does it cost?

The software is MIT-licensed and free. Local turns cost nothing per token. Paid engines
bill your own vendor account, and each project can carry dollar and turn caps summed from
the ledger: a cap that trips parks the work and tells you the command to grant more. There is
no cap until you set one.

### Why PostgreSQL and not SQLite?

Several worker processes claim jobs at the same time, which needs row-level locking,
and the ledger is guarded by database roles the application cannot step outside.
SQLite has neither. The reasoning is in
[ADR-0002](https://github.com/the-vibey-project/vibey/blob/develop/docs/architecture/decisions/0002-postgres-not-sqlite.md).

### How do I cite vibey?

Use GitHub's "Cite this repository" on [vibey](https://github.com/the-vibey-project/vibey),
which reads [CITATION.cff](https://github.com/the-vibey-project/vibey/blob/develop/CITATION.cff).
Cite the paper for the design and the repository for the software.

### Where do I report a security issue?

Privately, through **Security → Report a vulnerability** on the affected repository.
Never in a public issue. The details are in
[SECURITY.md](https://github.com/the-vibey-project/vibey/blob/develop/SECURITY.md).

### Who maintains vibey, and can I hire the maintainer?

vibey is maintained by Adam Matthew Steinberger, an independent AI platform engineer in
Greenville, South Carolina, working US-remote. Separately from the project, Adam takes
fixed-scope contract work in the same territory: AI codebase and security reviews, RAG
chatbots, LLM cost and policy gateways, Okta and Entra ID governance, and SOC 2 and
OWASP LLM Top 10 readiness for AI features.

Each engagement starts with a [written intake](https://github.com/adammatthewsteinberger/resume/blob/develop/freelance/intake.md)
rather than a discovery call, and a fixed scope and acceptance checklist are agreed in
writing before work begins. The offers, and the work behind each one, are in
[SERVICES.md](https://github.com/adammatthewsteinberger/resume/blob/develop/SERVICES.md).
Paid work never buys a place in the project's roadmap or review queue: contributions are
reviewed by the same gates whoever sends them.

---

MIT-licensed. Built in the open and maintained by
[Adam Matthew Steinberger](https://vibewithadam.matthewsteinberger.com/)
([résumé](https://github.com/adammatthewsteinberger/resume#readme) ·
[contract work](https://github.com/adammatthewsteinberger/resume/blob/develop/SERVICES.md)).
