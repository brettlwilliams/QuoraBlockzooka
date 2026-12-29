# Quora Watch — agent setup guide

Give this file to an agent that can use a browser and keep lists. It sets up the Quora moderation workflow in this repo. Read these three files first, in this order:

1. `agent/SETUP_GUIDE.md` — this file: the contents, tools, workflow, and hard rules.
2. `agent/quora_watch.md` — the full classification rules and the standard Red evaluation procedure. This file is the authority. The guide only sums it up.
3. `agent/quora_guys.md` — the defined "guys" types. Each type is a standing Red trigger.

## What this repo gives you

- `agent/quora_watch.md` — classification rules, the standard Red evaluation procedure, the scan workflow, Space handling, and field notes.
- `agent/quora_guys.md` — the guy-type definitions. Each is a standing Red trigger.
- `agent/scan_settings.json` — scan settings: block cap, wave cap, followers per Red, batch sizes, and waits. You can edit it. The workflow reads it fresh each run.
- `red_list/profiles.txt` — red-listed profile URLs (blocked), newest first.
- `yellow_list/profiles.txt` — yellow-listed profile URLs (watch), newest first.
- `green_list/profiles.txt` — green-listed profile URLs (known good), newest first.
- `red_list/spaces.txt` — red-listed Space URLs (content farms), newest first.
- `green_list/spaces.txt` — green-listed Space URLs (verified legitimate), newest first.
- `source_list/spaces.txt` — source Space URLs (troll-hunting/alert spaces, swept for leads).
- The bookmarklet install page (https://brettlwilliams.github.io/QuoraBlockzooka/bookmarklet.html) — the six browser tools below.

## The tools

Install: drag a button on the install page to the bookmarks bar. Click it on the matching Quora page. Each tool is also a `.js` file under `blockzooka/` in the source repo.

- **block** (`blockzooka/block.js`): On a user's profile page: automate the multi-click block flow (More menu → Block → confirm).
- **blockzooka** (`blockzooka/blockzooka.js`): Paste a list of profile URLs and automate blocking all of them.
- **contributorslist** (`blockzooka/contributorslist.js`): On a Quora Space: collect the profile links of the Space's contributors.
- **extractSpaceReports** (`blockzooka/extractSpaceReports.js`): Profile scraper for Quora Space feeds: extract profile links from Space posts.
- **followerslist** (`blockzooka/followerslist.js`): On a user's profile: collect the profile links from the followers list.
- **spacemute** (`blockzooka/spacemute.js`): On a Quora Space: automate muting the Space.

## Operating workflow

1. **Collect candidates** — the home feed, notifications, and the source
   Spaces (recent posters in each).
2. **Check the lists before you open anything.** Check each profile against the Red, Yellow, and Green lists and the seen-URLs record. Check each Space against the Red and Green Space lists. Remove all that are already classified. Never sweep Green Spaces. Never re-check Green profiles.
3. **Assess only unclassified profiles.** Use the standard Red evaluation procedure in `quora_watch.md`. Work **log-first**: go straight to the edit log. Use identity, content, and Spaces checks only if the log does not settle the verdict. Instant header verdicts apply: ban is Red; owner-follows is Green; a BLOCKED badge on an unclassified profile is Red, pre-existing and left untouched; celebrity name or photo identity is Red. Act as soon as the verdict is clear. Skip steps that cannot change it.
4. **Red, with high confidence:** collect the first 20 unclassified follower URLs before you block. Snowball outwards from there. Block, and check the block on the page. Report to Quora only for spam or sexual-abuse-material verdicts, and only in the current run. In assessment-only mode, assess 150, block and report none, red-list Reds, and still collect their first 20 unclassified followers.
5. **Yellow** → watch list. **Green** → known-good list, never re-checked.
6. **Follower sweeps:** each confirmed Red triggers a sweep. List-check its first unclassified followers first. Assess each one, file it, then block it. Work in waves under the block cap in `scan_settings.json`. A guy-type match triggers a wider sweep: up to 100 followers, each assessed on its own. Never expand to followers' followers.
7. **Farm Spaces:** a Space that matches the farm fingerprint triggers a sub-scan. Assess its admins, moderators, and frequent posters. Then red-list and mute the Space. Block the Red operatives.

## Hard rules

- Red needs **high confidence** in a fake operation: spam, identity
  fraud, extraction, romance-bait, survey spam, thin identity + bait,
  fabricated credentials + financial bait, bot behavior, AI-slop/engagement
  farming, content-farm operation, racist content, sexual abuse material,
  Red-Space concentration, troll accounts, guy-type matches, farm Spaces,
  clear disruption, or a Quora ban (a ban is Red by itself).
- **Never Red on political viewpoint alone.** Partisan commentary backed by
  real identity signals is not Red.
- **When in doubt between Red and Yellow → Yellow.**
- **The account owner's follow is an automatic Green** — no assessment.
- **Pre-existing blocks are never touched**: record them, never unblock.
- **Guy-type match is Red at once**, then run the wider follower sweep.
- **Report after block:** only spam or sexual-abuse-material verdicts. Only profiles blocked in the current run. If Quora rate-limits you, stop all reporting for 12 hours. Block only in that time.
- **Never run two browser sessions on Quora at once.** They share one browser profile and corrupt each other's state.

## Defined guy types (13)

Each type is a standing Red trigger. A profile that matches most traits is Red at once. Full definitions: `agent/quora_guys.md`.

- **Guys** (the Billy Flowers type): A fake troll account with a joke name, fake job claims, and shock-humor content in bursts is Red at once if it matches most traits below.
- **Anti-Leftoid** (polemic-guy type): A fake troll account branded as the attacker of a named ideological enemy, with burst bait content, is Red at once if it matches most traits below.
- **Musical Theater** (template-spam guy type): A fake troll account that repeats one stage-musical question template dozens of times is Red at once if it matches most traits below.
- **streets of** (pity-bait guy type): A fake troll account that repeats homeless pity-bait questions built on one streets template is Red at once if it matches most traits below.
- **Burn for eternity** (damnation-bait guy type): A fake troll account that repeats damnation-bait questions with only the target swapped is Red at once if it matches most traits below.
- **Former Democrat** (conversion-pitch guy type): A fake troll account that claims it changed political sides to persuade others, acts in one burst, and repeats question templates is Red at once if it matches most traits below.
- **Proud Minority** (manufactured-minority-identity guy type): A fake troll account that brands itself with a made-up "proud minority" identity and uses that claim as cover for grievance bait is Red at once if it matches most traits below.
- **Memes** (follow-bait meme-farmer guy type): A sockpuppet troll account that repeats follow-bait comments in bursts and posts a meme-aggregator content mix is Red at once if it matches most traits below.
- **Gender-bait** (manosphere provocation-bait guy type): A sockpuppet troll account that repeats gender-grievance provocation templates and amplifies rage-bait in meme Spaces is Red at once if it matches most traits below.
- **Slogan-bait** (partisan-slogan bait guy type): A fake troll account that uses a political slogan as its identity and posts only bait questions to anger an out-group is Red at once if it matches most traits below.
- **Strong Prisoner** (prison-restraint hypothetical guy type): A fake troll account that repeats prison-restraint hypothetical questions with only the strong subject and restraint condition swapped is Red at once if it matches most traits below.
- **Prison privatization** (jurisdiction-swap bait guy type): A fake troll account that repeats a prison-privatization pitch question with only the jurisdiction swapped is Red at once if it matches most traits below.
- **Incel** (sexlessness-grievance guy type, deliberately broad): A profile whose output is dominated by repeated first-person grievance questions about involuntary celibacy, dating failure, and withheld manhood is Red at once if it matches most traits below.

## Rules-file map (`agent/quora_watch.md`)

- Companion files
- Glossary
- Workflow — check the lists BEFORE opening anything
- 🔴 Red evaluation procedure (canonical — every profile assessment follows these steps)
- 🔴 Red — block immediately
- Reference examples
- 🟡 Yellow — compact (for briefs)
- 🟡 Yellow — watch
- 🟢 Green — known good
- 🟢 Green Spaces — never swept
- 🔍 Source Spaces — swept for leads
- Field notes

## Staying current

Each sync rebuilds this guide from the live definitions. So the guy list and section map always match `quora_watch.md` and `quora_guys.md`. The definitions are the source of truth. Review the fixed text (workflow, hard rules, tool uses) when the rules change.
