# "Daedalus" / "Dédalo" as a public seller or brand name: does it collide with anything?

> Researched 2026-12-06 by `researcher`. Question: the author plans to sell
> AI agent skills (SKILL.md) on marketplaces such as Agensi.io. The repository
> stays private and internal (`habilis`). The candidate *public* name is now
> "Daedalus" (Portuguese "Dédalo"), the master craftsman of Greek myth who
> made Icarus' wings, chosen to link to Free Wings. Does it collide with an
> existing product, company, repository, marketplace listing, domain or
> trademark that could cause confusion or trademark trouble? Companion to
> `2026-12-06-habilis-name-check.md`, same structure and same method.
>
> Public sources only. No sign-up, no login, no form, no contact with
> anyone. Each item is marked **VERIFIED** (read at the URL given),
> **SUMMARY ONLY** (seen only in a search-result summary or an aggregator, not
> at the primary source), or **NOT FOUND / NOT SEARCHED**.
>
> Method limits, stated plainly:
> - Pages were fetched through a tool that returns a model-written summary of
>   the page, not the raw HTML. Quotes are as that tool returned them.
> - This agent has no shell: WHOIS/RDAP was done through the fetch tool only.
> - **No trademark register could be queried directly** (USPTO TSDR, EUIPO,
>   WIPO, TMview, INPI Brazil). US data comes from search-result summaries of
>   third-party aggregators (Justia, Markinton, TrademarkDir); the aggregator
>   pages themselves returned 403 or DNS failure when opened (section 5).
> - Whether a name "collides" legally (likelihood of confusion) is a legal
>   judgment. This file reports facts; it is not legal advice. Privacy: names
>   of individual domain registrants were left out on purpose; they are in the
>   RDAP records at the URLs given.

## 0. Short version

- **Collision risk: HIGH for "Daedalus" (or "Dédalo") as a standalone public
  seller or brand name for AI agent skills.** This is my assessment from the
  findings below, not a finding from a source. It is higher than "Habilis"
  (MEDIUM). Why: not one dominant owner, but a *crowded* field, with
  several uses inside the same niche (Claude Code and coding agents), one
  of them already **on Agensi itself**, plus a well-funded near-homophone
  ("Dedalus Labs") with a **pending US trademark application in classes 9 and
  42 covering AI agent services**. It stays LOW if the name remains only an
  internal identifier, as with `habilis`.
- **Closest existing uses (verified unless stated):**
  1. **Agensi.io skill named `daedalus`** (https://www.agensi.io/skills/daedalus),
     free, category "Agents & Orchestration", last updated 2026-10-25, seller
     "Jishnu Raj". It helps diagnose a "Daedalus audio plugin for Claude
     Code". Same marketplace, same product type, same word. I could not find
     the plugin's own repository.
  2. **KohlJary/daedalus** (GitHub; PyPI `daedalus-cli`): "a Claude Code plugin
     plus a small CLI" that installs agents and skills into `.claude/`
     (skills such as `/inhale`, `/exhale`, `/reflect`). Created 2025-12-20,
     pushed 2026-11-22, 358 commits, MIT, but 0 stars. Active, tiny audience,
     same audience as yours. It also uses the myth theme (Icarus, Ariadne,
     Mnemosyne). Its README says Claude "adopts the Daedalus identity - the
     builder/craftsman" (search summary of the README).
  3. **npm `daedalusrh`** (2026-11-16): "DAEDALUS - the master craftsman. An AI
     coding agent that lives only in your terminal" (keywords include claude,
     anthropic). The same "master craftsman" idea as the author's rationale.
  4. **Dedalus Labs** (dedaluslabs.ai; Y Combinator S25; spelled DEDALUS, one
     letter fewer): AI-agent infrastructure, reported $11M seed (Oct 2025).
     **US trademark application DEDALUS, Serial 99428659, classes 9 and 42,
     filed 2025-10-06, pending** (aggregator snippet only).
  5. **DAEDALUS by Intellecta Solutions**: an enterprise "autopoietic
     multi-agent AI platform" listed on G2 (SUMMARY ONLY).
  6. **Brazil:** **Dedalus** (spelled with "us"), an IT company with a São
     Paulo base offering Cloud and Data & AI services, active in 2026 news
     (SUMMARY ONLY). Phonetically very close to "Dédalo" in Portuguese.
- **Domains:** all five Daedalus domains checked (.com, .ai, .dev, .io,
  .com.br) are **registered**; `dedalo.com.br` is also registered (since 2008).
  None is free.
- **Agensi:** one skill named exactly `daedalus` exists (item 1). No creator
  page named Daedalus was reachable (connection refused, not a 404, so
  unknown).
- **Not answerable here:** USPTO TSDR, EUIPO, WIPO and INPI could not be
  queried. INPI (Brazil) is the most relevant one for a Brazilian seller and is
  fully unknown.

## 1. Existing products, companies and projects

Spelling matters: **Daedalus** (ae), **Dedalus** (no a) and **Dédalo** are
three different strings in a register, but a person searching or speaking
treats them as nearly the same word. Items marked "Dedalus" are therefore
near-collisions, not exact ones.

| What | Sector | Active? How prominent? | Status | Source |
| :- | :- | :- | :- | :- |
| **Agensi skill `daedalus`** (seller Jishnu Raj) | Claude Code audio-notification helper ("doctor" command, log analysis, sound packs). Free, v1.0, category "Agents & Orchestration" | Updated 2026-10-25; security scan passed 2026-10-18; install counts and ratings not shown | VERIFIED | https://www.agensi.io/skills/daedalus |
| **KohlJary/daedalus** (PyPI `daedalus-cli` 0.3.0, uploaded 2026-11-22) | Claude Code plugin and CLI: memory layer, "gameplan", parallel workers ("Icarus"), orchestration ("Ariadne"); installs agents and skills into `.claude/` | Created 2025-12-20, pushed 2026-11-22, MIT, 0 stars, 0 forks. Active, no audience yet | VERIFIED (README via fetch tool; repo metadata via GitHub API) | https://github.com/KohlJary/daedalus , https://api.github.com/repos/KohlJary/daedalus , https://pypi.org/pypi/daedalus-cli/json |
| **npm `daedalus-cli`** (maintainer `bgill55_art`; repo bgill55/daedalus) | "Local-first AI coding CLI with embedded model router, multi-agent orchestration, and codebase indexing". Same name as the PyPI package above, different project | v3.85.0 on npm (published 2026-11-03 per the search listing); GitHub repo 5 stars, 1 fork, created 2026-06-18, pushed 2026-11-03 | VERIFIED | https://registry.npmjs.org/daedalus-cli , https://api.github.com/repos/bgill55/daedalus |
| **npm `daedalusrh`** (homepage daedalusrh.com) | "DAEDALUS - the master craftsman. An AI coding agent that lives only in your terminal" | Created 2026-11-16, v0.1.0, one maintainer. The homepage had a certificate error, so unread | VERIFIED (registry only) | https://registry.npmjs.org/daedalusrh |
| **npm `@daedalus-ai/cli`** | "Daedalus is an engineering framework that standardizes AI-assisted software development" | One version, 2026-08-13; no repo or homepage listed | VERIFIED (registry only) | https://registry.npmjs.org/@daedalus-ai/cli |
| **Daedalus AI SDK** (GitHub org `daedalus-ai-dev`; npm `@daedalus-ai-dev/ai-sdk` 0.1.12, 2026-03-24) | MIT TypeScript library for LLM agents, tools and multi-agent workflows; copyright line "Daedalus AI (2026)" | Small; not Claude-specific | VERIFIED (docs page and npm search listing) | https://daedalus-ai-dev.github.io/ai-sdk/guide/getting-started , https://registry.npmjs.org/-/v1/search?text=daedalus&size=20 |
| **Other npm hits** in the same search: `@nguylabs/daedalus` ("AI-native development framework CLI"), `@omicron-x/daedalus-sdk` (workflow orchestrator worker SDK), `ddg-tools` (x402-payable AI-agent tools), `idrive-skills` (fork of an agent-skills ecosystem "with Daedalus agent support") | AI coding and agent tooling | 53 npm packages match "daedalus" in total; 20 read | VERIFIED (descriptions as listed) | https://registry.npmjs.org/-/v1/search?text=daedalus&size=20 |
| **shahzar07/daedalus**, **tuttlebr/daedalus-agent**, **techdelight/daedalus** | A self-hosted agent that "writes its own skills"; an agent on NVIDIA's NeMo toolkit; a tool to run Claude Code autonomously in Docker | Not opened; star counts and activity unknown | SUMMARY ONLY | web search results (awesomeskills.dev, GitHub) |
| **Dedalus Labs** (dedaluslabs.ai) | "Fastest Persistent Computer for Agents": persistent VMs ("Dedalus Machines") for AI agents. Earlier: "Vercel for agents", MCP hosting and an MCP server marketplace | Y Combinator S25; $11M seed announced 2025-10-15 (company blog and several press items); free tier and $20/month Pro. Site did not mention skills or Claude Code. Most prominent AI-agent "Dedalus" | VERIFIED (own site, as summarised); funding and marketplace features SUMMARY ONLY | https://www.dedaluslabs.ai , https://www.dedaluslabs.ai/blog/dedalus-seed-round (search result) , https://www.ycombinator.com/companies/dedalus-labs (search result) |
| **adamsardo/dedalus-skills** | Third-party skills for building agents on the Dedalus platform (not Daedalus) | Not opened | SUMMARY ONLY | https://tessl.io/registry/skills/github/adamsardo/dedalus-skills/use-dedalus-sdk |
| **DAEDALUS by Intellecta Solutions** | "World's first autopoietic multi-agent AI platform designed for enterprise" (Ask, Agent, Flow modes) | Listed on G2; the G2 page returned 403, so unread. Prominence unknown | SUMMARY ONLY | https://www.g2.com/products/daedalus-by-intellecta-solutions/discuss (search result) |
| **Daedalus** (Y Combinator W2020; daedalus.de) | "AWS for precision manufacturing"; 7 people, San Francisco | Real company, other industry | VERIFIED (YC page as summarised) | https://www.ycombinator.com/companies/daedalus |
| **Daedalus Futures** (Madrid) | AI strategy, policy and applied ethics consultancy | Directory listing only | SUMMARY ONLY | https://app.dealroom.co/companies/daedalus_futures (search result) |
| **Daedalus (Cardano wallet)** | `input-output-hk/daedalus`, "open source cryptocurrency wallet for ada": 1,246 stars, pushed 2026-12-06 | The most active, widely known "Daedalus" in software, but crypto | VERIFIED | https://api.github.com/search/repositories?q=daedalus+in:name&sort=stars |
| **Dédalo** (cultural-heritage archive platform; dedalo.dev) | Free, open-source (AGPL-3.0) web platform for cataloguing cultural heritage, developed by a small community supported by a company called Render | Real, niche, long-lived (source licensed 2008). Not AI | SUMMARY ONLY (search results; dedalo.dev not opened) | https://dedalo.dev/ , https://dedalo.dev/the_project (search results) |
| **Dedalus Group** (healthcare software, Florence) | One of the largest healthcare-software groups in Europe; "over 40 countries"; about 7,300 to 7,700 staff by company pages | Very large. Spelled Dedalus. Trademark details not found | SUMMARY ONLY | https://www.dedalus.com/global/en/about-us/ (search result) |
| **Dedalus** (Brazil) | IT company, São Paulo base; "Cloud and Data & AI" services in 2026; cloud broker, workflow platform; the 2026 news items name a new CTO and "80% sales growth in data and AI". Whether it is linked to Dedalus Group was not established | Real, active, in Brazil, in IT and AI services | SUMMARY ONLY | https://tiinside.com.br/en/10/02/2026/dedalus-anuncia-crescimento-de-80-em-vendas-no-segmento-de-dados-e-ia/ , https://tiinside.com.br/22/01/2026/eduardo-junqueira-e-o-novo-diretor-de-tecnologia-da-dedalus/ (search results) |

**NOT FOUND:** a product called "Dédalo" in AI, agents or developer tools (one
search in Portuguese and Spanish; search-engine result only, not a registry
check). A seller or product called "Daedalus Skills" (one search; the closest
hits were Dedalus Labs and `dedalus-skills`).

Reading (inference): the word is **already in use for Claude Code tooling, in
the same marketplace and with the same "craftsman / Icarus" story** the author
intends, and the best-funded user is a near-homophone selling to AI-agent
developers. A buyer who searches "daedalus claude code" lands on
KohlJary's repo and the Agensi `daedalus` skill, not on a new seller.

## 2. Skill marketplaces

- **Agensi.io: FOUND (exact word).**
  - `https://www.agensi.io/skills/daedalus` is a real skill page (section 1,
    first row). Seller shown: "Jishnu Raj". This is a *skill* named Daedalus,
    not a creator account named Daedalus.
  - `https://www.agensi.io/creators/daedalus`: **connection refused**
    (ECONNREFUSED), so the result is unknown, not a confirmed absence.
  - `sitemap-skills.xml` (about 4,970,000 characters): only the first 100,000
    were read; no "daedal"/"dedal" in them. **Coverage about 2%**, so this says
    nothing; the skill above exists regardless.
  - `sitemap-creators.xml` (about 744,000 characters): only the first 100,000
    were read; no "daedal", "dedal" or "jishnu". **Coverage about 13%.**
  - A "Dedalo" skill or creator on Agensi: **NOT SEARCHED** beyond a
    web-search query, which returned nothing relevant.
- **SkillsCat** (skills.cat): a user named `daedalus` exists, 1 skill
  (`ai-vuln-harness`, multi-agent vulnerability-research pipelines), 6 total
  stars, joined June 2026. VERIFIED. https://skills.cat/u/daedalus
- **SkillsMP** (skillsmp.com): `https://skillsmp.com/creators/daedalus` appears
  in search results; the fetch returned HTTP 403, so unread. A search summary
  says the creator "daedalus" has 32 skills (SUMMARY ONLY, unverified).
  Probably the same person as the GitHub user `daedalus` (inference).
- **awesomeskills.dev** lists `shahzar07/daedalus` and
  `tuttlebr/daedalus-agent` (SUMMARY ONLY).
- **Other directories** (Smithery, LobeHub, ClaudSkills, Tessl): no direct
  query made. NOT SEARCHED beyond general web search.

## 3. GitHub, npm, PyPI

GitHub (REST search API, queried 2026-12-06):

- **Repositories with "daedalus" in the name: 2,137.** First 19 by stars read
  (about 100k of 163k characters of the response). Top: `iTXTech/Daedalus`
  (1,463 stars, Android DNS tool), **`input-output-hk/daedalus`** (1,246,
  Cardano wallet, pushed today), `DaedalusX64/daedalus` (694, N64 emulator),
  `GaloisInc/daedalus` (99, a data description language, pushed 2026-12-05).
  **None of the top 19 is an AI-agent or Claude Code project.** The
  agent/Claude projects are small (KohlJary 0 stars; bgill55 5; a `daedalus-crm`
  "AI-native CRM" 22).
- **Users and organisations with "daedalus" in the login: 962**, of which
  **157 organisations**. First 30 of each read.
  - **`github.com/daedalus` is a personal user** (name "Darío Clavijo", account
    from 2009, 516 repos, 394 followers). The plain handle is taken.
  - Organisations seen: `DaedalusLabs` (display name "Daedalus Labs", "A
    Bitcoin and Nostr Technology Development Company", created 2023-08-28, 4
    repos, 17 followers, last updated 2024-11-27), `daedalus-labs`,
    `daedalusLAB`, `daedalus-agent-lab`, `daedalus-developers`,
    `daedalus-org`, `daedalus-project`, `Daedalus-Technologies`,
    `daedalushub`, `daedalusbuild` and others. `daedalus-ai-dev` is the
    Daedalus AI SDK org (from the docs page, not in the list read).
- Verdict: **no single dominant repository or organisation in the agent
  space, but the namespace is thoroughly taken**, including most obvious
  variants ("daedalus-labs", "daedalusLAB").

npm and PyPI:

- npm: **53 packages match "daedalus"**; 20 read (section 1). Names
  `daedalus` (2015, old), `daedalus-cli`, `daedalus-dev` ("placeholder CLI
  reserving the package name", 0.0.71, 2026-10-20), `daedalusrh`,
  `@daedalus-ai/cli` exist. VERIFIED.
- PyPI: `daedalus` returned HTTP 404 (**free at the time of the check**);
  **`daedalus-cli` exists** (KohlJary, 0.3.0). VERIFIED.

## 4. Domains

RDAP was reachable for .com, .dev and .com.br. The .ai and .io rows rely on a
WHOIS mirror (who.is), which was shown to be unreliable in the Habilis check.

| Domain | Registered? | Details | Live content | Source |
| :- | :- | :- | :- | :- |
| **daedalus.com** | **Yes** | Registry RDAP (Verisign): created **1993-10-25**, expires 2027-10-24, registrar Atom.com Domains LLC, Google Cloud DNS nameservers | Page titled "Daedalus - Applied Intelligence Laboratory"; no details given. (Inference: Atom.com is a domain marketplace, so the name may be for sale; not verified.) | https://rdap.verisign.com/com/v1/domain/daedalus.com ; https://daedalus.com |
| **daedalus.ai** | **Yes** | WHOIS mirror: created 2017-12-16, updated 2026-08-12, expires 2028-04-16, Namecheap, transfer-locked, AWS Route 53 nameservers | "Isn't pointed at a website"; my fetch got a DNS failure (ENOTFOUND) | https://who.is/whois/daedalus.ai |
| **daedalus.dev** | **Yes** | Registry RDAP (Google): created 2019-02-28, expires **2031-02-28**, last changed 2026-02-04, locked | A software consultant's site (C/C++, GPU, VR/AR consulting and training) | https://pubapi.registry.google/rdap/domain/daedalus.dev ; https://daedalus.dev |
| **daedalus.io** | **Yes** | WHOIS mirror: created 2012-12-27, updated 2026-10-30, **expires 2026-12-27**, Namecheap, Cloudflare DNS, registrant hidden by privacy service | Not checked. The expiry is three weeks away; whether it renews is unknown | https://who.is/whois/daedalus.io |
| **daedalus.com.br** | **Yes** | Registry RDAP (registro.br): created 2022-11-16, expires 2027-11-16, active, DNSSEC signed; registrant an individual | Not checked | https://rdap.registro.br/domain/daedalus.com.br |
| **dedalo.com.br** | **Yes** | Registry RDAP (registro.br): created **2008-07-16**, expires 2027-07-16, active; registrant an individual, hosted on a Brazilian ISP's name servers | Plesk default page: no business published | https://rdap.registro.br/domain/dedalo.com.br ; https://dedalo.com.br |
| *extra:* **dedalo.com** | Yes | Registry RDAP: created 1997-12-11, **expires 2026-12-10**, SRSPlus | Not checked | https://rdap.verisign.com/com/v1/domain/dedalo.com |
| *extra:* **dedalo.dev** | Yes | Registry RDAP: created 2020-12-30, expires 2026-12-30, 1&1/IONOS | The Dédalo cultural-heritage project's site (search result) | https://pubapi.registry.google/rdap/domain/dedalo.dev |

Verdict: **none of the target domains is free.** The most plausible purchase
candidates are domains with no live business: `daedalus.ai` (no site; owner
unknown, held since 2017) and `dedalo.com.br` (placeholder page). Price and
willingness to sell are unknown. `dedalo.com`, `dedalo.dev` and `daedalus.io`
expire between 2026-12-10 and 2026-12-30; they may simply renew.

## 5. Trademarks

**What could and could not be searched.**

| Register | Result |
| :- | :- |
| **USPTO** (US) | TSDR / official search not queried. Aggregator pages (Justia) returned **HTTP 403**; Markinton and TrademarkDir returned **DNS failure**. Everything below comes from web-search result summaries of those aggregators |
| **EUIPO**, **WIPO Global Brand Database**, **TMview** | Not readable in the Habilis check (connection reset, captcha, firewall); the TMview attempt this time returned an empty page. **NOT SEARCHED, answer unknown** |
| **INPI Brazil** | The mark database needs interactive use. A Portuguese web search for "DÉDALO"/"DEDALO" class 42 found nothing and said so itself. **NOT QUERIED, answer unknown** |
| **UK IPO** | Two UK Trade Mark Journal pages for DEDALUS-type filings (2025-024 and 2025-028) appeared in search results; **not opened** |

What the search summaries show for the US (all SUMMARY ONLY; confirm at TSDR):

| Mark | Owner | Classes and goods | Status as reported | Relevance |
| :- | :- | :- | :- | :- |
| **DEDALUS**, Serial 99428659 | Dedalus Labs, Inc. | Classes **9 and 42**; goods and services include software for API management, "hosting, scaling and managing third-party artificial intelligence-related services", Gateway-as-a-Service for hosting MCP servers, AI agent services | **Filed 2025-10-06, pending** | **Highest.** Near-homophone of both Daedalus and Dédalo, same field |
| **DEDALUS LABS**, Serial 99428660 | Presumably the same owner | Not read (title only) | Not read | Same |
| **DAEDALUS**, Serial 99216501 | Daedalus Innovation Labs LLC | Class 42, SaaS | **Dead**, filed June 2025, abandonment notice dated 2026-02-20 | Exact word, but abandoned |
| **DAEDALUS**, Reg. 2022039 | Not read | Class 9, educational software | **Cancelled**, Section 8 | Dead |
| **DAEDALUS**, Serial 97617550 | Daedalus Technologies Inc. | Design, development and implementation of software for stock trading | Filed Oct 2022; only a "new application" record, no examiner assigned (unclear what that means today) | Exact word, other field |
| **DAEDALUS**, Serial 98366405 (title "DAEDALUS TECHNOLOGY GROUP") | Daedalus Technology Group, Inc. | "Research and development of technology in the field of software"; filed 2024-01-19; class not stated | Status not read | Exact word, close field (software R&D) |
| **DAEDALUS**, Serial 97774698 | Daedalus Endeavors | Classes 9 and 16, filed 2023-01-31 | Listed as live and pending | Exact word; Class 9 is software, but the goods text was not read |

Appeared in search results by title only and were **not read**: DAEDALUS
75033614, 90562009, 73687710, 79249469; DAEDAL 75376543; DEIDALOS 99771269.

What this means (reading, not legal advice):

- **No registered DAEDALUS mark in AI software was found in the US**, but the
  one *pending* application in AI-agent software (DEDALUS, Dedalus Labs) is a
  one-letter variant by a funded company. If it registers, it can be cited
  against a similar mark in classes 9 and 42, which is where selling skills
  would sit. Whether the examiner or a court would treat "Daedalus" and
  "Dedalus" as confusingly similar is a legal judgment I cannot make; they
  differ in spelling but are near-identical in sound.
- Several unrelated owners hold or held exact DAEDALUS marks in software
  classes. Others may exist: only a fraction of the 2,137 repos' worth of
  "Daedalus" users, and of the US register, was seen.
- **EU, Madrid, UK and Brazil: unknown, not "absent".** Dedalus Group (health
  software, 40+ countries) and Dedalus (Brazil, IT services) are likely
  holders of DEDALUS marks in the EU and Brazil, respectively; I found no
  record either way, and this expectation is my inference only.
- Descriptiveness (inference): "Daedalus" is a common mythological name, not
  descriptive of skills, so it is likely registrable on its own merits; its
  weakness is that it is common, not that it is generic.

## 6. Would a variant lower the risk?

My reading of the findings, **not a recommendation of a final name**:

- **"Daedalus Skills"**: probably little. "Skills" describes the goods, so it
  adds almost no distinguishing power next to an identical lead word (general
  trademark practice; my reasoning, not a sourced finding). It does not
  separate you from the Agensi `daedalus` skill, KohlJary's Claude Code plugin
  or `daedalusrh`, whose users search for the word "daedalus". No one named
  "Daedalus Skills" turned up, so the *exact* string is free, but the
  confusion risk sits in the shared word, not the whole string.
- **"Daedalus Labs" / "Dédalo Lab"**: likely **worse**. "Labs" is the exact
  suffix of **Dedalus Labs** (funded, pending marks, AI agents); the GitHub
  org `DaedalusLabs` and orgs `daedalus-labs` and `daedalusLAB` exist. "Dédalo
  Lab" in Portuguese sounds almost like "Dedalus Labs".
- **"Dédalo" alone vs "Daedalus"**: in AI and agent tooling I found **no
  product called Dédalo**, which is a point for the Portuguese form, but (a)
  the search was a single-pass web search and the INPI register is unqueried,
  (b) it is phonetically close to Dedalus (Brazil IT services; Dedalus Labs),
  (c) the Dédalo cultural-heritage platform is a long-lived open-source
  project of the same name (different field), and (d) `dedalo.com.br`,
  `dedalo.com` and `dedalo.dev` are all taken. The two spellings are different
  strings for each register, so each needs its own clearance.
- **What would reduce risk (inference)**: a **distinctive, non-descriptive
  second element** (a coined or unrelated word, not "skills", "labs", "AI",
  "agent", "studio") or a name that does not share the lead word with the
  Claude Code projects above. Two practical points: the seller/handle name on
  Agensi can differ from the code repository name, and the myth theme is
  already used by KohlJary (Icarus, Ariadne) and `daedalusrh` ("master
  craftsman"), so "link to Free Wings through Icarus' wings" is not unique.

## 7. Hand checks for the author (free, official)

1. **USPTO:** https://tmsearch.uspto.gov, search `daedalus`, `dedalus`,
   `dedalo` (live marks), classes 9, 35, 42. Read **Serial 99428659 (DEDALUS,
   Dedalus Labs, Inc.)** and 99428660 in full: goods text, status and any
   office action. Also open 98366405 (Daedalus Technology Group) and 97774698.
2. **EUIPO / TMview:** https://euipo.europa.eu/eSearch/ and
   https://www.tmdn.org/tmview/ , `daedalus`, `dedalus`, `dedalo`, classes 9,
   35, 42; TMview also shows US and Brazil.
3. **INPI Brazil:** the "Pesquisa de marcas" database on gov.br/inpi (free
   account needed): `DÉDALO`, `DEDALO`, `DEDALUS`, `DAEDALUS`, classes 9, 35,
   42, both "radical" and "exata". Most important if selling in Brazil, since
   Dedalus (IT services) operates there.
4. **WIPO:** https://branddb.wipo.int , same names.
5. **Agensi:** use the site's own search for `daedalus` and `dedalo` on the
   skills page, and open the `daedalus` skill and its seller profile. Check
   whether the seller name "Daedalus" is available on signup (without
   registering, only the signup form will say).
6. **Daedalus audio plugin for Claude Code:** find its repository or site
   (my tools did not) to see whether it is a product with its own reach.
7. **Domains:** open daedalus.ai and daedalus.io in a browser; check whether
   daedalus.com (Atom.com) and dedalo.com.br can be bought, and the expiry
   outcome of daedalus.io (2026-12-27) and dedalo.com (2026-12-10).
8. **Handles:** X, LinkedIn, YouTube, Hugging Face, npm scope `@daedalus`
   (note npm `daedalus-cli` and `daedalus-dev` taken; PyPI `daedalus` free).
   `github.com/daedalus` is another person.
9. **If it becomes a public brand:** ask a trademark attorney, with the
   Dedalus Labs application and the Brazilian Dedalus company on the table,
   before spending on branding.

## Sources checked (2026-12-06)

- Agensi skill — https://www.agensi.io/skills/daedalus ;
  https://www.agensi.io/sitemap-skills.xml (first 100k of about 4.97M chars) ;
  https://www.agensi.io/sitemap-creators.xml (first 100k of about 744k chars) ;
  https://www.agensi.io/creators/daedalus (connection refused) ;
  https://www.agensi.io/sitemap.xml (HTTP 503)
- Other directories — https://skills.cat/u/daedalus ;
  https://skillsmp.com/creators/daedalus (HTTP 403, search snippet only)
- GitHub — https://api.github.com/search/repositories?q=daedalus+in:name&sort=stars&per_page=30 ,
  https://api.github.com/search/users?q=daedalus+in:login&per_page=30 ,
  https://api.github.com/search/users?q=daedalus+in:login+type:org&per_page=30 ,
  https://api.github.com/orgs/DaedalusLabs ,
  https://api.github.com/users/daedalus ,
  https://api.github.com/repos/KohlJary/daedalus ,
  https://api.github.com/repos/bgill55/daedalus ,
  https://github.com/KohlJary/daedalus
- npm / PyPI — https://registry.npmjs.org/-/v1/search?text=daedalus&size=20 ,
  https://registry.npmjs.org/daedalus-cli , /@daedalus-ai/cli , /daedalusrh ,
  https://pypi.org/pypi/daedalus-cli/json , https://pypi.org/pypi/daedalus/json (404)
- Companies — https://www.dedaluslabs.ai ,
  https://www.ycombinator.com/companies/daedalus ,
  https://daedalus-ai-dev.github.io/ai-sdk/guide/getting-started
- Domains — https://rdap.verisign.com/com/v1/domain/daedalus.com , /dedalo.com ;
  https://pubapi.registry.google/rdap/domain/daedalus.dev , /dedalo.dev ;
  https://rdap.registro.br/domain/daedalus.com.br , /dedalo.com.br ;
  https://who.is/whois/daedalus.ai , https://who.is/whois/daedalus.io ;
  https://daedalus.com , https://daedalus.dev , https://dedalo.com.br
- Web search summaries only (not opened): G2 (Intellecta DAEDALUS), Dealroom
  (Daedalus Futures), dedalo.dev and open-archaeo.info (Dédalo platform),
  dedalus.com pages, Brazilian trade press (tiinside.com.br), Justia,
  Markinton and TrademarkDir trademark records, awesomeskills.dev, Tessl,
  Startuphub and other press on Dedalus Labs.

Fetches that failed or were blocked: Justia trademark pages (403);
Markinton and TrademarkDir (DNS failure); G2 (403); skillsmp.com (403);
`agensi.io/creators/daedalus` (connection refused); `agensi.io/sitemap.xml`
(503); `daedalus.ai` (DNS failure); `daedalusrh.com` (certificate does not
match); TMview (empty page); EUIPO, WIPO, INPI and USPTO (not queried).

## Confidence

- **Confirmed (read at the page):** the Agensi skill `daedalus`; the
  KohlJary Claude Code plugin and its PyPI package; npm `daedalus-cli`,
  `daedalusrh`, `@daedalus-ai/cli`; the Dedalus Labs site and its focus on
  agent infrastructure; the five Daedalus domains and dedalo.com.br are
  registered (registry RDAP for .com, .dev and .com.br; WHOIS mirror for .ai
  and .io); GitHub counts and the personal ownership of `github.com/daedalus`;
  PyPI `daedalus` free.
- **Likely but not certain:** that the DEDALUS application (99428659) is
  pending as the aggregator snippet says and covers AI-agent services; that
  the 2025 DAEDALUS Class 42 application is dead; the funding and marketplace
  features of Dedalus Labs; that `skillsmp` and `github.com/daedalus` are the
  same person.
- **Genuinely unknown (not searchable by my tools):** any DAEDALUS, DEDALUS
  or DÉDALO mark at USPTO TSDR directly, EUIPO, WIPO, UK or INPI; whether the
  Brazilian Dedalus is linked to Dedalus Group; what the Daedalus audio plugin
  is; whether Agensi has other Daedalus/Dédalo skills or creators beyond the
  first 2% of the skills sitemap and 13% of the creators sitemap; who owns
  daedalus.ai and whether it is for sale.
- **Overall: collision risk HIGH for a public seller or brand name; the main
  uncertainty is on the registers I could not reach, INPI first.**
