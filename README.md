<div align="center">

# repo-audit

> **Maintenance mode.** This project is stable and receives security fixes. New features aren't planned, but issues and pull requests are still welcome.

Audit a repo against its own code, or get it ready to open-source.

[![GitHub stars](https://img.shields.io/github/stars/conorbronsdon/repo-audit?style=social)](https://github.com/conorbronsdon/repo-audit/stargazers)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=flat-square)](LICENSE)
[![X](https://img.shields.io/badge/X-@ConorBronsdon-black?style=flat-square&logo=x)](https://x.com/ConorBronsdon)

<img src="docs/demo.gif" alt="repo-audit reading its own worked example: the bottom line, a P1 finding where a stated guarantee has no mechanism behind it, and the checks that came back clean" width="800">

<sub>Recorded from <a href="docs/demo.tape">docs/demo.tape</a> with <a href="https://github.com/charmbracelet/vhs">vhs</a> — re-render it when the output changes.</sub>

</div>

---

An agent skill ([`SKILL.md`](SKILL.md)) with two modes.

| Mode | Question | What it does |
|---|---|---|
| **Audit** | Is everything this repo claims about itself true? | Reads your source, tests, hooks, and CI **before** your README, then reports `P1`/`P2`/`P3` findings with the evidence it checked and what it could not verify. |
| **Launch** | What stands between this and a release people can adopt? | Audits first, proposes a plan, and on approval writes the README and supporting files your chosen checklist packs call for. |

It runs in [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Codex, or any [agentskills.io](https://agentskills.io)-compatible agent that reads a skill directory. No dependencies, nothing to run in CI.

## The check that does most of the work

Most documentation tools grade prose. This one asks whether your claims are true, and one gate does most of the work:

> For every claim that something is **prevented, blocked, refused, or guaranteed**, find the mechanism.

| Backed by | Verdict |
|---|---|
| A hook, CI job, test, or validator that fails closed | **Enforced** — the claim stands |
| A warning that prints but does not block | **Advisory** — reword it |
| A sentence telling an agent not to do it | **Guidance** — not enforcement |
| A real mechanism whose trigger you could not observe | **Conditional** — filed, with the condition in the body |
| Nothing | **Unsupported** — `P1` |

From the first repo this ran against: a memory tool whose README said *"the dream commands refuse to push."* The mechanism was an instruction to a model in a markdown file, plus an install-time warning that printed and continued. No hook, no CI. On a tool whose whole pitch is keeping private data local, a reader could reasonably believe pushing was impossible when it was one command away.

It checks **scope** too, not just existence. A guard that scans one directory does not back a claim about the whole build. It catches the inverse case as well: a mechanism that still exists but no longer runs. Those rot quietly, because a step that never executes never fails.

## Checklist packs

Packs are opt-in, because an audit that files findings you will never act on teaches you to ignore the report. A private internal tool does not need community health files.

| Pack | Apply when |
|---|---|
| [Core](checklists/core.md) | Always — license, description, line endings, hygiene |
| [Open source](checklists/open-source.md) | Going public: contribution path, security policy, conduct, issue forms |
| [Release](checklists/release.md) | Shipping versioned artifacts — tags, packages, binaries |
| [Agent readiness](checklists/agent-readiness.md) | Agents will work here, or the repo ships skills |
| [Distribution](checklists/distribution.md) | Anyone is meant to find it |
| [Safety gates](checklists/safety-gates.md) | **Mandatory before any public flip** |

A checklist your repo already ships outranks all of these. Repo-local expectations beat received best practice.

[`checklists/modules/`](checklists/modules/) adds six narrower packs picked by the repo's shape rather than your intent — each names the trigger that makes it apply, and gets offered rather than applied. [Self-proof](checklists/modules/self-proof.md) when the product is a judgment *and* the repo is made of the thing it judges, so it can run on itself. [MCP server](checklists/modules/mcp-server.md) when the repo ships one, starting with whether the config block in the README resolves at all. [Single source of truth](checklists/modules/ssot.md) when a number is written in more than one file. [Pinned knowledge](checklists/modules/pinned-knowledge.md) when the repo restates someone else's spec. [Live data](checklists/modules/live-data.md) when a published number comes from a scheduled job, and the page cannot tell a successful fetch from recent data. [Evidence grading](checklists/modules/evidence-grading.md) when the repo itself ships a grader.

With no interactive caller (a subagent, a scheduled run), the modules whose triggers are objectively met are applied anyway, listed with the trigger observed, and each finding is tagged with the module that produced it, so you can discount a module's whole output in one read.

## README templates

Launch mode picks by product shape, because a CLI README and a game README should not look alike.

[`cli`](templates/readme/cli.md) · [`library`](templates/readme/library.md) · [`service`](templates/readme/service.md) · [`agent-skill`](templates/readme/agent-skill.md) · [`app` / `game-or-narrative`](templates/readme/app.md)

They are skeletons, filled from your code. A section that cannot be filled from evidence gets deleted rather than padded.

[`templates/`](templates/) also carries `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, a PR template and issue forms under `github/`, and a `gitattributes`. The last two are stored without the leading dot; they go into your repo as `.github/` and `.gitattributes`.

## What you get

```
## Repo Audit — <repo>

**Bottom line:** could a stranger clone this and use it?

**Audited at:** <sha>, <branch>, fetched yes
**Product shape:** cli
**Packs applied:** core, open-source, safety-gates
**Evidence checked:** the exact files, help output, tests, and configs read
**Coverage limits:** what could not be verified, and why

### Verified clean
- `path:line` What was checked and passed

### P1
- `path:line` Finding.
  Why it matters: ...
  Required change: ...

### P2
### P3

### Known / in-flight
- Already fixed on open PR #<n>, verified against the diff. Excluded from the counts.

### Required verification
Commands that would settle each unverified claim.
```

**Coverage limits can never be omitted.** An empty section is itself a claim — that everything was checked — so it has to be made deliberately.

Two real reports are checked in:

- [`examples/repo-audit-self-audit.md`](examples/repo-audit-self-audit.md): this skill run against this repository at commit `38f10d3`, unedited, including the findings against itself. Several of those findings were fixed in the same pull request that added the file; the report is not edited to match, so it describes that commit, not the current tree.
- [`examples/agent-memory-kit-audit.md`](examples/agent-memory-kit-audit.md): the first public repo it audited, and the source of the demo above.

## Install

Install the whole directory. `SKILL.md` alone is not enough — launch mode reads `checklists/` and `templates/` from disk beside it.

```bash
# Claude Code (project)
mkdir -p .claude/skills/repo-audit && curl -fsSL \
  https://github.com/conorbronsdon/repo-audit/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=1 -C .claude/skills/repo-audit

# Codex
mkdir -p .agents/skills/repo-audit && curl -fsSL \
  https://github.com/conorbronsdon/repo-audit/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=1 -C .agents/skills/repo-audit
```

For a global install, replace the directory in both the `mkdir -p` and the `-C` argument with `~/.claude/skills/repo-audit` (Claude Code) or `~/.agents/skills/repo-audit` (Codex). Use `git clone` instead of the tarball if you want history.

If you install `SKILL.md` on its own anyway, the skill fetches each missing checklist and template from `raw.githubusercontent.com` at the moment it needs one, and reports the ones it could not fetch under Coverage limits rather than proceeding as if they said nothing.

### Codex plugin manifest

The repository root also carries a Codex plugin manifest, [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json), and `skills/repo-audit/SKILL.md` is a short adapter that points Codex at the root `SKILL.md` and its `checklists/` and `templates/`. Codex installs plugins from a marketplace, and this repo does not ship a marketplace file, so the skill install above is the supported route. If you list the plugin in your own marketplace, keep the whole repository; the adapter does not work alone.

Run the skill against your target repository, not the plugin installation directory. Installing the plugin does not install external tools or authorize changes to your files.

## First use

```
Audit this repo with repo-audit — I'm about to make it public.
```

```
Use repo-audit to prepare this for open source. It's a CLI.
```

Audit mode reports and stops. Launch mode shows you a plan and waits. Both are instructed not to edit, commit, or push until you say so, and never to flip a repository public. Those are instructions to your agent, not a block: your agent's permission settings are what enforce them (see [`SECURITY.md`](SECURITY.md)).

## What it does not do

- **Grade your prose.** Pair it with [`avoid-ai-writing`](https://github.com/conorbronsdon/avoid-ai-writing); this skill will not grow a second hype-word list.
- **Review a diff.** It audits repositories, not changes.
- **Run your tests.** It reads what your gates check; it does not execute them.
- **Score you out of 100.** A number invites arguing with the number instead of the finding.

The skill's [Toolbox](SKILL.md#toolbox) section names the tool for each gap it deliberately leaves: demo GIFs, SSOT drift, benchmark credibility, skill authoring.

## Design notes

Four guards exist because each failure happened in practice:

- **Step 0 fetches before reading.** An audit of a stale checkout invents findings that were fixed weeks ago and states them with confidence. It also checks open pull requests before calling anything missing.
- **Uncommitted work never offsets a finding.** A concurrent session fixed half a P1 in the working tree while an audit was running. Working-tree changes are invisible to a clone and gone on the next checkout, so they are reported separately and never subtracted. `git status` gets re-checked at the end of the audit, not only at the start.
- **The product-shape exception.** The language gates assume a developer tool and misfire on games and consumer apps, where evocative prose is correct. Filing that finding costs the reader's trust in every other finding.
- **Launch mode proposes before it writes.** Generating a dozen boilerplate files unasked is how a repo ends up with an unstaffed code of conduct pointing at an unattended inbox.

## Credit

The audit structure adapts [`readme-audit`](https://github.com/nnennandukwe/skills/tree/main/skills/readme-audit) and [`dx-audit`](https://github.com/nnennandukwe/skills/tree/main/skills/dx-audit) by [Nnenna Ndukwe](https://github.com/nnennandukwe), used under Apache-2.0: a severity taxonomy without numeric scores, the mandatory *Evidence checked* and *Coverage limits* sections, reading sources before the README, the enforcement-versus-guidance gate, and repo-local expectations outranking generic best practice. Her rule that a report must say what it could not verify, and that an empty coverage section is itself a claim, is the part that changed how this one works.

## About

Built by [Conor Bronsdon](https://conorbronsdon.com/?utm_source=github&utm_medium=referral&utm_campaign=repo-readme&utm_content=repo-audit). I host the [Chain of Thought](https://chainofthought.show/?utm_source=github&utm_medium=referral&utm_campaign=repo-readme&utm_content=repo-audit) podcast on AI infrastructure and developer tools. More tools: [ai-tools-for-creators](https://github.com/conorbronsdon/ai-tools-for-creators).

---

## Disclaimer

*This is an independent personal project, not affiliated with, sponsored by, or endorsed by any company. All views expressed are my own.*

## License

Apache-2.0 (see [`LICENSE`](LICENSE)), matching the upstream this adapts. If you redistribute a derivative, §4(d) asks you to carry [`NOTICE`](NOTICE) with it.

The adapted material described under [Credit](#credit) is recorded in [`NOTICE`](NOTICE). It is used under Apache-2.0, the same license this repo carries, so [`LICENSE`](LICENSE) is the copy.
