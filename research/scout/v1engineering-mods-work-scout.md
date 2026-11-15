# v1engineering-mods — work ledger

Generated **2026-11-15** by `claude-opus-5`, `work-scout-v1`, repo `E:/git/v1engineering-mods`. Rendered from the JSON by `scout_ledger.py`: no new content.

**Assessment behind this ledger:** [`docs/state/2026-11-15-V1ENGINEERING-MODS-STATE-OF-PROJECT.md`](../../docs/state/2026-11-15-V1ENGINEERING-MODS-STATE-OF-PROJECT.md). Read it first.

**Machine-readable twin:** [`v1engineering-mods-work-scout.json`](v1engineering-mods-work-scout.json).

Four-year public collection of V1 Engineering machine mods, build logs and BOMs (LowRider 3/4, MP3DP v4/v5, ZenXY v3, MPCNC-TNG) read by the V1E forum community, with one hand-run link checker and no other gate.

## Repo activity

Last commit 2026-11-09, 6 quiet days. In flight: MP3DP v4 Klipper tuning (mp3dp-v4/klipper/printer.cfg, 30 revisions, newest commit), ZenXY v3 pre-release BOM (zenxy-v3/README.md, committed 2026-11-07), LR4 strut plate G-code (lowrider4/mods/aza-strut).

Three of the last five commits fall in the last nine days. 1224 of 1940 tracked files share the touch date 2022-08-16 (one generated batch), so file dates are a weak axis and revision counts carry the signal. Four paths were already uncommitted when this scout started and were left alone: modified tools/README.md and tools/check-links.ps1, untracked lowrider4/mods/drag-chain/ and lowrider4/mods/vac-hose/drag-vac-hose.MD.

## The ledger

| ID | Title | Shape | Age (days) | Route | Cost of delay |
|---|---|---|---|---|---|
| [V1E-W1](#v1e-w1) | The published ZenXY v3 BOM fails its own link checker eight days after being committed as verified | doc-rot | 8 | batch | Each quarter is another quarter of a public shopping plan sending V1E customers to 404s under a verified banner, and the forum topic slug has already been renamed once, so the redirect count only grows. |
| [V1E-W2](#v1e-w2) | The link checker's Amazon MANUAL behaviour is documented in committed docs but has sat uncommitted for 111 days | drift | 111 | just-do-it | Every day the working tree is the only copy of the best version of the repo's only tool, and the committed docs stay wrong for anyone who reads them. |
| [V1E-W3](#v1e-w3) | Three incompatible licences are asserted over one public tree, one of them Noncommercial and inherited from a fork | irreversible | 1552 | just-do-it | Nothing visible, until it is not: each new folder compounds the contradiction, and the Noncommercial folder is the 63%-of-the-repo one that is still served by raw URL. |
| [V1E-W4](#v1e-w4) | The repo's live GitHub Pages site has served the word 'test' from its root for 1402 days | fossil | 1402 | just-do-it | Nothing much, beyond four years becoming five. |
| [V1E-W5](#v1e-w5) | Two committed scrape snapshots republish a third party's front-end keys, and the scraper that made them is unmaintained | orphan | 573 | just-do-it | Nothing measurable |
| [V1E-W6](#v1e-w6) | The repo's front door omits 11 of 16 populated sections, and 15 content folders are named in no document at all | doc-rot | 735 | batch | Every quarter adds folders, so the gap and the cost of closing it both grow; meanwhile work the author did (41 files in mp3dp-v4/mods/case, 18 in dupont-mount) stays invisible to the forum community the repo exists for. |
| [V1E-W7](#v1e-w7) | The repo's one story log is pre-schema and the repo has no agent instructions to carry the format rules | drift | 40 | batch | The log is the only place the v5 PTFE reversal is recorded, and the longer it stays unreadable by the tools the more likely the next entry is never written at all. |
| [V1E-W8](#v1e-w8) | Three tuning values on the live MP3DP v4 are marked unknown in its config, the oldest for 1269 days | untested-assumption | 1269 | just-do-it | Low and slow: every print until then carries a small unknown in extrusion and bed tilt, and the most recent TPU failure in the story log was a feed problem, which is the same neighbourhood. |
| [V1E-W9](#v1e-w9) | An LR4 drag-chain design and a vac-hose calculation sheet have sat untracked in the working tree for over 600 days | orphan | 624 | just-do-it | Unbounded in the small: the only copy is one disk failure from gone, and it will keep costing a second of attention in every git status until it is resolved. |

**Quota check:** 7 of 9 older than 90 days, met.

Seven of nine candidates have a last substantive touch older than 90 days, the oldest at 1552 days. The two recent ones are not WIP promoted by recency: V1E-W1 is a public BOM that is already wrong eight days after being committed as verified, which would be listed at any age, and V1E-W7 is drift at birth against a practice written three days ago. The coldest finds in the repo (a Pages site serving 'test' for 1402 days, a four-year licence contradiction, 15 folders no document names) all came from hunting cold rather than from the commit log.

---

## Candidates

<a id="v1e-w1"></a>
### V1E-W1 · The published ZenXY v3 BOM fails its own link checker eight days after being committed as verified

`doc-rot` · last substantive touch **2026-11-07** (8 days) · route **`batch`** · who `dev`

```text
Problem: A reader following the ZenXY v3 BOM today hits three dead V1 Engineering shop links and ten forum links that land on a renamed topic, under a line of the same document promising every link is machine-verified.
Cause: check-links.ps1 only runs when somebody types it: there is no git hook, no CI and no schedule, so the document's verified state is whatever it was on the day the author last ran it by hand.
Fix: Fix the three dead shop links and the ten renamed forum slugs, then install the checker as a pre-commit hook or a scheduled run over every tracked .md so the claim is re-earned instead of inherited.
Impact: The one document in this repo that strangers are most likely to spend money on stops lying, and every future BOM edit gets checked before it is published rather than months later.
Risk: A hook that calls the network can block a commit when a third-party host is merely rate-limiting or bot-blocking; the checker already classifies 401/403/429/503 as BLOCKED and never fails the run on them, so the hook must keep that behaviour and stay skippable.
Goal: ./tools/check-links.ps1 zenxy-v3/README.md -LibraryPath E:/git/new-zenxy/models/library/v1e exits 0, and a hook or scheduled run makes that the gate rather than a habit.
```

**What its age means.** The document is eight days old and already wrong, which is the point: the rot rate here is weeks, not years, so a hand-run check can never hold. Asked of a two-year-old equivalent nobody had mentioned, a public BOM with three dead shop links would still be listed.

**Why this route.** The repo already owns the gate command and it already returns a non-zero exit code: ./tools/check-links.ps1 zenxy-v3/README.md -LibraryPath ... printed exit 1 today and will print exit 0 when the work is done, which is exactly what a batch is.

**Steelman against.** ZenXY v3 is unreleased, so most of this BOM is provisional anyway and will be rewritten the week Ryan publishes the design files; the three dead links are to v2 parts shown only as 'nearest V1E part, WRONG width for v3', and the ten redirects still resolve to the right forum posts. Nobody has complained.

**Cost of delay.** Each quarter is another quarter of a public shopping plan sending V1E customers to 404s under a verified banner, and the forum topic slug has already been renamed once, so the redirect count only grows.

**Evidence.** `zenxy-v3/README.md:70`; `zenxy-v3/README.md:122`; `zenxy-v3/README.md:123`; `zenxy-v3/README.md:139`; `tools/README.md:78`; `tools/check-links.ps1:436`

<a id="v1e-w2"></a>
### V1E-W2 · The link checker's Amazon MANUAL behaviour is documented in committed docs but has sat uncommitted for 111 days

`drift` · last substantive touch **2026-07-27** (111 days) · route **`just-do-it`** · who `dec`

```text
Problem: Anyone who clones this repo gets a checker that reports an Amazon 2xx as OK, while two committed documents tell them it reports MANUAL and warn at length that a 2xx from Amazon proves nothing.
Cause: 184 lines of check-links.ps1 and 38 lines of tools/README.md implementing MANUAL, per-host throttling and the honest user-agent were written on 2026-07-27 and never committed; the zenxy-v3 README describing the behaviour was committed on 2026-11-07 regardless.
Fix: Review the working-tree diff in tools/, commit it, and confirm the documented statuses table lists MANUAL alongside OK, REDIRECT, BROKEN, BLOCKED and UNGROUNDED.
Impact: The repo's documentation and its only tool agree again, and the dead-Amazon-link trap the author spent a page documenting actually fires for other people.
Risk: The diff is the owner's in-flight work and may be mid-thought; committing it without their say could publish a half-finished policy, and the working tree is the only copy that exists.
Goal: git status is clean for tools/, git show HEAD:tools/check-links.ps1 contains MANUAL, and the statuses table in tools/README.md lists it.
```

**What its age means.** The working-copy mtime is 2026-07-27 13:11, the same day as the last tools commit, so this is not fresh WIP: it is 111 days of finished-looking work held back, during which the author committed a document describing it as shipped. Uncommitted work has no backup and no history.

**Why this route.** The code is written and runs correctly today (verified: tools/README.md reported manual=1, exit 0), so the remaining work is a read of the diff and one commit; the only reason it is not a pure dev task is that the diff belongs to the owner.

**Steelman against.** If the author deliberately held this back because the Amazon policy is still being argued with themselves, committing it freezes a stance they had not settled; the behaviour also makes the tool noisier (six MANUAL rows on the ZenXY BOM) and a cautious author may prefer that out of the default path.

**Cost of delay.** Every day the working tree is the only copy of the best version of the repo's only tool, and the committed docs stay wrong for anyone who reads them.

**Evidence.** `tools/check-links.ps1:33`; `tools/check-links.ps1:344`; `tools/README.md:33`; `zenxy-v3/README.md:244`

<a id="v1e-w3"></a>
### V1E-W3 · Three incompatible licences are asserted over one public tree, one of them Noncommercial and inherited from a fork

`irreversible` · last substantive touch **2022-08-16** (1552 days) · route **`just-do-it`** · who `dec`

```text
Problem: A reuser cannot tell what licence governs any file here: the root says MIT, zenxy-v3 says CC BY-SA 4.0 'matching the V1 Engineering docs', and a folder forked from someone else's Printables model says CC BY-NC-SA 4.0, which MIT cannot grant.
Cause: Four years of folders arrived with whatever licence their upstream or their author felt right, and the 2022 root MIT file was never scoped to say what it does and does not cover.
Fix: Have the owner rule folder by folder, then record it: a LICENSES section in the root README mapping each top-level folder to its licence, and a SOURCE.md for each third-party drop (BTT sensor, rowokii spool holder, niget2002 filament guide, Voron parts, Jamie's strut generator) naming the upstream URL and terms.
Impact: Reusers and remixers get a straight answer, upstream authors get the attribution their terms require, and the repo stops implicitly relicensing other people's work.
Risk: The honest answer may be that the Noncommercial folder cannot stay under a repo offering MIT, which could mean carving it out or removing it; and once stated, the mapping is a public commitment that is awkward to walk back.
Goal: Every top-level folder's licence is stated in one place, every third-party geometry folder has a SOURCE.md with an upstream URL and terms, and no two statements in the repo contradict.
```

**What its age means.** The MIT-versus-Noncommercial contradiction has existed since the repo's second day and became three-way on 2026-07-27. Every file published in those 1552 days inherited it, and publication is the part that cannot be undone by an edit.

**Why this route.** Writing the mapping is half an hour once the answers exist, but the answers are the owner's alone: only they know what they intended to grant and what they promised Jamie, BTT, rowokii and niget2002.

**Steelman against.** Nobody has ever asked, hobby CNC remixing runs on good manners rather than licence text, and a public per-folder licence table invites exactly the pedantic argument the author has happily avoided for four years. A single sentence in the root README saying 'per-folder licences win' would buy most of the value for a tenth of the work.

**Cost of delay.** Nothing visible, until it is not: each new folder compounds the contradiction, and the Noncommercial folder is the 63%-of-the-repo one that is still served by raw URL.

**Evidence.** `LICENSE:1`; `zenxy-v3/README.md:253`; `lowrider3/strut-plate-variable/README.md:38`; `mp3dp-v4/mods/filament-guide/specs/btt-smart-filament-sensor/SOURCE.md:8`; `mp3dp-v4/mods/filament-guide/STORY-LOG.md:15`; `mp3dp-v4/mods/rowokii-parametric-spool-holder/LICENSE.txt`

<a id="v1e-w4"></a>
### V1E-W4 · The repo's live GitHub Pages site has served the word 'test' from its root for 1402 days

`fossil` · last substantive touch **2023-01-13** (1402 days) · route **`just-do-it`** · who `dec`

```text
Problem: https://aaronse.github.io/v1engineering-mods/ returns 200 and the single word 'test', and the site also publishes a stale 2023 index and a page whose body is an alert() script tag.
Cause: index.html was created on 2023-01-13 as a one-line Pages experiment alongside index.md, Pages was left switched on, and nothing ever pointed back at either file so nobody saw them again.
Fix: Decide what the site is for, then either make index.html a redirect to the README or a real landing page, or delete index.html and mp3dp-v4/test.md and let Pages serve the README, or turn Pages off.
Impact: A link that is already public stops embarrassing the collection, and whichever answer the owner picks becomes the one front door instead of three competing ones.
Risk: Turning Pages off breaks any forum post or bookmark pointing at the github.io host; deleting index.html changes what Jekyll serves at the root, which is a visible change to a live URL.
Goal: A fetch of the Pages root returns either a real landing page or a 404, and no page served by this repo contains a script tag or a 2023 index.
```

**What its age means.** One commit, 1402 days ago, never revisited, and publicly serving the whole time. This is the clearest case in the repo of cold meaning unwitnessed rather than settled: nobody has looked at this URL in nearly four years.

**Why this route.** Each of the three outcomes is minutes of work, but the choice between them is the owner's (the Pages setting is theirs alone, and only they know whether the github.io URL was ever shared).

**Steelman against.** A site nobody visits harms nobody, github.io/<repo> is not a URL anyone guesses, and the GitHub repo page is the front door everyone actually uses. Deleting index.html to expose a stale index.md trades one wrong landing page for another.

**Cost of delay.** Nothing much, beyond four years becoming five.

**Evidence.** `index.html:1`; `index.md:1`; `mp3dp-v4/test.md:1`; `README.md:1`

<a id="v1e-w5"></a>
### V1E-W5 · Two committed scrape snapshots republish a third party's front-end keys, and the scraper that made them is unmaintained

`orphan` · last substantive touch **2025-04-21** (573 days) · route **`just-do-it`** · who `dec`

```text
Problem: Two saved Printables pages committed as scraper reference output carry that site's public client configuration, including an analytics key, an error-reporting endpoint, an OAuth client id and two site keys, and the scraper that produced them has unpinned dependencies and has not run since 2025-04-21.
Cause: The snapshots were committed deliberately, as insurance against Printables changing its page layout, and nobody looked at what else a whole saved page contains.
Fix: Have the owner rule on the scraper's future, then either delete both snapshots or replace them with the small extract the script actually parses, and mark find-step-files as a one-shot whose durable deliverable is the .step file list already in its README.
Impact: The repo stops redistributing another site's client configuration, and a reader can tell at a glance that the scraper is a historical artifact rather than a tool to run.
Risk: Deleting the snapshots removes the layout reference the author kept them for; and because they are in git history, a scrub of the working tree alone does not remove them from a clone, so a complete removal means rewriting history on a public repo.
Goal: No tracked file in this repo contains another site's keys or client configuration, and find-step-files states its status and pins or drops its dependency list.
```

**What its age means.** 573 days public and unexamined. The scraper's own README calls scrapers like this brittle, so the tool is almost certainly already dead; the snapshots it left behind are the part still doing something, and what they are doing is not what was intended.

**Why this route.** Removing or trimming two files is minutes, but the first step is a ruling: the owner has to choose between keeping the layout reference, scrubbing the working tree only, or rewriting public history, and only they can authorise the last.

**Steelman against.** These are not the owner's secrets and not secrets at all: they are Printables' own public front-end configuration, served to every visitor's browser, so republishing them in a 575-day-old saved page adds essentially nothing to their exposure. The honest reading is tidiness and good manners, not a breach, which is why this is not filed as on fire.

**Cost of delay.** Nothing measurable. The cost is that the repo's own stated policy about being a good guest to other people's servers is contradicted by a file sitting in it.

**Evidence.** `lowrider4/mods/find-step-files/example-files-200.html:159`; `lowrider4/mods/find-step-files/example-models.htm:936`; `lowrider4/mods/find-step-files/requirements.txt:1`; `lowrider4/mods/find-step-files/README.md:8`; `tools/README.md:57`

<a id="v1e-w6"></a>
### V1E-W6 · The repo's front door omits 11 of 16 populated sections, and 15 content folders are named in no document at all

`doc-rot` · last substantive touch **2024-11-10** (735 days) · route **`batch`** · who `dev`

```text
Problem: A reader arriving at the README cannot find most of the repo: it lists Tools, ZenXY v3, LR4 and LR3 and omits mp3dp-v4's 425 files entirely, lowrider4/README.md tells them to go rummage around the folders, and 15 folders holding about 90 files are mentioned in no markdown file anywhere.
Cause: Four overlapping hand-maintained indexes (README.md, index.md, lowrider3/README.md, lowrider4/README.md) each drifted at its own rate while folders kept arriving, and nothing ever checked that a folder with files is reachable from a document.
Fix: Add a generated section index listing every folder that holds files, with its file count and its own README link where one exists, and a coverage check that exits non-zero while any such folder is unreferenced; keep the four hand-written indexes for the prose they carry.
Impact: Everything in the repo becomes findable by a stranger and by an agent, and the collection stops silently swallowing work the author did.
Risk: A generated index of 60-odd folders can read as noise next to the curated lists, and a coverage gate will be loud on the day it lands; folder names alone do not say what a mod is, so the generated rows will be thin until somebody writes the one-liners.
Goal: Every folder in the repo that holds files is reachable from the root README in at most two clicks, and a coverage check over the repo exits 0.
```

**What its age means.** The last attempt to organise the indexes was 735 days ago (commit 'Organizing and cleaning up collections of LR3 and LR4 mods'), and it ended with a note in the LR4 index telling future readers to assume it is stale. The staleness is declared, not hidden, and has been true for two years.

**Why this route.** The work is gated by a command that can give an exit code: a coverage check that lists folders holding files and unreferenced by any .md, exiting non-zero while the list is non-empty, which today would print 15 folders.

**Steelman against.** This is a personal scratch collection and its author navigates it by memory and by file system, not by index; a generated index is a second thing to maintain, and the 15 unreferenced folders may be deliberate dead ends rather than lost work. GitHub's own folder browser already does most of what a generated index would.

**Cost of delay.** Every quarter adds folders, so the gap and the cost of closing it both grow; meanwhile work the author did (41 files in mp3dp-v4/mods/case, 18 in dupont-mount) stays invisible to the forum community the repo exists for.

**Evidence.** `README.md:4`; `lowrider4/README.md:7`; `lowrider3/README.md:12`; `index.md:1`; `mp3dp-v4/mods/case`; `lowrider3/controller-case`

<a id="v1e-w7"></a>
### V1E-W7 · The repo's one story log is pre-schema and the repo has no agent instructions to carry the format rules

`drift` · last substantive touch **2026-10-06** (40 days) · route **`batch`** · who `dev`

```text
Problem: storylog verify warns that mp3dp-v4/mods/filament-guide/STORY-LOG.md is not a storylog log yet, no pre-commit hook runs the check, there is no STORY-DECISIONS.md or decisions: key saying what is true now, and the repo has no AGENTS.md or CLAUDE.md, so every agent session re-derives the layout from scratch.
Cause: The log was written by hand in the legacy newest-first shape on 2026-10-06, before or without the migration step, and this repo is the only one in its family with no agent instructions file at all.
Fix: Run storylog migrate on the log, install the hook, add the true-now file or the decisions: header key, and add an AGENTS.md carrying the storylog AGENTS snippet plus this repo's own conventions.
Impact: The log becomes machine-readable, so collate can harvest its routed lines for the forum topic and the YouTube channel, and an agent opening this repo starts from instructions rather than from 1940 files.
Risk: Migration rewrites a file whose value is its prose, and the house format may fit a software project better than a one-entry hardware log, so the format could end up costing more ceremony than the log is worth.
Goal: storylog verify . prints 0 errors and 0 warnings, .git/hooks/pre-commit calls it, and AGENTS.md exists carrying the snippet.
```

**What its age means.** The log is 40 days old and was written after the practice it does not follow, which makes this drift at birth rather than decay. The practice (v0.1, 2026-11-12) was written about exactly this: 11 of 30 logs under E:/git are still legacy, and no repo runs verify in a hook.

**Why this route.** Every part of the fix is checked by one command with an exit code (storylog verify .), which today exits 0 with one warning and must exit 0 with none.

**Steelman against.** One 46-line log with one entry does not need an index, a decisions file and a hook; the ceremony could outlast the log. The migration also only pays off if something downstream actually harvests the routed lines, and today nothing does, which is the practice's own complaint.

**Cost of delay.** The log is the only place the v5 PTFE reversal is recorded, and the longer it stays unreadable by the tools the more likely the next entry is never written at all.

**Evidence.** `mp3dp-v4/mods/filament-guide/STORY-LOG.md:15`; `mp3dp-v4/mods/filament-guide/STORY-LOG.md:43`; `mp3dp-v4/mods/filament-guide/README.md:58`; `E:/git/azab2c-private/practices/story-logs.md:27`

<a id="v1e-w8"></a>
### V1E-W8 · Three tuning values on the live MP3DP v4 are marked unknown in its config, the oldest for 1269 days

`untested-assumption` · last substantive touch **2023-05-26** (1269 days) · route **`just-do-it`** · who `op`

```text
Problem: The printer that produces the STLs and G-code this repo publishes runs with rotation_distance marked TODO:??? since 2023-05-26, pressure_advance carrying 'Figure out what value to use' since 2025-02-19, and z_tilt positions marked a rough estimate since 2023-05-23.
Cause: Each value was set well enough to print and the calibration that would settle it needs the machine, a test print and an hour, so it kept losing to whatever was being built that week.
Fix: Run the three standard Klipper calibrations on the machine (extruder rotation_distance by measured extrusion, a pressure-advance tower, and measured z_tilt positions), commit the measured values, and delete the TODO comments.
Impact: Extrusion accuracy and corner quality stop being guesses on the machine whose output other people print, and the repo's most-revised file stops advertising three unknowns.
Risk: Calibration changes dimensional results, so parts printed before and after will differ slightly; and the gear_ratio line commented out on 2025-02-19 while chasing over-extrusion suggests the extruder story is not fully understood, so a measurement may surface a bigger problem.
Goal: printer.cfg carries measured values with the date and method in the comment, and no TODO remains on rotation_distance, pressure_advance or z_tilt.
```

**What its age means.** git blame dates the three lines to 2023-05-26, 2025-02-19 and 2023-05-23, so these have survived 30 revisions of the file, including a commit six days ago that carefully measured axis travel by eye. The author clearly does measure when they sit down to it; these three just never came up.

**Why this route.** The procedures are standard and documented upstream, so there is nothing to study; the work simply cannot be done without the physical printer, filament and a few hours, which makes it the owner's to execute rather than an agent's.

**Steelman against.** The printer prints well enough that four years of parts came off it, pressure_advance at 0.03 is a reasonable value rather than a wrong one, and a TODO comment on a working machine is a note to self, not a defect. Nobody else runs this config verbatim.

**Cost of delay.** Low and slow: every print until then carries a small unknown in extrusion and bed tilt, and the most recent TPU failure in the story log was a feed problem, which is the same neighbourhood.

**Evidence.** `mp3dp-v4/klipper/printer.cfg:186`; `mp3dp-v4/klipper/printer.cfg:194`; `mp3dp-v4/klipper/printer.cfg:196`; `mp3dp-v4/klipper/printer.cfg:371`; `mp3dp-v4/todo.txt:1`

<a id="v1e-w9"></a>
### V1E-W9 · An LR4 drag-chain design and a vac-hose calculation sheet have sat untracked in the working tree for over 600 days

`orphan` · last substantive touch **2025-03-01** (624 days) · route **`just-do-it`** · who `dec`

```text
Problem: lowrider4/mods/drag-chain/drag-chain.scad (2025-03-01) and lowrider4/mods/vac-hose/drag-vac-hose.MD (2025-02-09) exist only in this working tree: no commit, no branch, no backup, and no document mentions either.
Cause: Both were created mid-project and never added, and because git status shows them as untracked rather than modified they read as noise in every status check since.
Fix: Have the owner say which to keep, then commit the keepers with a one-line README saying what they are and discard the rest, and delete the two empty untracked directories (v1e-10/, mp3dp-v4/mods/2026-min-spool-holder/) while there.
Impact: Two years of design work either gains a history and becomes findable, or stops showing up in every status check pretending to be pending work.
Risk: The .scad may be an abandoned dead end the owner does not want published, and the .MD is raw arithmetic with a shopping link rather than a document; committing either as-is publishes scratch.
Goal: git status on this repo shows no untracked files under lowrider4/, and anything kept is committed with a sentence saying what it is.
```

**What its age means.** 624 and 644 days by file mtime, with no git history at all, on a machine whose repo is otherwise the backup. If this disk died today these two files are what the repo would lose, and nobody would know they had existed.

**Why this route.** Committing or deleting two files is a minute's work; the ruling on which is the owner's, because only they know whether the drag chain was abandoned for a reason.

**Steelman against.** A 7 KB .scad and a page of arithmetic are not much to lose, the author has had 624 days to commit them and chose not to each time, and a repo that publishes every scratch file is worse to read than one that leaves them on the floor.

**Cost of delay.** Unbounded in the small: the only copy is one disk failure from gone, and it will keep costing a second of attention in every git status until it is resolved.

**Evidence.** `lowrider4/mods/drag-chain/drag-chain.scad:1`; `lowrider4/mods/vac-hose/drag-vac-hose.MD:1`; `lowrider4/README.md:7`

---

## Considered and dropped

| Looked at | Why it did not clear the bar |
|---|---|
| Retire or relocate the 1224 generated strut SVGs (27 MB, 63% of tracked files) | Their stated consumer is gone, and that is verified rather than suspected: docs.v1e.com/lowrider/calculator/ and its calculator.js contain no reference to aaronse, strut-plate-variable or raw.githubusercontent, and the repo's own wording is already past tense ('Was used to enable fast downloading', README.md:26). But the raw URLs still return 200, forum posts nobody can enumerate may deep-link them, and removal buys only clone time on a 371 MB .git. Deleting a working public URL to save disk is the wrong trade, so this is a finding, not work. |
| Rewrite the root-absolute /folder/README.md links in the four index files | I expected these to 404 on github.com and checked: GitHub rewrites them, serving href="/aaronse/v1engineering-mods/blob/main/tools/README.md". They work where it matters. They would break in a raw markdown viewer or an editor preview, which is not where anyone reads them. |
| Tidy mp3dp-v4/README.md (978 lines, eight TODO and TBD markers) | It is a build journal, and a journal with open questions in it is doing its job. Rewriting it would cost days and destroy the dated texture that makes it useful; the TODO markers are notes to self, not promises to a reader. |
| Remove the committed klippy.log (99 KB, 2023-12-20) and klipper/bugs/230526-config_max31865 | Swept both for passwords, API keys, tokens, SSIDs, IPv4 literals and e-mail addresses: nothing. A dated debug artifact next to the config it describes is evidence, and 99 KB is not a problem worth a commit. |
| Shrink the 371 MB .git history | The size is the direct consequence of a deliberate stance: committing G-code, STLs and F3D files so makers can download exactly what was printed. Rewriting history on a public repo to save clone time fails the cost test by a wide margin. |
| Chase the remaining cold TODO markers (btt-octopus-v1.1 image note, lowrider3/idex 'so much to do', kinematic-mount's 2024-10-28 pivot note) | These are honest self-documentation of paused or abandoned side projects. The kinematic-mount README in particular already records why the author walked away from the setup it describes, which is the most useful thing it could say. |
| Record a collection date in the V1E parts library snapshot used for -LibraryPath grounding | Real and load-bearing (the snapshot is the ground truth for UNGROUNDED, has no date, and still lists three handles that are 404 live), but the file lives in the sibling new-zenxy repo and this scout writes nothing there. The consequence for this repo is folded into V1E-W1. |
| Finish federating mp3dp-v4/mods/filament-guide into Maker Galaxy (project.json, STORY-DECISIONS.md, STORY-LOG-INDEX.md) | The layout is half-adopted and registered nowhere, but the mod is Fusion-authored with no .scad, so the generated-parameters half of that contract cannot apply to it at all. Whether a non-parametric mod should federate is a question for the hub repo, not work for this one; the story-log half is V1E-W7. |

## Caveats

Three limits on the above. First, the 404 and redirect counts for zenxy-v3/README.md are a single measurement by the repo's own tool at 2026-11-15; v1e.com began answering 429 to my follow-up requests, so per the tool's own policy I did not re-request to confirm by hand, and the tool classifies 429 as BLOCKED rather than BROKEN, so the three 404s landed before the limit. Second, I did not run lowrider4/mods/find-step-files/get-step-files.py, because it would mean installing playwright and cloudscraper; its brittleness is inferred from its own README and its unpinned requirements, not observed. Third, the four pre-existing uncommitted paths (modified tools/README.md and tools/check-links.ps1, untracked lowrider4/mods/drag-chain/ and lowrider4/mods/vac-hose/drag-vac-hose.MD) were left exactly as found and are themselves candidates V1E-W2 and V1E-W9; the checker behaviour I verified by running is the working-tree version, not HEAD's. onFire is deliberately empty: the nearest thing to an exposure is another site's public front-end configuration inside a 573-day-old saved page (V1E-W5), which no single operator action meaningfully undoes.

## Other fields

**isBaselineReal.** `true`
