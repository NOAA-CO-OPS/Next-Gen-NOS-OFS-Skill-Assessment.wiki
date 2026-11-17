The **dev fork's wiki** is the source of truth for all project documentation. The **public repository's wiki** is a mirror of it, republished by hand on the release schedule. This page covers how to perform that sync and how to verify it afterwards.

You only need this page if you are publishing a release. Day-to-day wiki editing happens on the dev wiki and needs nothing special.

> **Note:** because the public wiki is a copy of the dev wiki, this page appears on both. It always describes the same one-way operation — dev is the source, public is the target — regardless of which wiki you are reading it on. The procedure is always run against a clone of the dev wiki.

If you are new to the repo, read [Setup and Installation](01.-Setup-and-Installation) first.

## Contents

- [How the two wikis relate](#how-the-two-wikis-relate)
- [When to sync](#when-to-sync)
- [One-time setup](#one-time-setup)
- [Sync procedure (mirror push)](#sync-procedure-mirror-push)
- [Alternative: content mirror](#alternative-content-mirror)
- [Post-sync verification](#post-sync-verification)
- [Gotchas](#gotchas)

---

## How the two wikis relate

A GitHub wiki is its own git repository, separate from the code repo it hangs off. So there are two independent wiki repos:

| Wiki | Git remote | Role |
|---|---|---|
| **Dev** | `NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment.wiki.git` | **Source of truth.** All wiki editing happens on the dev wiki. |
| **Public** | `NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment.wiki.git` | Read-only mirror, overwritten by a manual push. |

The sync is a **total overwrite**: the public wiki is made to match the dev wiki exactly. Anything that exists only on the public wiki — edits made there directly, old page names, extra files — is discarded.

**Do not edit the public wiki.** Changes belong on the dev wiki. If someone does edit it directly, port the change over before the next sync or it will be lost.

## When to sync

On the release schedule, at the same time the dev fork is merged to the public repo's `main` branch.

The timing matters because the README uses repo-relative wiki links of the form `../../wiki/Page-Name`. GitHub's renderer resolves those against *whichever repo is rendering them*, which is what lets one README work in both repos — but it also means the public README's links 404 until the public wiki has the same page names.

## One-time setup

Only a clone of this dev wiki is needed for the standard method. Note the `.wiki.git` suffix — cloning the code repo will not get you the wiki.

```bash
# clone the wiki
git clone https://github.com/NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment.wiki.git devwiki
# move into wiki dir
cd devwiki
# adjust settings to handle “:” characters in filenames
git config core.protectNTFS false
git reset --hard origin/master
```

Wiki clones do **not** inherit a global git identity in most setups, so set one explicitly or your commits will be attributed to whatever git falls back to:

```bash
git config user.name  "your-github-username"
git config user.email "your.name@noaa.gov"
```

Add the public wiki as a second remote of the same clone. This is what makes the one-command mirror push possible:

```bash
# add public remote
git remote add public https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment.wiki.git
```

Pushes go over the `github-noaa` SSH host alias. If you use a different alias for NOAA repos, substitute it throughout.

## Sync procedure (mirror push)

This is the standard method. The public wiki becomes byte-for-byte identical to dev, history included.

**1. Bring the dev clone current.** People edit the dev wiki through the web UI, which lands as `Updated <page> (markdown)` commits — so always pull first, or the sync will publish a stale snapshot and silently revert their edits.

```bash
git pull origin master
```

**2. Preview what the overwrite will discard** on the public side (optional but recommended):

```bash
git fetch public
git diff --stat public/master origin/master
```

**3. Force-push dev onto public.** This is the total overwrite:

```bash
git push public origin/master:master --force
```

That is the whole sync. No commit is made on the public side — its history becomes the dev wiki's history.

## Alternative: content mirror

Use this only if the public wiki needs to keep its own commit trail — for example one `Sync wiki pages from dev fork` commit per release, which is how syncs worked before 2026. It requires a second clone of the public wiki, with its own identity configured:

```bash
# One-time: clone the public wiki alongside your dev wiki clone, and set an
# identity on it too.
git clone git@github-noaa:NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment.wiki.git \
  /path/to/pubwiki

rsync -a --delete --exclude='.git' /path/to/devwiki/ /path/to/pubwiki/
cd /path/to/pubwiki
git add -A
git commit -m "Sync wiki pages from dev fork"
git push origin master
```

The trailing slash on the source path is significant to `rsync` — it copies the
*contents* of the dev clone rather than nesting the directory inside the target.

`--delete` is not optional. Page renames do not redirect, so stale pages under old names must be removed rather than left beside the new ones. The mirror push handles this automatically; `rsync` needs to be told.

## Post-sync verification

GitHub gives no warning for broken wiki links, so verify over HTTP. All of these are read-only checks.

**1. Every page exists on the public wiki.** Run this from your dev wiki clone — after a successful sync the two are identical, so the local file list is the right source. Expect `200` on every line:

```bash
base="https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment/wiki"
for f in *.md; do
  page="${f%.md}"
  [ "$page" = "Home" ] && page=""
  # URL-encode the special-character pages (see Gotchas)
  page="${page//(/%28}"; page="${page//)/%29}"; page="${page//‐/%E2%80%90}"
  printf '%s  %s\n' "$(curl -s -o /dev/null -w '%{http_code}' "$base/$page")" "$f"
done
```

**2. The public README's wiki links resolve.** Only meaningful after the release merge has put the current README on the public `main`:

```bash
curl -s "https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment" \
  | grep -o 'href="[^"]*/wiki/[^"]*"' | sort -u
```

Every href listed should match a page that returned `200` in step 1.

**3. Spot-check an image-heavy page** in a browser — [Graphical User Interfaces](10.-Graphical-User-Interfaces-%28GUI%29) is a good one. Images are served from the wiki repo's `images/` directory through relative `src` attributes, so they only render if `images/` shipped with the sync.

## Gotchas

- **Page renames do not redirect.** Renaming a page breaks every inbound link to the old name — in other wiki pages, in the README, and in anyone's bookmarks. When a page is renamed on the dev wiki, sweep the in-page cross-links and Home in the same session. The public wiki inherits the rename only at the next sync, so the two can disagree in the meantime.

- **Link forms that work, and ones that quietly break:**
  - Between wiki pages, use the **plain page name**: `[Text](01.-Setup-and-Installation)`. Both `/wiki/X` and `wiki/X` resolve *outside* the wiki and 404.
  - From a wiki page into repo files, use `../blob/main/<path>` — it is repo-relative and therefore works in both repos.
  - In the README, use `../../wiki/Page-Name`. GitHub rewrites it to the current repo's wiki, which is what makes a single README correct in both places.

- **Special characters in page names.** Three pages need care when building raw URLs:
  - `10.-Graphical-User-Interfaces-(GUI)` — parentheses. Balanced parens are legal in markdown link destinations, or encode as `%28`/`%29`.
  - `B.-Contributing-Code:-Pull-Request-Template` — a colon, which is fine as-is.
  - `E.-CO‐OPS-ADCP-current-processing` — the character after `CO` is a Unicode hyphen (U+2010), **not** an ASCII `-`. Encoded, it is `%E2%80%90`.

  Copy page names from `ls` rather than retyping them.

- **The overwrite is intentional and total.** The first mirror push also discarded the public wiki's own pre-2026 sync-commit history. That is the desired behavior — the public wiki should never carry state of its own.

- **The dev wiki moves while you work.** Web-UI edits land as their own commits, so `git pull` immediately before the push, not at the start of your session.

- **Identity.** Wiki clones do not inherit a global git identity in this environment, which is why the setup step configures one explicitly. Check with `git config user.name` before your first commit if you are unsure.
