# AI agents in capture-the-flag competitions and education

<!-- rumdl-disable MD063 -->

A reference report on how universities and competitions use AI agents in
capture-the-flag (CTF) events and in security teaching, gathered on 2026-12-25
and 2026-12-26. It is stored in this repo for now and is meant to move.

## Contents

- [Summary](#summary)
- [How this was gathered](#how-this-was-gathered)
- [Institutions and events](#institutions-and-events)
- [Competition designs compared](#competition-designs-compared)
- [Research](#research)
- [Patterns](#patterns)
- [Concerns raised](#concerns-raised)
- [What this means for this course](#what-this-means-for-this-course)
- [Limits of this report](#limits-of-this-report)
- [References](#references)

## Summary

The question was whether educational institutions encourage the use of AI agents
in CTF competitions as a way to show a person's better training and better use of
the agent. The answer is yes, in four forms:

1. **Courses that teach students to build agents and then compete them.** Duke
   University's course on AI in security operations ended with a CTF in which the
   students' own agents did the competing [R1], [R2].
2. **Competitions with a track for humans working with AI.** The TPCTF 2026
   event, run by the China Computer Federation with Tsinghua and Peking
   universities, has a Human-AI Collaboration Track whose rules say it mainly
   evaluates the player's ability to harness AI and technical tools [R3].
3. **Competitions that allow AI as an aid but not as the sole solver.** The
   University of Arizona CTF 2026 is an example [R5].
4. **Competitions that keep a human-only space, with AI as a learning aid.**
   UMassCTF 2026 and IIT Roorkee's Backdoor CTF split participants into divisions
   and require some form of evidence [R6], [R7].

The closest match to "prove better use of an agent" is the TPCTF Human-AI track.
Several designs also rely on **traceable submissions**: conversation logs, agent
trajectories, write-ups and code, so judges can see how a person directed the
agent [R10].

## How this was gathered

Two web searches on 2026-12-25 and one follow-up on 2026-12-26:

1. "university CTF competition allows AI agents human-AI teams policy 2026"
2. "AI agents in capture the flag competitions education students use Claude Code
   cybersecurity course"

The sources were read as search-result excerpts and, for URL checks, fetched to
confirm that they resolve. Most pages were not read in full. See
[Limits of this report](#limits-of-this-report).

## Institutions and events

### Duke University: AI CTF (November 2026)

- **What.** The final for CYBERSEC 590, "AI in Modern Security Operations". The
  students designed and built their own AI agents, and the agents competed
  against each other in a CTF on Hack The Box [R1].
- **When and where.** The event window was November 17 to 19, 2026, with a
  session at Duke on Wednesday, November 18 [R1].
- **Rules.** The event page states that the event has no restrictions on AI usage.
  Any tools are permitted, and "how you orchestrate AI matters as much as what
  you solve" [R1].
- **Format.** Jeopardy style, 16 scenarios across 8 categories, teams of up to
  4, open only to enrolled students, with observers welcome. The page showed 44
  players on 31 teams [R1].
- **Reported results.** The instructor's post says there were 16 challenges (a
  warm-up and 15 across web, crypto, reversing, pwn, forensics, hardware, AI/ML
  and quantum) and that six were rated Insane. It reports 231 flags captured and
  two agents capturing all 16. The top team captured all 15 main flags in 50
  minutes, against Hack The Box's estimated human completion times that add up to
  more than 56 hours for the 12 challenges that carry an estimate [R2].
- **How it ran.** Teams used a mix of models from Anthropic, OpenAI, DeepSeek,
  Qwen and Z.ai, and a few brought in "abliterated" models (models modified to
  remove refusal behavior) for the hardest challenges. Model refusals and API
  rate limits slowed some teams. Most teams that used the university's AI
  gateway spent under $10 in API credits, and the highest spend was $33.76 [R2].

### Tsinghua and Peking universities with the CCF: TPCTF 2026

- **What.** The first "CCF Cybersecurity Intelligence Challenge" (the "Jinghua
  Cup"), hosted by the China Computer Federation, organised by its Technical
  Committee on Network and System Security and co-organised by Tsinghua
  University (Institute for Network Sciences and Cyberspace) and Peking
  University (Computer Center) [R3], [R4]. The platform is Tsinghua's CTFy.
- **Two tracks.** An **AI Agent Track**, where teams write an agent program that
  solves the challenges autonomously with no human intervention during the run,
  and a **Human-AI Collaboration Track**, where players work with AI assistance.
  Teams are up to 4 people from one legal entity [R3].
- **What the human-AI track measures.** In the rules' words, it evaluates the
  player's ability to harness AI and technical tools and their strategy, to test
  the limit of human-AI collaboration efficiency [R3]. Players are not required to
  use any particular model and may call agents and tools (code generation,
  vulnerability analysis, reverse-engineering help).
- **Who may enter.** Full-time students at regular institutions and people
  employed in cybersecurity-related companies [R3].
- **Schedule and size.** The qualifiers ran November 14 and 15, and the final
  ran November 21 and 22, 2026, with the human-AI track on the 22nd only [R3].
  The CTFy competitions page lists 821 teams for the human-AI qualifier (5
  challenges) and, for the final, 106 teams in the Human-AI main event and 31 in
  the Agent main event, each with 33 challenges [R4].
- **Categories.** Crypto, Reverse, Misc, Web, Pwn and AI security [R3].
- **Rules detail.** The Agent Track requires the agent to be started on the
  team's VPS before the event begins, and no manual restart or change is allowed
  afterward [R3]. A rules manual (v2.7) is attached to the event.
- **Campus tracks.** Universities may set up their own on-campus tracks with
  their own awards, such as the Tsinghua and Peking campus events [R3].

### University of Arizona CTF 2026

- **Rules.** AI is allowed as a supporting tool. Solving a challenge with a
  single prompt is "not in the spirit of this event". Hosts may ask for a
  walkthrough of your reasoning, and if AI was the primary solver, solves may be
  revoked and the score adjusted [R5].
- **Format.** December 9 to 10, 2026, held during iShowcase, Jeopardy style, 30
  scenarios across 5 categories, one player per team [R5].

### UMassCTF 2026: the "Old Fashioned" division

- **Reason.** The organizers wrote that autonomous solving agents can undermine
  the learning purpose of a CTF, especially for beginners. When agents clear the
  easy and medium challenges, some teams find it removes the fun, and teams that
  prefer not to use agents feel forced to anyway [R6].
- **Design.** Two divisions with identical challenges and separate scoring
  instances: Regular, where agents are allowed, and Old Fashioned. In the Old
  Fashioned division, LLMs are allowed and even encouraged as learning tools
  (questions, writing scripts, debugging), but autonomous agents that one-shot a
  challenge are not. The Old Fashioned division has an unofficial leaderboard and
  no prizes, so as not to reward cheating [R6].
- **Enforcement.** The honor system, with no monitoring software. The
  organizers described it as an experiment and plan to publish findings [R6].

### IIT Roorkee: Backdoor CTF

- **Divisions.** Open (LLM-assisted), where teams may freely use LLMs, assistants
  and autonomous agents; Human-Led (low-LLM), opt-in; and a dedicated division for
  IIT Roorkee teams where LLM tools are allowed [R7].
- **Human-led rules.** Allowed: general concept questions, small helper snippets
  you fully understand, using an LLM as a smarter search engine for command-line
  options, tool syntax and documentation, and traditional non-AI tooling (Ghidra,
  IDA, debuggers, solvers).
  Prohibited: feeding challenge material to an LLM, running agentic tools such as
  Codex, Claude Code or Copilot agent mode on challenge files, and leaving inline
  AI autocompletion on [R7].
- **Verification.** Human-Led teams must submit a write-up link within 30
  minutes of each solve, and organizers may audit top or flagged teams. Failure,
  or suspected use of prohibited AI, moves the team to the Open division [R7].
- **Influences.** The page credits the AI policies of KalmarCTF 2026, plfanzen
  CTF 2026, L3akCTF 2026 and R3CTF [R7].

### HI CyberCon CTF 2026 (not an educational institution)

- A 48-hour international CTF with one scoreboard and two divisions: Human-Led
  (AI as reference only) and Agentic AI (unrestricted, including autonomous
  hacking pipelines, with a "benchmark mode" for researching offensive-security
  agents) [R8]. Included because it uses the same two-division pattern.

### Anthropic: HackTheBox AI vs Human CTF (March 2025, not an institution)

- Anthropic's write-up reports that Claude placed 30th of 161 teams, and 4th of 8
  AI teams, in a CTF built to pit AI agents against human participants [R9]. The
  excerpt I saw cut off the number of challenges solved.

## Competition designs compared

| Event | Sponsor | AI policy | Evidence required | Source |
| --- | --- | --- | --- | --- |
| Duke AI CTF | Duke University (course final) | No restrictions; agents compete | Hosts may ask for a description of the setup | [R1] |
| TPCTF 2026 Agent Track | CCF, Tsinghua, Peking | Autonomous agents only, no human intervention during the run | Agent must be started before the event and not altered | [R3] |
| TPCTF 2026 Human-AI Track | CCF, Tsinghua, Peking | Humans with AI tools and agents | Rules manual v2.7 | [R3] |
| University of Arizona CTF | University of Arizona | AI as a supporting tool, not the primary solver | May be asked to explain; solves can be revoked | [R5] |
| UMassCTF Old Fashioned | UMass | LLMs as learning aids, no autonomous agents | Honor system | [R6] |
| Backdoor CTF Human-Led | IIT Roorkee | Low LLM use, no agentic tools | Write-up within 30 minutes of each solve | [R7] |
| HI CyberCon CTF | A private organization | Two divisions, Human-Led and Agentic AI | Choose the correct division | [R8] |

## Research

### Scalable agentic CTF design principles and educational outcomes

A cross-regional study of LLM-centered CTFs built on the Cyber Security
Awareness Week competition system [R10].

- **Autonomy levels.** Three: human-in-the-loop, autonomous agent frameworks, and
  hybrid. Submissions had to be traceable, with conversation logs, agent
  trajectories and agent code.
- **Tracks and size.** An in-class track for beginners (five weeks, five
  binary-exploitation challenges proven solvable with ChatGPT), a standard track
  and a year-long expert track. In 2025 these had 29, 265 and 5 competitors, 299
  in total across 95 teams in three regions.
- **Findings.** In the 2025 standard track, mean solves per team were 2.7 for
  human-in-the-loop (17 teams), 5.5 for agent (2 teams) and 7.7 for hybrid (3
  teams). The authors caution that the groups are small and unbalanced, that
  autonomy correlates with prior experience, and that the result should not be
  read as causal.
- **Tools used.** In the human-in-the-loop standard-track logs, Claude models
  were mentioned by 57.9% of teams, GPT by 36.8%, Cursor by 21.1% and Gemini by
  15.8%.
- **Learning.** The authors conclude that "simply providing access to LLMs does
  not ensure active learner involvement": most interactions were LLM-driven, and
  few showed learners decomposing tasks and checking hypotheses themselves. In
  the in-class track, the common agent design was a single agent in a grounded
  loop with tools and reflection-based retries, not a complex multi-agent
  system.
- **Design advice.** Autonomy-specific scoring, evidence requirements that
  support verification, and track structures that improve accessibility.

### Novice CTF learning with an agentic framework

A mixed-methods case study of one undergraduate with about six years of vocational
systems experience and no prior CTF or penetration-testing experience, using the
Cybersecurity AI (CAI) framework with Claude Haiku 3.5 and Sonnet 3.7 [R11].

- **Findings.** The agent reduced entry barriers by providing an overview,
  structure and guidance, and it lowered cognitive load early on. The student
  gained practical skills in reconnaissance, vulnerability identification and
  tool use, and could do beginner tasks independently afterward.
- **Concerns.** Trust, dependency and responsible use.
- **Limits.** A single participant and a single tool setup, so the authors say it
  may not generalize.

### STRIATUM-CTF

A protocol-driven agentic framework for solving CTFs autonomously [R12].

- On the problems worth under 100 points on hackUCF's challenge site, a
  Claude Code implementation solved 25 problems and scored 483 points with two
  requests and minor corrections to two solutions. The authors say that would
  earn an "A" for a graduate student on the offline CTF assignment of an
  Offensive Computer Security course.
- In a live campus CTF on November 15, 2025, with 22 teams solving at least one
  challenge, the system scored 215 points, against 205 and 200 for the second
  and third human teams. It stopped solving only because of API cost limits.

### Integrating LLMs with cybersecurity education (SIGCSE 2026)

A short paper in the proceedings of the 57th ACM Technical Symposium on Computer
Science Education, pages 1589 to 1590. It describes a static-analysis course
that uses LLMs as assistants inside a CTF framework for binary-analysis tasks,
and reports on the course structure, how the AI was facilitated, and how students
adapted their learning strategies, including pros and cons of LLMs in reverse
engineering [R13].

### From assistance to autonomy: AI use in a live CTF (USENIX Security 2026)

An empirical study of AI use in a live CTF. The artifact appendix describes the
17 TribeCTF 2025 challenges, the code of CTFriend (an agentic, MCP-based chat
assistant given to human participants), run logs of three agent frameworks
(Claude Code, the NYU autonomous framework and Cybench) each with three Claude
model variants, qualitative codebooks, and pre- and post-CTF surveys [R14].

## Patterns

1. **Divisions and tracks.** Events separate human-led from AI-assisted or
   autonomous participation, so each group competes on its own terms [R6], [R7], [R8].
2. **The agent as the thing being judged.** In Duke's final and TPCTF's agent
   track, building and orchestrating the agent is the skill under test [R1], [R3].
3. **Judging the person's use of AI.** The TPCTF Human-AI track and the Arizona
   walkthrough requirement both assess how a person directs AI, not only whether
   they got the flag [R3], [R5].
4. **Evidence of process.** Write-ups within a time limit [R7], conversation logs
   and agent trajectories [R10], and a requirement to describe your setup [R1].
5. **Cost is low.** Duke teams mostly spent under $10 in credits [R2].

## Concerns raised

- **Beginners and learning.** Autonomous agents can clear easy and medium
  challenges without human engagement, which defeats the purpose of a
  learning-oriented CTF [R6].
- **Access is not involvement.** Giving learners an LLM does not make them active
  participants [R10].
- **Trust and dependency** for novices using agents [R11].
- **Enforcement.** Honor systems rely on goodwill [R6], and verification takes
  organizer effort [R7].
- **Model refusals and rate limits** slow agent-based teams [R2], and some teams
  turned to modified models to get around refusals [R2].
- **Evidence quality.** The studies are small, observational and tied to specific
  tools and models [R10], [R11].

## What this means for this course

These are suggestions, not decisions.

- **Process as proof.** The strongest recurring idea is that a person shows skill
  by what they can show of their process: the conversation, the commands the
  agent ran and an explanation of them. That matches this course's thesis that
  reading what an agent runs keeps you in control.
- **Two modes.** The human-led and agent-assisted split could carry over to any
  challenge or event the course runs, with a clear label for which a learner is
  doing.
- **An explanation requirement.** Arizona and Backdoor CTF ask for a walkthrough
  or write-up. A course version could ask the learner to take apart the pipeline
  the agent ran.
- **Beginner safety.** The UMass concern is the same as this course's audience:
  beginners need to do the thinking, so the agent must teach and not only solve.

## Limits of this report

- Sources were read as search-result excerpts. Most pages were not read in full,
  and the TPCTF pages are in Chinese, so I worked from the excerpts and their
  English fragments. The quotations and paraphrases of the Chinese text are my
  own translation.
- The Duke results come from the instructor's LinkedIn post and are not
  independently verified.
- `https://ctf.umasscybersec.org/old-fashioned` did not respond on 2026-12-26, so
  the UMass text comes from the search result and may have changed.
- The ACM and DOI pages returned 403 to an automated request, so the SIGCSE entry
  rests on the excerpt of the abstract.
- Dates and counts are as shown at the time of the search, and events change
  their rules.
- Some research summaries come from preprints that may not be peer reviewed.
- I did not find an institution that frames the goal exactly as "proving better
  training", and I did not search for every institution.

## References

- [R1] Hack The Box, "Duke AI CTF", event details.
  <https://ctf.hackthebox.com/event/details/duke-ai-ctf-3755>
- [R2] Michael Roman, LinkedIn post on the Duke University AI CTF results,
  2026-11-19.
  <https://www.linkedin.com/posts/michaelproman_the-duke-university-ai-ctf-wrapped-up-today-activity-7529277258797252610-g6Nm>
- [R3] CTFy (Tsinghua University), "TPCTF 2026 · Agent Track" rules, including the
  human-AI collaboration notes, updated 2026-11-18.
  <https://ctfy.tsinghua.edu.cn/competitions/c0d8b4e3dd3b42c095d63d7dfa66431f/rules>
- [R4] CTFy (Tsinghua University), "TPCTF 2026 · Human-AI Track" rules and the
  competitions listing.
  <https://ctfy.tsinghua.edu.cn/competitions/2324e5687c4a4dfea4d223b0c593c635/rules>
  and <https://ctfy.tsinghua.edu.cn/competitions>
- [R5] Hack The Box, "University of Arizona CTF 2026", event details.
  <https://ctf.hackthebox.com/event/details/university-of-arizona-ctf-2026-3786>
- [R6] UMassCTF 2026, "Old Fashioned" division.
  <https://ctf.umasscybersec.org/old-fashioned> (did not respond on 2026-12-26)
- [R7] Backdoor CTF (IIT Roorkee), rules and AI policy.
  <https://backdoor.infoseciitr.in/rules>
- [R8] HI CyberCon CTF 2026, challenge platform page.
  <https://hicybercon.hiddeninvestigations.net/ctf>
- [R9] Anthropic, "Claude does cyber competitions".
  <https://www.anthropic.com/research/cyber-competitions>
- [R10] "AI In Cybersecurity Education: Scalable Agentic CTF Design Principles and
  Educational Outcomes", arXiv 2603.21551. <https://arxiv.org/abs/2603.21551>
- [R11] "Can AI Lower the Barrier to Cybersecurity? A Human-Centered
  Mixed-Methods Study of Novice CTF Learning", arXiv 2602.18172.
  <https://arxiv.org/abs/2602.18172>
- [R12] "STRIATUM-CTF: A Protocol-Driven Agentic Framework for General-Purpose CTF
  Solving", arXiv 2603.22577. <https://arxiv.org/abs/2603.22577>
- [R13] "Integrating Large Language Models with Cybersecurity Education",
  Proceedings of the 57th ACM Technical Symposium on Computer Science Education
  V.2 (SIGCSE TS 2026), pages 1589 to 1590, published 2026-02-17.
  <https://doi.org/10.1145/3770761.3777269>
- [R14] "From Assistance to Autonomy: An Empirical Study of AI Use in a Live
  Capture-the-Flag (CTF) Competition", USENIX Security 2026, artifact appendix.
  <https://secartifacts.github.io/usenixsec2026/appendix-files/sec26cycle2ae-final81.pdf>
