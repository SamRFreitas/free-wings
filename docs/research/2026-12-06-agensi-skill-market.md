# What sells on Agensi, at what price, where the gaps are, and what the "improve a best-seller" idea risks

> Researched 2026-12-06 by `researcher`. Question: the author is considering
> building NEW SKILL.md skills to sell on Agensi.io, "focusing on what sells
> best" and sometimes making "an improved version of a best-selling skill".
> (1) What sells there? (2) At what prices? (3) Where are the gaps? (4) What
> does the wider free market look like? (5) What do Agensi's terms and the
> licenses of popular free skills allow for an improved version?
>
> Context, not repeated: the company check is in
> `docs/research/2026-12-06-agensi-offer-check.md` (legitimate, unproven;
> 70/30 split; terms 6.3a, "repackaged free skills get rejected").
>
> Public sources only. No sign-up, no login, no purchase, no contact. Each
> item is marked **VERIFIED** (read at the URL given), **CLAIMED** (stated by
> Agensi or a third party, not independently confirmed) or **NOT FOUND**.
>
> **Method limit, stated plainly.** Pages were read through a tool that returns
> a model-written summary of the page, not the raw HTML. For the catalog cards
> I asked for the raw number strings. Agensi's cards carry **no labels** on
> their numbers, so what each number means is partly **inference** (see 1.2).
> Terms text was quoted by the tool; re-read it on the page before relying on
> it (terms last updated 2026-12-03). Several sites blocked or refused the tool
> (SkillsMP 403, Reddit, dev.to unreachable, Agensi's own `/requests` list
> loads by script and came back empty).
>
> Not legal advice. Where I describe what a license means, that is my reading
> of the license text, not an opinion of a lawyer.

## 0. Short version

- **What sells: nothing public shows sales.** Agensi publishes no sales
  counts, no revenue, no best-seller list with numbers. The "What users are
  buying" and "Trending" sections on the home page carry no names or counts
  (VERIFIED). The only usage numbers are per-skill "uses" (and votes, ratings)
  on catalog cards. Those show **free skills dominate usage by a wide margin**:
  the top free skills have 330 to 2,300 uses; the paid skills I could see have
  at most about 300 and mostly 15 to 160.
- **Price: the paid market sits at the floor.** In the first 24 default
  cards, 11 of the 14 paid skills cost exactly **$5**, 2 cost $9.99, 1 costs
  $19. Card checkout starts at $5 (below that, only from an Agensi balance).
  The highest prices listed are $75, $39, $39, then $19 to $21. Agensi's own
  guide says "$5-15 ... most of the marketplace sits in this range."
- **Free vs paid share: not determinable.** The Free page says "9,320 free
  skills" against 38,335 total (24%), yet 23 of the 24 newest listings were
  free. These do not reconcile; I report both and draw no share.
- **Gaps: no demand data is public.** The requests board (the only direct
  demand signal) could not be read. Supply counts per category are visible,
  but a thin category may mean no demand rather than an opportunity. Details
  and the few usable proxies are in section 3.
- **Wider market: free is huge and bigger than Agensi.** `anthropics/skills`
  shows 205k GitHub stars; `mattpocock/skills` 341k; skills.sh (Vercel) shows
  installs in the millions for its top skills. Agensi's own comparison names no
  other marketplace with creator payments.
- **Improve-a-best-seller: high risk, mostly not allowed in the form
  imagined.** Paid skills cannot be seen or copied (terms 5.2, 8.2), so an
  "improved version" cannot start from a paid skill's text. Free skills on
  Agensi state **no license** on the pages I read, so by default no right to
  derive. Free skills on GitHub under MIT or Apache-2.0 do allow derivatives,
  including commercial ones, but Agensi's "repackaged free skills get
  rejected" rule, its ban on pointing buyers to "any version of it"
  elsewhere, and the name-similarity rule (terms 3.1 and 6.3b) all cut
  against it. See section 5.

## 1. What sells on Agensi

### 1.1 What Agensi publishes about sales (VERIFIED: nothing numeric)

| Item | Finding | Source |
| :- | :- | :- |
| Home page sections | "Trending skills in the last 30 days" and "What users are buying" (best sellers, last 90 days) exist but show **no skill names, prices or counts** in the page content. "Skill of the Month": "LLM becomes an Award-Winning App & Site Designer", $9.99, creator Aman G. | https://www.agensi.io/ |
| Only site-wide numbers | 38,000+ skills, 32,000+ users, 6,500+ creators (self-reported; see the offer-check file) | same |
| Leaderboard | Tabs Today / This Week / This Month / All Time; "Skills ranked by community upvotes"; **no rows rendered** to the tool | https://www.agensi.io/leaderboard |
| Install, download, sales counts | not shown on the home page; per-skill "uses" appear on catalog and skill pages | home page; section 1.2 |
| Median creator earnings | NOT FOUND in the guides read (sell, how-to-sell, what-sells, monetize, for-creators). One search summary said Agensi's own guide gives "less than $50 per month"; I could not find that line when I read the guides, so I do not rely on it | the guides listed in Sources |

### 1.2 What the catalog cards show (VERIFIED as displayed; meaning partly inferred)

Each card shows two number groups: a first number (for example `50`) and a
second string (for example `2.3k4.5(27)`, which splits as `2.3k` / `4.5` /
`(27)`). Without labels:

- First number = **votes**. Supported: with `sort=most_voted` the first number
  falls steadily from 50 to 10, and the leaderboard says it ranks by upvotes.
  (inference, well supported)
- Second string = **uses**, then **rating**, then **(number of reviews)**.
  Supported: individual skill pages show "Uses: 2,276", "4.5 out of 5 (27
  reviews)" for the same skill (Code Reviewer: card `2.3k4.5(27)`). (VERIFIED
  on three skills: Code Reviewer, humanize writing, prompt engineer.)
- Whether "uses" equals **purchases** for paid skills is **not stated**. Agensi's
  own monetization guide treats it that way (it computes "$436+" as 70% of $7 x
  89 uses), but that is Agensi's arithmetic, not a sales report.
- My first read of one fetch showed `145` for Cold Email & Outreach; the raw
  string is `145.0(1)`, which is 14 uses and rating 5.0. Rating always has one
  decimal, so strings like `475.0(1)` are 47 uses. All figures below follow
  that reading.

**Top free skills by uses** (https://www.agensi.io/skills/free, which sorts by
uses; page says "9,320 free skills"):

| Skill | Uses | Rating (reviews) | Creator (where checked) |
| :- | -: | :- | :- |
| Code Reviewer | 2,276 | 4.5 (27) | Samuel Rose (same name as Agensi's founder) |
| humanize writing | 1,132 | 4.6 (21) | Roy Yuen |
| prompt engineer | 637 | 4.8 (11) | Roy Yuen |
| git commit writer | 535 | 4.8 (10) | Samuel Rose |
| readme generator | 404 | 4.8 (10) | not checked |
| frontend motion wizard | 403 | 4.2 (9) | not checked |
| codex grade coding | 392 | 4.8 (5) | not checked |
| skill creator | 339 | 5.0 (6) | Shippers ("mrmanhattan") |
| technical scanner | 338 | 4.5 (4) | LF_academy |
| deep research team | 330 | 4.2 (10) | not checked |

Observation (VERIFIED names, **inference** on meaning): the two most-used free
skills by count are under the founder's own name. Free top-usage may include
platform-seeded or promoted skills; I cannot tell how much. Skill-page URLs
used: `/skills/code-reviewer`, `/humanize-writing`, `/prompt-engineer`,
`/git-commit-writer`, `/skill-creator`, `/technical-scanner`.

**Paid skills with the most use or votes that I could read** (default,
`most_voted` and `price_desc` views, first pages only; I could not get a
paid-only sort, so this is **not** a complete top list):

| Skill | Price | Votes | Uses | Rating (reviews) |
| :- | -: | -: | -: | :- |
| LLM becomes an Award Winning App & Site Designer (Skill of the Month) | $9.99 | 46 | 303 | 4.3 (11) |
| GEO SEO Suite: AI Search Optimization | $9.99 | 19 | 162 | 5.0 (1) |
| Incident Postmortem | $5 | 14 | 151 | none shown |
| temporal reasoning sleuth | $15 | 7 | 118 | 5.0 (1) |
| Digital Product Builder | $19 | 1 | 94 | 5.0 (1) |
| Git History Archaeologist | $5 | 14 | 89 | 5.0 (1) |
| Sql Query Clinic | $5 | 12 | 81 | none shown |
| Docker Ops Playbook | $5 | 12 | 79 | none shown |
| Novel Engine: AI Editorial Team | $19 | 2 | 60 | 5.0 (1) |
| Coding Teacher | $39 | 4 | 39 | 5.0 (1) |
| Bounty Security Pattern Master Library | $75 | 7 | 19 | 5.0 (1) |

Upper-bound arithmetic (mine, assumes every "use" is a full-price purchase,
which is **not verified**): 70% of $9.99 x 303 is about $2,100 lifetime; 70% of
$5 x 80 to 150 is about $280 to $525; 70% of $75 x 19 is about $1,000. Real
figures are lower if uses include free trials, bundles or credit spend. Most
paid skills on the first pages have 1 or 0 reviews.

### 1.3 What Agensi says sells (CLAIMED, marketing content)

All from Agensi's own pages; none gives sales evidence.
- "Creators sell skills that automate a specific job: outreach, audits,
  reporting, code review, research." "Buyers pay for finished work." Tool-backed
  skills get a search ranking boost. https://www.agensi.io/sell
- Guide `what-skills-sell-best` (2026-04-26, updated 2026-08-25): "Code review
  skills" top sellers, "Git automation skills" second, "Testing skills have the
  highest engagement"; DevOps "$9 to $15". Does not sell: generic "best
  practices" skills, ultra-niche libraries, skills that duplicate what the base
  agent already does well. https://www.agensi.io/learn/what-skills-sell-best-on-agensi
- Guide `how-to-sell-skills`: "Developers pay for specificity"; stack-specific
  workflow tools, team workflow automation, domain expertise.
  https://www.agensi.io/learn/how-to-sell-skills-on-agensi
- Guide `how-developers-make-money-selling-ai-skills` (2026-07-14): one named
  example, keyword-research, $7, 89 uses, "$436+ in creator revenue"; also
  "Skills with supporting files sell for 2-3x more" (stated without a
  baseline). https://www.agensi.io/learn/how-developers-make-money-selling-ai-skills
- Test of the claim against the catalog: code review is the claimed top
  seller, yet the most-used code-review skill is **free** with 2,276 uses.
  The claim is not contradicted (it may mean paid sellers), but nothing public
  confirms it.

## 2. Prices

| Item | Finding | Status | Source |
| :- | :- | :- | :- |
| Price floor | One-time from $1; card checkout starts at $5, under $5 only from Agensi balance; subscriptions from $5/month, card only; buyer offers from $5; deals at least 15% off, never below $5 | VERIFIED | https://www.agensi.io/docs/pricing-your-skill , https://agensi.io/llms.txt |
| First 24 default cards | 10 free (one with no price shown), 14 paid: 11 at $5, 2 at $9.99, 1 at $19 | VERIFIED, one page, one moment, "Trending" default order | https://www.agensi.io/skills |
| Highest prices | `sort=price_desc`: $75, $39, $39, $20.99, then seven at $19, $15, $14.99, $14, five at $10 (one a $10/month subscription), then $9.99 | VERIFIED, first page | https://www.agensi.io/skills?sort=price_desc |
| Median | "$9.99 is the median price of paid skills that use tools" | CLAIMED, covers only tool-using skills | https://www.agensi.io/sell |
| Guidance | Free for simple utilities and first listings; $5-15 single-purpose, "Most of the marketplace sits in this range"; $20-50 deep domain expertise; best sellers "priced as an impulse buy ($5 to $20)" | CLAIMED (Agensi guides) | how-to-sell-skills; monetize-ai-skills-2026 |
| Free share | "9,320 free skills" on the Free page; total 38,335. Newest-sorted first page: 23 free, 1 paid. First default page: 10 of 24 free | VERIFIED as displayed; the three **do not reconcile** (24% vs 96% vs 42%). Share NOT determinable | https://www.agensi.io/skills/free ; `?sort=newest` ; `/skills` |
| Subscription | Exists (monthly or yearly); only one subscription skill seen ("Adjust Voxme Survey PDF", $10/mo, 3 votes, 5 uses) | VERIFIED, n=1 | `price_desc` page |
| What top paid skills charge | The paid skills with the most use are $9.99 or $5; priced $19 and up have 19 to 94 uses | VERIFIED for pages read, not exhaustive | section 1.2 |

Reading (inference): paid skills cluster at the lowest price a card can pay
($5). At $5 the creator share is $3.50 per sale (70%). The offer-check file
(4.4) says card sales to a Stripe account are paid at the time of sale and
the $3.50 minimum applies to credit-purchase earnings, so the payout
threshold is not the limit at this price; volume is.

## 3. Gaps

**Result: no public demand data was reachable, so any "gap" below is a
weak proxy, not a finding.**

| Source of demand signal | What I found | Status |
| :- | :- | :- |
| Requests board (posted requests, votes, bounties $5 to $5,000, 7-day window) | The page renders its list by script; the tool saw only "Loading requests". A search summary mentioned one open request (a Chinese web-scrape and deep-research skill with 2 suggestions). Sort options exist: Newest, Highest bounty, Ending soon, Most suggestions | **NOT FOUND** (mechanics VERIFIED at https://www.agensi.io/requests and https://www.agensi.io/docs/request-a-skill; list contents not read) |
| Search queries | Not published | NOT FOUND |
| Reviews asking for features | Most paid skills have 0 or 1 review; I did not read review text | NOT FOUND |
| "Community Demand Analyzer" skill | A free skill (12 uses) that claims to compare open requests with the catalog; its page gives **no numbers** | VERIFIED, no data. https://www.agensi.io/skills/agensi-community-demand-analyzer-with-grok |
| Category supply counts | Visible (below). A low count could mean opportunity or no demand | VERIFIED as counts |

Category supply, 2026-12-06 (https://www.agensi.io/skills, sidebar). Total
listings 38,335; counts overlap if skills sit in more than one category.
- Largest: Agents & Orchestration 2,892; Business & Operations 2,658; LLM Ops
  1,727; Workflow Automation 1,671; Research & Analysis 1,612; Security 1,532;
  Marketing & SEO 1,530; Productivity 1,423; APIs & Backend 1,167; DevOps &
  Cloud 1,098; Testing & Debugging 986; Code Quality & Review 898.
- Smallest: Translation & Localization 114; Web3 & Crypto 262; Branding &
  Design 277; Mobile Development 313; Product Management 335; Game Development
  376; HR & Recruiting 389; Legal & Compliance 420; UX & UI Design 418; Digital
  Products 443.
- For scale, in Agensi's own August 2026 guide "code review (86 skills)",
  "DevOps (252)": the same categories now show 898 and 1,098. Supply grew
  roughly ten-fold in months; I cannot say how much of it is real, authored
  work (offer-check file, section 3).

Usable proxies, each weak:
1. **Where free is strong, paid is weak.** The "de-slop" theme has the free
   "humanize writing" at 1,132 uses and "Anti prose slop" at 4.4K installs on
   skills.sh, while the paid "Human Centric Writing Stop Slop" ($10) shows 6
   uses and the paid "Anti AI Slop UI" ($5) shows 24. Code review, git commit
   and README skills also have strong free versions. A paid skill in a
   category with a strong free one competes against a free one. (VERIFIED
   numbers; the cause is my inference.)
2. **Higher-priced niche skills do get some use.** RFP/bid compliance ($14.99),
   Coding Teacher ($39, 39 uses), security pattern library ($75, 19 uses),
   Digital Product Builder ($19, 94 uses). Small numbers, mostly one review
   each; this is n=1 per item, not a trend.
3. **Agensi's stated ranking.** Agent-search results get a boost for paid
   skills, for skills agents report working well, and for skills that use
   Agensi tools (https://www.agensi.io/docs/find-skills). Skill pages show an
   "agent score" (for example 96% from 50 reports). CLAIMED as how ranking
   works; I did not test it.
4. **Agensi's own "does not sell" list** (section 1.3): generic best-practice
   skills, ultra-niche libraries, duplicates of base-agent ability.

I cannot honestly name a category with "demand but few or weak offerings" from
public data. The requests board is the one place that could, and it needs a
browser that runs its script.

## 4. The broader market (free alternatives)

| Place | What it is | Popularity as displayed | Status | Source |
| :- | :- | :- | :- | :- |
| anthropics/skills | Official reference repo, 19 skill folders (docx, pdf, pptx, xlsx, frontend-design, skill-creator, mcp-builder and others) | 205.0k stars, 24.0k forks | VERIFIED as displayed | https://github.com/anthropics/skills |
| mattpocock/skills | 27 skills (engineering and productivity), including `grill-me`, `grilling`, `tdd`, `code-review` | 341.0k stars, 28.9k forks, MIT | VERIFIED as displayed | https://github.com/mattpocock/skills |
| obra/superpowers | Skills collection | star count not read (page unreachable); license MIT (Copyright 2025 Jesse Vincent) | License VERIFIED, stars NOT READ | https://raw.githubusercontent.com/obra/superpowers/main/LICENSE |
| vercel-labs/skills | The `skills` CLI (`npx skills add owner/repo`), installs skills from GitHub; supports Claude Code, Cursor, Codex and "75 more" | 42.5k stars, MIT (the CLI) | VERIFIED as displayed | https://github.com/vercel-labs/skills |
| skills.sh (Vercel) | Directory and leaderboard of skills installed with the CLI. Ranking uses "anonymous telemetry data collected from the skills CLI"; page does not say installs are verified; no pricing mentioned | Root page, "All Time": #1 find-skills 4.7M installs, agent-browser 1.9M, design-mobile-apps 1.8M, hyperframes (HeyGen) 1.8M, reddit-automation 1.7M, grill-me 1.7M. The `/trending` page showed tens of thousands for a different window | VERIFIED as displayed; the two pages' numbers differ by two orders of magnitude and I could not tell why. Treat as relative order only | https://www.skills.sh/ ; https://www.skills.sh/trending ; https://www.skills.sh/docs |
| SkillsMP | Aggregator of public GitHub skills | **Unreachable (HTTP 403)**. Agensi's comparison says "800,000+" and "at least 2 GitHub stars"; a search summary said ~17,570 in one snapshot and "10000+" elsewhere | CLAIMED, contradictory | https://skillsmp.com |
| ClawHub | Registry for OpenClaw skills and plugins | "30 skills 12 plugins" on the page I read; no download numbers; no paid mention | VERIFIED as displayed | https://clawhub.ai/ |
| Agensi's own comparison of marketplaces | Names Skills.sh, SkillsMP, LobeHub, ClaudeSkills.info, MCP Market, Anthropic directory and others; marks **only Agensi** as paying creators | CLAIMED (written by Agensi, the interested party) | https://www.agensi.io/learn/best-ai-agent-skills-marketplaces-2026 |
| Other paid attempts | SkillHQ, agentskill-shelf, x402 pay-per-use skills named in search summaries | CLAIMED, not opened. A Cursor forum thread by agentskill-shelf's operator says "nobody had posted" after a month | https://forum.cursor.com/t/will-people-buy-and-sell-skill-md-style-workflows/159349 |

What is popular among free skills (skills.sh, root page): general-purpose
tooling (find-skills, agent-browser), AI media generation (video, image, music,
avatar), design, reddit-automation, planning/"grilling" skills, writing
de-slop. Note repetition: several top entries come from the same repo or
publisher (HeyGen `hyperframes` appears four times in the top ten), so the
leaderboard is not 10 independent demand signals. (VERIFIED names; reading is
mine.)

Willingness to pay, the one independent discussion found (Cursor forum, April
to May 2026, about a different small marketplace): a participant says "A skill
that can be written by an AI is hard to justify a price for"; free GitHub
repos "ranked by stars" are the alternative; conditions for paying were
complexity, regular updates, validation and difficulty to duplicate; **no one
said they would pay for a specific skill**. VERIFIED that this was said; it is
two or three people, not a survey.

Accuracy flag: Agensi's comparison article says `anthropics/skills` is
"MIT-licensed". The repo's README says Apache 2.0 and the LICENSE.txt files I
opened (docx, frontend-design) are Apache-2.0. The primary source wins; a
claim in Agensi's own marketing was wrong on this point.

## 5. The "improve a best-seller" idea: terms, licenses, risks

### 5.1 What Agensi's terms and pages say (VERIFIED, quotes via the tool)

| Rule | Text | Source |
| :- | :- | :- |
| Originality warranty (6.3) | Creator must be "the original author of the skill or have all necessary rights to distribute it", and warrants no third-party IP infringement | https://www.agensi.io/terms |
| Repackaging | "Yours to sell, or properly licensed. Repackaged free skills get rejected." Not defined: how much change makes a skill non-repackaged is **not stated** anywhere I read | https://www.agensi.io/sell |
| Docs on rights | "Only list work you own or have the right to sell." The Review and Approval, What you can sell and Security-scan pages say **nothing** on duplicates, copies, repackaging, originality, open source or licensing | https://www.agensi.io/docs/protect-your-work ; `/docs/review-and-approval` ; `/docs/what-you-can-sell` ; `/learn/how-agensi-security-scan-works` |
| Similar names (6.3b, 3.1) | A listing name "80% or more like a proven listing of another creator (one with a sale or 10 or more users)" is refused; existing ones "rank at half their score, unless it has more users than that skill" | https://www.agensi.io/terms |
| No outside copy (6.3a) | "Listings may not send buyers outside Agensi to get, use, try or buy the skill or any version of it." Listings that link to other sites always go to a person for review | terms; `/docs/review-and-approval` |
| Discretion (6.2) | Agensi may "reject, remove, or suspend any skill listing at its sole discretion, including for quality, safety, or policy reasons" | terms |
| Paid skills cannot be taken | Skills are never downloaded; buyers get "a permanent, personal, non-transferable licence to use the skill through your agent" and "may not copy, save, export, redistribute, resell, sublicense, or share" it (8.2, 5.2); each paid load carries the buyer's order ID so copies can be traced (8.3); repeat infringers lose accounts | terms; https://www.agensi.io/dmca |
| What the human review checks | completeness, clarity, category fit; security scan; "A person approves. Every new listing." | `/docs/review-and-approval` ; security-scan guide |

### 5.2 Licenses of popular free skills

| Skill or repo | License | Status |
| :- | :- | :- |
| Agensi free skills I opened (Code Reviewer, humanize writing, prompt engineer, git commit writer, skill creator, technical scanner) | **"Not stated"** on every page. No license field, no "based on" line, no GitHub link | VERIFIED as absent on those pages. Agensi has no visible license field for creators (NOT FOUND) |
| anthropics/skills | Apache-2.0 (README; docx and frontend-design LICENSE.txt opened). README says "Many skills", not "all"; each folder needs its own check | VERIFIED for what was read |
| mattpocock/skills | MIT, Copyright (c) 2026 Matt Pocock | VERIFIED (raw LICENSE) |
| obra/superpowers | MIT, Copyright (c) 2025 Jesse Vincent | VERIFIED (raw LICENSE) |
| vercel-labs/skills | MIT (the CLI, not the skills it installs) | VERIFIED as displayed |

Observation, not an accusation: Agensi lists a free "skill creator" (339 uses,
creator "Shippers") with the same name as a folder in Anthropic's Apache-2.0
repo (`skill-creator`), and its page carries no attribution. I did **not**
compare content, so I do not know whether it is derived from it. It shows that
no visible attribution convention exists on Agensi, which matters for 5.3 (c).

### 5.3 What this means for building an improved version (analysis, mine)

- **(a) From a paid Agensi skill: not possible in practice and prohibited.**
  The skill's text is not downloadable and the buyer license forbids
  copying or exporting it. An "improved version" could only be written from
  scratch from the idea, without the text. Ideas and functions are not what
  copyright covers; wording and structure are (my general knowledge, not
  checked against a source here, not legal advice).
- **(b) From a free Agensi skill with no stated license: no right to
  derive.** In most legal systems, work with no license grants no reuse
  rights beyond viewing (general copyright knowledge, not verified here).
  "Free to use" on Agensi is not a license to modify and resell.
- **(c) From a free GitHub skill under MIT or Apache-2.0: legally allowed,
  including commercially, but the platform may not allow it.**
  MIT requires keeping the copyright and permission notice; Apache-2.0
  requires keeping the license and notices, and marking changed files
  (section 4 of the license I read). Neither requires open-sourcing your
  version. But Agensi's own rules pull the other way: "Repackaged free skills
  get rejected" (undefined), 6.3a bars pointing buyers to "any version of it"
  elsewhere (so the MIT original could not be linked from the listing), the
  buyer license says buyers cannot redistribute the content (while the MIT
  parts stay MIT for anyone), and I found no place to show attribution. Whether
  an attributed, substantially changed MIT derivative passes the "repackaged"
  review is **unanswerable from public sources**; only Agensi can say.
- **(d) Name and positioning risk.** An "improved X" will tend to resemble X's
  name and description. Names 80% or more similar to a proven listing (a sale
  or 10 users) are refused or ranked at half. How similarity is measured is
  not stated (terms mention names only).
- **(e) Trademarks.** Apache-2.0 section 6 does not grant use of the
  licensor's names. Calling a skill "Anthropic ..." or after a person's brand
  is a separate problem from copying.
- **(f) You compete with a free original.** The free skills with thousands of
  uses sit one click away (and skills.sh installs from GitHub with one command).
  The data in 3 (proxy 1) shows paid copies of free themes with single-digit
  to low-double-digit uses.
- **(g) Platform risk (from the offer-check file).** Terms and the 70/30 split
  can change with 30 days' notice; no documented creator exit or delisting;
  Agensi can remove any listing at its sole discretion.
- **(h) Untested assumption.** That Agensi ranks or sells by the same signals
  as the numbers visible on cards is an assumption; the ranking is not
  published.

What the evidence supports without the risks above: a skill written from
scratch, with the author's own method, in a domain where he is the original
author. That is what 6.3 and /sell ask for. That is not the same as "improved
version of a best-seller" and is the lowest-risk reading of the two ideas.

## 6. Open points (what public sources cannot settle)

- Actual sales, revenue or buyer counts for any skill: NOT FOUND. "Uses" is not
  defined as purchases.
- The requests board contents (the best demand signal): not readable by my
  tool; a person in a browser can read `https://www.agensi.io/requests`
  (sort "Most suggestions" and "Highest bounty").
- Whether free share is 24% or far higher (the numbers conflict).
- A paid-only most-used ranking: the `sort=most_used` and paid filter did not
  change the order for my tool; a browser may do it (filter Paid, sort Most
  Used).
- Whether Agensi would accept a derivative of an MIT or Apache skill, and what
  "repackaged" means: ask Agensi in writing.
- Whether the founder-named top free skills are promoted or just popular: not
  determinable.
- SkillsMP size and whether anything there is paid: unreachable.
- Reddit, X and Indie Hackers discussion of what sells: not reachable by my
  tool (see the offer-check file).

## Sources checked (2026-12-06)

Agensi (company-controlled; shows what Agensi says, not that it is true):
- https://www.agensi.io/ ; https://agensi.io/llms.txt
- https://www.agensi.io/skills (default, `?sort=most_voted`, `?sort=price_desc`,
  `?sort=newest`, `?sort=best_rated`, `?category=security`,
  `?category=testing-debugging`, `?category=marketing-seo`,
  `?category=devops-cloud`, `?category=finance-accounting`,
  `?category=mobile-development`, `?category=legal-compliance`)
- https://www.agensi.io/skills/free ; https://www.agensi.io/leaderboard ;
  https://www.agensi.io/requests
- Skill pages: `/skills/code-reviewer`, `/humanize-writing`, `/prompt-engineer`,
  `/git-commit-writer`, `/skill-creator`, `/technical-scanner`,
  `/digital-product-sales-booster-v3`,
  `/agensi-community-demand-analyzer-with-grok`
- https://www.agensi.io/terms ; https://www.agensi.io/dmca ;
  https://www.agensi.io/sell
- Docs: `/docs`, `/docs/find-skills`, `/docs/request-a-skill`,
  `/docs/pricing-your-skill`, `/docs/what-you-can-sell`,
  `/docs/review-and-approval`, `/docs/protect-your-work`
- Guides: `/learn/how-to-sell-skills-on-agensi`,
  `/learn/what-skills-sell-best-on-agensi`,
  `/learn/how-developers-make-money-selling-ai-skills`,
  `/learn/monetize-ai-skills-2026`, `/learn/for-creators`,
  `/learn/how-agensi-security-scan-works`,
  `/learn/best-ai-agent-skills-marketplaces-2026`

Third-party:
- https://github.com/anthropics/skills ;
  https://raw.githubusercontent.com/anthropics/skills/main/README.md ;
  `.../skills/docx/LICENSE.txt` ; `.../skills/frontend-design/LICENSE.txt`
- https://github.com/mattpocock/skills ;
  https://raw.githubusercontent.com/mattpocock/skills/main/LICENSE
- https://raw.githubusercontent.com/obra/superpowers/main/LICENSE
- https://github.com/vercel-labs/skills
- https://www.skills.sh/ ; https://www.skills.sh/trending ;
  https://www.skills.sh/docs
- https://clawhub.ai/
- https://forum.cursor.com/t/will-people-buy-and-sell-skill-md-style-workflows/159349
- Web search summaries only (not opened): SkillsMP size snippets, SkillHQ,
  AgentSkills.io, promptspace.in mirror of Agensi guides.

Failed or unreachable: skillsmp.com (403), obra/superpowers GitHub page,
dev.to ClawMart article (connection refused), Agensi `/api/requests` (404),
`/skills/paid` and `/paid-skills` (404), `/skills?page=900` (connection
refused), Agensi `/requests` (list empty), skills.sh install verification.

## Confidence

- **Confirmed (read at the page, with the method limit above):** the catalog
  numbers as displayed (uses, votes, ratings, prices); the price clustering at
  $5; the highest prices; Agensi's terms 3.1, 6.2, 6.3, 6.3a, 6.3b, 8.2, 8.3 and
  the "repackaged free skills get rejected" line; the licenses of
  anthropics/skills, mattpocock/skills and obra/superpowers; that Agensi
  publishes no sales counts.
- **Likely but not certain:** that free skills dominate usage over paid ones
  on Agensi (supported by the pages I could read, but I could not sort
  paid-only by use); that paid skills with traction sit at $5 to $10.
- **Claimed, unverified:** what Agensi says sells; Agensi's comparison of other
  marketplaces; skills.sh and SkillsMP install and index figures; the
  earnings figures in Agensi's guides.
- **Genuinely unsettled / not found:** any demand data per category; sales or
  revenue per skill; the free/paid split; whether a derivative of a free MIT or
  Apache skill passes Agensi's review.
- **Fast-moving:** the catalog grew roughly ten-fold in months; terms updated
  2026-12-03; repeat the reads before acting.

## Check before moving on (comprehension, not a recommendation)

This file compares numbers that Agensi does not label. Core question, in plain
terms: *what do the visible numbers on Agensi really tell us about what sells?*
Short answer in this file: they show free usage, not sales, and nothing
public shows how many people paid. Before this is used for any decision, it
should be clear to the person (a) that "uses" is not "sales", (b) that
"best-seller" has no public definition on Agensi, and (c) that "improve a
best-seller" collides with three separate rules (6.3/repackaged, 6.3a, 3.1/6.3b)
plus the license of whatever it starts from. Questions or an explanation back
in the person's own words are welcome; no next step is recommended here.
