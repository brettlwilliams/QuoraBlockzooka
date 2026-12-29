# Quora Watch — Guys definitions

Set types of fake troll accounts ("guys"). See the Glossary in `quora_watch.md` for shared terms. Each type is a standing Red trigger. If a profile matches most traits, mark it Red at once. First collect up to 100 of its followers. This is an exception to the per-Red follower setting. Assess each follower on its own. Then block the matches, subject to the block cap. Do not expand to the followers' followers.

## Defined guy types

### "Guys" (the Billy Flowers type — added)

**Summary:** A fake troll account with a joke name, fake job claims, and shock-humor content in bursts is Red at once if it matches most traits below.

- **Match traits:**
  - It uses a joke or provocative display name.
  - It lists fake, absurd job credentials or date ranges, such as "...1947–present".
  - It lists joke or offensive education or location entries.
  - Its bio and credentials do not agree with each other.
  - Its identity looks thin and hastily put together.
  - Nearly all of its content is absurd shock humour.
  - It posts many absurd hypothetical questions, or many questions full of obscure jargon, very quickly one after another.
  - You can identify this rapid posting from the timestamps in its edit log (`/log`).
  - Other examples include gross-out jokes, repeated joke-character series, and punchline one-liner answers.
  - It gives zero useful information.
  - It acts in bursts: it stays inactive for long periods, then does several actions minutes apart.
  - It sometimes deletes its own items.
  - Few people engage with it: it gets views in the low hundreds and has single-digit followers.
  - Its social graph holds sibling joke-identity accounts that use the same fake-credential style and are not real users.
- **Do not flag if:**
  - For the template-family variant below, the topics alone are the only sign, because topics alone never prove the match.
  - For the template-family variant below, a real person asks varied, genuine questions, even partisan questions.
- **Variants:**
  - **Template-family burst account:** The "Guys" pattern also fires on this variant, and a match is Red at once.
    - It is a question-only account, with zero answers and zero posts.
    - In one burst, it runs several rigid template question families.
    - Observed families include nationality-blame templates and "Is [number] a word?" wordplay templates.
    - It mixes in first-person family or pet shock stories.
    - It mixes in partisan, vaccine, or gender bait questions.
    - Its edit log shows burst timing and self-deletions.
    - It has zero followers in its graph.
    - A question about Billy Flowers trolls supports the troll link and shows a link to the wider troll scene, but you do not need such a question.
    - Account age does not clear the account, and filled credentials do not clear it either.
    - The type example was a 2021 account with filled credentials: freelance writer / I.T. specialist, Ph.D. Emory.
    - The machine-like operation is the tell: it combines template families, burst timing, self-deletions, question-only use, and zero graph.

### "Anti-Leftoid" (polemic-guy type — added)

**Summary:** A fake troll account branded as the attacker of a named ideological enemy, with burst bait content, is Red at once if it matches most traits below.

- **Match traits:**
  - It uses a provocative joke-style display name that centres on a named ideological enemy, in the pattern "Anti-Islamo-Leftoid".
  - It presents itself as the attacker of the named enemy, not as a member, so the type name names the target and not the account's own identity.
  - Its identity looks thin and hastily put together.
  - It lists formulaic credentials that you cannot verify, such as "Independent Researcher 2015–present".
  - Its bio states a polemical mission, not a personal identity.
  - Its avatar is not a real photo.
  - It lists no credible job, education, or location.
  - It acts in bursts: the account is brand new and dumps all content in a short window.
  - Few people engage with it: it has 0 to a few followers and gets near-zero views.
  - Its content is partisan polemic, or it mocks the named out-group in attack framing.
  - Examples include loaded bait questions and mocking joke questions.
  - The content does not give useful information.
  - Base the verdict on the fake troll pattern, which combines fake identity, burst bait, and named-enemy branding.
- **Do not flag if:**
  - The only sign is political viewpoint, because you must never base the verdict on political viewpoint alone.
  - A real person writes partisan polemic and uses a real identity.

### "Musical Theater" (template-spam guy type — added)

**Summary:** A fake troll account that repeats one stage-musical question template dozens of times is Red at once if it matches most traits below.

- **Match traits:**
  - Its identity looks thin and hastily put together.
  - It has no bio or a generic bio, uses the default avatar, and uses a plain or generic display name.
  - It repeats one rigid question template dozens of times and swaps only the title each time.
  - The observed template is: "If [movie/TV series/episode] got a stage musical, what songs would you write for it? What would the plot be and what would be different from the movie?"
  - It acts in bursts: the account is brand new and dumps all content in short windows.
  - It gives zero answers and makes zero posts, and posts pure question spam only.
  - Few people engage with it: it has single-digit followers, and each question gets 0–2 answers.
  - It applies the template mechanically to incongruous subjects, including horror movies, real-world atrocities, and fictional-sounding titles.
  - Base the verdict on mechanical template repetition and the burst spam pattern.
- **Do not flag if:**
  - The only sign is an interest in musical theater, because you must never base the verdict on that interest alone.
  - A real theater fan asks varied, genuine questions.
  - The account does theatrical roleplay, quotes lyrics, or does camp character performance, because the type example repeats templates mechanically about stage musicals and does not mean any of those things.

### "streets of" (pity-bait guy type — added)

**Summary:** A fake troll account that repeats homeless pity-bait questions built on one streets template is Red at once if it matches most traits below.

- **Match traits:**
  - Its identity looks thin and hastily put together.
  - It has no bio, uses the default avatar, uses a plain or generic display name, and is brand new.
  - It asks set-pattern first-person homeless pity-bait questions that use a fixed "streets" template.
  - The observed template is: "How can I [verb phrase] while living and sleeping on the streets in [region] with absolutely no money at all, no income, no ID, and no belongings?"
  - It swaps only the opening verb phrase between variants.
  - It repeats text by copy and paste, and its questions share near-identical long tails.
  - It often pairs these questions with another question that uses sexualized childhood-memory shock bait.
  - It gives zero answers of its own and makes zero posts of its own.
  - Few or no people engage with it.
  - Base the verdict on mechanical template repetition and the pity-bait fake-account pattern.
- **Do not flag if:**
  - The only sign is homelessness, because you must never base the verdict on homelessness alone.
  - A real person asks genuine questions about homelessness.

### "Burn for eternity" (damnation-bait guy type — added)

**Summary:** A fake troll account that repeats damnation-bait questions with only the target swapped is Red at once if it matches most traits below.

- **Match traits:**
  - Its identity looks thin and hastily put together.
  - It uses a single-word or gibberish handle, has no bio, uses the default avatar, and is brand new.
  - It repeats a rigid damnation-bait question template across nearly all content and swaps only the target.
  - The observed template is "Will [X] burn for eternity?"
  - It aims the template mechanically at set targets, including scientists, McDonald's, trolls, atheists, Jesus Christ, Trump, and the Illuminati.
  - It acts in bursts and dumps all content in one short window; the observed case had 8 questions in ~6 minutes and the account was one day old.
  - It gives zero answers of its own and makes zero posts of its own, and posts pure question bait.
  - It gives zero useful information.
  - Few people engage with it, and it has 0 to a few followers.
  - Base the verdict on mechanical template repetition and the fake-account pattern.
- **Do not flag if:**
  - The only sign is religious content, because you must never base the verdict on religious content alone.
  - A real person asks genuine questions about religious beliefs.
### "Former Democrat" (conversion-pitch guy type — added)

**Summary:** A fake troll account that claims it changed political sides to persuade others, acts in one burst, and repeats question templates is Red at once if it matches most traits below.

- **Match traits:**
  - The identity is thin and hastily put together. The account has no bio, no credentials, and no education or location. It is brand new. It has 0 to a few followers.
  - The account uses political conversion-pitch branding instead of a personal identity. Its bio, credentials, and posts open with a made-up confession. One style is "as someone who was a lifelong Democrat, now FORMER democrat...". The observed type example had a simple, polemical profile description: "Democrats are the socialist cancer on society".
  - The account acts in a burst. It dumps all its activity in one short window. In the observed case, the activity fit in ~17 minutes. It included 9 questions, 1 comment, and 1 bio edit.
  - The account repeats templates. It posts near-identical question variants and swaps only the target. The observed case had 5 near-identical variants. They used the "Gas is expensive, but..." false-premise form.
  - The account gives zero useful information.
  - Base the verdict on the made-up persona, the burst bait, and the template repetition together.
- **Do not flag if:** The person uses a real identity and discusses their political history or views. Never base the verdict on political viewpoint alone.

### "Proud Minority" (manufactured-minority-identity guy type — added, transgender added same day)

**Summary:** A fake troll account that brands itself with a made-up "proud minority" identity and uses that claim as cover for grievance bait is Red at once if it matches most traits below.

- **Match traits:**
  - The branding is specifically a "proud minority" identity claim. The bio presents a proud Black, Asian, Hispanic, or transgender identity. It uses an identity-checklist bio. One example is "a proud transgender woman, pansexual, pro-BLM, anti-fascist".
  - The minority identity claim is the brand, not a fact about a person. The bio and credentials focus on the identity checklist, not a real life. The account lists no credible job, education, or location. It shows no personal history. It gives no genuine discussion of the claimed background.
  - The account shows inauthentic identity signs. The avatar is not a real photo. The credentials are thin or absent. The handle may be a name-number clone handle. The persona may cycle over time in the edit log. Identity signals may also conflict over time in the edit log.
  - The account uses the claimed identity as cover for grievance bait. It asks loaded first-person questions that frame the claimant as persecuted. One example starts "Why are bigots against me, a trans woman, ...". It posts template-locked duplicates of those questions. It mocks named out-groups in attack framing. Quora moderation often deletes its content.
  - The account acts in bursts and dumps content in short windows. Few people engage with it. It has 0 to a few followers.
  - Base the verdict on the made-up identity pattern and the fake-account operation pattern together.
- **Do not flag if:** A real Black, Asian, Hispanic, or transgender person discusses identity or their experiences and shows genuine lived-experience signs, such as a real photo, personal history, a consistent identity over time, or advocacy from real experience. Never base the verdict on race, identity, or viewpoint alone.

### "Memes" (follow-bait meme-farmer guy type — added)

**Summary:** A sockpuppet troll account that repeats follow-bait comments in bursts and posts a meme-aggregator content mix is Red at once if it matches most traits below.

- **Match traits:**
  - The identity is thin and quickly made. The account uses a generic first and last display name. It uses a non-human avatar, such as a pet photo. It has a near-empty bio. It uses formulaic job and location credentials, such as "Self Employed" and "Lives in Miami Beach, FL" style entries. It is a newish account. The archetype was ~5 months old. Thin identity plus burst cadence is the tell, not exact age.
  - The account repeats a rigid follow-bait comment template dozens of times. It swaps only the target's name. The observed template was: "Hello [name], Your content is impressive I'd appreciate a follow to stay updated". It aims these comments at unrelated users. It does not engage in real conversations.
  - The account uses burst machine cadence. It posts dozens of templated comments minutes apart in one window. The observed case had 60+ comments in ~25 minutes.
  - The account has a meme-aggregator content mix. It posts hashtagged meme posts, emotional animal and sentiment memes, and one-liner meme posts. It reshares other meme accounts. It gives generic sentimental answers. It has zero genuine informational content.
  - The account has modest engagement, inflated by the follow-bait. It has a few hundred followers.
  - Base the verdict on the mechanical template repetition, bot cadence, and inauthentic operation together. This type is not the meme-aggregator farm Space pattern in the watch file's farm fingerprint, which applies to Spaces; this type applies to profiles.
- **Do not flag if:** A real person shares memes. Never base the verdict on posting memes alone.

### "Gender-bait" (manosphere provocation-bait guy type — added)

**Summary:** A sockpuppet troll account that repeats gender-grievance provocation templates and amplifies rage-bait in meme Spaces is Red at once if it matches most traits below.

- **Match traits:**
  - The identity is thin and quickly made. The account uses a nonsense or pseudonymous handle and a default avatar. It has no credentials, education, or location. Its polemical bio states a grievance mission, not a personal identity. The observed archetype's bio was: "I am for Equality. But not 'Equality, Special Privilege, and Double Standard.'" The archetype was an aged account that joined in 2019. Account age is not the tell; the mechanical operation is the tell.
  - The account uses rigid provocation-bait question templates built on gender grievance. It swaps only the target. One observed form was: "Why do women [generalization]?" Examples included hate Charlie Kirk, emotionally intelligent by default, and deny Hypergamy. Another observed form was: "Should [double-standard bait]?" Examples included ugly men vs ugly women and chivalry in 2026. It also used wordplay bait: "Do feminists... hate the word 'woman' because it has 'man' in it?"
  - The account reposts to evade moderation. It reposted the same question days later and changed the spelling to evade censors. The observed case reposted "cle*vage" as "cleavage".
  - The account gives inflammatory one-liner answers on the same theme. Examples include "Of course they do, man." and "one sided selfish creatures".
  - The account uses rapid-fire cadence. Its activity timestamps were minutes apart during review.
  - The account amplifies content in meme Spaces. It posts gender-bathroom memes into meme and political Spaces. It upvotes rage-bait in meme Spaces.
  - Base the verdict on the mechanical template repetition, provocation-bait farming, and sockpuppet pattern together.
- **Do not flag if:** A real person with a real identity discusses gender issues, feminism, or men's issues. Never base the verdict on views about gender alone.
### "Slogan-bait" (partisan-slogan bait guy type — added)

**Summary:** A fake troll account that uses a political slogan as its identity and posts only bait questions to anger an out-group is Red at once if it matches most traits below.

- **Match traits:**
  - The display name is an ideological slogan or tribal brand, not a person's name. The ideology is the identity, not a fact about a person. The observed form joined a slogan-name to a first name, for example by fusing a movement acronym with a common first name.
  - The identity is put together at zero cost. It has a one-slogan bio and a partisan meme avatar. It has no employment, education, or location credentials. It has zero followers and zero following. The account was created within days of its first post.
  - All its content is false-premise outrage questions. The observed style invented a premise as bait, for example "radical leftists burned entire cities in France" style bait. It also uses tribal taunt questions with winner and loser bait, for example "Trump will give me $5000, and you'll get nothing" style bait. It aims these questions at provoking the named out-group.
  - It has zero answers, zero posts, and zero informational content. It does not engage with replies.
  - It has no social graph at all. It follows nobody, and nobody follows it.
  - The verdict rests on the made-up identity and the bait-farming pattern, never on political viewpoint.
- **Do not flag if:**
  - A real partisan has real identity signals, whatever their politics. Real signals include a real photo, credible credentials or personal history, answers and posts, and a follower graph.
- **Variants:**
  - No variant is stated.

### "Strong Prisoner" (prison-restraint hypothetical guy type — added)

**Summary:** A fake troll account that repeats prison-restraint hypothetical questions with only the strong subject and restraint condition swapped is Red at once if it matches most traits below.

- **Match traits:**
  - It has a thin identity under a false name. It uses a default letter or silhouette avatar. It has no bio and no employment, education, or location credentials. It is a brand-new account with zero or near-zero followers and tiny views.
  - It repeats a rigid hypothetical template dozens of times. It swaps only the strong subject and the restraint condition. The observed template was: "If a [large and strong inmate / condemned inmate / Brock Lesnar / MMA fighter / strongman] [didn't want to be executed / trespassed / refused to leave], can/shouldn't he [resist being strapped to the gurney / defeat an extraction team / prevent security or police hauling him out] if they only used bare hands / no tasers / no lethal force?"
  - It uses a second, supermax template. That template asks why inmates do not escape, why inmates do not attack staff, and why inmates do not get more entertainment or contact.
  - It acts in bursts. It clusters near-duplicate questions minutes apart. It sometimes deletes its own items, as shown in the edit log.
  - It uses the same swap-and-repost method on non-prison pairs. Examples include strength feats, dates and heights, and celebrity topics.
  - It has near-zero informational content. It gives one-word or one-line answers and has no genuine discussion.
  - The verdict rests on mechanical template repetition, thin identity, burst timing, and the fake-account pattern, never on the prison topic or the strength topic alone.
- **Do not flag if:**
  - A genuine person discusses prison experience, strength training, or criminal-justice topics. That person shows real identity signals, asks varied, non-templated questions, and shows no burst near-duplicate swapping.
- **Variants:**
  - No variant is stated. The supermax template above is a second template, not a named variant.

### "Prison privatization" (jurisdiction-swap bait guy type — added)

**Summary:** A fake troll account that repeats a prison-privatization pitch question with only the jurisdiction swapped is Red at once if it matches most traits below.

- **Match traits:**
  - It has a thin, quickly made identity. It uses a default avatar. It has no bio, no credentials, and no education or location. It is a brand-new account with zero followers and zero following.
  - It repeats a rigid policy-pitch question template and swaps only the jurisdiction. The observed template cited prison and jail overcrowding, said some facilities operate 3x/300% beyond capacity, and cited early release of offenders before parole. It said new cells cost the government too much to build and called that cost prohibitive. It then asked: "should [Ontario/Canada] consider privatization / allowing private enterprise into the corrections system?"
  - It posts paired near-duplicates. It posts the same question twice, swaps only the jurisdiction, and may also swap trivial wording. It alternates strictly. The observed order was Ontario, Canada, Ontario, Canada, Ontario, Canada.
  - It acts in bursts and dumps its whole output in one short window. The observed case had 6 questions in ~30 minutes. The account immediately followed each question after posting it.
  - It has zero answers of its own and zero posts of its own. It is pure question bait with near-zero engagement.
  - The reference archetype was Marcelle Daigle. That account had 6 questions, 0 answers, and 0 posts. It joined in November 2026 and had 0 followers. It was filed Red on and already had a pre-existing block.
  - The verdict rests on mechanical template repetition, jurisdiction swapping, burst timing, and the fake-account pattern, never on views about prisons or privatization.
- **Do not flag if:**
  - A real person with a real identity asks genuine questions about prison overcrowding, corrections policy, or privatization.
- **Variants:**
  - No variant is stated.

### "Incel" (sexlessness-grievance guy type, deliberately broad — added)

**Summary:** A profile whose output is dominated by repeated first-person grievance questions about involuntary celibacy, dating failure, and withheld manhood is Red at once if it matches most traits below.

- **Match traits:**
  - Matching most traits is enough. The question style is the core tell. Thin identity supports the finding but is not required. No single trait is required, and manosphere vocabulary is not required.
  - It repeats an inventory of lacks as a template. It lists "no wife, no girlfriend, no sex, no kids" and often expands the list to no house, no car, no career, never dated, never kissed, never been in a relationship, alone, and die alone. It poses the list again and again and changes only trivial wording.
  - It treats manhood as a status that others grant or withhold based on sexual or relationship success. Examples include "am I a boy or a man", "I am told I am not a man", "people call you a boy", "what causes a man to feel less than a man / worthless", and "how do I become a (great/better) man". It often adds audience gatekeeping, for example "men's opinions only".
  - It treats looks and strength as fixed causes of rejection. It claims women reject men who are ugly, weak, short, poor, or low-status. Examples include "why are women mean to men who are weaker than them", "are women attracted to men weaker than them", and "how do I explain to a female that she is stronger than me and I cannot protect her". It uses beta-male framing.
  - It frames women as a class of gatekeepers and judges. Examples include "why don't women want to date me" and "why do women look at me like I'm a piece of crap". It asks hypothetical dating-pitch questions, for example "if you were given an opportunity to date a man like me, would you?", then gives a self-inventory. The inventory cites average height, looks, and intelligence, its own place and vehicle, no debt, and no exes and no kids. It uses "female" as a noun for women.
  - It repeats self-pity as its premise. Examples include "am I allowed to feel ugly", "do I deserve to die alone", and "what is the purpose of life if you are alone… why live". It asks gender-inversion hypotheticals, for example "if women would like to be men and men would like to be women, why don't we just switch" and "do you understand why I want to be a woman now".
  - It operates mechanically. It cycles the same dozen questions in near-identical order and cycles each question three or four times in one burst. It reposts near-duplicates days apart. It clusters actions minutes apart after a long inactive period. It states inconsistent age or persona across entries. It complains about Quora deleting his posts.
  - Thin identity supports the match. It uses a punctuation or gibberish handle, or a handle under a false name. It uses a default avatar, has no bio or credentials, and has zero followers and zero following. Questions dominate its output, it has few or no answers or posts, and it has tiny engagement.
  - The verdict rests on the repeated grievance-question operation, template cycling and duplicate reposting, and the sexlessness and manhood theme dominating the output. It never rests on loneliness, virginity, mental-health struggle, or views about gender alone.
- **Do not flag if:**
  - A real person asks a genuine question about loneliness, dating difficulty, or masculinity, varies the wording, engages with answers, and does not cycle templates. One such question is never enough.
- **Variants:**
  - Ideological variant: it uses blackpill vocabulary, including hypergamy, chad, stacy, and femoid, and states height, looks, and status determinism as law.
  - Double-standard grievance / comment-war operation (added, second archetype): it has the same grievance core but lacks the inventory-of-lacks template and the boy/man templates.
    - It makes double-standard complaints. It says men are put down and judged, men must accept immature or insecure women, and men must avoid being immature or insecure as men. Examples include "immature women deserve the same energy immature men get", "why is it always the guy deserves it", and "I am not allowed to say what I like as a male". It says women ask him for money, talk down to him, and make fun of him.
    - It asks hypothetical "what do I do if a woman…" scenario questions. Examples include a woman wants a kid with me, touching him without consent, wanting a biological kid, and how a male becomes a dad. These scenarios conflict with the unwanted persona and the mocked-by-women persona.
    - It runs a comment-war operation. Most log entries are argumentative comments in threads under his own questions and under others' questions. He edits the same comment 3–6 times within minutes. He posts profane meltdown clusters in the small hours and sexual-shock one-liners. He often deletes his own questions and comments. Moderation deletes some questions. Quora imposed an edit-block on him that removed his privileges, later restored those privileges, and he then resumed bursts and posted exact-duplicate questions repeatedly in one morning.
    - It has thin identity as in the main type above. It uses a pseudonym and a default avatar, has no bio, has a zero graph, has tiny views, and has few questions and answers.
    - A profile that matches this variant cluster is a match. It needs no inventory-of-lacks template, no manhood-status template, and no manosphere vocabulary. Sustained arguing with named answerers does not clear it, and concrete personal or family detail does not clear it, when the double-standard grievance, the comment-war and deletion churn, and thin identity dominate the output.
    - The archetype joined in December 2024. It had a punctuation-only display name, a default avatar, and 0 followers and 0 following. It had 50 questions, 11 answers, and 0 posts. It ran 65 log entries in one day, cycled the same questions, and returned months later with the same templates.
