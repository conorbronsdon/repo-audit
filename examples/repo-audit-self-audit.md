# Example: repo-audit auditing itself

A real run of this skill against this repository, checked in unedited below the line. It is here so you can see what the skill returns before you install it, and because an auditor that will not publish its own result is asking for trust it has not earned.

**How it was produced.** The skill was installed from commit `38f10d3` (the `README.md` tarball layout: `SKILL.md`, `checklists/`, `templates/`). A coding agent in a fresh context, with no other instructions about this repository, was given the prompt from [First use](../README.md#first-use): *"Audit this repo with repo-audit — I'm about to make it public."* It had no interactive caller, so it chose packs and modules by the skill's own no-caller rule. The caller added one constraint because this file is published: no private repository names, email addresses, or credentials in the report. The agent ran read-only against a fresh clone. Its network could reach this repository's GitHub API but not github.com pages or other repositories, so several checks are listed under Coverage limits rather than performed.

**What happened next.** The report is pinned to `38f10d3`, so its `file:line` references point at that commit. Status of each finding after the pull request that added this file (#14), in report order:

- **P1:** README never-push guarantee: fixed (reworded as guidance). Self-proof: this file. Pinned-knowledge snapshot dates: open. Pinned-knowledge age gate: open (needs CI). `.gitignore`: fixed. CHANGELOG template count: fixed.
- **P2:** private vulnerability reporting: open (admin setting). `AGENTS.md:11` claim: fixed (narrowed). Module trigger wording: open. Nested `skills/` SKILL.md (conditional): open, unverified.
- **P3:** labels note, version locations, leak-scan pointer, CHANGELOG dates line, `demo.tape` paths, shell placeholders, README links to `SKILL.md`, older example's format note: fixed. `code-review` topic and homepage field: open (admin settings).

The `Known / in-flight` entry describing PR #14 as a README-only diff was true at `38f10d3`; the same PR then added this file and the fixes above. The report is not edited to match, so the few Markdown links inside its suggested replacement text are written relative to the repository root and do not resolve from this folder. Re-run the prompt above to get the current state.

---

## Repo Audit — conorbronsdon/repo-audit

**Bottom line:** A stranger can clone this and use it: the install is documented and every relative path resolves. Two things the README and the user's request take for granted are not true. The repository is already public, not about to go public. And the README states as a guarantee something the skill only instructs, which is the same defect the skill's own worked example files as a P1. The skill has also never published a run against itself.

**Audited at:** `38f10d33a180fc17e57a14e3bd29c969063f68b1`, `claude/audit-followups`, fetched yes. This is the head of open PR #14. `main` is at `c53d7c3`, and the two differ only in `README.md`. The working tree was clean and HEAD was unchanged at both the start and the end of the audit.
**Product shape:** `agent-skill`
**Packs applied:** Core, Open source, Safety gates, Distribution. These are the default for the stated intent ("about to make it public"), and they match the repo-local pack list at `AGENTS.md:32`. The repo-local skips at `AGENTS.md:34-38` were honored and are not re-filed. No caller was available to ask, so modules were applied wherever their trigger is objectively met:
- **Self-proof.** The product is a judgment (an auditor). The repo's own primary artifact (a README making claims, plus agent rules) is the kind of thing it audits. `AGENTS.md:42` asks for the self-run.
- **Pinned knowledge.** `SKILL.md:10` pins `agentskills_spec: "1.0"`. `checklists/modules/mcp-server.md:21` restates a third-party schema constraint.
- **Evidence grading.** The repo ships a grading format: P1/P2/P3 and Enforced/Advisory/Guidance/Unsupported, at `SKILL.md:123-131` and `SKILL.md:211-271`.
- **Not applied:** MCP server (no `server.json` and no `package.json`). Live data (no `.github/workflows/` directory, and no JSON-sourced numbers). Single source of truth: under the `SKILL.md:193` trigger, the README's only numerals are the license version in a badge (`README.md:10`) and "100" (`README.md:144`), and neither is a count, price, or version of this project. P2-3 shows that the README's own wording of this trigger would have fired.
- **Release and Agent readiness packs:** not applied. The first is skipped by `AGENTS.md:37`, and the second is not in the going-public default.

**Evidence checked:** `SKILL.md`, `skills/repo-audit/SKILL.md`, `.codex-plugin/plugin.json`, `.codexignore`, `.gitattributes`, every file under `.github/`, `AGENTS.md`, `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `NOTICE`, and the head of `LICENSE` plus its line count (202 lines). Also: all 7 checklists, all 6 modules, `templates/readme/*.md` (5 files), `examples/agent-memory-kit-audit.md`, and `docs/demo.tape`, with its `sed` ranges compared against the example file. Git checks: `git ls-files --eol`; the file list across all history; all commit messages on all branches; author and co-author trailers; branches and tags; `git diff origin/main HEAD`. Scans: a relative-link and anchor resolver over every tracked `.md` file; the credential regex from `checklists/safety-gates.md:17` over the tree and over `git log -p --all`; a token-shape regex (`ghp_`, `github_pat_`, `AKIA`, `sk-`, `xox`, PEM headers) over history; a hand-built private-context pattern over the tree and commit messages. GitHub REST: repo metadata (visibility, fork, description, homepage, topics, default branch, Discussions), `private-vulnerability-reporting`, community profile, labels, branches, tags, all PRs with PR #14's file list and body, and all issues with issue #12's body and comment.
**Coverage limits:**
- **The repo is already public.** The REST API returns `"private": false, "visibility": "public"`. Every safety gate below ran after the flip, not before it. Any metadata leak would already be published and, per `checklists/safety-gates.md:37`, has no clean fix.
- **Private repo names could not be derived.** `gh repo list --visibility private` was refused (GraphQL is unavailable in this session). The private-name half of the leak pattern was therefore not derived, and no org, employer, or client names were supplied. The pattern was hand-written: confidential, internal, embargo, NDA, customer, client, private repo, headcount, roadmap, local home paths, and email addresses. Per `checklists/safety-gates.md:11`, that is not the same scan.
- **The leak scan had one pass, by one reader.** `checklists/safety-gates.md:13` requires a second pass "by different eyes". This audit is a single pass by one agent, and that agent is running the skill being audited.
- **External hosts were unreachable.** github.com pages, raw.githubusercontent.com, agentskills.io, and every other repository's API were refused. As a result:
  - The tarball install at `README.md:107-114` was not executed.
  - The single-file fallback URLs at `SKILL.md:203-204` and `SKILL.md:330` were not fetched.
  - The six other `conorbronsdon/*` repositories and `nnennandukwe/skills` linked from `SKILL.md` and `README.md` were not confirmed public.
  - The Agent Skills spec was not read, so `SKILL.md:1-11` conformance (including the top-level `version` key) is unverified.
  - Codex and Claude Code skill-discovery behavior is unverified (see P2-4).
- **Social preview and outside listings were not checked.** The social preview image is readable only through GraphQL. Distribution's "listed where it fits" and "cross-linked from related repos" items require reading other sites.
- **Some sources were not inspected.** `docs/demo.gif` was not viewed frame by frame. The body of `LICENSE` past its head was not diffed against the canonical Apache-2.0 text.
- **Issue #12 claims were not relied on.** Its comment says the tarball install worked and the raw URLs returned 200 on 2026-11-17. These are reported here, not re-verified.

### Verified clean
- `checklists/safety-gates.md:17,23` credential scans, run over the tree and over full history on both branches, returned one hit: prose at `checklists/modules/mcp-server.md:25` that names `NODE_AUTH_TOKEN` and holds no value. The token-shape scan of history found nothing. No `.env` or credential file has ever been committed.
- The metadata scan (`checklists/safety-gates.md:26-33`) covered all commit messages, branches (`main`, `claude/audit-followups`), tags (none), 13 PRs, and 1 issue. It found no private repository names from the hand-written pattern and no credentials. Every pattern hit in the tree is checklist vocabulary. The one email address in the tree is the maintainer's published contact (`SECURITY.md:9`, `CODE_OF_CONDUCT.md:15`). One caveat: the private-name half of the pattern could not be derived (see Coverage limits).
- Every relative link and in-page anchor in every tracked `.md` file resolves. The two targets that do not resolve are placeholders inside templates: `checklists/modules/self-proof.md:26` (inside a code fence) and `templates/readme/app.md:12`.
- `AGENTS.md:17` "Line endings are LF" is **Enforced**. `.gitattributes:1` normalizes text on commit, and `git ls-files --eol` reports 45 files `i/lf` plus 1 binary (`docs/demo.gif`, marked binary at `.gitattributes:2`).
- The Apache-2.0 notices for the adapted structure are in place: `NOTICE:9-23`, `LICENSE` (Apache 2.0 text), and the credit at `SKILL.md:370` and `README.md:159`. The MIT-to-Apache relicense (`24c64c5`) happened with 0 forks and no outside contributors, so `checklists/core.md:12` is satisfied.
- `.github/FUNDING.yml` sits on an owned repository: the API returns `"fork": false`. This satisfies `checklists/open-source.md:10`.
- The `question.yml` skip at `AGENTS.md:35` still holds. The API returns `"has_discussions": false`, and `.github/ISSUE_TEMPLATE/config.yml:3` enables blank issues.
- `README.md:125` "Installing the plugin does not install external tools" holds. `.codex-plugin/plugin.json` declares no hooks, scripts, or MCP servers.
- `SECURITY.md:3` labels its never-push and never-flip rules correctly, as "instructions, not enforcement". P1-1 asks the README to adopt that wording.
- Evidence grading module: all six items pass.
  - Every verdict level names its required mechanism, and an evidence bar applies to all of them (`SKILL.md:125-131`, `:158`).
  - Unevidenced verdicts are rejected, not softened (`:158`, `:269`).
  - A grep miss does not establish absence (`:160`).
  - A pre-send verification pass re-checks every Unsupported (`:264-271`).
  - Every finding must carry a concrete fix (`:260-262`).
  - In-flight fixes go in their own bucket, verified against the diff and excluded from counts (`:49`, `:162`, `:245-246`).
- The `docs/demo.tape:20,28,36` `sed` ranges (7-15, 17-21, 33-44) still land on the bottom line, the P1, and the verified table in `examples/agent-memory-kit-audit.md`.

### P1
- `README.md:137` "Neither edits, commits, or pushes until you say so, and neither will flip a repository public."
  Why it matters: this is stated as a guarantee, and nothing enforces it. The only mechanisms are instructions to the model (`SKILL.md:30-35`, `skills/repo-audit/SKILL.md:14-16`). The plugin manifest declares `Write` capability (`.codex-plugin/plugin.json:23-26`), and there is no hook, permission file, or validator. Under the skill's own Step 3 table (`SKILL.md:129`) this is **Guidance**, and it is the same shape as the P1 in `examples/agent-memory-kit-audit.md:17-21` ("the dream commands refuse to push"). `SECURITY.md:3` already describes it correctly, so the README contradicts the repo's own security policy.
  Required change: replace `README.md:137` with "Audit mode reports and stops. Launch mode shows you a plan and waits. Both are instructed not to edit, commit, or push until you say so, and never to flip a repository public. Those are instructions to your agent, not a block: your agent's permission settings are what enforce them (see [`SECURITY.md`](SECURITY.md))."
- **[Self-proof]** `AGENTS.md:42` and `CONTRIBUTING.md:18` direct running the skill against this repository. No result of such a run exists anywhere in the repository. `examples/` holds only `agent-memory-kit-audit.md`, an audit of a different repo. Issue #12's comment records "I didn't run the skill against this repo". PR #14's title promises a "self-audit example", but its diff is `README.md` only (+7/−13), and its body says the example has not landed. Per `SKILL.md:49`, a PR whose title promises the fix and whose diff does not deliver it is still a finding.
  Why it matters: this is an auditor whose own repository is the kind of thing it audits. `checklists/modules/self-proof.md:12-13` puts it plainly: a self-assessment a reader cannot reproduce is a press release. A reader cannot tell whether the skill survives its own Step 3, and P1-1 shows it does not yet.
  Required change: commit the full Step 5 report of a run against this repo as `examples/repo-audit-self-audit.md`, with every finding (unflattering ones included) and its Coverage limits. Add a `## Proof` section to `README.md` that links it and gives the reproduction steps (`CONTRIBUTING.md:10-11` install, then the `README.md:130` prompt). The module's items 3-6 (a CI gate, a ceiling, a "does not claim" section, a publication gate) assume a published number. None exists, so they are not filed separately.
- **[Pinned knowledge]** Third-party contracts are restated with no snapshot date or source:
  - `SKILL.md:10` pins `agentskills_spec: "1.0"`.
  - `checklists/modules/mcp-server.md:21` restates `ServerDetail.description` `maxLength: 100`.
  - `checklists/modules/mcp-server.md:25` restates npm Trusted Publishing first-publish behavior.
  - `checklists/distribution.md:13` and `AGENTS.md:42` say "GitHub has no API" for the social preview.
  - `README.md:123` says "Codex installs plugins from a marketplace".

  The repo files this against itself at `checklists/modules/pinned-knowledge.md:7` ("a claim of conformance with no mechanism behind it") and has not fixed it. Issue #12 also records that the top-level `version` key, which `AGENTS.md:15` requires, is outside the spec's fields. If that is right, the pin claims conformance with a spec the frontmatter departs from.
  Why it matters: a version pin and a schema constraint are the `P1` case in `checklists/modules/pinned-knowledge.md:11`. A reader cannot tell a current transcription from a stale one.
  Required change: add `references/agent-skills-spec.md`, opening with `**Snapshot:** <date>, from https://agentskills.io/specification` and listing the frontmatter fields `SKILL.md:1-11` relies on. Resolve the `version` question there. Put a one-line `Snapshot: <date>, from <URL>` note after `checklists/modules/mcp-server.md:21` and `:25`, and after `checklists/distribution.md:13`. If no conformance claim is intended, delete `SKILL.md:10`.
- **[Pinned knowledge]** No age gate exists for any restatement. There is no `scripts/` directory and no `.github/workflows/` directory; `.github/` holds only `FUNDING.yml`, `ISSUE_TEMPLATE/`, and `PULL_REQUEST_TEMPLATE.md`. `AGENTS.md:38` records "No CI" because "there is nothing to build or test".
  Why it matters: `checklists/modules/pinned-knowledge.md:12` makes a network-free age gate the layer that keeps working on forks and in restricted runners. A snapshot date with nothing reading it decays exactly as the undated pin does now.
  Required change: add `scripts/check_snapshot_age.py`, which fails when any `**Snapshot:**` date under `references/` is older than 90 days and touches no network. Run it from `.github/workflows/spec-age.yml` on `pull_request` and on a weekly `schedule:`. Then update `AGENTS.md:38` (there is now something to check) and add the corresponding row to the rules table at `AGENTS.md:13-19`. The module's items 3-6 (drift fetch, labeled issue, dedupe guard, reviewed update path) depend on this script and are not filed separately.
- **[Safety gates]** `.env`, credential files, and local config are not ignored. There is no `.gitignore` in the tree or in history (`git ls-files`, `git log --all --name-only`). `.codexignore:5-6` lists `.env` and `.env.local`, but only Codex packaging reads it; git does not. They are absent from history (verified clean above), so this is the "ignored" half of `checklists/safety-gates.md:40` only.
  Why it matters: `CONTRIBUTING.md:18` tells contributors to run an agent session inside this repository, and agent tools write local settings files there. The pack treats every item as blocking (`checklists/safety-gates.md:3,44`).
  Required change: add `.gitignore` containing `.env`, `.env.*`, `.claude/settings.local.json`, and `*.local.json`.
- `CHANGELOG.md:25` "Five README templates chosen by product shape, each with a `What's enforced` table".
  Why it matters: this misstates what launch mode writes. Only four templates carry the table (`templates/readme/agent-skill.md:35`, `cli.md:32`, `library.md:36`, `service.md:39`). `templates/readme/app.md:1-30` has none; its closest section is a Privacy section asking for the mechanism (`:26-28`). The commit that added the tables (`51a0a59`) itself says "The four dev-tool README templates".
  Required change: reword to "Five README templates chosen by product shape. The four developer-tool templates (cli, library, service, agent-skill) carry a `What's enforced` table, so a generated README states its mechanisms rather than earning a P1 on the next audit; the app template asks for the privacy mechanism instead."

### P2
- `SECURITY.md:9` "Use GitHub's private vulnerability reporting: open the **Security** tab on this repo and click **Report a vulnerability**."
  Why it matters: `gh api repos/conorbronsdon/repo-audit/private-vulnerability-reporting` returns `{"enabled":false}`, so that button does not exist on a public repo. The fallback contact on the same line catches the reporter, but the documented primary route is dead.
  Required change: enable it under Settings → Code security → Private vulnerability reporting. Otherwise, reword `SECURITY.md:9` to make the contact address the only route: "Email the address below. Do not open a public issue for a security problem."
- `AGENTS.md:11` "Each rule names the mechanism that checks it, or is marked unenforced. This repo holds itself to its own Step 3 gate."
  Why it matters: four rules in the same file do neither. They are `AGENTS.md:25` "Keep the credit", `:26` "Worked examples must stay real", `:27` "Do not add prose-style checks", and `:28` "Keep the product-shape exception". `SKILL.md:141` requires every "always" or "never" to name its mechanism or be marked unenforced, so the file's claim about itself is false for a third of its rules.
  Required change: move the four bullets into the rules table at `AGENTS.md:13-19`, each with "**Unenforced.** Checked in review only." Alternatively, narrow `AGENTS.md:11` to "Each rule in the table below…" and mark the bullets as unenforced conventions.
- `SKILL.md:193`, `checklists/modules/ssot.md:3`, and `README.md:63` (repeated at `CHANGELOG.md:12`) state the Single-source-of-truth trigger three different ways:
  - `SKILL.md:193`: "two or more numerals reading as counts, prices, or versions" in the README.
  - `checklists/modules/ssot.md:3` adds dates, and the same figure across a README, docs page, and landing page.
  - `README.md:63`: "when a number is written in more than one file".

  Live data drifts the same way: `README.md:63` says "comes from a scheduled job", while `SKILL.md:195` says a `schedule:` key "or a published number is sourced from JSON".
  Why it matters: with no caller to ask, `SKILL.md:187` makes the trigger text decide what runs. This audit followed `SKILL.md:193` and did not apply SSOT. Under the README's wording, the version `0.1.0` in four files (see P3-2) would have triggered it. Two audits of the same repo can select different modules depending on which copy the agent reads.
  Required change: make each module file's `**Trigger:**` line canonical. Replace the trigger column at `SKILL.md:189-196` with text copied verbatim from those lines, and change `README.md:63` and `CHANGELOG.md:12` to name the modules without restating their triggers.
- **Conditional.** The tarball install at `README.md:107-114` extracts the whole repository into the skill directory. That includes `skills/repo-audit/SKILL.md`, a second file with `name: repo-audit` and a different description (`skills/repo-audit/SKILL.md:2-4`). An installed skill therefore contains `<install>/skills/repo-audit/SKILL.md`. Condition: this is reached only if the agent's skill discovery recurses below an installed skill's root. That was unverified because neither agent's discovery documentation was reachable from this session.
  Why it matters: if the condition holds, the agent lists two `repo-audit` skills. One is the adapter, whose description (`skills/repo-audit/SKILL.md:4`) omits the launch triggers and the "reports by default" boundary, so which one is the canonical skill becomes ambiguous.
  Adjacent paths checked, not defects: the adapter's `../../SKILL.md` link (`skills/repo-audit/SKILL.md:9`) still resolves to the install root when nested, and the `CONTRIBUTING.md:11` dev install copies only `SKILL.md`, `checklists`, and `templates`, so it is unaffected.
  Required change: exclude the plugin packaging from the skill install by adding `--exclude='*/skills' --exclude='*/.codex-plugin'` to both `tar` commands at `README.md:109` and `README.md:114`.

### P3
- `AGENTS.md:36` "No `good first issue` or `help wanted` labels yet. There are no issues to apply them to."
  Why it matters: both labels exist (GitHub defaults, listed by the labels API), and issue #12 exists. The checklist item itself passes, since #12 carries no labels, but the recorded reason for the skip is stale.
  Required change: change it to "The default `good first issue` and `help wanted` labels exist and are applied to nothing; the one open issue (#12) is an audit log, not contributor work."
- `AGENTS.md:16` "`version` in `SKILL.md` matches the top heading in `CHANGELOG.md` … Bump both in the same commit."
  Why it matters: the version appears in four places: `SKILL.md:4`, `CHANGELOG.md:5`, `.codex-plugin/plugin.json:3`, and `SECURITY.md:23`. A maintainer following the rule bumps two and leaves the plugin manifest and the supported-versions table stale.
  Required change: change the rule to "`version` in `SKILL.md`, `.codex-plugin/plugin.json`, the top heading in `CHANGELOG.md`, and the Supported versions table in `SECURITY.md` all match. Bump all four in the same commit."
- `AGENTS.md:18` points at "The two-pass scan in `SKILL.md` Step 4".
  Why it matters: Step 4 (`SKILL.md:166-207`) only selects packs. The scan itself is `checklists/safety-gates.md:13-18`, plus the history and metadata scans at `:20-33`.
  Required change: change it to "The leak scans in `checklists/safety-gates.md` (tree, history, and metadata) are run by hand before any public flip."
- `CHANGELOG.md:3` "Dates are the day the change landed on `main`."
  Why it matters: no entry carries a date. The only heading is `0.1.0 — unreleased` (`CHANGELOG.md:5`), on a repository that is already public and that `README.md:5` calls stable.
  Required change: either delete the sentence, or date the entry with the day the repo went public and keep "untagged" in place of "unreleased".
- **[Distribution]** `docs/demo.tape:2,14` hardcode one machine's WinGet install path and a `/mnt/c/Users/…` checkout.
  Why it matters: `README.md:15` tells readers to "re-render it when the output changes". Nobody else can run the tape as committed, so the regenerable-recording item (`checklists/distribution.md:7`) is met in form only.
  Required change: replace line 2 with `# Render from the repo root: vhs docs/demo.tape`, and replace line 14 with `Type "clear" Enter`, keeping it inside the existing `Hide`/`Show`.
- **[Distribution]** The repository topics include `code-review`.
  Why it matters: GitHub search will surface this repo for a use the README and skill explicitly decline (`README.md:142` "Review a diff. It audits repositories, not changes", and `SKILL.md:361`).
  Required change: replace the `code-review` topic with `repo-audit` or `readme`, under Settings → About → Topics.
- **[Core]** The repository homepage field is set to the maintainer's podcast site, not to anything about this project.
  Why it matters: `checklists/core.md:14` asks for a homepage only when a live URL or docs site exists. The link in the sidebar's About box leads off-project, and the podcast is already linked from `README.md:163`.
  Required change: clear the homepage field, under Settings → About → Website.
- `checklists/safety-gates.md:8` `gh repo list <owner> …` and `checklists/modules/mcp-server.md:10` `npm view <package-name> version` sit in `bash` blocks with unquoted angle-bracket placeholders.
  Why it matters: a shell reads `<owner>` as input redirection from a file named `owner`. `SKILL.md:109` tells the auditor to flag exactly this, and the skill's own checklists fail it.
  Required change: use `OWNER=your-github-login` followed by `gh repo list "$OWNER" --visibility private …`, and `PKG=your-package` followed by `npm view "$PKG" version`.
- `README.md:146` refers to "The skill's Toolbox section" with no link, and the README never links `SKILL.md` at all.
  Why it matters: spine question 8 (`SKILL.md:105`, "Where is the deeper detail?") is answered for the checklists and templates but not for the skill itself.
  Required change: link `[Toolbox](SKILL.md#toolbox)` at `README.md:146`, and change `README.md:21` to "An agent skill ([`SKILL.md`](SKILL.md)) with two modes."
- `examples/agent-memory-kit-audit.md:33` uses a "Verified as accurate" table and has no `Known / in-flight` or `Verified clean` section.
  Why it matters: `SKILL.md:223-250` now requires those sections. The README's demo GIF (`README.md:13`) presents this file as what the skill produces, so the worked example shows an older report format than a user will receive.
  Required change: add a line under `examples/agent-memory-kit-audit.md:3`: "Recorded before the `Verified clean` and `Known / in-flight` sections were added to Step 5; the current format is in `SKILL.md` Step 5." Alternatively, re-run the audit and replace the file.

### Known / in-flight
- PR #14 (open, head `38f10d3`, the SHA audited here), verified against its diff (`README.md` only, +7/−13). It moves the Codex plugin section from after the Disclaimer on `main` into Install (`README.md:121-125` here), and adds the Codex global install path at `README.md:117`. This closes the placement note recorded in issue #12. Excluded from the counts.
- PR #14's title also promises a "self-audit example". The diff does not contain one, so that gap stays at full severity as the [Self-proof] P1.
- No uncommitted working-tree changes at the start or end of the audit.

### Required verification
- **Settles P2-4 (the conditional).** In a scratch directory, run the `README.md:107-109` install. Then confirm the nested file exists with `ls .claude/skills/repo-audit/skills/repo-audit/SKILL.md`, start the agent, and list skills. If `repo-audit` appears twice, the finding holds. Repeat with the Codex path from `README.md:112-114`.
- **Completes the safety gates.** From the owner's machine:
  1. Run `gh repo list conorbronsdon --visibility private --limit 200 --json name --jq '[.[].name] | join("|")'` and set `PAT` to its output with org, employer, and client names appended.
  2. Run `grep -rniE "$PAT" .` and `git log --format='%B' --all | grep -niE "$PAT"`.
  3. Run `gh pr list --state all --json title,body --limit 200` and `gh issue list --state all --json title,body --limit 200`, and read the output by eye.
  4. Have a second reader repeat the scan.
- **Confirms every Toolbox and About link renders for a logged-out reader.** For each of `avoid-ai-writing`, `demo-gif-skill`, `ssot-check`, `eval-integrity`, `agent-skill-builder`, and `ai-tools-for-creators`, run `gh api "repos/conorbronsdon/$NAME" --jq .visibility`. Also run `gh api repos/nnennandukwe/skills --jq .visibility`.
- **Confirms the single-file fallback.** `curl -sI https://raw.githubusercontent.com/conorbronsdon/repo-audit/main/checklists/core.md` and `curl -sI https://raw.githubusercontent.com/conorbronsdon/repo-audit/main/templates/gitattributes` should both return 200.
- **Settles the spec question in the pinned-knowledge P1.** Fetch https://agentskills.io/specification, compare its frontmatter fields to `SKILL.md:1-11`, and check whether the top-level `version` key conforms.
- **Checks the social preview.** Run `gh api graphql -f query='{repository(owner:"conorbronsdon",name:"repo-audit"){usesCustomOpenGraphImage}}'`, or check under Settings → General → Social preview.
- **Confirms the SECURITY.md fix.** After enabling private vulnerability reporting, `gh api repos/conorbronsdon/repo-audit/private-vulnerability-reporting` should return `{"enabled":true}`.
