---
title: "V1Engineering Mods — State of the Project"
filename: "2026-11-15-V1ENGINEERING-MODS-STATE-OF-PROJECT.md"
status: "point-in-time-assessment"
date: "2026-11-15"
generated_by: "claude-opus-5"
audience: ["Product Planner Agents", "Operator", "Dev Agents"]
purpose: >
  First full account of a four-year, 1940-file public repository of V1 Engineering
  machine mods, build notes and BOMs, so a planner can tell which parts are load-bearing
  published artifacts, which are private scratch, and which claims no longer hold.
sources:
  - "README.md"
  - "index.md"
  - "index.html"
  - "LICENSE"
  - "tools/README.md (working tree and HEAD)"
  - "tools/check-links.ps1 (working tree and HEAD)"
  - "zenxy-v3/README.md"
  - "lowrider3/README.md"
  - "lowrider3/strut-plate-variable/README.md"
  - "lowrider4/README.md"
  - "lowrider4/mods/find-step-files/README.md"
  - "lowrider4/mods/vac-hose/drag-vac-hose.MD (untracked)"
  - "mp3dp-v4/README.md"
  - "mp3dp-v4/build-log.md"
  - "mp3dp-v4/todo.txt"
  - "mp3dp-v4/test.md"
  - "mp3dp-v4/klipper/printer.cfg"
  - "mp3dp-v4/scripts/export-components.py"
  - "mp3dp-v4/mods/filament-guide/README.md"
  - "mp3dp-v4/mods/filament-guide/STORY-LOG.md"
  - "mp3dp-v4/mods/filament-guide/specs/btt-smart-filament-sensor/SOURCE.md"
  - "mpcnc-tng/README.md, esp3d/README.md, marlin/README.md, fluidnc/README.MD, jackpot/README.md"
  - "E:/git/azab2c-private/practices/story-logs.md (canonical practice)"
  - "E:/git/azab2c-private/practices/project-knowledge.md (canonical practice)"
  - "E:/git/aza-makergalaxy/projects/pipe-cup/project.json, creator.json, docs/state/2026-11-15-AZA-MAKERGALAXY-STATE-OF-PROJECT.md"
  - "E:/git/new-zenxy/models/library/v1e/catalog.json"
repo_activity:
  last_commit: "2026-11-09"
  quiet_days: 6
  is_active: true
invalidated_by: >
  Ryan / V1 Engineering releasing ZenXY v3 design files, a v3 calculator or a v3 kit
  (most of zenxy-v3/README.md becomes obsolete the day that lands); any commit of the
  uncommitted tools/check-links.ps1 MANUAL work; a further V1E shop re-catalogue
  (three BOM links died within 8 days of the last commit); a ruling on which licence
  governs which folder; GitHub Pages being reconfigured or turned off for this repo.
---

# V1Engineering Mods — State of the Project

## 1. TLDR

This is a four-year, 1940-file **public** collection of V1 Engineering machine mods, build logs and
BOMs — LowRider 3/4, MP3DP v4/v5, ZenXY v3, MPCNC-TNG, plus controller and firmware notes — authored
by one person and consumed by the V1E forum community. The engineering content is real and in places
better than the official docs. The problem is that **nothing witnesses it**. The repo's one piece of
tooling, `tools/check-links.ps1`, is a genuinely good link-and-catalogue checker (`real`: run today,
exit 1, 66 links on the ZenXY BOM), but it runs only when invoked by hand: no CI, no git hook, no
schedule. Run today against `zenxy-v3/README.md` — committed eight days ago with the sentence "All
links in this file are machine-verified" — it finds **three dead V1 Engineering shop links and ten
forum links pointing at a renamed topic slug**. Worse, the checker's newest behaviour (`MANUAL`, the
refusal to call an Amazon `200` healthy) has sat **uncommitted in the working tree since 2026-07-27**,
111 days, while the committed docs describe it as if it shipped — so a fresh clone gets a checker that
reports exactly the false clean bill its own README warns about. Underneath that sits a findability
collapse: the root README omits **11 of 16 populated top-level sections, including all 425 files of
mp3dp-v4**, `lowrider4/README.md` tells the reader in a `<mark>` tag to "assume this index is stale, go
rummage around the folders", and 15 content folders are mentioned in no markdown file at all. Three
mutually incompatible licences are asserted over one tree (MIT at the root, CC BY-SA 4.0 in zenxy-v3,
CC BY-NC-SA 4.0 over a fork of someone else's work), and a GitHub Pages site has been serving the
literal word `test` from `index.html` for 1402 days. **The gate: every claim in this repo is trusted
on faith, because the one tool that could check it is run by hand, is 111 days behind its own
documentation, and already fails on the flagship document.**

## 2. What changed since the last state doc

**There is no previous state doc, ledger, portfolio card or `BACKLOG-INDEX.md` — this is the first
scout of this repo.** The pack confirms it (`Previous artifacts`: none of the four). So instead of a
delta, what follows is the first full account, and the burndown list in the ledger is empty by
construction.

For orientation on where the project has actually been moving, the last nine days carry three of the
repo's last five commits:

| Date | Commit | What |
|---|---|---|
| 2026-11-09 | `2682a99` | MP3DP v4: X/Y `position_min` set to measured travel past the endstops |
| 2026-11-07 | `b461fd2` | ZenXY v3 README: sand sourcing, dead links removed |
| 2026-11-07 | `7765d29`, `a98be34`, `8eed33a` | Spool-holder STLs, LR4 strut G-code, `PRIME_LINE` ooze tuning |

Before that, the repo was quiet from 2026-07-27 to 2026-10-06 and again to 2026-11-07.

## 3. What it is intended to do

The root README states the stance plainly: "Collection of modifications for V1 Engineering related
projects that are (initially...) too small to be worth spinning out as separate repos"
(`README.md:2`). Read against four years of behaviour, that resolves into:

- **A staging area, not a product.** Anything that outgrows the repo leaves: `4cbdd98` moved the
  v1e-10 gallery work out to a `v1e-vnext` repo, and `lowrider4/mods/find-step-files` is explicitly a
  one-off answer to one forum question.
- **Public by design, for the V1E forum.** Nearly every folder's README opens with a forum or
  Printables link, usually with `?u=azab2c` attribution. The author is credited as a contributing
  author on the official V1E LowRider calculator page (`real`: `docs.v1e.com/lowrider/calculator/`
  line 1212 carries `github.com/aaronse`). The repo is therefore read by strangers, and its
  correctness is other people's problem too.
- **Deliberately upstream-friendly.** `zenxy-v3/README.md:132` reuses Ryan's own `vicicn-20` Amazon
  affiliate links rather than substituting the author's, and pushes buyers to the V1E shop first.
  That is a stance, not an accident, and it should survive any edit.
- **Honest about confidence.** The ZenXY v3 BOM carries a ✅/🟡/❓ legend per line
  (`zenxy-v3/README.md:63-67`) and a "Do not buy the maybe parts yet" warning at the top. This is the
  single best pattern in the repo.

Deliberate exclusions, as far as the evidence shows: no build system, no tests, no CI, no issue
tracker, no `AGENTS.md`/`CLAUDE.md`, no `BACKLOG.md`. Generated output **is** committed on purpose —
1224 SVGs under `lowrider3/strut-plate-variable/svg_0`/`svg_1` exist so LR3 builders could download a
pre-generated strut by raw URL (`lowrider3/strut-plate-variable/README.md:20-21`).

## 4. What is actually built

### 4.1 `real` — read, run, or measured

| Thing | Evidence |
|---|---|
| `tools/check-links.ps1` works, including the `MANUAL` class | Ran `pwsh -NoProfile -File ./tools/check-links.ps1 -Path tools/README.md -LibraryPath E:\git\new-zenxy\models\library\v1e` → `1 links \| manual=1`, exit **0**. Then `-Path zenxy-v3/README.md` → `66 links \| blocked=2 broken=3 manual=6 ok=45 redirect=10`, exit **1**, ~40s |
| Three V1E shop links in the published BOM are 404 | Same run: `zenxy-v3/README.md:122 v-wheel`, `:123 zenxy-v2-hardware-bundle`, `:139 zenxy-v2-printed-parts-set`. All three **are** present in the local library snapshot, so grounding passed and only the live check caught them |
| Ten forum links point at a renamed slug | Same run: `forum.v1e.com/t/zenxy-build/54481...` → `.../zenxy-v3-build/54481...`, ten `REDIRECT` rows |
| The `MANUAL` implementation is uncommitted, 111 days old | `git show HEAD:tools/check-links.ps1 \| grep -i manual` → no hits; working tree has 11 hits from `tools/check-links.ps1:33` on. `git diff --stat` → `tools/check-links.ps1 \| 184 +++---`, `tools/README.md \| 38 ++-`. Working-copy mtime `2026-07-27 13:11` |
| GitHub Pages is live and its root is the word `test` | `GET https://aaronse.github.io/v1engineering-mods/` → `200`, body `test`. `index.html` is one line, one commit, `9accbfc 2023-01-13 Create index.html` |
| The raw-URL strut CDN still resolves | `GET https://raw.githubusercontent.com/.../svg_0/lr3-strut-plate-variable_780.svg` → `200` |
| …but its consumer is gone | `docs.v1e.com/lowrider/calculator/` and its `calculator.js` contain **no** reference to `aaronse`, `strut-plate-variable` or `raw.githubusercontent`. The repo's own wording is already past tense: "**Was used** to enable fast downloading" (`README.md:26`, `lowrider3/README.md:12`) |
| Three incompatible licences over one tree | `LICENSE:1` MIT (2022); `zenxy-v3/README.md:253` CC BY-SA 4.0 "matching the V1 Engineering docs"; `lowrider3/strut-plate-variable/README.md:38` CC BY-**NC**-SA 4.0 over a fork of Jamie's Printables model |
| The one story log is pre-schema | `storylog verify .` → `warn ... not a storylog log yet (no schema: in a yaml header block)`, `0 error(s), 1 warning(s)`, exit 0. No `.git/hooks/pre-commit` exists |
| The front door omits most of the repo | `for d in <16 top dirs>; grep -q $d README.md` → 11 missing, including `mp3dp-v4` (425 tracked files), `cnc-proj` (27), `btt-octopus-v1.1` (9) |
| 15 folders no markdown mentions | `git grep -l <name> -- '*.md' '*.MD'` returns 0 files for `3dp-profiles`, `3d-chameleon`, `bed-snugger`, `biqu-h2-fan-duct`, `crown`, `dupont-mount`, `h2-fan`, `lit-panels`, `niget2002-filament-guide`, `shims`, `z-post-m`, `z-post-stop`, `controller-case`, `core-next`, `file-cab-base` (~90 files) |
| 26 mod folders have files and no README | `find <dir> -maxdepth 1 -iname 'README.*'` empty, including `mp3dp-v4/mods/case` (41 files) and `mp3dp-v4/mods/dupont-mount` (18) |
| Third-party front-end keys sit in two committed scrape snapshots | `lowrider4/mods/find-step-files/example-files-200.html:159` and `example-models.htm:936` carry Printables' public client config (analytics, error-reporting, OAuth client id, two site keys). Described, not reproduced |
| No secret of the owner's is exposed | Swept `*.cfg`, `*.py`, `*.ps1`, `*.json`, `*.yaml`, `*.html`, the 99 KB `klippy.log` and `printer.cfg` for password/key/token/ssid patterns, IPv4 literals and e-mail addresses: nothing |
| `mp3dp-v4/test.md` publishes a script tag | Three lines, an inline `<script>alert("hello!")</script>`, served by the live Pages site |
| MP3DP v4 Klipper config is the live workstream | `mp3dp-v4/klipper/printer.cfg`, 1013 lines, 30 revisions, newest in the repo. `HEAD` documents a by-eye travel measurement and a 1 mm safety margin |

### 4.2 `seam` — the interface exists, the thing behind it does not

- **Maker Galaxy federation of `mp3dp-v4/mods/filament-guide`.** Commit `fa8c586` (2026-10-06) says
  "Align filament-guide with Maker Galaxy federated project layout". What landed: `README.md`,
  `STORY-LOG.md`, `img/`, `archive/`, `specs/.../SOURCE.md`. What the layout actually requires, per a
  conforming sibling (`E:/git/aza-makergalaxy/projects/pipe-cup/`): `project.json`,
  `STORY-DECISIONS.md`, `STORY-LOG-INDEX.md`, a flat model entry file. None of those exist here, and
  the mod is Fusion-authored (`.f3d`/`.stl`, no `.scad`), so the generated-`parameters` half of that
  contract cannot apply to it at all. Nothing in `aza-makergalaxy` references this repo
  (`grep -rln v1engineering-mods` → no hits), so the mod is not federated anywhere.
- **The offline grounding check as a delisting detector.** `tools/README.md:31` (and HEAD's `:30`)
  claims grounding "catches links to products that never existed **or no longer do**". The second half
  cannot hold: the ground truth is an undated 111-product snapshot
  (`E:/git/new-zenxy/models/library/v1e/catalog.json`, keys `source_collection`,
  `products_collected`, `products` — no collection date). Today's run proves it: all three dead
  handles are **in** the snapshot and were caught only by live HTTP.
- **`storylog` adoption.** One log exists in the shape of the format, so a reader thinks the practice
  is in force; the schema header, the hook, the `STORY-DECISIONS.md` "true now" file and
  `collate`-able routed lines are all absent (`story-logs.md` §1.1, §1.2, §3.3, §4.1).

### 4.3 `claimed` — a doc says so, and I could not verify it

- **"All links in this file are machine-verified"** (`zenxy-v3/README.md:70`) was presumably true on
  2026-11-07; it is false on 2026-11-15. Whether V1E delisted those three products in the intervening
  eight days or the claim was made against a stale 24 h cache, I cannot tell from here.
- **Every milling number in `lowrider3/README.md:30-44` and `lowrider4/README.md:20+`** is attributed
  to named forum members. Community-sourced, unverified by the author or by me, and presented in a
  table that reads like a spec.
- **The ZenXY v3 hardware list** is quoted from one forum post of 2026-07 (`zenxy-v3/README.md:16-22`)
  and is 🟡/❓ by the file's own legend. Correctly labelled by the document itself.
- **The BTT, rowokii, niget2002 and Voron third-party geometry** is redistributed with no recorded
  upstream URL or licence; `specs/btt-smart-filament-sensor/SOURCE.md:8` says so in as many words
  ("Upstream URL and license: TODO, not recorded when the files were added").
- **`find-step-files` still works.** Unpinned (`requests`, `cloudscraper`, `playwright`,
  `beautifulsoup4`, no versions), scraping a site its own README calls brittle, last touched
  2025-04-21. Not run — running it would mean installing, which is out of scope here.

### 4.4 `aspirational`

`zenxy-v3/README.md`'s Printed Parts, Sizing and Assembly sections are three `<mark>TODO:</mark>`
blocks waiting on an unreleased design (`:139`, `:155`, `:188`), plus a `// WAITING ON RYAN` block at
`:205`. That is the honest state of a pre-release BOM, not drift.

## 5. Ambition vs. implemented reality

| Ambition | Reality | Verdict |
|---|---|---|
| "A BOM is only as good as its links" — a checker suitable for a pre-commit hook or CI (`tools/README.md:78`) | No hook, no CI, no schedule; the flagship BOM fails the checker today | **Drift.** The gate was built and never installed |
| The checker refuses to call an Amazon `200` healthy | True only in the working tree. `HEAD` has no `MANUAL` at all, so a clone silently reports the opposite | **Drift, 111 days.** Doc shipped, code did not |
| Grounding catches products that "no longer" exist | Cannot, against an undated frozen snapshot | **Spec-compliant overreach.** The implementation is right; the sentence is wrong |
| The README is the index to the collection | Omits 11 of 16 populated sections, including 425 files of mp3dp-v4 | **Rot.** Four overlapping indexes (`README.md`, `index.md`, `lowrider3/README.md`, `lowrider4/README.md`), none complete |
| `lowrider4/README.md` is a mod index | Lists 3 of 11 mods and tells the reader to go rummage (`lowrider4/README.md:6-7`) | **Rot, self-declared.** 735 days |
| One MIT licence covers the repo | Two other licences are asserted inside it, one of them Noncommercial and inherited from a fork | **Contradiction.** MIT cannot cover `strut-plate-variable`; publication is not reversible |
| Generated struts serve the LR3 calculator | The calculator no longer links them; the raw URLs still resolve | **Fossil, benign.** 1224 files, 27 MB, 63% of tracked files |
| A GitHub Pages landing page | Serves `test` | **Abandoned scaffold.** 1402 days, publicly visible |
| `filament-guide` is federated into Maker Galaxy | Layout half-adopted, registered nowhere | **Seam** |
| The story log is in the house format | Pre-schema; `storylog verify` warns | **Drift,** 40 days, caught by a command |
| MP3DP v4 is tuned | `rotation_distance` (`printer.cfg:186`, `TODO:???`, 2023-05-26), `pressure_advance` (`:194`, "Figure out what value to use", 2025-02-19) and `[z_tilt]` (`:371`, `TODO:P1 Rough est`, 2023-05-23) are open on the machine that prints the parts this repo publishes | **Untested assumption,** up to 1272 days |

## 6. Age and activity

- **In flight:** MP3DP v4 Klipper tuning (`printer.cfg`, 30 revisions, HEAD 6 days ago), ZenXY v3 BOM
  (8 days), LR4 strut G-code (8 days).
- **Paused, recoverable:** `tools/check-links.ps1` + `tools/README.md` — 184 and 38 changed lines,
  working tree only, mtime 2026-07-27. This is the most valuable abandoned thing in the repo, because
  the committed docs already promise it.
- **Paused:** `mp3dp-v5` (5 files, 2024), `mpcnc-tng` (3 files, 2026-07 notes on a forum thread),
  `lowrider3/idex` ("TODO: So much to do, so little time...", 2023-11-18),
  `lowrider4/mods/kinematic-mount` (README records a 2024-10-28 pivot away from the setup it
  documents).
- **Abandoned:** `index.html`/`index.md` (1402 days), `mp3dp-v4/test.md`, `v1e-10/` and
  `mp3dp-v4/mods/2026-min-spool-holder/` (empty untracked directories, tracked by nothing),
  `mp3dp-v4/klipper/klippy.log` (99 KB, 2023-12-20) and `klipper/bugs/230526-config_max31865`.
- **Oldest load-bearing thing:** `LICENSE`, 2022-08-15, 1553 days. It is the only repo-wide legal
  statement, it is wrong for at least one folder, and every file published since has inherited the
  contradiction.
- **Decisions taken and never implemented:** install the checker as a hook or CI
  (`tools/README.md:78`, 111 days); commit the `MANUAL` work (111 days); "go rummage around the
  folders, see what you find" as an index strategy (735 days).
- **Assumptions that may have expired:** the V1E shop catalogue (three BOM links died within 8 days of
  a commit that removed dead links); the undated 111-product library snapshot used as ground truth;
  `playwright`/`cloudscraper` against Printables, unpinned since 2025-04-21; `forum.v1e.com` topic
  slugs, which have already been renamed once under ten live links.
- **Date is a weak axis here.** The pack is explicit: 1224 of 1940 files share the touch date
  2022-08-16, because they were committed in one generated batch. Revision count and folder-level
  dates carry the signal.

## 7. What is next

The project's own answer is in three places, and it is still credible as far as it goes:

1. `zenxy-v3/README.md:203-216` — `// WAITING ON RYAN` (design files, printed parts list, extrusion
   profile and cut lengths, belt formula, kit availability), `// DECIDED` (Jackpot3), `// TODO` (table
   design, sand, confirm the 50×50 block part number).
2. `mp3dp-v4/todo.txt` — test cube, springs/levelling nuts, rail lubricant, a mirrored 5015 fan
   housing. Last touched 2024-05-01; the first item is partly answered by the calibration G-code
   already in `mp3dp-v4/mods/calibration/`.
3. `mp3dp-v4/mods/filament-guide/STORY-LOG.md:43` — one open `**Shot:**` (a photo of the kinked v4
   PTFE tube, "TODO, not yet in `img/`"), which blocks nothing but is the only routed content line in
   the repo.

What the project has **not** said, and a planner should not infer it has: nothing in the repo proposes
to fix the indexes, resolve the licence contradiction, commit the checker work, or turn the checker
into a gate. Those are this scout's framing, not the owner's plan.

## 8. Cross-project relationships

| Repo | Relationship | Divergence a planner must not paper over |
|---|---|---|
| `new-zenxy` | Supplies `models/library/v1e/catalog.json`, the ground truth for `check-links.ps1 -LibraryPath`. The path is hard-coded in both READMEs and the script's `.EXAMPLE` | The snapshot carries **no collection date** and still lists three handles that are 404 live. One repo's frozen snapshot is silently the other repo's authority |
| `aza-makergalaxy` | Owns the federated project layout that `filament-guide` was aligned to, and the `azab2c` creator identity | `filament-guide` has no `project.json`, `STORY-DECISIONS.md` or `STORY-LOG-INDEX.md`, has no `.scad`, and appears nowhere in `aza-makergalaxy`. "Aligned" means the story log and folder shape only |
| `storylog` | Owns `SPEC.md`, the only format authority, and the installed `storylog` CLI | This repo's log predates the schema; `storylog verify` warns, no hook is installed, and the repo has no `AGENTS.md`/`CLAUDE.md` to carry the required AGENTS snippet (`story-logs.md` §1.1) |
| `azab2c-private/practices` | `story-logs.md` v0.1 (2026-11-12) applies to this repo by its own **Applies when** line; `project-knowledge.md` applies only nominally (one-repo project, no `TERMINOLOGY.md`, none needed) | This repo is one of the 11-of-30 legacy logs that practice was written about. It has no fork of the practices and no pointer to them |
| `v1e-vnext` (not on this disk) | `4cbdd98` moved the v1e-10 gallery work there in 2025-03 | `v1e-10/` is still an empty directory here. The gallery/QR/offline-event tooling described in commits `8675203`, `2f9d6d3`, `d7422c1` lives there, not here |
| V1 Engineering upstream (`docs.v1e.com`, `forum.v1e.com`, `www.v1e.com`) | Not a repo, but the real dependency: the shop catalogue, the forum slugs and the official docs are all cited as fact | Three shop 404s and ten renamed slugs measured today. The author is credited on the official calculator page, so this repo's content partly feeds back upstream |

**Story-logs practice checklist (canonical v0.1, 2026-11-12), as assessed:**

- [ ] §1.1 agent instructions carry the AGENTS snippet — **fails**, no `AGENTS.md` or `CLAUDE.md` exists
- [ ] §1.2 hook installed and `storylog verify` exits 0 — **partial**, exits 0 with 1 warning; no hook
- [x] §2.1 read order, never a whole log — honoured; the one log is 46 lines and was read in full only because it is shorter than its own index would be
- [ ] §3.2 headline ≤140 chars, closed tag set, `**Why it matters:**` — **passes in substance** (84-char headline, `#incident`, `**Why it matters:**` present) but unverifiable by `verify` until the log carries a schema
- [ ] §3.3 routed lines harvested, `content_status` advances — **fails**, `**Shot:**` is a TODO and `content_status: logging` has never moved
- [ ] §4.1 a "true now" file or a `decisions:` header key — **fails**, neither exists (`spec: none`, `license: <TODO>`)
- [x] §4.2 seal past 150 KB — not applicable, the log is ~2 KB
- [x] §5.1 nothing on `redaction:` appears in a tracked file — no `redaction:` list; independent sweep found no owner secret

## 9. Reading list + authority chains

Read in this order:

1. `README.md` — the stated purpose and the scope of the collection (but not a complete index).
2. `zenxy-v3/README.md` — the best document in the repo and the one most likely to be wrong next week.
3. `tools/README.md` **in the working tree, then `git show HEAD:tools/README.md`** — the difference is
   the story.
4. `mp3dp-v4/klipper/printer.cfg` — the live machine.
5. `mp3dp-v4/mods/filament-guide/` — the one folder in the house documentation style.
6. `lowrider3/strut-plate-variable/README.md` — the generated-artifact stance, and a licence.

Authority chains, when two artifacts disagree:

- **Behaviour:** the script wins over its README, and `HEAD` wins over the README for anyone who
  cloned. Today those three disagree, which is candidate `V1E-W2`.
- **Link health:** a `check-links.ps1` run wins over any "verified" sentence in a document. A run
  against `-LibraryPath` wins over the live check **only** for "this handle never existed"; for "this
  product is gone", live HTTP is the only authority.
- **Licence:** `LICENSE` is the repo-wide statement, but a folder README asserting a different licence
  over forked third-party work wins for that folder, because the upstream terms bind regardless of
  what the root file says. Nothing in the repo adjudicates this; that is candidate `V1E-W3`.
- **Story log format:** `E:/git/storylog/SPEC.md` is the only format authority, and
  `azab2c-private/practices/story-logs.md` says how to keep one. This repo's log restates neither and
  conforms to neither yet.
- **Maker Galaxy layout:** `aza-makergalaxy` is the home repo; a conforming sibling project folder
  (`projects/pipe-cup/`) wins over anything inferred from `filament-guide`.
- **V1E facts:** `docs.v1e.com` and `www.v1e.com` always win over this repo. Where this repo
  disagrees deliberately — the threadlocker and baking-soda links the author found dead in the
  official docs (`zenxy-v3/README.md:240-241`) — the disagreement is the contribution, and should be
  reported upstream rather than silently reconciled.
