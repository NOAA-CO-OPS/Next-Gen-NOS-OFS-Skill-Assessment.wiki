Releases are published from the **dev fork** to the **public repository** on a regular schedule. A release is not a single action — it is a version bump, preparing the release notes, a code merge across two repositories, a tagged GitHub release (included posting the prepared release notes), and a wiki republish, in that order.

This page covers the whole sequence. For the wiki step specifically, see [Syncing the Wiki to the Public Repository](G.-Syncing-the-Wiki-to-the-Public-Repository).

> **Note:** this page is mirrored to the public repository's wiki along with the rest of the documentation, so it appears on both. It always describes the same one-way operation — the dev fork is the source, the public repository is the target — regardless of which wiki you are reading it on.

## Contents

- [What a release consists of](#what-a-release-consists-of)
- [Version numbering](#version-numbering)
- [Step 1 — Bump the version](#step-1-bump-the-version)
- [Step 2 — Draft the release notes](#step-2-draft-the-release-notes)
- [Step 3 — Merge the dev fork into the public repository](#step-3-merge-the-dev-fork-into-the-public-repository)
- [Step 4 — Tag and publish the release](#step-4-tag-and-publish-the-release)
- [Step 5 — Sync the wiki](#step-5-sync-the-wiki)
- [Post-release verification](#post-release-verification)
- [Gotchas](#gotchas)

---

## What a release consists of

| # | Artifact | Where it lands |
|---|---|---|
| 1 | Version bump in `src/ofs_skill/__init__.py` | dev fork, merged like any other change |
| 2 | Prepare release notes | see Step 4 |
| 3 | Code merge, dev `main` → public `main` | a pull request on the public repository |
| 4 | Git tag + GitHub release | the public repository (release notes: GitHub release body (right column of code page) on public repo |
| 5 | Wiki republish | the public repository's wiki |

Only the public repository carries tags and releases. The dev fork has none, by design — it is the working repository, and its history is what gets published rather than what gets tagged.

## Version numbering

The scheme in use is `vX.Y.Z-beta`:

- **Y** increments for a normal feature release (`v1.6.0-beta` → `v1.7.0-beta`).
- **Z** increments for a patch or documentation-only release (`v1.7.0-beta` → `v1.7.1-beta`).
- The `-beta` suffix has been carried on every release so far. Keep it unless there is a deliberate decision to drop it.

The GitHub release is named `vX.Y.Z-beta release` and the tag is `vX.Y.Z-beta`.

## Step 1: Bump the version

The single source of truth for the package version is:

```python
# src/ofs_skill/__init__.py
__version__ = '1.7.1'
```

`pyproject.toml` reads it from there rather than declaring its own:

```toml
[project]
dynamic = ["version"]
# ...
version = {attr = "ofs_skill.__version__"}
```

So this one line is the only place to edit. Edit it on the dev repo. Note the value is written **without** the leading `v` and **without** the `-beta` suffix — those belong to the git tag, not the package version.

Bump it on the dev fork through a normal pull request, before the release merge, so the merged code carries the version it is released as.

Nothing in the package surfaces this value — there is no `--version` flag and no code reads `__version__` — so a missed bump is invisible at runtime and shows up only in the metadata of a built distribution. Confirm it explicitly rather than assuming it is current:

```bash
grep __version__ src/ofs_skill/__init__.py
gh release view --repo NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment --json tagName --jq .tagName
```

The package version carries no `v` and no `-beta`, so `__version__ = '1.7.1'` corresponds to tag `v1.7.1-beta`.

## Step 2: Draft the release notes

Release notes are written by hand into the GitHub release body, during Step 4. If they were prepared by someone else just use that set; if not, then to prepare them (this Step), start from the set of pull requests merged to the dev fork since the previous release:

```bash
gh pr list --repo NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment \
  --state merged --search "merged:>YYYY-MM-DD" --limit 200 \
  --json number,title,mergedAt \
  --jq '.[] | "#\(.number)  \(.mergedAt[0:10])  \(.title)"'
```

Use the previous release's date as `YYYY-MM-DD`. Group the result by theme rather than listing PRs in merge order.

Lead with anything the user must **act on** — breaking CLI changes, new or removed config keys, and whether the conda environment needs re-creating. Past releases have put this in an "Action Required" section at the top, which is worth keeping: a user who reads only the first screen should still learn whether their existing setup will keep working.

For a documentation-only release, say so explicitly in the first line — the `v1.7.1-beta` notes open with "Documentation update only — no code changes."

## Step 3: Merge the dev fork into the public repository

The dev repository is a genuine GitHub fork of the public one, so the merge is a **cross-repository pull request**: head is the dev fork's `main`, base is the public repository's `main`.

Before opening it, confirm what is actually being released. **Do not use a GitHub compare URL for this** — see the Gotchas, it silently reports zero. The reliable check is local:

```bash
# in a new folder create a clean clone of the dev fork:
git clone https://github.com/NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment

git remote add public https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment.git

git fetch public main
git fetch origin main

git rev-list --count public/main..origin/main     # how many commits are being released
git log --oneline public/main..origin/main        # exactly which ones
```

Then open the pull request on the **public** repository. Use the "compare across forks" button, so you can see the dev fork. Selecting the dev fork as the head repository from the dropdown. So it is from public rep's main on left and dev repo's main on right. Title it after the release, e.g. `Merge dev fork to public repository for v1.8`.

This PR is large by nature — the `v1.6` merge carried 146 commits across 85 files — so it is a formality rather than a line-by-line review; every commit in it was already reviewed on the dev fork. 

Merge it with a merge commit, not a squash: squashing would collapse the entire release history into one commit on the public side and make future comparisons meaningless.

## Step 4: Tag and publish the release

First make sure you have permission to create a new release. If not, request it.

Tag and release on the **public** repository, targeting `main` after the merge from Step 3 has landed:

If you put the release notes from Step 2 in to a file release_notes.md, this will work:

```bash
gh release create v1.8.0-beta \
  --repo NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment \
  --target main \
  --title "v1.8.0-beta release" \
  --notes-file release_notes.md
```

Otherwise go to https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment/releases/new and use the pulldown menus to set the target, tag, and title to values in the above bash command, then cut-paste the release notes in to that section. 

Check the release notes markdown renders correctly — GitHub's release body is markdown, and a mis-nested list or an unclosed code fence is easy to miss in a plain editor.

## Step 5: Sync the wiki

Republish the wiki so the public documentation matches the code being released. The full procedure and its verification steps are on [Syncing the Wiki to the Public Repository](G.-Syncing-the-Wiki-to-the-Public-Repository).

Do this **as part of the release, not after it**. The README uses repo-relative wiki links (`../../wiki/Page-Name`) that resolve against whichever repo renders them, so the public README's links break until the public wiki has matching page names.

## Post-release verification

```bash
PUB=NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment

# The release exists and points at the merged main.
gh release view --repo $PUB --json tagName,targetCommitish,publishedAt

# The public main now matches the dev main that was released.
gh api repos/$PUB/commits/main --jq .sha
gh api repos/NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment/commits/main --jq .sha
```

The two SHAs will not be identical — the public side has an extra merge commit — but the public `main` tree should contain the dev fork's work. Confirm with a SHA-to-SHA compare (see Gotchas for why the branch-name form does not work), for example:

`gh api repos/NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment/compare/${PUB%%/*}:<SHA1>...<SHA2>   -H "Accept: application/vnd.github.v3.diff"`

Then run the wiki verification from [Syncing the Wiki to the Public Repository](G.-Syncing-the-Wiki-to-the-Public-Repository), and spot-check that a README wiki link resolves on the public side.

## Gotchas

- **GitHub compare between these two repos silently reports zero.** Because the dev fork and the public repository are owned by the *same* organization, the `owner:` prefix in a compare ref is ambiguous, and GitHub resolves it to the base repository instead of the fork. Every one of these forms collapses to `main...main` and reports **0 commits** — with no error, in the API *and* in the web UI:

  ```
  .../compare/main...NOAA-CO-OPS:main
  .../compare/main...NOAA-CO-OPS:dev-Next-Gen-NOS-OFS-Skill-Assessment:main
  ```

  At a point when the two repositories were genuinely **152 commits** apart, all of the above reported `0`. A release manager checking "what am I about to publish" would conclude there was nothing to release.

  Use commit SHAs, which are unambiguous:

  ```bash
  DEV_SHA=$(gh api repos/NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment/commits/main --jq .sha)
  gh api repos/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment/compare/main...$DEV_SHA \
    --jq '.total_commits'
  ```

  Or compare locally with two remotes in one clone, as in Step 3. Both give the true answer.

- **The version bump is easy to forget and impossible to notice.** No code reads `__version__` and there is no `--version` flag, so a stale version breaks nothing visibly — it only surfaces in the metadata of a built distribution, where nobody is looking. Nothing will remind you: make the bump a checklist item rather than something you expect to catch later.

- **Do not squash the release merge.** Squashing the dev-to-public PR collapses the whole release into a single commit on the public side, discarding the per-PR history and making future dev-vs-public comparisons unreadable.

- **Tags and releases live only on the public repository.** Creating them on the dev fork puts them where nobody looks and where the public release automation does not read.

- **The wiki is a separate repository** and is *not* carried by the code merge. It has to be pushed separately — see [Syncing the Wiki to the Public Repository](G.-Syncing-the-Wiki-to-the-Public-Repository). Forgetting this is what breaks the public README's documentation links.
