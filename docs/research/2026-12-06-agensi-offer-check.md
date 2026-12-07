# Agensi.io: is the unsolicited listing offer legitimate, and is it what it claims?

> Researched 2026-12-06 by `researcher`. Question: on 2026-12-04 the
> author received an unsolicited email from "Joeri Brons
> <joeri.brons@agensi.io>" inviting him to list Free Wings (public, MIT)
> on Agensi.io, a marketplace for AI agent skills. The email asks for no
> money, credentials or data. Is Agensi a real company, does its public
> record match what the email says, and what in its terms matters for an
> MIT repository?
>
> Public sources only. No sign-up, no login, no form, no contact with
> anyone. Each item is marked **VERIFIED** (read at the URL given),
> **CLAIMED** (stated by Agensi or the email, not independently
> confirmed), or **NOT FOUND** (looked for, not located).
>
> Method limit, stated plainly: pages were fetched through a tool that
> returns a model-written summary of the page, not the raw HTML. Quotes
> below are as that tool returned them. Anything load-bearing (the terms
> sections in particular) should be re-read on the page before the person
> signs up. The Agensi terms were last updated 2026-12-03 and the privacy
> policy on 2026-12-06 (the day of this research), so the text can change.
>
> **Addendum at the end of this file (same day, later): the Dutch register
> and the seller-experience searches were retried. Read it with sections 1,
> 2 and 7, which it qualifies.**

## 0. Short version

- **Verdict: legitimate company, offer matches its own public terms, no
  scam signal found. But it is very young, and almost everything about its
  size and track record is self-reported.** I would call it "legitimate,
  unproven", not "doubtful" and not "red flags".
- **VERIFIED:** Agensi is operated by **Agensi BV, Netherlands** (its terms
  and privacy policy), founded by **Samuel Rose**, publicly named on its
  About page, contact page and the July 2026 press release. The domain was
  registered **2026-01-02** (one WHOIS mirror). Third-party traffic
  estimate: **about 228.7K visits in October 2026** (Similarweb).
- **VERIFIED:** the email's money terms match the terms of service: 70%
  to the creator, affiliate 20% for 6 months. The email's "you keep 90%"
  is the sum 70% + 20% (see 4.3). Nothing in the email contradicts the
  terms. One loose phrase: "20% of anything else they buy" (terms say
  skill purchases; see 4.3).
- **VERIFIED:** Joeri Brons is listed as an Agensi employee on Agensi's
  public LinkedIn company page. His title and role are not shown.
- **Doubtful / unverifiable:** the user and skill counts. Agensi's own
  July 2026 press release said 2,000+ skills and 3,000+ registered users;
  its site now says 38,000+ skills and 32,000+ users. A tenfold jump in
  five months may be real, but I found nothing independent that confirms
  it.
- **NOT FOUND:** any independent report (Reddit, HN comments, X, forums) of
  Agensi payouts, complaints, spam outreach or IP misuse, in either
  direction. Absence of complaints in a four-month-old marketplace is weak
  evidence, not a clean record.
- **Fit with an MIT repo:** no exclusivity requirement; creator keeps
  ownership. But three things need a decision before listing: a listing
  cannot link buyers to another place to get "any version of it" (the
  GitHub repo), "repackaged free skills get rejected", and the terms say
  nothing about how a creator delists. See section 6.

## 1. The company

| Item | Finding | Status | Source |
| :- | :- | :- | :- |
| What it is | Marketplace for SKILL.md agent skills; buyers connect an agent via MCP; also sells per-run "tools" (image, voice, data) | VERIFIED (own site) | https://www.agensi.io/ |
| Legal entity | "operated by Agensi BV, a company registered in the Netherlands" | VERIFIED (own terms) | https://www.agensi.io/terms |
| Same entity, privacy | Data controller "Agensi BV"; "Netherlands (full address available upon written request)"; contact info@agensi.io | VERIFIED | https://www.agensi.io/privacy |
| Founder | "Samuel Rose", "Founder & CEO of Agensi"; "Agensi B.V. is based in Amsterdam and was founded in 2026 by Samuel Rose" | VERIFIED (own site) | https://www.agensi.io/about , https://www.agensi.io/contact |
| Founder, independent | Same name as press-release contact. The Hacker News poster of the Show HN is "Samuellrose" | VERIFIED (consistent across 3 places, all Agensi-controlled or self-posted) | https://news.marketersmedia.com/agensi-crosses-2000-skills-three-months-after-launching-its-ai-agent-marketplace/89197058 ; HN Algolia API, query "agensi.io" |
| Domain registered | Created **2026-01-02**, updated 2026-08-11, expires 2027-01-02; registrar GoDaddy; registrant hidden behind Domains By Proxy (privacy proxy, normal) | VERIFIED, one WHOIS mirror only. The RDAP endpoints I tried failed (HTTP 403 / DNS error), so there is no registry-direct confirmation | https://who.is/whois/agensi.io |
| Founding date | "founded in March 2026" | CLAIMED (Dealroom profile, which its own page marks as partly AI-generated; the terms' effective date is 2026-03-02, which fits) | https://app.dealroom.co/companies/agensi_io (search-result summary; page itself returned 403 to me) |
| Company registry (KvK) number | not published on terms, privacy or contact pages | NOT FOUND. I could not query the Dutch register (kvk.nl) or OpenCorporates (403); a name search through a search engine found no "Agensi BV" record. A Dealroom summary writes "Agensi BV i.o." ("in oprichting", in formation) in one search result, which I could not confirm on the page | search results only |
| Address | LinkedIn company page: "Gustav Mahlerlaan 5, Amsterdam" (Zuidas business district); not on Agensi's own site | CLAIMED, unverified; whether that address is an office or a shared/virtual one I could not tell | https://www.linkedin.com/company/agensi-io (publicly visible part) |
| Team size | LinkedIn: "2-10 employees", "View all 6 employees"; founded 2026; 393 followers | CLAIMED (self-maintained profile) | same |
| Funding | "Antler" named as early-stage investor in the press release; Dealroom lists a **EUR 180k seed round**, investors not named | CLAIMED. No Antler announcement or press coverage found; the Agensi About page does not mention funding | press release above; Dealroom |
| Press coverage | The only coverage found is a single paid-distribution press release (MarketersMEDIA, 2026-07-09), republished on Newsfile, Barchart, Finanznachrichten and NatLawReview press-release pages | VERIFIED that it exists; it is a company-issued release, not journalism. **No independent news article found** | link above |
| Directory presence | G2 seller listing, Product Hunt page (old description, 3 followers), Peerlist, Pitchwall, Slashdot comparison pages | VERIFIED to exist; none is independent evidence of size (directory listings are self-created) | search results |
| Show HN | "Show HN: Agensi - Curated marketplace for AI agent skills (SKILL.md)", 2026-04-21, 1 point, 0 comments, by the founder | VERIFIED | HN Algolia API |

Reading: a real, registered-in-the-Netherlands startup, four to eleven
months old depending on whether you count the domain (January) or the
terms (March), with a named founder and a named investor claim. The
infrastructure of a small legitimate company is present (terms, privacy
policy, DMCA policy, Stripe terms, security-disclosure page). Its
registry number is not public on its own site, which I would expect from
a Dutch BV (the Dutch rules for web shops normally require it; I did not
verify the rule).

## 2. Reputation

- **Trustpilot** (VERIFIED, https://www.trustpilot.com/review/agensi.io):
  TrustScore 4.6 from **18 reviews, all 5-star**; profile claimed May 2026;
  Trustpilot notes the company "hasn't invited customers recently". Twelve
  reviews visible: several are very short or generic, one is promotional,
  one has inconsistent dates (page shows Aug 2026 and a body date of
  Aug 2025), most reviewers have 1-4 reviews. **No review mentions a payout
  problem, spam or a scam.** No review describes actually receiving
  money either; the one that discusses earnings (2026-10-29) says uploading
  "won't bring hundreds of dollars overnight". This is thin and uniformly
  positive evidence; I would not lean on it.
- **Reddit:** two searches, no thread about Agensi found. Reddit blocks the
  fetch tool, so direct search of Reddit was not possible. NOT FOUND, which
  is not the same as "no threads exist".
- **Hacker News:** only the founder's own two submissions (the Show HN, and
  an Agensi article on 2026-04-23), 1 and 2 points, 0 comments. No comment
  mentions Agensi (Algolia comment search matched only the English word
  "agencies"). NOT FOUND for any third-party discussion.
- **X, Product Hunt reviews:** Product Hunt has a listing with 3 followers
  and a description that predates the skills pivot ("hire AI agents").
  X was not searchable by the tool. NOT FOUND.
- **Complaints on payouts, spam outreach, IP misuse:** none found. **This
  outreach pattern has not been reported by anyone I could find.** The
  email's own text could not be matched to a published template.
- **Agensi's own guidance** on promotion tells creators to avoid spam and to
  disclose that they built the skill
  (https://www.agensi.io/learn/how-to-promote-skills-on-agensi), and its
  affiliate rules forbid spam ("Referring yourself or accounts you
  control, spam, misleading claims", https://www.agensi.io/affiliates).
  That is about creators and affiliates; Agensi's own staff outreach is not
  covered by any policy I found.
- **Privacy policy and the outreach itself** (VERIFIED, absence): the
  policy lists collection from sign-up, purchases, submissions, agent usage,
  communications, technical data and analytics. It does **not** mention
  collecting email addresses from GitHub or other public sources for
  outreach. How Joeri Brons got the address (likely a public GitHub
  profile or commit email) is therefore not disclosed. Whether that is
  lawful under Dutch/EU rules for business contact is a legal question I
  did not research.

## 3. Traffic and user numbers

| Claim | Where | Public check | Status |
| :- | :- | :- | :- |
| "30,000+ users" (email) | Email; site header now says "32,000+ users", "6,500+ creators", "38,000+ skills" | None independent | CLAIMED, **cannot be checked** |
| "175,000+ visitors a month, mostly from organic search" (email) | Email | Similarweb: **about 228.7K visits in October 2026**, up 19.4% on the month; global rank #171,711; **Direct is the largest source (41.1%)**, Organic Search second, Referrals third (no percentages given) | Order of magnitude **consistent** with the email's number. But "visits" and "visitors" are different metrics, and Similarweb's estimate is a panel-based modelled number, not a count. "Mostly from organic search" is **not** what Similarweb shows (direct is first). Top countries: US 33.5%, India 12.1%, Indonesia 3.7%, Brazil 3.5%, UK 3.5% |
| July 2026 press release: 2,000+ skills, 3,000+ registered users, 50,000+ monthly visitors, 200+ creators, three months after launch | MarketersMEDIA, 2026-07-09 | Same figures repeated by Dealroom (an AI-assisted aggregator, probably copying the release) | CLAIMED |
| Live catalog count | https://www.agensi.io/skills?page=170 shows "38,335 skills found" over 1,315 pages | Seen by me once | VERIFIED as what the site displays; **not** verified as 38,335 distinct, creator-authored skills. Cached search snippets showed "2,000+", "4022" and "250+" at other times |

What does not add up cleanly, stated without drawing a conclusion: from
2,000 skills and 3,000 users (July 2026) to 38,000 skills and 32,000
users (December 2026) is about 19x and about 11x in five months, with
"growth organic, no paid advertising" claimed. Nothing public explains the
jump (for example bulk import, an open-submission wave since "Now open
worldwide", or an automated submission route via MCP `submit_skill`). Free
skill listings with 0 uses are common in the index pages I sampled (4 of 5
sampled showed 0 uses; creator and license are not shown on the index). I
cannot say whether the catalog is inflated or simply grew fast. **The
"30,000+ users" cannot be checked; the "175,000+ visitors" is the same
order of magnitude as the one independent estimate.** The Similarweb page
was read once; the estimate is for one month.

## 4. Terms for sellers

Source: https://www.agensi.io/terms (effective 2026-03-02, last updated
2026-12-03), plus https://www.agensi.io/sell and
https://www.agensi.io/affiliates. Section numbers are as the page gives
them. Not read: the Stripe payment terms page (/stripe-terms).

### 4.1 Rights the seller grants (VERIFIED)

- Section 8.1: "Creators retain full ownership of their skills." The
  creator grants Agensi "a non-exclusive, worldwide license to display,
  distribute, and deliver the skill through the Platform".
- Section 8.2: buyers get a personal, non-transferable license. (I did not
  read its full text; see 6.)
- Section 6.5: every live listing is available through Agensi's agent
  connection; "Creators cannot opt listings out of agent distribution or the
  credit system."
- Section 6.3: the creator warrants being "the original author of the skill
  or have all necessary rights to distribute it", no infringement, no
  malicious code; listings "may not offer their own refund or money-back
  terms".
- The terms say nothing about using skills for marketing or for AI training
  (NOT FOUND either way).

### 4.2 Revenue split as written vs the email

| Item | Email | Terms | Match |
| :- | :- | :- | :- |
| Seller share | "keep 70%" | Sections 6.4, 7.1: creator gets 70% of the net sale price excluding VAT; Agensi keeps 30% | Match |
| Payment fees | "payment fees on us" | "All payment processing costs are included in the platform fee" | Match |
| Free to list | "free to list" | /sell: "Skill listings cost nothing, with no monthly fee" | Match |
| Non-exclusive | "Non exclusive" | No exclusivity clause; license is non-exclusive | Match |
| You set prices | yes | Creators set prices (Sell page) | Match |
| Split can change | not mentioned | Section 7.1/terms: "Agensi reserves the right to modify the revenue split with 30 days' notice to active Creators"; "may update these Terms at any time by posting the revised version" | **Not in the email**; the 70% is not locked |

### 4.3 Affiliate program (VERIFIED)

- Section 7.6: an affiliate earns "20% of the price, excluding VAT, of each
  skill purchase made by a Referred User" within 6 months of that user's
  sign-up. The commission "is paid from Agensi's share and does not reduce
  the Creator's share"; a creator who is also an affiliate "earns
  commission on purchases of their own skills by their Referred Users".
- Affiliates page: held 30 days (so refunds come back first), paid on the
  1st of the month once cleared balance reaches $3.50; refunded or
  charged-back purchases are clawed back from the next payout; self-referral,
  spam, misleading claims and paying people to sign up are prohibited, and
  breaking the rules "pauses your account and its payouts".
- **The email's "you keep 90%" reconciles:** 70% creator share + 20%
  affiliate commission on your own skill sold to someone you referred = 90%.
  The terms and affiliate page never state "90%"; it is the arithmetic of two
  clauses (inference, mine). It applies only to referred, new accounts.
- **"20% of anything else they buy in their first 6 months":** the terms say
  20% of "each skill purchase"; the affiliate page says repeat purchases and
  subscription payments count. Whether per-run tool purchases or credit
  top-ups count is **not stated** in the pages I read. The email is a
  slightly looser paraphrase.

### 4.4 Payouts, tax, delisting

- **Method (VERIFIED, /sell and terms 6.1, 7.2):** Stripe Connect in the
  EEA, UK, Switzerland, Gibraltar, US and Canada; elsewhere USDC on Solana
  through "Zoneless". Stripe takes precedence if both are active. KYC is
  required for payouts ("Creators are required to KYC to receive payouts").
- **Thresholds and timing (VERIFIED):** $3.50 minimum. Card sales to a
  Stripe account are paid at the time of sale; credit-purchase earnings
  transfer once the balance reaches $3.50. USDC: payable 14 days after an
  amount enters the pending balance; amounts added **before 2026-11-17**
  were payable after 72 hours, so this hold was lengthened recently.
  Stripe then pays the bank on its own schedule.
- **Tax (VERIFIED, 5.1 and 7.5):** "Agensi is the merchant of record for
  all transactions on the Platform", collecting and remitting buyer
  VAT/sales tax; creators agree to self-billing and remain responsible for
  their own income tax and any VAT on their revenue share. The /sell page
  and the creator guide do not cover tax (NOT FOUND there). Which VAT or
  income-tax treatment applies to the person depends on where he lives; not
  researched.
- **Delisting by the creator: NOT FOUND.** Section 6.2: Agensi "reserves the
  right to reject, remove, or suspend any skill listing at its sole
  discretion"; section 12: it may terminate an account "at any time for
  violation of these Terms, without prior notice". Neither the terms nor the
  creator guides I read say how a creator removes his own listing, deletes
  his account, or what happens to buyers' existing licenses afterward
  (buyers "keep every skill you bought", section 5.2; after termination
  skills stay usable "for a reasonable period ... subject to Agensi's
  discretion", section 12). A dashboard control may exist behind login;
  I could not look. Combined with 6.5 (no opt-out of agent distribution),
  this is a point to ask Agensi in writing before listing.
- **DMCA route** (VERIFIED, https://www.agensi.io/dmca): rights-holders
  email info@agensi.io; acknowledged within 3 business days; material
  removed if valid.
- **Governing law (VERIFIED):** Netherlands; courts of Amsterdam.

## 5. Joeri Brons

- **VERIFIED:** the public part of Agensi's LinkedIn company page lists
  "Joeri Brons" among its employees (with Akanksha Gupta, Muhammad
  Shahmeer, Anay Arya; "View all 6 employees" is behind login). Only his
  name and a profile link are shown. https://www.linkedin.com/company/agensi-io
  I did not open his personal profile and did not use anything behind a login.
- **NOT FOUND:** any mention on Agensi's own site (About and Contact name
  only Samuel Rose), in press, or in search results. His title and role are
  unknown. I did not check whether the email's headers (SPF/DKIM, return
  path) authenticate; that needs the raw message, which I do not have.
- **Reading (inference):** he appears to be a genuine employee of a
  six-person startup, most plausibly in growth or partnerships, but his
  role is not confirmed. If the person wants certainty, the safe check is
  to reply to a contact address published on agensi.io (info@agensi.io) or
  to look at the email's authentication headers, and not to click anything
  in the email.

## 6. Fit with an MIT repository

What the terms and pages say that touches already-public MIT content:

1. **No exclusivity** anywhere (terms, /sell, email). Listing does not stop
   the repo staying public under MIT. VERIFIED.
2. **Originality:** the warranty is "original author ... or all necessary
   rights to distribute it" (6.3). The author of Free Wings satisfies the
   first branch for his own files. /sell adds: skills must be "Yours to
   sell, or properly licensed", and "**Repackaged free skills get
   rejected**". Whether an author's own MIT-licensed public repo counts as a
   "repackaged free skill" is **not defined** in the pages I read. Open
   question, answerable only by Agensi.
3. **No link back to the repo:** 6.3a: "Listings may not send buyers outside
   Agensi to get, use, try or buy the skill or any version of it." Agensi
   may remove such links without notice. A listing therefore cannot point
   people to the GitHub repository for the same content. VERIFIED. For a
   project whose reason to exist is to be public and traceable
   (Dumont), this is the clause most in tension.
4. **The license a buyer receives is Agensi's, not MIT:** 8.2 gives buyers
   "a personal, non-transferable license". Content already MIT can be
   copied by anyone regardless, so this does not weaken MIT for the repo,
   but the listed copy would be offered under different terms. I did not
   read the 8.2 text in full; **not verified**. Which license text would
   sit on a listing, and whether a creator can state MIT on it, is NOT
   FOUND.
5. **Nothing in the terms refers to open source, MIT or GitHub imports**
   (DMCA page and /sell checked): NOT FOUND. MIT itself allows anyone,
   including Agensi or a third party, to redistribute the repository
   without asking, with the notice kept; I am stating what MIT permits, not
   a legal opinion.
6. **Format fit (inference from the repo's own CLAUDE.md, not from
   Agensi):** Agensi sells SKILL.md skills. Free Wings is a layer of
   `FOUNDATION.md`, blueprints, adapters and a compiler (`construct`); only
   its four skill blueprints map directly to the SKILL.md format. Whether a
   whole harness is listable as one "skill" is not addressed in any
   public page.
7. **Control:** Agensi may reject, remove or suspend any listing at its
   discretion, can change terms by posting them, and can change the 70/30
   split with 30 days' notice (4.2, 4.4). The creator has no documented
   exit (4.4).

## 7. Open points (what public sources cannot settle)

- Whether the 30,000+ user and 38,000+ skill figures are real: NOT
  CHECKABLE publicly. One independent proxy (Similarweb visits) is the right
  order of magnitude for the visitor claim only.
- KvK number, registered address, and that "Agensi BV" is registered and
  not still "in formation": NOT FOUND; check kvk.nl directly (free search).
- Whether anyone has actually been paid out by Agensi: NOT FOUND in public
  sources. Tasting it needs an account (out of scope here).
- How creators delist or delete an account, and the 8.2 license text: ask
  Agensi in writing, or read behind the sign-up.
- Whether an MIT public repo by its own author passes the "repackaged free
  skills" rule: ask Agensi.
- Joeri Brons's role and the email's authentication (needs the raw email
  headers).
- Reddit and X reports: tool could not search them; a manual search by the
  person could change the picture.
- Independent press coverage and the Antler investment: not located.

## Sources checked (2026-12-06)

Agensi (company-controlled; reading them proves what Agensi says, not that
it is true):
- Home — https://www.agensi.io/
- Terms (last updated 2026-12-03) — https://www.agensi.io/terms
- Privacy (last updated 2026-12-06) — https://www.agensi.io/privacy
- About — https://www.agensi.io/about
- Contact — https://www.agensi.io/contact
- Sell — https://www.agensi.io/sell
- Affiliates — https://www.agensi.io/affiliates
- DMCA — https://www.agensi.io/dmca
- Creator guides — https://www.agensi.io/learn/how-to-sell-skills-on-agensi ,
  https://www.agensi.io/learn/how-to-promote-skills-on-agensi ,
  https://www.agensi.io/learn/for-creators
- Catalog pages — https://www.agensi.io/skills?page=170 ,
  https://www.agensi.io/skills/all/6 , https://www.agensi.io/skills?sort=newest
- llms.txt — https://agensi.io/llms.txt

Third-party:
- Similarweb (October 2026 estimate) — https://www.similarweb.com/website/agensi.io/
- Trustpilot — https://www.trustpilot.com/review/agensi.io
- WHOIS mirror — https://who.is/whois/agensi.io
- Press release, MarketersMEDIA (2026-07-09) —
  https://news.marketersmedia.com/agensi-crosses-2000-skills-three-months-after-launching-its-ai-agent-marketplace/89197058
  (republished: Newsfile, Barchart, Finanznachrichten, NatLawReview; not
  read separately; the Newsfile fetch returned empty)
- LinkedIn company page (public part only) — https://www.linkedin.com/company/agensi-io
- Hacker News Algolia API (queries "agensi.io" in stories, "agensi" in comments)
- Search-result summaries only (not opened): Dealroom
  (https://app.dealroom.co/companies/agensi_io), G2
  (https://www.g2.com/sellers/agensi), Product Hunt, Peerlist, Pitchwall,
  Antler Netherlands coverage.

Fetches that failed: RDAP at rdap.org (403) and the .io registry RDAP
(DNS failure); Dealroom page (403); G2 seller page (403); OpenCorporates
(403); Reddit (blocked by the tool); Agensi `/stripe-terms` (not attempted).

## Confidence

- **Confirmed (read at the page):** operator Agensi BV in the Netherlands;
  founder Samuel Rose; the 70/30 split, $3.50 threshold, 14-day USDC
  timing, merchant-of-record and self-billing, affiliate 20% for 6 months,
  and the absence of exclusivity, as written in the terms of 2026-12-03;
  that the email's money terms match them (with 90% = 70% + 20%); the
  Similarweb October estimate; Trustpilot 4.6 from 18 reviews; domain
  creation date 2026-01-02 (single mirror); Joeri Brons listed on the
  company LinkedIn page; clauses 6.3a and "repackaged free skills get
  rejected".
- **Likely but not certain:** that Agensi is a real, operating,
  early-stage company of a handful of people; that Joeri Brons is staff.
- **Claimed, unverified:** 30,000+/32,000+ users, 38,000+ skills, 6,500+
  creators, Antler backing, EUR 180k seed, 3,000 users in July.
- **Genuinely unsettled:** whether creators get paid reliably (no
  independent account either way); how delisting works; whether a
  public MIT repo is eligible.
- **Fast-moving:** terms were updated on 2026-12-03 and the payout hold
  changed on 2026-11-17. Re-read before acting.

---

## Addendum, 2026-12-06 (later the same day): Dutch register and seller experiences

> Added at the coordinator's request to close two open points. Sections 0
> to 7 above are unchanged; this addendum says what it changes in them.
> Same rules: public sources only, nothing signed up, submitted or
> contacted. Same method limit: pages are read through a summarizing tool.

### A1. Dutch company register

**Result: a KvK entry was found, but through one third-party aggregator
only. It could not be confirmed at kvk.nl.**

| Item | Finding | Status | Source |
| :- | :- | :- | :- |
| Name | Agensi B.V. | FOUND, one aggregator | https://www.bedrijvenmonitor.info (search for "agensi", then search for "42085535"; company page path `/bedrijf/advisering-onderzoek/agensi-b-v/7384450`) |
| KvK number | **42085535** | FOUND, one aggregator; **not corroborated**: a web search for the number returned nothing about Agensi, and no second register mirror answered | same |
| Registration / start date | **16 June 2026** ("Startdatum") | FOUND, one aggregator. "Startdatum" is the aggregator's label; I did not confirm whether it is the incorporation date or the date of registration in the Handelsregister | same |
| Status | "Actief" (active) | FOUND, one aggregator | same |
| Place | Amsterdam | FOUND, one aggregator | same |
| Street address, postcode | not shown on the aggregator page | NOT FOUND. LinkedIn's "Gustav Mahlerlaan 5" (section 1) remains unconfirmed | same |
| Legal form | "B.V." in the name; the legal-form field is not shown for the company | NOT CONFIRMED beyond the name | same |
| Branch of business | "Advisering, onderzoek en overige specialistische zakelijke dienstverlening" (consultancy / specialist business services, a generic category; not "software") | FOUND, one aggregator; the SBI code is not shown. Generic category choices are common for new companies; I draw no conclusion | same |
| Directors | not shown | NOT FOUND | same |

Routes tried and what each returned:
- **kvk.nl search** (`https://www.kvk.nl/zoeken/?source=all&q=agensi...`):
  returned the page's navigation and footer but no results; the search
  page does not render results for this tool. **Not readable by my tools.**
- **OpenCorporates** (web page and API): HTTP 403 and HTTP 401. Blocked.
- **oozo.nl, liza.nl:** one returned a homepage without results, one
  HTTP 403.
- **Web search** ("Agensi B.V." / "Agensi BV" with KvK terms, twice): only
  look-alike names (Agin Handel, Agency Group and similar), none Agensi.
- **Agensi's own pages** (terms, privacy, contact, DMCA, `/stripe-terms`):
  none states a KvK number, VAT number or street address. `/stripe-terms`
  names only "Agensi BV", Netherlands.
- **bedrijvenmonitor.info:** the only route that answered. Two searches
  (by name and by the number) gave the same record.

**What this changes in the sections above:**
- Section 1 row "Company registry (KvK) number" said NOT FOUND. Now: a
  number and a start date were found in one aggregator, still unconfirmed
  at the official register. Section 7's first KvK bullet is therefore
  partly answered, not closed.
- **New point worth knowing, not an error in earlier text:** the register
  start date (16 June 2026) is later than three things that already said
  "Agensi BV": the terms' effective date (2026-03-02), the Show HN
  (2026-04-21) and the Trustpilot profile claim (May 2026); it is earlier
  than the press release (2026-07-09). So for roughly March to June the
  terms named a company that, on this record, did not yet exist as a
  registered BV. That fits the "BV i.o." (in formation) wording seen in
  one Dealroom summary and is common for new startups; the founder may have
  traded personally or the BV may have been formed earlier and registered
  later. I cannot tell which. It does mean that any sales or agreements
  made before 16 June 2026 had an unclear counterparty. It does not affect
  an agreement made today, if the register entry is real.
- Section 1's reading "four to eleven months old" stands; the **registered**
  entity is about **five and a half months** old (16 June to 6 December,
  inference from the aggregator date).

**Domain, a discrepancy found along the way (not resolved).** A second
mirror (https://webrate.org/site/agensi.io/, page "last checked" 2026-12-06)
shows agensi.io created **2020-10-04**, registrar Tucows, expiry
**2024-10-04**, registrant country Canada, and its own traffic estimate of
about 4,725 unique daily visitors (undated; the page's own SSL data is from
2020). That conflicts with the who.is record in section 1 (created
2026-01-02, GoDaddy, registrant behind Domains By Proxy). The most likely
reading (**inference**) is that the webrate record is the old registration
of a previous owner, and the name was registered again in January 2026 after
lapsing, which would give a fresh creation date. I could not confirm this
(web.archive.org is blocked for my tool). Section 1's "Created
2026-01-02" is correct for the **current** registration as reported by
who.is, but the name may have had an earlier owner; I cannot say whether
that matters, and I found no sign that it does.

**Exact search the person can run by hand (free, official):**
1. Go to https://www.kvk.nl/zoeken/ and search for `Agensi`, or for the
   number `42085535`.
2. Open the "Basisprofiel" (basic company profile) of "Agensi B.V." and
   check: KvK number, date of registration ("Datum vestiging" /
   "Inschrijving"), statutory name, legal form, registered visiting and
   postal address, and the activity/SBI codes. (That the basic profile is
   free is from my general knowledge of kvk.nl, not checked here; the
   extract that lists directors is, to my knowledge, paid.)
3. Compare with this addendum: number 42085535, start 16 June 2026, status
   active, Amsterdam. If the register shows a different number, name or
   date, the aggregator record above is wrong and should be dropped.

### A2. Seller experiences and the same email

**Result: still nothing independent from a real seller, and no report of
this outreach email. The routes below were limited by what my tools can
reach, so this remains "not found", not "does not exist".**

| Route | What it returned |
| :- | :- |
| Web search `site:reddit.com agensi.io` | No reddit.com results at all. Returned Agensi's own skill pages, Product Hunt, G2, Trustpilot DK, a webrate page and unrelated dev.to feeds. The search tool did not surface Reddit; this says nothing about whether threads exist |
| `old.reddit.com` search page | Blocked by the fetch tool ("unable to fetch"). `www.reddit.com/search.json` was blocked the first time as well |
| Web search, extended, "agensi reddit ... payout / got paid / scam / spam" | No Reddit threads; only Agensi's own guides and unrelated companies |
| Hacker News Algolia, comments, restricted to comment text | **No comment about Agensi.** Matches were only the word "agencies" (Who-is-hiring threads) and an unrelated Italian URL |
| Hacker News Algolia, `"agensi.io"` in stories and comments, by date | **2 hits, both stories by the founder (`Samuellrose`)**: the Show HN of 2026-04-21 (1 point, 0 comments; the founder asks for feedback on revenue splits, security scanning and competitive moat) and an Agensi article on 2026-04-23 (2 points, 0 comments). Zero third-party comments |
| dev.to API, tag `agensi` | Returned an empty list (no articles under that tag) |
| Indie Hackers search | HTTP 403. Blocked |
| X / Twitter | Not reachable by the tools (not retried) |
| Web search for first-person accounts ("I listed", "I sold", "my experience") | Mostly Agensi's own guides. Three items surfaced, assessed below |

Items that surfaced, and how much weight each deserves:
- **themenonlab.blog, 2026-11-03** ("Agensi: An App Store for Agent
  Skills", author Prahlad Menon,
  https://themenonlab.blog/blog/agensi-marketplace-sell-ai-agent-skills):
  read. It is a **summary of Agensi's pitch, not a first-hand account**: no
  personal sales or payouts, only Agensi's own illustrative numbers (for
  example $20.30 net on a $29 sale), explicitly "what's possible, not
  what's typical"; no affiliation disclosure; it links to agensi.io/sell.
  Not evidence of payouts.
- **docs.bswen.com, URL dated 2026-03-15**
  (https://docs.bswen.com/blog/2026-03-15-skill-md-monetization): HTTP 403,
  **not read**. A search summary says it describes a developer with 16
  skills, "100+ downloads" and an **80% revenue share**. That is
  unverified, second-hand, and conflicts with the 70% in the terms; if the
  post is real, 80% may have been an earlier rate, but I cannot tell.
- **promptspace.in** (search summary, not opened): also says 80%. A
  promptspace.in page with the same title as an Agensi guide ("how to
  promote skills on agensi") appeared in earlier results, so it looks like
  a mirror or syndication of Agensi content, not an independent source
  (inference).
- **Agensi's own guide** (search summary, not opened): says the median
  listed skill earns "less than $50 per month". If accurate, it is a useful
  admission of modest typical earnings, but I did not read the page
  myself.
- **Cursor forum thread** ("Will people buy and sell SKILL.md-style
  workflows?"): about a different, smaller marketplace; not about Agensi.

**What this changes in the sections above:**
- Section 2 and section 7 ("Reddit and X reports") stay as they were: no
  independent report on payouts, complaints, spam or IP misuse, and no
  report of this outreach email, from any route I could reach. The new
  routes (HN Algolia in two forms, dev.to, a site-restricted web search)
  were checked and are now **recorded as returning nothing independent**;
  Reddit, Indie Hackers and X are **still blocked or unsearchable**, so a
  manual search remains the open step.
- New detail for section 4.2: two third-party sources (one unread, one
  possibly a mirror) say 80% rather than 70%. This does not change what
  the terms of 2026-12-03 say (70%), but is consistent with the terms'
  statement that the split can change with 30 days' notice.
- The Trustpilot caution in section 2 stands.

**Manual searches the person can run** (not done here): Reddit search for
`agensi` and for `"agensi.io"` (try r/ClaudeAI, r/ClaudeCode,
r/SideProject, r/ChatGPTCoding); X search for `agensi.io`; a search of the
person's own inbox and GitHub/other-maintainer groups for the same
"Saw <repo>, your reusable harness ..." opening line.

### A3. Effect on the verdict

- **Overall verdict unchanged: legitimate, unproven.**
- **Slightly firmer:** a Dutch company with this exact name appears in a
  register aggregator as active in Amsterdam, which fits the terms and the
  press release. (Single source, unconfirmed at kvk.nl.)
- **Slightly more cautious:** the registered entity started only on 16 June
  2026, three months after the terms named "Agensi BV"; and the domain may
  have had a previous owner (unresolved). Neither is a red flag; both fit a
  young startup.
- **Still not found:** any independent seller payout account, any complaint,
  any report of this outreach email.

### Sources checked for the addendum (2026-12-06)

- Bedrijvenmonitor (KvK record via aggregator) —
  https://www.bedrijvenmonitor.info (name search and number search)
- Webrate WHOIS/traffic page — https://webrate.org/site/agensi.io/
- Agensi Stripe terms — https://www.agensi.io/stripe-terms (no company
  identifiers)
- Hacker News Algolia API — https://hn.algolia.com/api/v1/search_by_date
  (query `"agensi.io"`, stories and comments) and `/search` with comment
  text restriction (query `agensi`)
- themenonlab.blog post — https://themenonlab.blog/blog/agensi-marketplace-sell-ai-agent-skills
- Web search results only (not opened): bswen post, promptspace.in, Cursor
  forum thread, dev.to articles about selling skills
- Failed or blocked: kvk.nl search (no results rendered), OpenCorporates
  (403, 401), oozo.nl (no results), liza.nl (403), old.reddit.com and
  reddit.com (blocked), Indie Hackers (403), web.archive.org (blocked),
  docs.bswen.com (403), dev.to API tag query (empty).
