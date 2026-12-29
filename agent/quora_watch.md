# Quora Watch — agent rules

Use these rules to classify profiles from a Quora home feed and notifications. Give this file to an agent that can use a browser and keep lists. The list files hold the verdicts.

## Companion files

- `quora_guys.md` — the defined "guys" types. Each is a standing Red trigger.
- `red_list/profiles.txt` — red-listed profile URLs (blocked), newest first
- `yellow_list/profiles.txt` — yellow-listed profile URLs (watch), newest first
- `green_list/profiles.txt` — green-listed profile URLs (known good), newest first
- `red_list/spaces.txt` — red-listed Space URLs (content-farm fingerprint), newest first
- `green_list/spaces.txt` — green-listed Space URLs (verified legitimate communities), newest first
- `source_list/spaces.txt` — source Space URLs (troll-hunting/alert spaces swept for leads), newest first

## Glossary

Use these terms the same way in both files.

- **Cadence:** the timing pattern of posts or actions.
- **Burst cadence:** many actions in a short time, minutes apart.
- **Template:** set wording reused with small changes.
- **Sockpuppet:** a fake account one person runs.
- **Pseudonymous:** using a made-up name, not a real name.
- **Polemic:** strong attack writing against a person or group.
- **SEO:** search-engine optimisation. It means content made to rank high in search results.
- **AI-slop:** low-quality content made with AI.
- **Thin identity:** very little personal detail. Signs include a default avatar, no bio, and few or no followers. Each rule states its exact signs.
- **Red at once:** mark Red right away, with no more checks.
- **Collect:** gather profile URLs before you assess or block.

## Workflow — check the lists BEFORE opening anything

Follow these steps in order for every scan.

### Collect and check first

1. Collect candidate profile URLs from the feed, notifications, and Space sweeps. Do not open any profile pages yet.
2. Check every candidate against the seen-URLs record and the Red, Yellow, and Green lists. Check every Space against the Red Spaces and Green Spaces lists. Check both the live files and the archives. Remove everything that is already classified. Never sweep Green Spaces.
3. Open and assess only profiles that are not yet classified. Never re-check Greens.

### Treat Spaces and their rosters carefully

4. Never re-mute a Space that is already on the Red Spaces list. Never re-block its roster. The roster is its list of admins and moderators.
   - Check admin roster URLs against the lists first.
   - Skip admins who are already Red. They are already blocked.
   - Flag Green-listed admins to the owner instead of blocking them. Their verdicts conflict.
   - Assess Yellow admins normally, through the standard procedure. Never upgrade them automatically.
   - A farm-admin verdict still needs its own high-confidence assessment. Apply the formulaic and human-appearing admin/mod rules in step 5 of the Red evaluation procedure.
   - Only assess unclassified admins as new cases for Red. Block them if they are Red.

### Verify URL identity

5. Never assess or block a profile URL that you guessed from a name search.
   - Search typeahead means the suggestions that appear as you type.
   - If you could resolve a candidate URL only through search typeahead, mark it unverified.
   - Confirm that the profile identity matches the expected person and context before you assess it.
   - If you cannot confirm it, skip it.

### File pre-existing blocks as Red

6. Pre-existing blocks changed on. A profile page may show that the profile is already blocked. It may show a BLOCKED badge, or “Unblock” in the menu.
   - File it Red, even if it matches no other Red criterion. The block itself is the verdict.
   - File the URL in the Red list, in `preexisting_blocked`, and in the seen-URLs record.
   - Leave the block untouched. Never unblock it.
   - Never re-file already-classified profiles on this basis.
   - If you spot a Green-listed profile blocked, flag it to the owner as a conflict. Do not move it to Red automatically.

## 🔴 Red evaluation procedure (canonical — every profile assessment follows these steps)

Browser tasks cannot read the rules file. So every assessment brief pastes this section in full, word for word. There is exactly one definition of how to evaluate a Red. This is that definition.

### How to work the steps

- For each unclassified profile, work the steps in order.
- Act as soon as you reach a verdict with high confidence. This is the short-circuit rule. Skip steps that can no longer change the outcome.
- **Log-first:** jump directly to the edit log for any profile you collect. Use the log to evaluate Red, Yellow, or Green. If the profile is Red, go to its followers next. Then snowball outwards through a follower sweep.
- Use identity, content, and Spaces checks only as a fallback. Use them when the log does not settle the verdict.
- Read the profile header on the way to the log only for instant verdicts:
  - A ban notice means Red.
  - the owner follows the profile: Green.
  - A BLOCKED badge on an unclassified profile means Red, pre-existing.
  - A celebrity name or photo identity means Red.

### 1. Edit log first ()

Open the profile’s edit log directly. Evaluate Red, Yellow, or Green from the log. Look for:

- burst activity;
- repeated asking of the same question;
- the cadence and templates of questions, answers, and posts;
- spam, extraction, and romance-bait items;
- deletions and moderation reversions;
- harassment, hate, threats, and vandalism;
- persona or credential changes; and
- the join date and account age.

If the log settles a high-confidence verdict, act on it.

- If Red, collect followers and snowball outwards. Then block, in full mode.
- If Yellow or Green, file the profile and move on.

Fall through to the identity, content, and Spaces checks below only if the log is inconclusive, empty, or unavailable.

### 2. Identity check (fallback)

Read the bio and the avatar. Note whether the avatar is a real photo or a default letter. Read the credentials: employment, education, and location. Read the join date. Read the follower and following counts.

Note:

- fabricated or formulaic credentials, such as the “Heritage Researcher at X Research Centre” style;
- persona cycling — that means name or credential changes in the log;
- sockpuppet signals — a sockpuppet is a fake account one person runs, and signals include name-plus-number clones and an inconsistent identity; and
- impersonation of real or famous people.

### 3. Content-volume triage

This step was added on. Posts were added to the count the same day.

Read the profile’s question, answer, and post counts.

- If **all three** counts are below 100, the edit log already carries the signal. See step 1. For thin profiles, the log carries the real activity signal. That signal includes comments, bursts, and deletions. Decide from identity plus the log. Sample content as needed.
- If any count is 100 or more, go to content review, step 4.

### 4. Content review (fallback)

Read a sample of answers, questions, and posts.

#### Spam, survey spam, and bot behavior

- Note spam. Spam includes scam links and phishing. Phishing means tricking people into giving up private information. Spam also includes fake giveaways and financial fraud. It includes repetitive promotional content and link farming. Link farming means posting many links to gain traffic or ranking. It includes commercial solicitation and SEO/affiliate spam. Any confirmed instance counts.
- Note survey spam. That means brand-new accounts posting survey-style questions.
- Note bot behavior. That includes mass near-identical answers or posts. It includes copy-pasted content at scale. It includes bulk-dumped generated content. It includes inhuman output volume. It includes hundreds of formulaic questions posted minutes apart.

#### AI-slop and engagement-bait farming

- Note AI-slop farming.
- Fabricated farm-template credentials plus any slop means Red, regardless of volume.
- Otherwise, more than 5 long maudlin or sentimental posts means Red. Maudlin means overly sentimental. The posts must pair with AI-generated images.
- Note formulaic engagement-bait farming. That means high-volume templated sentimental or engagement-bait content. It is Red even with real identity signals.

#### Bait and fabricated credentials

- Note romance-bait solicitation. That means dating or relationship solicitation. Watch especially for fake job credentials or inbox solicitation.
- Note thin identity plus bait content. Bait questions, bait posts, or reposted bait from thin-identity accounts means Red. Zero content stays Yellow. The batch-created sock cluster rule is the exception.
- Note fabricated credentials plus financial bait.

#### Racist, sexual-abuse, and disruptive content

- Note racist content. That includes slurs, racial targeting, and sustained race-bait harassment.
- Note sexual abuse material. That includes child sexual abuse material. It includes questions or content that solicit child sexual abuse. It includes content that describes or eroticizes child sexual abuse. Any instance is Red.
- Violent sexual abuse material targeting adults is Red. Examples are rape or sexual-violence content, or sexual threats.
- Legitimate support, prevention, or legal discussion of abuse is **not** Red.
- Note clearly disruptive behavior. That includes harassment, hate speech, threats, and doxxing. Doxxing means publishing someone’s private information.
- Do not reproduce explicit material in reports. Note the indicator instead. For example, write “sexual content involving minors”. Then move on.

### 5. Spaces check (fallback)

Identify which Spaces the profile’s posts appear in. Cross-reference those Spaces against the Red Spaces list.

- A profile’s posts may concentrate in Red-listed Spaces. That is a strong Red indicator. It supports the content-farm operative verdict.
- One or two stray posts in a Red-listed Space stays Yellow.

#### Farm-Space participation

Participation in a farm Space is a Red indicator. the owner added this rule on. He refined it the same day per the Humanity case.

Serving as admin or moderator of a Red-listed farm Space counts as a Red signal. But it is **not** automatic.

- Formulaic admin/mod profiles are Red on participation alone. Block them. Formulaic means they follow a set template. Formulaic signs include:
  - templated taglines, such as “Forever Quoran” and “A believer in positive humanity”;
  - thin or implausible credentials;
  - industrial posting volume, in the tens of thousands;
  - massively inflated view counts; and
  - coordinated posting behavior.
- Human-appearing admins/mods are **never** blocked on farm association alone. Assess them on their own behavior. They may be unwitting participants. Or they may be genuine authors. The farm may be parasitizing those authors for content.
- You may doubt whether a farm admin/mod is formulaic or human-appearing. If so, do not block. Flag the profile to the owner.
- Association alone is not a Red signal for accounts with real identity signals. Assess each such account on its own behavior.

#### Exception: guilt by association for thin-identity accounts

the owner added this exception on.

A thin-identity account **is** Red on association alone if:

- it participates in a Red-listed Space;
- its posts appear in a Red-listed Space;
- it serves as admin, moderator, or contributor of a Red-listed Space; or
- its following list contains a Red-listed profile.

The thin-identity gate makes the association decisive. A human-appearing account is never blocked on association alone. Human-appearing means a real photo and credible credentials.

### 6. Verdict

Red requires **high confidence** on one or more indicators above.

- Never mark Red on political viewpoint alone. Partisan commentary backed by real identity signals is clear.
- When in doubt between Red and Yellow, choose Yellow.

A zero-history provocateur is Red regardless of volume. That means a brand-new profile with no bio, no followers, and no answers. It has nothing but bait questions. The bait glorifies violent criminals or sexual predators. Or it glorifies similarly disturbing content.

Troll-hunting Space flags support the verdict. But they are leads, not verdicts.

#### Quora ban = Red

The profile page may show that Quora has banned the account. It shows “This account has been banned”. That is a Red verdict by itself. Quora’s own moderation has confirmed the account.

File the profile as Red. Attempt the block. But banned pages usually offer no working Block action. In that case, file Red (banned) with no block step. The ban itself already neutralizes the account.

### 7. the owner’s follow is an automatic Green

The profile page may show that the owner follows them. It shows “Following”. Then put the profile straight on the Green list, with no assessment.

Assess a profile that merely follows the owner normally.

## 🔴 Red — block immediately

Use high confidence only. A profile is Red when it shows one or more of the criteria below.

- Never mark Red on political viewpoint alone. Partisan commentary backed by real identity signals is not Red.
- When in doubt between Red and Yellow, choose Yellow.

### Instant verdicts

- Quora ban: a profile shows Quora's "This account has been banned" notice. It is Red on the ban alone and needs no further assessment. Attempt the block if the page offers a working Block action. Banned pages usually don't offer one; in that case, the ban itself is the neutralization.
- Pre-existing block: a profile page shows a BLOCKED badge, or it shows 'Unblock' in the menu. It is Red on the badge alone. It needs no criteria match and no further assessment. File it Red and preexisting_blocked. Leave the block untouched. Never unblock it. Never re-file already-classified profiles on this basis.

### Fraud and spam

- Spam: scam links, phishing, and fake giveaways. Phishing means tricking people into giving up private information. Spam includes impersonator accounts promoting scams, financial fraud, repetitive promotional content, link farming, and commercial solicitation. Link farming means posting many links to gain traffic or ranking. It includes SEO/affiliate spam. Any confirmed instance counts. There is no minimum-volume qualifier.
- Extraction: repetitive off-platform contact solicitation, such as WhatsApp, Telegram, Zangi, etc. This is the romance or investment scam pattern: it moves a victim where Quora can't see.
- Romance-bait solicitation: dating or relationship solicitation content is Red. One style is "I'm single… looking for a serious relationship" posts; watch especially for posts paired with selfies. This is the romance-scam pattern: a thin-identity account solicits romantic contact. Confirmers include fabricated job credentials paired with the solicitation, such as a fake "USA Network" job, a fake "Submarine" job, or a fake "Dr" title. Confirmers also include inbox or contact solicitation, such as "Add me" and inbox requests.
- Survey spam: brand-new accounts are Red when their first or only activity is survey-style questions, such as health/pharma surveys and product surveys. This is commercial data-harvesting spam.
- Fabricated credentials + financial bait: fabricated employment or location credentials combine with crypto or financial bait content, such as "Manager at Investing" and "Lives in Swizland". That combination is Red: identity fraud in service of a financial scam.

### Fake identity

- Identity fraud: impersonating a real or famous person with fabricated credentials, such as a fake employer, fake education, or fake location. For celebrities, the celebrity-impersonation rule below applies; that rule needs no fabricated credentials.
- Celebrity impersonation (added; extended same day): the account's identity is a celebrity. That means the display name is the celebrity's exact name, with a role or number suffix or none — examples are "Actress-1", "Golfer", and "Country-Music" — and/or the avatar is the celebrity's photo or face. Such an account is Red whether it presents itself as the celebrity, as a fan account, or as a parody. It needs no fabricated credentials, scam, solicitation, or bait. Fan-style posts do not clear it. Disclaimers do NOT clear it, such as "fan account", "not the real X", and "parody". The account trades on the celebrity's identity either way. This rule does not cover a real person posting fan content under their own name: it fires on the account's identity being the celebrity's, not on the topic of its posts.
- Thin identity + bait content: a thin-identity account posts bait questions or bait posts. Thin identity here means a default avatar, no bio, and no followers. Such an account is Red: it exists to bait, not to participate. Volume doesn't matter. Reposted bait counts; reposting others' bait stories is bait content. Thin identity with zero content stays Yellow (dormant watch), except for a batch-created sock cluster, below.
- Batch-created sock cluster: two or more accounts share the same identity template, use identical credential formulas such as "[X] at Chief Executive Officers", share the same join window, and have matching thin or zero-content profiles. They are Red as a batch-created sock operation, even with zero content. The verdict rests on the coordination signal: the shared template across accounts is evidence of one operator manufacturing identities, and no genuine user independently invents the same credential formula in the same month. A lone account with a formulaic credential and zero content stays Yellow (dormant watch); the template match across accounts makes it Red, never the content of any one profile.

### Farming, bots, and inauthentic operation

- Clearly inauthentic / bot behavior: mass near-identical answers or posts, copy-pasted content at scale, bulk-dumped generated content, inhuman output volume, or engagement patterns that do not fit a real person. This includes bot-cadence question spam: hundreds of formulaic questions posted minutes apart, nearly all of them unanswered.
  - He posted 293 formulaic AGI-doom questions at machine cadence, used a fabricated "Cyber-Philosopher" persona with a credential that said "Cashier", and used a fake citation, "Bulletin of Atomic Scientists 09.07.2026".
  - Observed pattern: the question-only farm node: 800 questions, 0 answers, and 0 posts within weeks of account creation; a common Western first and last name; a default letter avatar and a completely blank profile; he follows each of his own questions immediately after posting it; near-duplicate How/Why variants seconds apart; AI template openers such as "Realistically, if..." and "Can I realistically..."; hyper-precise decimals; long, comma-separated noun lists; missing-space tokenization artifacts in his raw posts, such as "andwildwindhorses", fixed by a self text-edit about 1 minute later; and a topic mix of false-premise paleontology, ethnicity bait, race/political bait, and workplace-absurdity lists.
  - Third Observed pattern: the template-permutation question farm: 573 questions, 0 answers, and 0 posts; a common Western first and last name plus a number suffix; a default letter avatar and a completely blank profile; he follows each of his own questions immediately after posting it; 2–3 locked question templates, such as "Do you agree with [time units] [listing]?" and "What is the best part of [era] early/mid/late?"; numeric-range permutations reposted as near-duplicates (generations 1900–1919/1920–1939 reappeared as 1907–1926/1927–1946, and as 1901–1920/1921–1940); false-premise bait questions; mechanical one-word signature tags appended to most questions, such as "Revolution" and "Dictator", a generator-artifact tell; and near-zero engagement. Any future profile matching most of these signals is Red on the pattern.
- Burst activity + repeated same-question asking (added; loosened same day): an account's edit log shows burst activity — clusters of actions minutes apart, across a short window — OR the account repeatedly asks the same question, adding the same question multiple times, not merely similar questions. Such an account is Red; either signal alone suffices. The verdict rests on the mechanical operation (burst cadence or verbatim repetition; verbatim means word for word), never on asking provocative questions alone. A single accidental repost does not count as repetition.
- AI-slop farming at scale: more than 5 long, maudlin/sentimental posts paired with AI-generated images. Maudlin means overly sentimental. That's bot-like content farming; it is Red.
- Formulaic engagement-bait farming: high-volume posting of formulaic sentimental or engagement-bait content is Red, such as templated emotional stories, bait questions, engagement-bait commenting, and high-volume reposting. It is Red even when the profile shows real identity signals, such as a real photo and a filled bio: the farm pattern is in the content, not the identity.
- Content-farm operative: a profile is embedded in content-farm Spaces, posts mass-produced trivia or sentimental AI-slop across unrelated topics at farm volume, and uses fabricated formulaic credentials bearing no relation to the claimed identity, such as "Heritage Researcher at X Research Centre" and "Photographic Archivist at Kyoto Visual Heritage Center".
- Sentimental farm-slop: a profile has fabricated farm-template credentials, such as "X Researcher/Analyst/Designer at Y Research Centre / Heritage Studio / Institute", and posts sentimental, trivia, or AI-slop content. Such a profile is Red regardless of volume; no post-count threshold applies. The credential fabrication is identity fraud and the content is inauthentic farm output. The old ">5 long maudlin posts with AI images" rule still covers non-farm-template cases on its own.
- Industrial engagement-bait question farm with self-owned Space sink (added per Sulaksh investigation): a brand-new account produces thousands of items within weeks of creation; one observed case produced about 1.5K answers, 700 questions, and 780 posts in about 1 month. It posts questions minutes apart, in bursts, and locks questions to viral-prompt templates using emotional, confessional, or nature-trivia bait, such as "What is the pettiest thing you have ever done after a breakup?" and "What is one thing your grandmother did that you only understood years later?" Identity tells: a single first-name persona with no surname; a non-photo avatar, such as a cartoon or illustration; zero credentials filled in; and a near-zero social graph, meaning single-digit followers and 0 following. It has a self-owned Space it administers, which acts as the distribution sink — a sink is where its posts concentrate. The verdict rests on the inauthentic operation (machine-cadence output, template-locked bait, and a manufactured persona), never on asking questions alone. A real person asking genuine varied questions stays clear.
- Sweet-persona engagement-farm node (added per Elana Oviedo investigation): a brand-new account is built around a saccharine template persona; saccharine means overly sweet. Its bio uses an emoji-laden "simple woman with a loving heart" style, and it has a thin single-claim credential, such as one job with no education or location. It burst-posts across unrelated engagement themes — romance-fishing, partisan politics, and a saccharine intro post — within days of account creation. Tells: its questions are "followed" rather than asked, which is engagement farming, not knowledge-seeking; it amplifies other blocked slop accounts, meaning it follows and reshares them; and its theme mix is one no genuine casual user produces in a burst. The verdict rests on the inauthentic operation (a template persona, burst multi-theme bait, and an amplification network), never on political viewpoint or posting about dating. A real person writing genuine personal content stays clear.
- "Guys" — formulaic sockpuppet-troll archetypes; the defined types live in the companion file `quora_guys.md`. A sockpuppet is a fake account one person runs; an archetype is a defined type. A profile matching most of any defined type's traits is an immediate Red. Extract up to 100 of its followers first, assess each follower individually, then block the matches, subject to the block cap. Do NOT expand to the followers' followers.

### Abuse and disruption

- Racist content: slurs, racial targeting, or sustained race-bait harassment is Red. This is not viewpoint: partisan commentary backed by real identity signals stays clear, but racial abuse does not.
- Troll account (zero-history provocateur): a brand-new profile has no bio, no followers, and no answers, and nothing but provocative bait questions. It is Red when the bait glorifies violent criminals, sexual predators, or similarly disturbing content. The zero-history pattern plus disturbing bait is the signature; volume doesn't matter, because the account exists only to provoke. Troll-hunting space flags support the verdict.
- Clearly disruptive: harassment, hate speech, threats, and doxxing. Doxxing means publishing someone's private information.
- Sexual abuse material: child sexual abuse material is Red on any instance, as are questions or content that solicit child sexual abuse and content that describes or eroticizes child sexual abuse. Violent sexual abuse material targeting adults is Red, such as rape or sexual-violence content and sexual threats. Legitimate support, prevention, or legal discussion of abuse is NOT Red; the rule targets predatory or exploitative content. Assessors note the indicator and do not reproduce explicit material.

### Association and Spaces

- Red-Space association and guilt by association (guilt by association added): when you assess a new profile, check which Spaces its posts appear in. Posts concentrating in Red-listed Spaces are a strong Red indicator and support the content-farm operative verdict; a pattern of posting across red-listed Spaces points Red. For accounts with real identity signals, one or two stray posts in a red-listed Space stays Yellow, and such an account is never Red on association alone — real identity signals include a real photo, specific credible credentials, and a normal social graph; assess it on its own behavior. EXCEPTION: a thin-identity account is Red on association alone in two cases. Thin identity here means a default letter avatar, no bio, and a sparse profile with few or no followers (the Yellow-section thin definition), and the stray-posts Yellow carve-out does not apply to it. Case (a): it participates in a Red-listed Space — its posts appear there, or it serves as admin, moderator, or contributor; any posts in a Red-listed Space, or holding an operator role, are enough. Merely following a Red-listed Space does not count as participation. Case (b): its following list contains a Red-listed profile. Do not re-check already-classified profiles under this rule, except where the owner explicitly orders a re-check, such as the Yellow-list sweep.
- Content-farm Space: a Space matches the farm fingerprint, below. Then it triggers a sub-scan: assess the admin/moderator roster and the most frequent recent posters, not every poster. Then put the Space itself on the Red list (## Red Spaces in the list file) and mute the Space. Add every operative you assess Red to the Red profile list and block those operatives. Never visit Red-listed Spaces again; do no routine re-sweeps.

### How to assess

Edit-log review (log-first; supersedes the short-circuit wording): jump directly to the edit log for every collected profile and evaluate Red, Yellow, or Green from the log. If the profile is Red, go to its followers, then snowball outwards. Use identity, content, and Spaces checks only as a fallback, when the log does not settle the verdict. Abusive behavior in the edit history, such as harassment, hate, threats, and vandalism, counts toward Red or Yellow the same as profile content.

### After a Red verdict

- Follower sweep: when a profile is confirmed Red, open its followers list and collect the follower profile URLs before blocking. While collecting, note which follower entries have no Follow button: those profiles are already blocked, so skip the block step for them if they assess Red and file them as a pre-existing block, but still assess them against the Red criteria and still sweep their followers. List-check them first against the seen-URLs record and the red, yellow, and green lists and archives; skip already-classified followers and never re-assess them. Then collect and assess in one-visit browser tasks of about 20 profiles per task. For each Red you confirm, collect the first 20 unclassified followers per Red, as listed on the followers page, assess them against the Red criteria on the same visit, file the results, then block, before you extract the next wave. Never extract more than 50 follower profiles ahead of the block portion, so unblocked Reds never pile up beyond 50. The sweep runs in waves — collect, assess, file, block, then next wave — and each newly confirmed Red from the sweep gets its own follower sweep. The sweep cascade ends after 5 waves, regardless of blocks. Block cap: two tiers, 50 total per scan or directed-work session. Tier 1 is 25 blocks WITH follower sweeps. Tier 2 is 25 more blocks, assess-and-block, with NO follower sweeps and NO new waves. After 50 total blocks, delete any remaining queued profiles, then close the scan. If you reach the cap, stop blocking and report the remainder to the operator.
- Assessment-only mode (redefined; originally added): the 20:00 prompt offers three options: full scan, assessment-only+redlist, and skip. Assessment-only classifies each profile Red, Yellow, or Green using the standard procedure and files each profile in the lists, with Reds on the red list. It does NO blocking and NO reporting, and it does not use the day's 50-block budget. Follower sweeps still collect the first 20 unclassified followers per Red, for assessment only. Assessment-only is roughly 1/3 the work of full mode, so its total limits are tripled; see `files/scan_settings.json` and read it fresh. `max_assessed_assessment_only` is 150 total assessed per scan, 3x the 50 block cap. `max_extraction_ahead_assessment_only` is 150 and overrides the 50 extraction-ahead limit above while this mode is on. Batch size stays 20. At 150 assessed, purge the remainder unmarked and close; purge means delete. Toggle: `assessment_only_mode` in scan_settings.json; false means full mode is the default.
- Report after block: when you block a Red whose verdict matched the spam criterion or the child-sexual-abuse-material criterion, also report it to Quora. Report flow: open the profile's Report option, choose "Entire Profile", then choose "Spam" for spam verdicts or "Sexual exploitation of minors" for child sexual abuse material. Select a minimum of 1 item and a maximum of 3 items matching the criteria. Wait a full 10 seconds after the selections visibly register — owner's fix, because clicking Submit immediately fails with a generic Quora error — then click Submit, then move on to the next profile. Report only profiles you blocked during the current scan; never report pre-existing blocks or banned accounts with no block action. If Quora shows a "you've reported too many times" error or a similar rate-limit error, stop all reporting immediately and pause the feature for 12 hours. Record the pause in hidden_files/report_pause.json; block-task briefs check that file before they attempt any reports, and while paused they block only. If the Report flow opens but the item picker shows no selectable content — zero answers or posts, or the offending items aren't listed, as with David-Walker-3480 on — log the outcome as "unreportable — no content" in hidden_files/quora_reports.json and move on; this is not a rate-limit and does not trigger a pause. Log every report outcome in hidden_files/quora_reports.json.

## Reference examples

These examples were moved from the Red criteria bullets in refactor Phase 2, P3, on. The definitions stay with their criteria. Do not paste these examples into assessment briefs. Bot-behavior examples stay inline with that criterion because they define the pattern.

**Spam**

- business account posting off-topic SEO content. SEO means content made to rank high in search results.
- high-volume B2B marketing/SEO persona. B2B means business-to-business. A persona is a made-up identity.
- affiliate-marketing promotional profile. Affiliate marketing means promoting products to earn commission.

**Romance-bait solicitation**


**Survey spam**

- brand-new account that posted one GLP-1 survey-style question. GLP-1 is a type of weight-loss and diabetes drug.

**Thin identity + bait content**

- 1 bait question.
- bait posts.
- atheist-bait and Putin/nuclear fear-bait questions.
- duplicate “best president” bait questions.
- crude sexual bait post.
- reposted bait-style “girl” stories.

**Batch-created sock cluster**

- joined Sep 2026; “Defense Organization Commander at Chief Executive Officers.”
- joined Sep 2026; “Military Base at Chief Executive Officers.”

Both had 0A/0Q/0P: 0 answers, 0 questions, and 0 posts. Both were reclassified from Yellow to Red on.

**Fabricated credentials + financial bait**


**Burst activity + repeated same-question asking** (added; loosened same day)

- filed Yellow on, reclassified Red the same day under this rule, blocked, and the block was checked on the page. Its log showed activity bursts on Oct 29 at 2:33:55, 2:36:45, and 2:50:32 p.m., and at 6:18:19 and 6:28:48 p.m. It added the same US-Christian-nation question word for word 3 times: Oct 28 at 10:37:51 p.m., Oct 29 at 1:20:34 a.m., and Oct 29 at 3:36:28 p.m.

**Formulaic engagement-bait farming**

Engagement bait tries to provoke clicks, comments, or anger.

- 2.4K posts/879 answers of formulaic sentimental engagement bait since Oct 2024.
- low-effort one-liner content farm, 1.2K answers/1.4K posts.
- high-volume reposter; engagement-bait commenting.

**Content-farm operative**


**Troll account (zero-history provocateur)**

- posted “serial killer friend” bait questions; throwaway account with 0 followers and 0 answers.

## 🟡 Yellow — compact (for briefs)

Yellow means watch. If in doubt between Red and Yellow, choose Yellow.

- A thin-identity account with zero content stays Yellow while dormant (inactive), except under two rules: the batch-created sock cluster rule, and guilt by association. Under guilt by association, a thin account that participates in a Red-listed Space or follows a Red-listed profile is Red (). For thin-identity accounts, any Red-Space participation is Red.
- One or two stray posts in a Red-listed Space stays Yellow for an account with real identity signals.
- Human-appearing farm admins and mods are Yellow when in doubt. Never block them for farm association alone. Flag doubtful cases to the owner with reasons.
- Never re-check profiles already classified.

## 🟡 Yellow — watch

The profile is probably disruptive, fake, or spam. It looks suspicious, but the proof is not clear. When uncertain, choose Yellow.

Indicators:

- **Thin identity:** default letter avatar (profile picture), no bio (short self-description), no location, sparse profile, very new account, few or no followers, following nobody. This matters most with an engagement-bait pattern.
- **Engagement bait:** low-effort provocative questions or answers designed to farm outrage, such as repetitive “blockade Canada”-style questions, short partisan one-liners at volume, or rage-bait with no substantive content. Partisan means strongly favouring one political side.
- **Sockpuppet signals:** name-plus-number clones of real users, or identity signals that conflict between profile and content. A sockpuppet is a fake account.
- **Viewpoint alone is never Yellow.** A real person writing partisan commentary is clear; do not mark them Yellow.

How Yellow applies:

- Yellow is suspicion without proof: thin identity with zero content (dormant watch, subject to the exceptions in the compact section above), or thin identity plus low-grade engagement patterns that match no Red rule.
- One concrete abusive act moves a profile to Red: for example, impersonation (pretending to be someone else), scam solicitation (asking for money or data by fraud), or threats.
- Repetition controls how serious it looks. High-volume repetition leans Red, even if the account looks real, because it looks like bot-like behavior. A bot is an automated account.
- Bait questions or bait posts from thin-identity accounts are Red regardless of volume (), subject to the zero-content and batch-created sock cluster rules above.
- Exception: a zero-history troll account that posts disturbing bait, such as glorifying violent criminals or sexual predators, is Red regardless of volume. See the Red rules.
- **Content-farm Space activity:** posting in a farm-fingerprint Space (below) is suspicious. One or two stray posts stays Yellow if the profile has no farm-template credentials (claimed jobs or qualifications). Fabricated farm-template credentials plus any farm slop (low-quality mass-produced content) is Red regardless of volume, under the sentimental farm-slop rule ().

### Content-farm Space fingerprint

This style of Space triggers a sub-scan, a closer check of that Space. A Space matches when it shows most of these signs:

- Its stated topic does not match the actual content: for example, it claims one subject but posts trivia, sentimental stories, or celebrity gossip.
- High post volume: established farms post ~8–10+ posts per day. Smaller or newer nodes (one Space in a network) may post less often. Volume alone does not decide.
- Posts use formulaic fake personas claiming implausible “heritage researcher / research centre” credentials.
- Upvote counts look inflated on thin content.
- Engagement bait is mixed in.
- Reuse of already-red-listed farm operatives as admins or mods is a strong supporting signal.

Common rules for the patterns below: on-topic content, topic match, or low volume does not clear a Space when the other farm signals are present. The verdict rests on the inauthentic (not genuine) operation, never on the topic, belief, humour, or politics alone. A genuine community of real people stays clear. A matching Space is Red-listed and muted, and formulaic operator personas are assessed Red on participation. Human-appearing operators are assessed on their own behavior and never blocked for association alone.

### Curator-farm and aggregation-farming

Added, from the Curiosity Unlocked investigation.

- **Curator-farm:** an admin runs multiple theme spaces. Their activity is pure reshares or aggregation (collecting other people’s content), not authorship.
- **Aggregation-farming:** reshares old viral answers by unrelated established users, instead of generating AI slop.

### Themed farm and spiky engagement

Added, from Honey Bee's Dark Science investigation.

- **Themed farm:** the stated topic is genuinely present, for example paleontology imagery (paleontology is the study of fossils), but the operation is farm-like: hyper-volume, fake personas, and no discussion.
- **Spiky engagement:** most posts get 0–10 upvotes, with occasional viral hits of 1K+. This fits algorithmic farming (driven by platform systems), not an organic community. Steady moderate engagement is the legitimate pattern.

### Political meme farm

Added, from Jon's political corner investigation. It farms partisan engagement. The content stays on-topic, so there is no topic-mismatch signal, but the operation is farm-like:

- Hyper-volume meme and share cadence (posting rate) of 30+ posts per day.
- Thin or fake poster personas, such as brand-new accounts bearing the Space's name, or blocked hyper-prolific (posting extremely often) reposters.
- Engagement-bait questions.
- Flat, not inflated, engagement: 0–1 upvotes per post.

### Manufactured-persona ring

Added, from the SharpenEdge investigation. Manufactured personas dominate the admin and contributor roster (list of people), even when post volume is low or content stays on-topic. Tells (signs that give it away):

- Fabricated credentials, such as a degree listed as a school: “studied at Bachelor of Arts Degrees.”
- Single-name, thin identities.
- Zero original answers or questions; they only reshare.
- Brand-new accounts already holding admin roles.
- Coordinated admin patterns across multiple Spaces: the same accounts co-admin the same pair of Spaces.

A roster full of manufactured personas is itself a farm signal. The Space matches on this element alone when most operators show these tells, regardless of volume or topic fit.

### Conspiracy-recruitment hub

Added, from the Real GangStalking Victims and Evidence investigation. The Space centres on a conspiracy-victimhood identity, such as “Targeted Individual” and gangstalking lore (shared stories and claims). It works as a recruitment network and echo chamber (repeating the same views), not a discussion or evidence venue. Tells:

- Formulaic first-person testimony posts presented as “proof,” despite the Space claiming to be an evidence repository (store of records).
- Pseudo-documentary links framed as evidence, such as surveillance-tech news re-captioned as victim proof.
- Explicit cross-space recruitment solicitations funnelling members to sibling conspiracy Spaces.
- Regional self-identification posts, such as “anyone targeted in NJ?”, mapping the audience for recruitment.
- Author credential lines that read as invented victim identities, such as “Witness to digitalglobe using energy weapons on me” and “Stalked by cult members.”
- An active echo-chamber commenter community: pinned posts get hundreds of comments, with no evidentiary (relating to evidence) standards.

The verdict rests on fabricated personas, recruitment funneling, and evidence claims without evidence, never on belief in the conspiracy alone. A genuine support community of real people discussing their experiences stays clear. Profiles whose posts concentrate there get a Red-Space association indicator.

### Meme-aggregator farm

Added, from the Something Offensive Memes Space investigation. The content stays on-topic, so there is no topic-mismatch signal, but the operation is farm-like:

- Hyper-volume meme cadence of 50+ posts per day.
- Operators posting in bursts: multiple posts within a single hour.
- Recycled image macros (captioned images) carrying external watermarks, so they are aggregated, not original.
- Operator profiles with joke or fabricated credentials.
- Recruitment funneling to an external site, through a tagline or links inviting members off-platform.
- Ownership churn (frequent change) across successive owners.
- A network of sibling or sister spaces.

The verdict rests on aggregation-farming, burst cadence, and recruitment funneling, never on the humor being offensive. A genuine meme community of real people posting original or attributed (credit given) content stays clear.

### Recruitment-scam funnel

Added, from the AU pair Nanny/Maid job Space investigation. The stated topic is job placement or recruitment, such as au pair, nanny, and domestic staffing, or visa-sponsored work. It funnels people to off-platform scam contact; it is not a real job venue. Tells:

- Posts route applicants to a personal email address, such as Gmail rather than a company domain, or to a Facebook or social profile using a mismatched third-party name. The named contact is neither the poster nor an admin.
- Urgency framing, such as “URGENT” and “reply asap.”
- Offers bundling implausible multiple roles: for example, au pair plus nanny plus maid, and possibly driver, chef, security, and work-from-home.
- US and Canada job offers targeting international applicants, implying visa or work-permit sponsorship.
- Posts harvesting CVs (résumés) through personal email.
- Admins with fake or unrelated personas, such as a solar-panel trainer or a “computer analyst” running a nanny-recruitment space.

Low post volume does not clear the Space when the funnel structure is present. The verdict rests on fake personas, off-platform contact funnels using mismatched names, and visa-framed lure offers, never on job postings alone. A genuine staffing agency, or a real family posting real jobs with verifiable contact details, stays clear.

### Racial-grievance recruitment Space

Added, from the It's OK to be White investigation. Benign-looking (harmless-looking) cultural framing, such as “positivity,” heritage celebration, or “not a group for racists,” masks sustained race-bait content: racial crime statistics aimed at one group, reparations-bashing, immigration fear-mongering, interracial-dating hostility, and victimhood-narrative grievance. There is virtually no actual cultural or heritage content. Tells:

- The stated framing does not match the actual content.
- Farm cadence of ~9–10 posts per day.
- Off-platform network links funnelling members elsewhere, such as Telegram, Gab, and X groups.
- Thin or sockpuppet personas dominating the operator roster, with ideological (belief-system-based) bios, joke or implausible credentials, and minimal substantive posting history.
- Already-Red fake personas reused as admins.

The verdict rests on masked framing, sockpuppet operators, and off-platform funneling; the racist-content rule also applies. It never rests on cultural pride or identity discussion alone. A genuine ethnic or cultural community of real people sharing heritage, history, language, and traditions, without supremacist or race-bait content, stays clear. Operator profiles showing slurs, racial targeting, or sustained race-bait in their own content are assessed Red for their own behavior.

### Mission-masked dumping ground

Added, from The Real Q Mods investigation. A stated civic or activist mission, such as moderation watch, community defense, or “looking out for each other,” masks industrial-scale off-mission content throughput (volume passing through). Tells:

- The stated mission starkly mismatches the actual feed: partisan meme and shitpost churn fills a Space claiming moderation activism.
- Hyper-volume cadence far beyond farm norms: 200+ posts per day observed.
- A mass-manufactured moderator roster: hundreds of mods for a tiny follower base, 219+ mods for 177 followers observed.
- Sockpuppet-style joke identities, such as “MagaDevil,” “Satan-807,” “Temu McFreud Burger,” and “Frmr Army Maj Nidal Hasan is a Republican Domestic Terrorist.”
- Duplicated roster entries, showing sloppy mass administration.
- Inverted (reversed) contributor and follower ratios: 984 contributors versus 177 followers observed.

The verdict rests on mission-masking, manufactured administration, and industrial throughput, never on the politics of the content. A genuine activist or moderation-watch community of real people posting on-mission content stays clear, however partisan its members are.

### Low-volume placeholder-credential aggregation Space

Added, from the Mindscape Central investigation. A general-interest Space with a catch-all stated topic, so there is no topic-mismatch signal, operating at only ~4 posts per day. Outside posters supply its whole feed, carrying template-generated credentials. Tells:

- Literal placeholders in credentials, such as “[Actual Company Name]” and “Actual Organization.” Placeholder text cannot occur in a genuine credential.
- Degrees listed as employers; bylines (lines naming the claimed author or workplace) naming research centres or labs.
- Spiky engagement: most posts get 0–1 upvotes, with occasional spikes of 235–1.2K upvotes on thin quote, photo, or trivia posts.
- No admin-authored content and no discussion culture; the sample has zero operator-authored posts.
- Templated personas dominating the poster population, even when the operator roster is small.
- No off-platform funneling and no extremist or recruitment content.

The farm signal is the manufactured-persona population plus spiky engagement, not volume or topic.

### How a fingerprint match is handled

Scans do not keep a standing sweep list. A scan may meet an unclassified Space through feed items, notification digests, or a profile whose posts concentrate there. The scan checks the Space against this fingerprint. On a match, run the sub-scan:

1. Assess the admin and moderator roster, plus the most frequent recent posters, keeping that group bounded at ~10.
2. Classify each person by the Red, Yellow, and Green rules.
3. Red-list the Space (## Red Spaces), mute it, and block the Red operatives.
4. Exclude a Red-listed Space from all future visits; never sweep it again.

Already Red-listed, muted, with operatives handled, and grandfathered as excluded (the old exclusion still applies): Thinking Spot, KnowBits, BizBlend, The National Archives, Open Post Zone, Write A Catalyst, All Things Today, and Human Stories & Ideas.

## 🟢 Green — known good

The profile is completely human and needs no further checks. A profile is Green when it shows all of these:

- Real photo avatar, not a default letter.
- Filled-out identity: bio, location, and/or credentials, including education and employment.
- Established history: joined a while ago, meaningful answer, question, and post counts, and a real follower base.
- Genuinely human content: original substantive answers, a personal voice, varied topics, and identity consistent across profile and content.
- No spam, bot, sockpuppet, or engagement-bait signals.

owner's follow is an automatic Green. If the owner follows the profile on Quora, the profile page shows “Following.” Put it straight on the Green list; do not assess it. The reverse carries no weight: a profile that follows the owner is assessed normally and can land on Red, Yellow, or Green.

Green profiles are recorded in the Green list and never loaded or checked again.

## 🟢 Green Spaces — never swept

A Space checked against the farm fingerprint and found to be a legitimate community goes on the Green Spaces list. Green Spaces are never visited or swept again, the same way Green profiles are never re-checked.

## 🔍 Source Spaces — swept for leads

These troll-hunting or alert Spaces post flags or links to suspicious profiles. Every scan sweeps each Source Space and collects, into the candidate pool for Red and Yellow evaluation:

- Profile URLs of recent posters.
- Profile URLs linked inside their posts.
- Profile URLs flagged inside their posts.

Assess each lead individually. An alert is a lead, not a verdict.

## Field notes

- The home feed has been uniformly clean: ~51 authors, all genuine. Reds surface through notifications, especially through troll-alert spaces, so weight notification actors accordingly. The feed scan mostly confirms greens.
- Account age matters. A very new account, joined within weeks, with bait or troll behavior adds a strong red or yellow signal, and number-suffixed throwaway usernames add to it. But an aged account is not a pass; behavior decides.
- Troll-hunting spaces over-flag, and viewpoint-only profiles caught in alerts are clear. Assess each alert individually, as above.
