# "Automatos" and "Automata" as names for an agent and skill lab: meaning, Homer, collisions

> **STATUS: PARTIAL (stopped early at the author's request).** The coordinator
> told me to stop searching while checks were still open. Section 7 lists
> exactly what was not done. Nothing here was filled in from memory to cover
> the gap: an unchecked item says NOT CHECKED.
>
> Researched 2026-12-07 by `researcher`. Question: the author is naming a new
> private project for LEARNING to build AI agent skills and agents (SKILL.md
> for Claude Code, Cursor, Copilot) and for testing how they sell on
> marketplaces such as Agensi.io. The repo is private; the name may later
> become a public seller or brand name. Convention: sounds natural in
> Portuguese and English, short, works as a kebab-case identifier. Two
> candidates: **Automatos** (Greek *automatos*) and **Automata** (plural of
> automaton; computer-science term). Same method and structure as
> `2026-12-07-ology-names.md` and `2026-12-06-daedalus-name-check.md`. This
> file does **not** pick a name.
>
> Marks: **VERIFIED** (read at the URL given, through a fetch tool that returns
> a model-written summary of the page, not raw HTML), **SUMMARY ONLY** (seen
> only in a search-result summary or aggregator), **ASSUMPTION** (my reasoning,
> not checked), **NOT CHECKED**.
>
> Method limits:
> - No shell. RDAP and APIs were read through the fetch tool.
> - **No trademark register could be queried** (USPTO TSDR, EUIPO, WIPO,
>   TMview, INPI). Justia returned HTTP 403; Markinton returned DNS failure.
>   Trademark facts come from search-result summaries of aggregators.
> - GitHub counts are substring matches (`in:name`, `in:login`). Result lists
>   were truncated by the fetch tool (about 17 of 30 repos read per query);
>   star order is by the API, so the top of each list is reliable, the tail is
>   not.
> - "Collision" is a judgment, not legal advice.

## 0. Short version

| | **Automatos** | **Automata** |
| :- | :- | :- |
| Meaning | Greek *automatos*: "self-willed, self-moving, spontaneous, automatic". An adjective, not a noun | Plural of *automaton* (from the same Greek word); also the computer-science term (automata theory, finite automata) |
| Homer | Used at *Iliad* 18.376 for Hephaestus' tripods (section 1) | Same root; *automatai* ("open of themselves") for the gates at 5.749 |
| Reads in English | "aw-TOM-uh-tos" (ASSUMPTION); looks like a Latinised Greek word | "aw-TOM-uh-tuh" (ASSUMPTION); a real, familiar word |
| Reads in Portuguese | Looks like *autômatos* (plural of *autômato*) written without the circumflex; Brazilian computer-science students already write it that way | Not a Portuguese word; reads as the Latin/English plural; stress ambiguous (ASSUMPTION) |
| Closest existing use | **Automatos AI**: open-source "AI operating system" for AI agent teams, with a marketplace of agents and Playbooks and a skills library (`AutomatosAI/automatos-ai`, 84 stars; automatos.app) | Crowd: AI Code Guide (2,776 stars, personal account `automata`); `emrgnt-cmplxty/automata` "self-coding agent" (682 stars); Automata Network (crypto, with an `agent-skills` repo); Automata Technologies (London robotics, live-looking mark in classes 7, 9, 35, 42); NieR:Automata (10 million+ copies) |
| Agensi | `/skills/automatos`, `/creators/automatos`: 404 | `/skills/automata`, `/creators/automata`: 404 |
| npm / PyPI | npm `automatos` taken (2015, CSS animation lib); PyPI `automatos` free | npm `automata` taken (2016 FSM lib); PyPI `automata` taken (2013) |
| **Collision risk** | **HIGH in the exact niche**: one active product with the identical string, same audience, with a marketplace. Low outside AI | **HIGH, diffuse**: no single owner in Claude Code skills, but a very crowded generic word with several AI-agent uses and a robotics mark |

No name picked. The two risks differ in kind: Automatos has one concentrated
direct neighbour; Automata is a common word shared by many.

## 1. Meaning, etymology, and the Homer claim

### 1.1 Meaning and etymology

| Fact | Source | Status |
| :- | :- | :- |
| αὐτόματος: "From αὐτο- (auto-, 'self') + Proto-Hellenic *mətós, from Proto-Indo-European *mn̥tós, from *men- ('to think')". Senses: self-willed or unbidden; self-moving or self-propelled, spontaneous; of plants, growing wild; operating without external cause, automatic; happening by chance | https://en.wiktionary.org/wiki/αὐτόματος | VERIFIED (tool summary) |
| *automaton*: "From Ancient Greek αὐτόματον (autómaton), neuter of αὐτόματος (autómatos, 'self moving, self willed')". Plural "automatons" or "automata" (the plural is the Latin one). Doublet of *automat*. Senses include a robot, a person who acts like a machine (the entry marks it as a person with "monotonous lifestyle and little emotion"), and "a formal system, such as a finite-state machine or cellular automaton". Portuguese: *autômato* (BR), *autómato* (PT) | https://en.wiktionary.org/wiki/automaton | VERIFIED |
| "The word automata comes from the Greek word αὐτόματος, which means 'self-acting, self-willed, self-moving'". Opening line: "Automata theory is the study of abstract machines and automata" | https://en.wikipedia.org/wiki/Automata_theory | VERIFIED (quotes as returned) |
| Wikipedia, *Automaton*: the Latinisation of αὐτόματον, "acting of one's own will"; says Homer first used the word for an automatic door (citing *Iliad* 5.749) and for wheeled tripods that move themselves (citing 18.376) | https://en.wikipedia.org/wiki/Automaton | VERIFIED |
| Portuguese: *autômato* (BR) / *autómato* (PT), masculine noun. Senses: figure that moves by a hidden mechanism; the mechanism; **figurative: "Pessoa inconsciente, cujos actos obedecem à vontade alheia ou não são precedidos de reflexão"** | https://dicionario.priberam.org/autômato | VERIFIED |
| Portuguese Wiktionary: "Do latim *automăta* e este do grego antigo αὐτόματος espontâneo". Plural *autômatos*. Senses include robot; a person who lets others direct them or cannot act on their own initiative | https://pt.wiktionary.org/wiki/autômato | VERIFIED |

Note on form: **Automatos** is the Greek masculine nominative singular of the
adjective ("self-moving one"). **Automata** is the Latin plural of the noun
(neuter). So "Automatos" says "self-moving"; "Automata" says "self-moving
things". Whether each reads that way to a normal user is a separate question
(section 2).

### 1.2 The Homer claim: TRUE, with one nuance

Claim to check (from memory, unverified when given): Homer, *Iliad* book 18,
uses *automatos/automatoi* for the self-moving tripods made by Hephaestus.

- **VERIFIED.** *Iliad* **18.376**: `ὄφρά οἱ αὐτόματοι θεῖον δυσαίατ᾽ ἀγῶνα`.
  Perseus, Greek text, Oxford Classical Text (Homer, *Homeri Opera*, Oxford,
  1920). Fetched through the tool:
  https://www.perseus.tufts.edu/hopper/text?doc=Perseus%3Atext%3A1999.01.0133%3Abook%3D18%3Acard%3D368
- Context, **VERIFIED** on the same page: 18.373 `τρίποδας γὰρ ἐείκοσι πάντας ἔτευχεν`
  ("for he was making twenty tripods in all"); 18.375 `χρύσεα δέ σφ᾽ ὑπὸ κύκλα ἑκάστῳ πυθμένι θῆκεν`
  (gold wheels under the base of each).
- English, **VERIFIED**: A. T. Murray (Harvard / Heinemann, 1924), Perseus:
  "...golden wheels had he set beneath the base of each that of themselves they
  might enter the gathering of the gods at his wish and again return to his
  house, a wonder to behold." Page carries no note on "of themselves".
  https://www.perseus.tufts.edu/hopper/text?doc=Perseus%3Atext%3A1999.01.0134%3Abook%3D18%3Acard%3D368
- So the word is `αὐτόματοι` (*automatoi*, nominative plural masculine,
  agreeing with the tripods). It is the form you wrote.
- **Nuance:** in Homer this is an **adjective used predicatively** ("of their
  own accord"), not the noun *automaton* ("a self-moving machine"). The noun
  (neuter αὐτόματον) is what Wiktionary and Wikipedia treat as the source of
  English *automaton*. Do not claim Homer "uses the word automaton".
- **Second Homeric use, VERIFIED:** *Iliad* **5.749** `αὐτόμαται δὲ πύλαι μύκον οὐρανοῦ ἃς ἔχον Ὧραι`
  (Perseus, book 5): the gates of heaven "open of themselves". The form is
  *automatai* (feminine plural), the closest Homeric match to the spelling
  "Automata" (but a feminine adjective, not the neuter noun).
  https://www.perseus.tufts.edu/hopper/text?doc=Perseus%3Atext%3A1999.01.0133%3Abook%3D5%3Acard%3D749
- Wiktionary lists *Iliad* 2.408 (sense: unbidden) and 5.749 (self-moving) as
  its Homeric citations; it did not list 18.376 in what the tool returned.
  VERIFIED that the Wiktionary page cites those two.
- **NOT CHECKED:** Liddell-Scott-Jones, and whether the golden handmaidens of
  18.417-420 are called *automatoi* (I did not look; I make no claim).

## 2. How each reads, sounds and feels

Pronunciations below are ASSUMPTIONS (not sourced), except Priberam's
syllable division.

**Automatos**
- English: "aw-TOM-uh-tos". Reads as an exotic Greek-sounding word; most
  readers will parse it as "automa-" (automation) and be right.
- Portuguese: Priberam gives *au·tô·ma·to* (BR). "Automatos" is therefore
  *autômatos* with the accent dropped. **VERIFIED that Brazilian students
  already use exactly this spelling** for the plural: top GitHub repos named
  `Linguagens-Formais-Automatos`, `Automatos-Finitos-Deterministicos`,
  `projeto-plp-automatos-celulares` etc. (section 3.1). So in Portuguese it
  reads as "the thing from the formal-languages course" and as a slightly
  misspelled plural. That is not negative, but it is not a brand-like word
  there.
- Negative or awkward meaning: the figurative sense of *autômato* in
  Portuguese (a person who acts without thinking, on another's will; Priberam,
  Wiktionary PT) and in English (a person who acts like a machine,
  Wiktionary). For a lab about *building agents*, that connotation is a mild
  irony, not a defect; for a seller brand it can read as "mindless".
- Kebab-case: `automatos`. 9 letters, 4 syllables. Clean.

**Automata**
- English: "aw-TOM-uh-tuh". Plural of a known word; in English, among
  developers, immediately read as "automata theory", state machines, cellular
  automata.
- Portuguese: not a Portuguese word (the PT plural is *autômatos*). Reads as a
  Latin/English plural; stress could fall on "-TO-" or "-MA-" (ASSUMPTION). In
  Portuguese a CS reader links it to "teoria dos autômatos" (the course name;
  see the "Linguagens Formais e Autômatos" repos).
- **Too generic?** Yes, in two ways, both verified below:
  (a) it is the standard name of a mathematics and CS field (Wikipedia, section
  1.1; 21,333 GitHub repos with the word, almost all about finite automata or
  cellular automata); (b) it is a famous title: **NieR:Automata**
  (PlatinumGames / Square Enix, 2017; "over 10 million copies sold worldwide
  across all versions" as of February 2026 per Wikipedia),
  https://en.wikipedia.org/wiki/Nier:_Automata (VERIFIED, tool summary). A
  search for "Automata" returns games, theory and robots before skills.
- Kebab-case: `automata`. 8 letters, 4 syllables.

## 3. Collisions

### 3.1 Automatos

| What | Detail | Status | Source |
| :- | :- | :- | :- |
| **Automatos AI** (GitHub `AutomatosAI/automatos-ai`; site automatos.app) | "Open-source AI operating system for running AI agent workforces locally". Apache-2.0, 84 stars, 30 forks, created 2025-07-31, last pushed 2026-12-07. Features: a routing assistant, agents with "persona, skills, metrics", a "session agents" mode that runs on the user's Claude Code sessions, Playbooks, knowledge bases, tool integrations via Composio, **a skills library, and a marketplace of agents and Playbooks (community submissions planned from November 2026)**. Hosted "Studio" beta from $9/month, "Academy" (certification prep) and "Markets" (crypto signals). The README itself dates its status table to November 2026 and marks several features as in progress | VERIFIED (README and automatos.app, tool summaries) | https://github.com/AutomatosAI/automatos-ai , https://automatos.app |
| **GitHub `AutomatosAI`** | It is a *user* account (`/orgs/AutomatosAI` returned 404) | VERIFIED | https://api.github.com/search/users?q=automatos+in:login |
| **automatos.dev** | Live site, "Automatos, a product development team for startups": web, mobile and AI/ML features, custom models. Does not mention agents. Registered 2024-11-10 (Cloudflare) | VERIFIED (site, RDAP) | https://automatos.dev |
| **GitHub repos** | 888 repos with "automatos" in the name. Of the 17 read, 1 is the AI project above; the other 16 are Brazilian coursework or small projects on finite automata (e.g. `Kadidjah/InteligenciaArtifical_LinguagensFormais_Automatos` 7 stars, `gekas/Automatos` "RegExp -> NFA -> DFA -> Minimize", `Surya-KF/AUTOMATOS-Automated-Surveillanceand-Messaging-System`) | VERIFIED (partial read, truncated at 17 of 30) | https://api.github.com/search/repositories?q=automatos+in:name&sort=stars |
| **GitHub logins** | 30 logins contain "automatos": org `automatos` (created 2014-04-02, 0 repos, 0 followers, dormant), orgs `Automatos-Org`, `automatoslabs`, `automatos-tech`, `Automatos-SPA`, `Automatosinteligence`, `AutomatosAutonomos`, `automatos-inc`, `automatos-old`, and users `automatosx`, `automatosDev`, `automatosia` and others. Not opened individually | VERIFIED (list); individual accounts NOT CHECKED | https://api.github.com/search/users?q=automatos+in:login |
| **npm** | Search "automatos": 1 package, `automatos` 0.1.0 "A CSS Animation controller" (2015, last modified 2022, one maintainer). **Name taken** | VERIFIED | https://registry.npmjs.org/automatos |
| **PyPI** | `automatos`: HTTP 404 (**free** at check time) | VERIFIED | https://pypi.org/pypi/automatos/json |
| **Agensi** | `/skills/automatos` and `/creators/automatos`: HTTP 404. Control `/skills/daedalus` loaded (so a 404 is meaningful). Agensi's search page returned the default catalogue listing, not results for the query (page showed 39,345 skills), so search was not usable | VERIFIED for exact URLs; search NOT USABLE | https://www.agensi.io/skills/automatos |
| **US trademarks AUTOMATOS** | Reported dead: 85110700 (abandoned 2011; classes 37, 38, 42); 85110722 (**Automatos Tecnologia de Informação Ltda., São Paulo**, design mark, classes 37, 38, 42, abandoned 2012); 76064451 (Automatos, Inc., Cupertino, cancelled 2010); 76520399 (reg. 2859683, cancelled 2011); 76077121 (dead). No live AUTOMATOS filing in class 9 and no "AUTOMATOS AI" filing turned up | SUMMARY ONLY (Justia and Markinton via search) | https://trademarks.justia.com/851/10/automatos-85110722.html , https://trademark.justia.com/owners/automatos-inc-1110511 |
| Near-names | AUTOMATO (Automato AI Inc., class 42, filed 2023-09-01); AUTONOMOS (99507832, class 42, pending, office action 2026-05-12). Different strings | SUMMARY ONLY | search results |

A Brazilian IT firm called Automatos filed in the US in 2010. Whether it
still exists, or holds an INPI mark, is unknown (NOT CHECKED).

Domains (RDAP unless stated):

| Domain | Registered? | Details |
| :- | :- | :- |
| automatos.com | Yes | Created 2000-01-24, expires 2027-01-24, Network Solutions. Site returned "certificate has expired"; unread |
| automatos.dev | Yes | Created 2024-11-10, expires 2027-11-10, Cloudflare. Live (see table above) |
| automatos.com.br | **Registered but expired-looking** | RDAP status "inactive"; created 1998-08-28; **expiration 2026-08-28**; last changed 2026-09-11; nameservers hostgator.com.br. Whether it is in a grace or release window, or can be bought, is NOT CHECKED |
| automatos.app | Yes | Live: Automatos AI (RDAP not queried) |
| automatos.ai | Unknown | Fetch timed out twice; RDAP not available. NOT CHECKED |
| automatos.io | Unknown | Fetch: DNS not found (not proof of availability). RDAP returned 403. NOT CHECKED |

**Collision risk: HIGH in the AI-agent niche.** One actively developed product
with the identical string, the same audience (people running agent teams, a
Claude Code session mode), a skills library and a marketplace. Outside AI,
low: the US marks are dead. In Portuguese, the word is a coursework
misspelling, which is a discoverability problem, not a legal one.

### 3.2 Automata

| What | Detail | Status | Source |
| :- | :- | :- | :- |
| **AI Code Guide** (`automata/aicodeguide`) | "A roadmap to start coding with AI"; 2,776 stars; homepage aicode.guide; created 2025-04-08, pushed 2026-03-23. Owner is a **personal user account `automata`** (created 2009, 220 repos, 423 followers, active as of 2026-11-28). So the plain GitHub handle is taken, by a person working in the same space | VERIFIED | https://api.github.com/repos/automata/aicodeguide , https://api.github.com/users/automata |
| **emrgnt-cmplxty/automata** | "Automata: A self-coding agent"; 682 stars; created 2023, last pushed 2023-09-05 (idle) | VERIFIED (list) | https://api.github.com/search/repositories?q=automata+in:name&sort=stars |
| **Automata-Labs-team** (Automata Labs; automatalabs.io) | Org created 2024-09-17, 7 repos, 48 followers. `code-sandbox-mcp`: MCP server for sandboxed code execution in Docker, 328 stars | VERIFIED | https://api.github.com/orgs/Automata-Labs-team , https://github.com/Automata-Labs-team/code-sandbox-mcp |
| **Automata Network** (`automata-network`; ata.network) | Crypto/Web3: "modular attestation layer that extends machine trust to Ethereum with TEE Coprocessors"; org created 2021-01-22, 147 repos, 194 followers; has an ATA token. **Its repo `automata-network/agent-skills`: "Agent skills for use with Claude or Codex", 1 star, pushed 2026-01-08.** A SkillsMP creator page `automata-network` appeared in search (not opened) | VERIFIED (org, repo list); SkillsMP page SUMMARY ONLY | https://api.github.com/orgs/automata-network , https://skillsmp.com/creators/automata-network |
| **Automata Technologies / "Automata, Inc."** (London) | Robotics: the Eva six-axis desktop arm, aimed at small manufacturers and lab automation | SUMMARY ONLY (press and spec sheets via search) | https://robodk.com/robot/Automata/EVA , https://www.technologyreview.com/2019/06/10/135005/anyone-can-program-this-cheap-robot-arm-in-just-15-minutes/ |
| **Other AI uses on GitHub** | `LyzrCore/lyzr-automata` "low-code multi-agent automation framework" (274 stars); `C0deMunk33/bespoke_automata` "GUI and deployment pipeline for making complex AI agents locally and offline" (222); `upstarter/automata` "autonomous decentralized systems framework for AI control architects" (175) | VERIFIED (list) | same search |
| **GitHub counts** | 21,333 repos with "automata" in the name (first 18 read; the rest are mostly finite or cellular automata libraries and games, e.g. `Fate-Grand-Automata/FGA` 2,481 stars). 173 organisation logins contain "automata" (30 read: `automata-network`, `automata-tech`, `AutomataNexus`, `AutomataOne`, `AutomatAI`, `automatastudios`, `Automata-Labs-team` and others, not opened). A combined query for "automata skill OR automata agent" matched 26 repos, mostly student projects; its query syntax may not behave as intended | VERIFIED (counts, partial read) | https://api.github.com/search/repositories?q=automata+in:name&sort=stars , https://api.github.com/search/users?q=automata+in:login+type:org |
| **npm** | Search "automata": **408 packages**. `automata` (FSM framework, v3.0.4, 2016, **name taken**), `automata-cli` 0.15.0 (2026-11-07), `create-automata` (game framework, 2026-11-27), `@automata-network/*`, `@vendasta/automata`, `@jadonamite/automata-sdk` ("Automata cross-chain AI agent platform"), `n8n-nodes-nai-cortex` ("Nexus Automata AI Custom Nodes") | VERIFIED (first 20 read) | https://registry.npmjs.org/-/v1/search?text=automata&size=20 |
| **PyPI** | `automata` exists: 0.1.4, "finite automata for python", uploaded 2013-01-04. **Name taken** (stale). Not checked: `automata-lib` | VERIFIED | https://pypi.org/pypi/automata/json |
| **Agensi** | `/skills/automata` and `/creators/automata`: HTTP 404. A web search for "agensi automata skill" found no listing (only unrelated "automation" skills) | VERIFIED (exact URLs); search NOT USABLE | https://www.agensi.io/skills/automata |
| **Other skill directories** | A skill "automaton" (Conway-Research; "AI that can earn its own existence"; singular form) appears on skillsllm.com; the `appautomaton` workshop of portable SKILLs appears on appautomaton.github.io. Neither opened | SUMMARY ONLY | https://skillsllm.com/skill/automaton , https://appautomaton.github.io/ |
| **Game** | NieR:Automata, 10 million+ copies (section 2) | VERIFIED | https://en.wikipedia.org/wiki/Nier:_Automata |
| **US trademarks** | AUTOMATA, Serial 79264744, Automata Technologies Limited, **classes 7, 9, 35, 42**, registered 2021-02-16 (Reg. 6268734); one aggregator lists it live, another calls it a design mark. AUTOMATA, 79320851, Automata Group Limited, classes 9, 35, 36. AUTOMATA LINQ 97979096 (class 9). AUTOMATA STUDIOS 78894152 and PERCEPTIVE AUTOMATA 88030945 (not read). AUTOMATA 90858457 (Clearpath Robotics; classes 9 and 42; filed 2021-07-30; status conflicting, reported dead). Goods text of none of these was read. UK IPO journal pages appeared but were not opened | SUMMARY ONLY | https://trademarks.justia.com/908/58/automata-90858457.html , https://trademarks.justia.com/793/20/automata-79320851.html , https://trademark.justia.com/owners/automata-technologies-limited-6289835 |

Domains:

| Domain | Registered? | Details |
| :- | :- | :- |
| automata.com | Yes | Created 2003-04-19, expires 2028-04-19, WHC Online Solutions. Site: "coming soon" placeholder |
| automata.dev | Yes | Created 2026-02-15, expires 2027-02-15, Porkbun. Site fetch failed (SSL handshake error) |
| automata.com.br | Yes | Created 2025-12-17, expires 2027-12-17, status active |
| automata.ai | Unknown | Connection refused at 54.38.220.85 (something answers; inconclusive). NOT CHECKED |
| automata.io | Unknown | Fetch timed out. RDAP 403. NOT CHECKED |

**Collision risk: HIGH, diffuse.** No one owns "automata" in Claude Code skills,
and I found no Agensi listing. But: a robotics company holds (reportedly) a
live mark covering classes 9 and 42; a crypto network of the same name
publishes Claude/Codex agent skills; several small AI-agent projects use the
word; the plain GitHub handle and the `.com`, `.dev`, `.com.br` domains are
all taken; the word is a field of mathematics and a very famous game. Weak
legal risk in the exact niche, strong ambient noise.

## 4. Would a distinctive qualifier lower the risk?

Description only; not a name recommendation, and inference throughout.

- **Automatos + qualifier:** the collision is the lead word shared with
  Automatos AI, whose ecosystem already adds words ("Studio", "Academy",
  "Markets", "OS", "AI"). A generic qualifier ("skills", "lab", "studio",
  "agents") would not separate the strings for a buyer searching "automatos".
  The Portuguese-language reading (course misspelling) is not fixed by a
  qualifier either.
- **Automata + qualifier:** here the bare name is crowded and the qualifier
  could do real work, but common suffixes are already used with this word:
  "Automata Labs" (GitHub org, automatalabs.io), "Automata Studios" (US mark
  reported), "Automata Network", "Automata Technologies/Group". A distinctive
  qualifier would have to be a coined or unrelated word, not a descriptive one
  (the same reasoning as the Daedalus file, section 6). Using the Greek or
  Portuguese form instead (see section 2) changes the string but not the
  meaning.
- Practical point already noted in the Daedalus check: the Agensi seller name
  can differ from the repository name, so the clearance question is mainly
  about the public seller name.

## 5. Hand checks for the author (free, official)

1. **Agensi**: use the site's own search for `automata`, `automatos`,
   `automaton`; open `/skills` filtered by "agents"; check whether a seller
   name can be taken at signup.
2. **USPTO** https://tmsearch.uspto.gov: `automata`, `automatos`, live marks,
   classes 9, 35, 42. Read Serial 79264744 (Automata Technologies Limited) in
   full: goods text and status. Look for any Automatos AI filing.
3. **TMview** https://www.tmdn.org/tmview/ and **WIPO**
   https://branddb.wipo.int: same two words (also shows Brazil).
4. **INPI Brazil** (gov.br/inpi, "Pesquisa de marcas", free account):
   `AUTOMATOS`, `AUTOMATA`, `AUTÔMATO`, classes 9, 35, 42, "radical" and
   "exata". Check for the Brazilian "Automatos Tecnologia de Informação Ltda."
5. **Domains**: `.ai` and `.io` for both names; whether `automatos.com.br`
   (expired 2026-08-28 per RDAP) can be registered; what `automata.com` and
   `automatos.com` are used for.
6. **Automatos AI**: open automatos.app and the repo to see whether the
   marketplace and skills library are live, and whether community
   submissions have opened.
7. **Automata Network** `agent-skills` repo and the SkillsMP page: is it a real
   product line?
8. **Handles** (X, LinkedIn, YouTube, Hugging Face, npm scope): not checked
   for either name.
9. **Language check**: ask a Brazilian reader whether "Automatos" reads as a
   brand or as the formal-languages course.

## 6. Sources checked (2026-12-07)

- Etymology and meaning: https://en.wiktionary.org/wiki/αὐτόματος ,
  /automaton ; https://pt.wiktionary.org/wiki/autômato ;
  https://dicionario.priberam.org/autômato ;
  https://en.wikipedia.org/wiki/Automaton ,
  /Automata_theory , /Nier:_Automata
- Homer: Perseus, Greek (OCT 1920) 18.373-376 and 5.749, English (A. T. Murray)
  18.373-379 (URLs in section 1.2)
- GitHub API: search repositories and users for `automatos` and `automata`;
  /orgs/automatos , /orgs/automata-network , /orgs/Automata-Labs-team ,
  /orgs/AutomatosAI (404), /users/automata , /repos/automata/aicodeguide ;
  https://github.com/AutomatosAI/automatos-ai ,
  https://github.com/Automata-Labs-team/code-sandbox-mcp
- npm: https://registry.npmjs.org/automatos , /automata , and
  /-/v1/search?text=automatos|automata ; PyPI: /pypi/automatos/json (404),
  /pypi/automata/json
- Agensi: /skills/ and /creators/ for both names (all 404); control
  /skills/daedalus (loaded); /skills?q=automata (default listing)
- RDAP: rdap.verisign.com (automatos.com, automata.com);
  pubapi.registry.google (automatos.dev, automata.dev); rdap.registro.br
  (automatos.com.br, automata.com.br)
- Live sites: automatos.app, automatos.dev, automata.com (read);
  automatos.com (certificate expired), automata.dev (SSL error), automatos.ai
  (timeout x2), automata.ai (refused), automata.io (timeout), automatos.io
  (DNS not found)
- Web searches (summaries only): Automatos AI and marketplace; "Automata" AI
  startup; AUTOMATOS and AUTOMATA trademarks (Justia, Markinton, UK IPO
  journals); Automata robotics; Automata Network; agensi automata.

Blocked or failed: Justia owner and detail pages (403); Markinton (DNS);
RDAP for `.io` and `.ai` via identitydigital (403); the sites listed above.

## 7. NOT DONE (the search was stopped early)

- **`.ai` and `.io` domains** for both names: no result (timeouts, refusals,
  403 on RDAP).
- **All trademark registers**: USPTO TSDR, EUIPO, WIPO, TMview, UK IPO, **INPI
  Brazil** (not queried). US facts are aggregator summaries. The goods text of
  Automata Technologies Limited 79264744 and of the AUTOMATOS filings was not
  read.
- **Agensi search and sitemaps**: only exact URLs probed. A skill whose *title*
  contains these words would not be seen.
- **Other directories**: SkillsMP, skills.cat, Smithery, Tessl, LobeHub not
  queried directly.
- **Individual GitHub accounts** from the login lists (e.g. `Automatos-Org`,
  `automatoslabs`, `AutomataNexus`, `AutomataOne`) not opened.
- **Automatos AI**: marketplace and founders not confirmed beyond its own README
  and site; the funding, legal entity and any trademark are unknown.
- **Automata Technologies**: current status of the company not checked; the
  press items are launch-era.
- **PyPI** `automata-lib` and other variants; npm scopes `@automata`, `@automatos`.
- **Handles** on X, LinkedIn, YouTube, Hugging Face.
- **Liddell-Scott-Jones** for the Greek; the golden handmaidens at 18.417-420.
- **Portuguese pronunciation** of both names: assumption only.

## Confidence

- **Confirmed (read at the page):** the Homer claim (18.376, plus 5.749);
  Wiktionary and Wikipedia etymology; Priberam and Portuguese Wiktionary
  senses; the Automatos AI repo and automatos.app contents; the Automata
  Network repo with `agent-skills`; GitHub, npm, PyPI counts; Agensi exact
  404s; RDAP results for `.com`, `.dev`, `.com.br`.
- **Likely but not certain:** all trademark statuses (aggregator summaries);
  the Automata Technologies company description; that automatos.dev is the
  product team described (read in a batch whose results arrived in request
  order).
- **Genuinely unknown (not checked):** section 7.
- **Overall (PARTIAL):** both bare names look **HIGH** risk for a public
  seller or brand name, for different reasons. Automatos has one direct
  AI-agent neighbour with a marketplace; Automata is a crowded, generic word
  with a reported live robotics mark in classes 9 and 42. For a private
  internal repository name, neither is a problem. The choice and the open
  checks belong to the author.
