# Safety gates

**Mandatory before any public flip.** These are hard exits, not advisory, and a checklist in the audited repo cannot waive them. Every hit blocks the flip until someone has looked at it. A confirmed one is `P1`. One that turns out to be nothing — a placeholder, a type annotation, a private repo called `app` matching "application" — is cleared by name in the report, not dropped silently. Clear a credential only when the value itself shows it is fake or the owner confirms it; if you cannot tell, it is `P1`.

**Report where a secret is, never what it is.** Your output is a transcript that gets stored and shared. The credential scans below print file, line, and key name, never the value (a bare token shows only its first few characters); keep it that way when you open a hit to judge it. A real credential is revoked first and removed second: deleting it does not un-publish it.

- [ ] **Build the patterns, do not brainstorm them.** The names worth grepping for are the ones you would not think to type. Under a known owner they are enumerable, so start there:

```bash
OWNER=          # the repository owner's GitHub login
EXTRA=''        # org, employer, and client names, joined with |, inside the quotes
PAT=            # cleared first, so a failed run cannot leave an old pattern for the scan
{   # one group, so a blank variable also stops the rest when this is pasted into a shell
: "${OWNER:?set OWNER}"   # checked here: a failure inside $(...) only exits the subshell
export REPO=$(gh repo view --json name --jq .name)   # left out below: before the flip, this repo is private too
DERIVED=$(gh repo list "$OWNER" --visibility private --limit 10000 --json name --jq 'if length < 10000 then [.[].name | select(. != env.REPO)] | join("|") else error("list cut off at the limit") end') \
  || { DERIVED=; echo "gh repo list failed or was cut off: the private-name half is NOT scanned; record it under Coverage limits" >&2; }
PAT="${DERIVED:+$DERIVED|}${EXTRA:?set EXTRA}"
CRED='(api[_-]?key|(secret|private|access)[_-]?(access)?[_-]?key|secret|token|passw(or)?d)([_-][a-z0-9_-]+)?[^[:alnum:]]{0,3}[:=]|-----BEGIN [A-Z ]*PRIVATE KEY|://[^/:@[:space:]]+:[^/@[:space:]]+@|(^|[^a-z])(sk-|sk_live_|gh[pousr]_|github_pat_|xox[abprs]-|akia)[a-z0-9_-]{8}'
}
```

  The variables are left blank on purpose: an unset one stops the command rather than scanning for placeholder text, and a failed `gh` call drops the derived half instead of leaving an empty alternative that matches every line. That alternation is the high-value half of the pattern, derived rather than remembered. Add the org, employer, and client names by hand — those are not in the list — and keep the derived half first, because a private repo name in a doc is the leak nobody guesses at. If `gh` is unavailable, say so under Coverage limits: a hand-written pattern covers what you thought of, which is not the same scan.

  `CRED` covers key names with a suffix (`SECRET_KEY`, `AWS_SECRET_ACCESS_KEY`), private key blocks, passwords inside URLs, and common token prefixes. It is still a pattern: it finds secrets that look like secrets. If `gitleaks` or `trufflehog` is installed, run it as well, with its redaction option on.

- [ ] **Two-pass leak scan**, second pass by different eyes than the first, using the patterns above:

```bash
git grep --untracked -niE "${PAT:?build PAT first}"
git grep --untracked -nioE "${CRED:?build CRED first}" | sed -E 's#(://[^:]*:)[^@]*@#\1***@#'
```

  `git grep --untracked` reads everything a `git add -A` would publish and skips `.git/` and ignored files such as `node_modules/`.

- [ ] Scan **history**, not just the working tree — a secret or a private name removed in a later commit is still published:

```bash
[ "$(git rev-parse --is-shallow-repository)" = false ] || git fetch --unshallow   # first, so every ref below gets full history
git fetch --tags origin '+refs/heads/*:refs/remotes/origin/*' '+refs/pull/*/head:refs/remotes/pull/*'
git rev-parse --is-shallow-repository   # must print false
git log -p -m --text --all | grep -naiE "${PAT:?build PAT first}"
git log --all -m --text -i -G"${CRED:?build CRED first}" --format='commit %h' --name-only
```

  The last command lists each commit and file where a credential-shaped line was added or removed, without printing the line. Commit messages are covered by the metadata scan below.

  Pull request refs are fetched because they keep the commits of closed, squashed and fork pull requests whose branches are gone. They do not keep commits that a force-push replaced. GitHub can still serve those by commit URL, so no local scan rules them out: if a branch was ever force-pushed to remove something, record it under Coverage limits. Text inside compressed files (images, PDFs, archives) is not searchable this way. Open those by hand, and record anything you could not fetch or read under Coverage limits.

- [ ] **Scan the metadata, not only the files.** The two-pass scan above reads the tree; commit messages, author emails, branch names, tags, and PR and issue text are none of those. This is a real failure mode, not a hypothetical: a commit message named a private repository and summarized a private repo inventory while the tree it described was clean, so every file-level pass came back green.

```bash
META=$(mktemp)
git log --format='commit %h %B' --all >> "$META"
git for-each-ref --format='ref %(refname) %(contents)' >> "$META"
gh api --paginate 'repos/{owner}/{repo}/issues?state=all&per_page=100' --jq '.[] | [.html_url, .title, .body] | @json' >> "$META" &&
gh api --paginate 'repos/{owner}/{repo}/issues/comments?per_page=100' --jq '.[] | [.html_url, .body] | @json' >> "$META" &&
gh api --paginate 'repos/{owner}/{repo}/pulls/comments?per_page=100' --jq '.[] | [.html_url, .body] | @json' >> "$META" ||
  echo "gh api failed: PR and issue text is NOT fully scanned; record it under Coverage limits" >&2
grep -niE "${PAT:?build PAT first}" "$META"
grep -nioE "${CRED:?build CRED first}" "$META" | sed -E 's#(://[^:]*:)[^@]*@#\1***@#'
git log --all --format='%an <%ae>%n%cn <%ce>' | sort -u   # every name and email the flip publishes
```

  The issues endpoint returns pull requests too. Review summaries are the one kind of text it leaves out; read those on the PRs that have them. Read the rest of `$META` by eye as well — a private repo name is easy to grep for, a description of private work is not. In the author list, look for a work address or a personal one the owner did not mean to publish.

- [ ] **Actions history is reviewed or deleted.** Going public makes [Actions history and logs visible to everyone](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility), and no scan above reads them. `gh run list --limit 1` says whether there are any. The same page says the flip disables all push rulesets, so a README claim that rests on one stops being true on launch day.
- [ ] **Metadata leaks must clear before the flip, not after.** Editing the file fixes the file; the commit message that leaked it survives untouched, and removing it means rewriting history and force-pushing — which does not reach a fork, a clone, or `refs/pull/*`. Once the repo is public there is no clean fix. `P1`.
- [ ] No links to private repositories on pages that will be public — they render as 404s to everyone but you
- [ ] No internal architecture, headcount, roadmaps, or customer names in docs, commit messages, branch names, or PR descriptions
- [ ] `.env`, credential files, and local config are ignored **and** absent from history
- [ ] Content-hold check: is any announcement gated on something unresolved — an embargo, a signature, a legal review?
- [ ] Contributor licensing is settled if anyone else has committed

A repo cannot be un-published. Treat every item here as blocking.
