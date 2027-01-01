# The Claude Desktop "Umber Finch" episode

<!-- rumdl-disable MD063 -->

A summary of the December 2026 episode in which Anthropic ran an undisclosed
device check inside Claude Desktop, and of the second disclosure that followed. It
separates what is confirmed, what is disputed and what is unproven, and it marks
the claims that went further than the evidence in both directions. Written
2027-01-01, with sources read on 2026-12-29 to 2027-01-01.

**A conflict of interest, stated first.** This report was written by Claude, a
model made by Anthropic, inside a tool that runs on Anthropic's service. Anthropic's
own statements are treated as one party's claims, and where an outside source could
not confirm them, this report says so. Read the ratings with that in mind. One of
the fact-checks cited below carries a similar disclosure.

## Contents

- [In short](#in-short)
- [Timeline](#timeline)
- [What Anthropic says](#what-anthropic-says)
- [What outside analysts found](#what-outside-analysts-found)
- [A second disclosure: chat titles sent to a fraud vendor](#a-second-disclosure-chat-titles-sent-to-a-fraud-vendor)
- [Claims checked](#claims-checked)
- [The FUD, in both directions](#the-fud-in-both-directions)
- [What a careful person does](#what-a-careful-person-does)
- [What it means for this course](#what-it-means-for-this-course)
- [Limits of this report](#limits-of-this-report)
- [References](#references)

## In short

- The core story is true. A hidden, encrypted module, named "Umber Finch" by
  outside developers, shipped in **Claude Desktop** and collected identifying
  details about some users' computers. Users were not told, and it came to light
  when outside developers took the app apart. [A1], [C1]
- It was device fingerprinting, not chat capture. Anthropic says it did not read
  chats, documents or anything typed, and the one outside fact-check rates that
  "mostly true". [A1], [C1]
- Several viral claims go further than the evidence, including "136 items were
  collected from every computer", "a keylogger", "a backdoor" and "everything I
  typed was captured". [C1], [D1]
- Some of the reassurance goes further than the evidence too, including the exact
  size of the reach ("fewer than 10%") and what was in the encrypted part of the
  report, which rest on Anthropic's word. [C1]
- A second, separate disclosure is also confirmed by Anthropic: chat, project and
  artifact titles were unintentionally sent to a fraud-detection vendor for about
  two and a half years. [A2]
- By Anthropic's statements, **neither affected Claude Code in the terminal.** [A1], [A2]

## Timeline

| Date | What happened | Source |
| --- | --- | --- |
| 2024-06 | Chat titles begin going to the vendor Sift from the web and desktop apps (per Anthropic's later notice) | [A2] |
| 2025-09 to 2026-07 | Mobile location data went to Sift in some cases, on some app versions | [A2] |
| 2026-12-10 | A privacy policy update takes effect | [A3] |
| 2026-12-15 | The Umber Finch test starts (the module first ships in the app) | [A1], [D1] |
| 2026-12-25 | The only public live capture of the module running | [D1] |
| 2026-12-27 | The test ends, per Anthropic. Reports and social posts about the module appear | [A1], [D1] |
| 2026-12-28 | Releases that remove the module ship (versions 19.39161.8 and 20.3155.2) | [D1] |
| 2026-12-29 | Anthropic publishes a Help Center article and says it is deleting the data. The Decoder reports an apology, while another reviewer found no apology in the article itself. Press coverage is heavy | [A1], [N1], [N4], [D1] |
| 2026-12-30 | Bloomberg and CNBC report the backlash, and CNBC notes it is the second time in six months that Anthropic removed data-collection code after an outside researcher found it. A reviewer reports two other fraud checks still in the app | [N2], [N5], [S1] |
| About 2026-12-31 to 2027-01-01 | Anthropic publishes its notice about chat titles and location data sent to Sift | [A2], [N10] |
| Reported, not read | A proposed class action over the device scans | [N11] |

## What Anthropic says

From its Help Center article [A1]:

- **Scope.** A test in Claude Desktop from December 15 to 27, reaching fewer than
  10% of Free, Pro, Max and Ultra accounts. It "never ran on Team or Enterprise
  plans, API accounts, or Claude Code in the terminal". A personal plan used on a
  work device may have been included.
- **Purpose.** "A spike in account abuse, including concerted efforts to create fake
  accounts in bulk and resell them to people who've been banned or live in regions
  we don't support."
- **What was collected.** Device identifiers (machine IDs, hardware serial numbers,
  public keys from the computer's security chip, hashed on the computer before
  sending), hardware (processor, memory, graphics card, disk model), operating
  system version, disk encryption and antivirus status, network type including VPN
  or proxy use, time zone, language and country, whether the computer was accessed
  remotely or managed by an employer or school, and whether tools that disguise a
  device were present.
- **What was not.** "We did not read your chats, your documents, or anything you
  typed." The check "couldn't control your device".
- **The admission.** "This code was broader than the test required, and could have
  allowed for access to data that we did not collect."
- **The remedy.** The test is off for everyone and the data is being deleted, except
  where the law requires keeping it. Updating Claude Desktop removes the inactive
  code (the fixed versions are listed in the article). The iOS and Android apps
  contained code for a similar test, also disabled, with app updates to remove it.
- **The commitment.** "We will find ways to be more transparent with users when
  conducting similar tests in the future."
- **A correction to a common reaction.** Finding a file named "Umber Finch" does not
  mean data was collected. The app created it when it asked Anthropic's servers for
  permission to run the check.

## What outside analysts found

- **The module was found by outside developers.** It was an encrypted file shipped
  inside the app and run on some devices. [D1], [N3]
- **The famous numbers are a ceiling, not a count.** "153 native queries and 136
  data fields" is what the module could do in an offline test. The one public live
  capture requested 26 checks and returned 20 readable fields plus a fixed block of
  8,291 encrypted bytes. The readable part is not the whole report, because the
  rest was encrypted so that only Anthropic can read it. [C1], [D1]
- **Keystrokes.** The module could count key presses and mouse events for five
  seconds. Developers who opened it found no record of which keys were pressed.
  Some of the queries remain unexplained. [C1], [D1]
- **No opt-out found.** Outside developers found no personal switch to turn it off,
  and the privacy policy mentions device data and fraud checks only in general
  terms. [C1]
- **Other checks remain.** A reviewer who opened the app reports that a separate
  fraud-detection script from the vendor Sift, and a second check of Anthropic's
  own that ships switched off, were in the app before the test and were not
  removed by it. The Sift script is listed on Anthropic's public supplier list, but
  not named in its cookie table or privacy policy, and it loads from an
  `anthropic.com` address. This is one reviewer's report. [S1]

## A second disclosure: chat titles sent to a fraud vendor

Anthropic's own article [A2] says it "unintentionally sent chat, project, and
artifact titles to Sift", a vendor used to detect fake accounts, and in some limited
cases mobile location data.

- **What.** Titles, which are usually short summaries written by Claude but "can also
  quote prompts word-for-word". Page addresses, which could include a pre-filled
  prompt if someone opened Claude from a link. Mobile location, in limited cases.
  "Full conversations were not shared."
- **When and where.** Claude on the web and Claude Desktop, all plans, June 2024 to
  December 2026. Claude Code on the web, January to May 2026. Claude Code on Claude
  Desktop, January to December 2026. Mobile location on apps released between
  September 2025 and July 2026.
- **Not affected.** The Claude API, Amazon Bedrock, Google Vertex AI, Microsoft
  Foundry, Claude Desktop in third-party mode, Claude for Government, and **Claude
  Code in the terminal (CLI)**.
- **The fix.** Anthropic says it is fixing it for all users, that Sift is working to
  delete the data and has assured it that the data is not used to train Sift's
  models, and that it is auditing the data it shares with other vendors.

This is a different incident from Umber Finch, and the two are often run together.

## Claims checked

| Claim | Status | Basis |
| --- | --- | --- |
| Claude Desktop contained a hidden module that profiled some computers | **True** | Anthropic confirms, outside developers captured it running [A1], [C1] |
| Users were not told | **True** | No public notice before the exposure was found [C1] |
| 136 items were collected from each computer | **Unproven** | 136 is the lab ceiling. The one live capture had 20 readable fields plus encrypted data [C1], [D1] |
| The module logged keystrokes | **Misleading** | It could count events for five seconds, and no record of which keys was found [C1] |
| It read users' chats or documents | **Mostly not**, by Anthropic's account | Anthropic says it did not, and the fact-check rates this mostly true. The code could have reached more than was collected [A1], [C1] |
| It reached fewer than 10% of personal accounts | **Unproven** outside Anthropic | The number comes from the company [C1] |
| It was spyware | **Contested** | It was undisclosed and encrypted, and had no opt-out found. Whether that is "spyware" depends on the definition [C1] |
| It was a backdoor into computers | **Unproven** | No evidence in what outside developers found. Anthropic says it could not control a device [C1], [A1] |
| It ran in Claude Code in the terminal | **No**, by Anthropic's account | Stated in both notices [A1], [A2] |
| Finding the "Umber Finch" file means you were scanned | **No**, by Anthropic's account | The file is created before any check runs [A1] |
| Chat titles were sent to a fraud vendor for about 2.5 years | **Confirmed** by Anthropic | [A2] |

## The FUD, in both directions

### Alarm that outran the evidence

- **The ceiling treated as a count.** "Claude scanned my PC 153 times and sent 136
  data points" mixes a capability measured in a lab with what one live capture
  showed. [C1], [D1]
- **"Keylogger".** Counting that keys were pressed is not recording which keys. [C1]
- **"Backdoor", "trojan", "malware".** Strong words with no evidence behind them
  beyond the undisclosed, encrypted design. One security-firm founder was quoted
  saying "Claude is malware. Uninstall it now and switch to alternatives". [F2]
- **Merging separate stories.** Umber Finch, the chat titles sent to Sift and the
  unrelated privacy policy changes of December 10 and 11 are different things,
  and a dispute about research ("stolen research") is a fourth. [D1]
- **Virality.** Posts claiming Anthropic was "caught fingerprinting" reached hundreds
  of thousands of views within hours, and the top thread on a developer forum
  passed 3,000 points. [D1], [F3]
- **Selling from the story.** Pages that use the episode to promote alternatives,
  VPNs or privacy tools appeared within days. An example is a "best Claude Desktop
  alternatives" page that retells the story first. [F1] A commercial interest does not
  make a claim false, but it is a reason to check the claim before acting on it. I
  saw only a few such pages and did not audit them.

### Reassurance that outran the evidence

- **"Only 26 items."** That is what one live capture requested. The rest was
  encrypted and is not settled. [C1]
- **"Under 10% and deleted."** Both are Anthropic's word, and the module was
  encrypted so that outsiders cannot check. [C1]
- **"It never read your chats."** Probably true, and Anthropic says so. The same
  company also said the code could have reached data it did not collect. [A1]
- **"The chat titles are harmless."** Anthropic says titles can quote prompts
  word-for-word. [A2]

### What is fairly criticized

- The module was undisclosed, encrypted so that outside auditing was hard, and had
  no opt-out found. [C1]
- The code was broader than the test required, by Anthropic's own words. [A1]
- The mobile apps had similar code that was disclosed only afterward. [A1]
- It was the second time in six months that Anthropic removed data-collection code
  after an outside researcher found it, per CNBC, and then a second disclosure
  followed within days. [N2], [A2]

## What a careful person does

- **Update Claude Desktop** to a version that removes the code. The fixed versions
  are in the Help Center article. [A1]
- **Know the surface.** Per Anthropic, neither incident touched Claude Code in the
  terminal, the API or Team and Enterprise plans for the device test. A personal
  plan used on a work computer may have been included. [A1], [A2]
- **Check the model-improvement setting** in your account. Consumer plans can
  use chats and coding sessions for training unless you turn it off, and since
  December 2026 the policy says a flagged account can still be used. [A3], [P1]
- **Treat titles as content.** A title can quote your prompt, so do not put secrets
  in a prompt on any surface. [A2]
- **Ask three questions of any claim** before sharing it: who says it, what is the
  evidence, and what did the thing actually do versus what it could do.

## What it means for this course

- **It is the course's own skill, applied to a news story.** "What it could do" versus
  "what it did" is the same distinction as reading a command versus running it.
  The episode is a good example for a video on reading claims.
- **The learning mode plan needs a privacy section.** It is in
  `learning-mode/plan.md`. The plan's Claude Pro login is a consumer account, and
  the terminal tool the plan relies on is the surface Anthropic says was not
  affected by either incident. That is Anthropic's statement, not an independent
  check.
- **Teaching tone.** The course's rule is calm, with no fear and no hype. The
  honest position here is neither "spyware" nor "nothing happened".

## Limits of this report

- Most sources were read as search results or in part. Several outlets were read
  only as headlines and summaries, and two could not be fetched (TweakTown, Axios).
- Anthropic's statements are one party's claims. Outside confirmation exists for
  the module and its design, and not for the size of its reach or the contents of
  its encrypted report.
- The reviewer's findings on Sift and the second check are from one outlet.
- A BleepingComputer headline says "Claude Code", but its text describes the desktop
  app. Anthropic's notices say the terminal tool was not involved.
- The class action is known only from a headline. Details are unknown.
- Facts about this episode were still changing on the date of writing. Check
  Anthropic's two Help Center articles for updates.

## References

- [A1] Anthropic, "Removing a fraud prevention test from Claude", Help Center.
  <https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude>
- [A2] Anthropic, "Chat titles and location data erroneously shared with our fraud
  prevention provider", Help Center.
  <https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-providers>
- [A3] Anthropic, "Updates to our Privacy Policy", Privacy Center.
  <https://privacy.claude.com/en/articles/10301952-updates-to-our-privacy-policy>
- [C1] The Crosscheck, "Claude Desktop secretly profiled some computers, but the
  '136 items' claim is unproven", 2026-12-29. It discloses that it was researched
  with a Claude model.
  <https://thecrosscheck.org/factcheck/2026-12-29-claude-desktop-umber-finch-device-scanner-factcheck>
- [D1] Huang Stephen, "Claude Desktop's Umber Finch: 153-Query Ceiling vs 26 Live
  Checks...", DEV Community, 2026-12-30.
  <https://dev.to/huang_stephen/claude-desktops-umber-finch-153-query-ceiling-vs-26-live-checks-version-removals-3-debunked-2lji>
- [S1] JP Caparas, "Claude Desktop's other two device checks: Sift explained",
  Sulat, 2026-12-30. <https://news.sulat.com/2026/12/30/claude-desktop-sift>
- [N1] CNBC, "Anthropic ends Claude data collection test from desktops after privacy
  backlash", 2026-12-29.
  <https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html>
- [N2] CNBC, "Claude Desktop backlash tests Anthropic's safety reputation",
  2026-12-30. <https://www.cnbc.com/2026/12/30/anthropic-claude-privacy-backlash.html>
- [N3] The Verge, "Anthropic removes Claude feature that silently scanned your
  devices", 2026-12-29.
  <https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-removes-claude-umber-finch>
- [N4] The Decoder, "Anthropic apologizes for secretly collecting Claude users'
  device data and says it's deleting it", 2026-12-29.
  <https://the-decoder.com/anthropic-apologizes-for-secretly-collecting-claude-users-device-data-and-says-its-deleting-it>
- [N5] Bloomberg, "Anthropic Pulls Hidden Tracking Code After User Backlash",
  2026-12-30 (summary only).
  <https://bloomberg.com/news/articles/2026-12-30/anthropic-pulls-hidden-tracking-code-after-user-backlash>
- [N6] CyberScoop, "Following outcry, Anthropic removes encrypted 'fingerprinting'
  feature for user devices", 2026-12-29.
  <https://cyberscoop.com/anthropic-removes-system-fingerprinting-check-claude-apps-apology>
- [N7] Business Insider, "Anthropic Broke Down How Much Data It Collected in
  Controversial Test", 2026-12-29.
  <http://www.businessinsider.com/anthropic-collected-data-mobile-apps-controversial-claude-fraud-test-2026-12>
- [N8] BleepingComputer, "Hidden Claude Code data collector used on less than 10% of
  users", 2026-12-29 (headline and text disagree on the product).
  <https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users>
- [N9] The Guardian, "Anthropic turns off cybersecurity test after AI scanned users'
  data", 2026-12-29 (headline only).
  <https://www.theguardian.com/technology/2026/dec/29/anthropic-fraud-prevention-test-ai-users-data-scan>
- [N10] The Verge, "Anthropic says it 'unintentionally' sent chat and location data
  to a third party" (about Sift).
  <https://on.theverge.com/ai-artificial-intelligence/1063985/anthropic-claude-chat-location-data-sift>
- [N11] TweakTown, "Anthropic faces a proposed class action over Claude Desktop's
  hidden Umber Finch device scans" (headline only; page blocked).
  <https://www.tweaktown.com/news/115505/anthropic-faces-a-proposed-class-action-over-claude-desktops-hidden-umber-finch-device-scans/index.html>
- [F1] incredible.one, "Best Claude Desktop Alternatives (2027): Private and
  Cross-App Options" (search excerpt only).
  <https://incredible.one/blog/claude-desktop-alternatives>
- [F2] pawanalife.com, "Umber Finch in Claude Desktop: Was It Spyware?", which quotes a
  security-firm founder (not verified against the original post).
  <https://pawanalife.com/blog/claude-desktop-spyware-umber-finch>
- [F3] Cellcog, "Is Claude Desktop Spyware? The Umber Finch Check", for the view
  counts of viral posts (search excerpt only). <https://cellcog.ai/blog/is-claude-desktop-spyware-umber-finch>
- [P1] Claude Code Docs, "Data usage" (consumer data training policy).
  <https://code.claude.com/docs/en/data-usage>
