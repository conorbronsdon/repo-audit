# Safety gates

**Mandatory before any public flip.** Any hit is `P1` and blocks the flip. These are hard exits, not advisory.

- [ ] **Build the pattern, do not brainstorm it.** The names worth grepping for are the ones you would not think to type. Under a known owner they are enumerable, so start there:

```bash
OWNER=          # the repository owner's GitHub login
EXTRA=''        # org, employer, and client names, joined with |, inside the quotes
PAT=            # cleared first, so a failed run cannot leave an old pattern for the scan
{   # one group, so a blank variable also stops the rest when this is pasted into a shell
: "${OWNER:?set OWNER}"   # checked here: a failure inside $(...) only exits the subshell
DERIVED=$(gh repo list "$OWNER" --visibility private --limit 10000 --json name --jq 'if length < 10000 then [.[].name] | join("|") else error("list cut off at the limit") end') \
  || { DERIVED=; echo "gh repo list failed or was cut off: the private-name half is NOT scanned; record it under Coverage limits" >&2; }
PAT="${DERIVED:+$DERIVED|}${EXTRA:?set EXTRA}"
}
```

  The variables are left blank on purpose: an unset one stops the command rather than scanning for placeholder text, and a failed `gh` call drops the derived half instead of leaving an empty alternative that matches every line. That alternation is the high-value half of the pattern, derived rather than remembered. Add the org, employer, and client names by hand — those are not in the list — and keep the derived half first, because a private repo name in a doc is the leak nobody guesses at. If `gh` is unavailable, say so under Coverage limits: a hand-written pattern covers what you thought of, which is not the same scan.

- [ ] **Two-pass leak scan**, second pass by different eyes than the first, using the pattern above:

```bash
grep -rniE "${PAT:?build PAT first}" .
grep -rniE "(api[_-]?key|secret|token|password)[\"' ]*[:=]" .
```

- [ ] Scan **history**, not just the working tree — a secret or a private name removed in a later commit is still published:

```bash
[ "$(git rev-parse --is-shallow-repository)" = false ] || git fetch --unshallow   # first, so every ref below gets full history
git fetch --tags origin '+refs/heads/*:refs/remotes/origin/*' '+refs/pull/*/head:refs/remotes/pull/*'
git rev-parse --is-shallow-repository   # must print false
git log -p -m --text --all | grep -naiE "${PAT:?build PAT first}"
git log -p -m --text --all | grep -naiE "(api[_-]?key|secret|token|password)[\"' ]*[:=]"
```

  Pull request refs are fetched because they keep the commits of closed, squashed and fork pull requests whose branches are gone. They do not keep commits that a force-push replaced. GitHub can still serve those by commit URL, so no local scan rules them out: if a branch was ever force-pushed to remove something, record it under Coverage limits. Text inside compressed files (images, PDFs, archives) is not searchable this way. Open those by hand, and record anything you could not fetch or read under Coverage limits.

- [ ] **Scan the metadata, not only the files.** The two-pass scan above reads the tree; commit messages, branch names, tags, and PR and issue text are none of those. This is a real failure mode, not a hypothetical: a commit message named a private repository and summarized a private repo inventory while the tree it described was clean, so every file-level pass came back green.

```bash
git log --format='%B' --all | grep -niE "${PAT:?build PAT first}"
git branch -a && git tag -l
gh pr list --state all --json title,body --limit 200
gh issue list --state all --json title,body --limit 200
```

Tune the pattern to the same names as the first pass. Check the PR and issue output by eye as well — a private repo name is easy to grep for, a description of private work is not.

- [ ] **Metadata leaks must clear before the flip, not after.** Editing the file fixes the file; the commit message that leaked it survives untouched, and removing it means rewriting history and force-pushing — which does not reach a fork, a clone, or `refs/pull/*`. Once the repo is public there is no clean fix. `P1`.
- [ ] No links to private repositories on pages that will be public — they render as 404s to everyone but you
- [ ] No internal architecture, headcount, roadmaps, or customer names in docs, commit messages, branch names, or PR descriptions
- [ ] `.env`, credential files, and local config are ignored **and** absent from history
- [ ] Content-hold check: is any announcement gated on something unresolved — an embargo, a signature, a legal review?
- [ ] Contributor licensing is settled if anyone else has committed

A repo cannot be un-published. Treat every item here as blocking.
