# StudyHub — Why Now?

**Research question**: Indian students have been going abroad for decades. Why hasn't anyone cracked the one-stop-shop for tuition + costs + jobs + loans? What's different now?

**Research date**: April 2026

---

## 1. Why Has Nobody Cracked This Yet?

Six structural barriers have kept this market fragmented. Each one is necessary to understand; together, they explain why "just aggregate everything" has never worked.

### 1.1 Data Availability — The Core Bottleneck

**Job outcome data for international students barely exists in usable form.**

- The US College Scorecard (run by the Dept. of Education) reports earnings by institution and program — but only for domestic students who received federal financial aid. International students on F-1 visas are excluded from this dataset. ([source](https://collegescorecard.ed.gov/data/))
- OPT/CPT employment data is collected by SEVP/ICE, but it tracks authorization counts, not salary outcomes. In 2024, 418,781 F-1 students were authorized to work via OPT, with 165,524 on STEM OPT — but there is no public database linking OPT authorization to salary, employer, or job title at the program level. ([source](https://www.tryalma.com/learn/opt-visa-statistics))
- The stat that only 44.6% of international students land jobs after graduation (vs. 62.1% domestic) comes from survey-based research, not systematic reporting. ([source](https://www.extern.com/post/us-job-market-international-students-guide))
- IPEDS (the federal data system) tracks enrollment and graduation for international students, but not post-graduation employment or earnings. No US government mandate requires institutions to report outcomes specifically for international students.
- For Canada, UK, Australia, and Germany — the other top destinations — outcome data is even more fragmented. No equivalent of College Scorecard exists for international students in any major destination country.

**True cost data is scattered and unreliable.**

- Tuition is published, but the real cost — visa fees, health insurance mandates, housing in specific cities, exchange rate impact, hidden lab/technology fees — requires manual aggregation across dozens of sources per university.
- The rupee's depreciation makes this worse: at ~INR 92.9/USD and ~INR 123/GBP (April 2026), every foreign expense is magnified, and families need real-time cost projections, not static fee pages. ([source](https://tukkbook.in/study-abroad-costs-for-indian-students-2026-rising-fast/))

**Bottom line**: The single most valuable dataset — "If I study X program at Y university, what job will I get, at what salary, and can I stay in the country?" — does not exist in any public, structured, machine-readable form. Anyone building a one-stop platform hits this wall immediately.

### 1.2 Business Model Conflicts — Commission-Driven Counseling vs. Honest Data

This is the deepest structural reason no incumbent has built this.

**How the money flows today:**

- Study abroad counseling platforms (Leverage Edu, Shiksha, IDP, etc.) earn commissions from universities for every student they place. At Leverage Edu, universities contribute 55% of total revenue through commissions, with students directly paying only 20%. ([source](https://www.techbuzz.ai/articles/leverage-edu-doubles-revenue-turns-profitable-amid-visa-chaos))
- GradRight's revenue is ~60% from loan facilitation commissions, with additional revenue from university marketing. ([source](https://canvasbusinessmodel.com/blogs/how-it-works/gradright-how-it-works))
- This creates a systemic conflict: an employee at one education firm admitted, "We send students to mostly those universities which give us highest commission... The owner of the firm has nothing to do with the quality of education." ([source](https://www.outlookindia.com/international/study-abroad-regulating-education-counsellors-acting-as-agents-need-of-the-hour-news-122374))
- "Double-dipping" — agents representing both students (as counselors) and institutions (as recruiting agents) — is widespread and recognized as a conflict of interest by NACAC's commission on international recruitment. ([source](https://nacacnet.org/wp-content/uploads/2022/10/reportcommissioninternationalstudentrecuitment.pdf))

**Why this blocks a one-stop platform:**

If you show students honest ROI data — "University X costs INR 40L but graduates earn INR 8L/year with 30% job placement" — you directly undermine the universities paying you commissions. No commission-funded platform has an incentive to surface data that makes their paying clients look bad. The business model and the user's interest are structurally opposed.

### 1.3 Regulatory Barriers — Surprisingly High

**Loan comparison is regulated.**

- India's RBI issued comprehensive Digital Lending Directions in May 2025, consolidating rules for all digital lending activity. Any platform acting as a Lending Service Provider (LSP) — acquiring customers, facilitating loan comparisons — must comply with strict requirements: all data stored on Indian servers, loan disbursals directly to borrower accounts, LSPs cannot collect fees directly from borrowers. ([source](https://www.rbi.org.in/commonman/english/scripts/FAQs.aspx?Id=3413))
- Digital Lending Apps must be registered on RBI's CIMS portal. Default loss guarantees are capped at 5% of portfolio. The regulated entity (bank/NBFC) remains fully liable for LSP actions. ([source](https://www.lawrbit.com/article/reserve-bank-of-india-digital-lending-directions-2025/))
- This means a platform like GradRight's FundRight (loan bidding marketplace) must maintain compliance infrastructure that a pure content/counseling platform wouldn't need. It raises the complexity and cost of building the "full stack."

**Counseling is essentially unregulated — which is also a problem.**

- In India, no license is required to operate as a study abroad consultant (except in Punjab, which requires a local municipality license). There are no national criteria to become an education counselor and no guidelines to regulate the business. ([source](https://www.infigonfutures.com/blogs/posts/how-to-start-your-study-abroad-consultancy-business-in-india))
- This means the market is flooded with low-quality operators, eroding trust in the entire category. Students can't distinguish legitimate platforms from commission-driven placement shops.

**Financial advice crosses regulatory lines.**

- Telling a student "you should take Loan A over Loan B" or "the ROI of University X makes it a better financial decision" edges into financial advisory territory. In India, SEBI regulates investment advisors; providing personalized financial advice without registration is technically non-compliant. This creates a gray zone that most platforms avoid by offering "information" rather than "advice."

### 1.4 Market Fragmentation — Each Piece Has a Different Owner

The study-abroad decision involves at least five distinct domains, each controlled by different players with different incentives:

| Domain | Key Players | Data Access |
|--------|-------------|-------------|
| University discovery & admissions | Shiksha, CollegeDekho, Collegedunia, Leverage Edu | Mostly public, but proprietary admit-rate models |
| True cost calculation | No dominant player | Scattered, requires manual aggregation |
| Education loans | Prodigy Finance, MPOWER, Leap Finance, SBI/HDFC, GradRight | Proprietary rates; API access limited |
| Job outcomes / ROI | Nobody owns this | Data doesn't exist in structured form |
| Visa / immigration | Government sources, consultants | Public but complex, changes frequently |

**Why aggregation hasn't happened:**

- Lenders (Prodigy Finance, MPOWER) don't expose loan rates via public APIs — they require individual applications. GradRight's FundRight is the closest to an aggregation layer, sending profiles to 15+ lenders simultaneously, but it's tightly coupled to their own platform.
- Universities don't publish standardized outcome data for international students. There's no common data schema or API.
- Prodigy Finance has funded 45,000+ students across 1,700 programs in 18-19 countries; MPOWER covers 500+ institutions in US/Canada. ([source](https://prodigyfinance.com/)) ([source](https://www.mpowerfinancing.com/)) Neither shares their proprietary data with third parties.

### 1.5 Demand-Side Issues — Trust and Behavior Patterns

**Students don't trust platforms. They trust peers.**

- An EdTechReview survey found ~80% of Indian students rely on friends and family for overseas education guidance, not consultants. ([source](https://www.jetir.org/papers/JETIR2305634.pdf))
- Reddit's r/Indians_StudyAbroad has become a primary information source. Posts like "'Rs 35 lakh spent, Rs 0 ROI': Indian Redditor slams Ireland" routinely go viral and get picked up by mainstream media (BusinessToday, BizzBuzz). ([source](https://www.businesstoday.in/nri/study/story/rs-35-lakh-spent-rs-0-roi-indian-redditor-slams-ireland-for-poor-education-job-prospects-posts-20-reasons-why-471491-2025-04-10))
- Reddit users specifically blame educational consultants for misleading students about job prospects and living conditions. ([source](https://www.bizzbuzz.news/international/are-indian-students-pursuing-masters-degrees-in-the-us-falling-into-a-scam-reddit-sparks-controversy-1342492))
- Yocket built a 1.5M-member community precisely because peer-to-peer information is what students actually want. Leap acquired Yocket in 2021 to capture this community layer.

**The behavior gap**: Students will spend weeks in WhatsApp groups and Reddit threads gathering peer intel, but won't trust a platform's curated data — because they know platforms have commission incentives. A new entrant must solve the trust problem before the data problem.

### 1.6 Technology Gaps — Previously Infeasible, Now Possible

**What's changed technically:**

- Before LLMs, personalizing advice across thousands of university-program-country-loan combinations required human counselors. Leverage Edu has ~800 employees across 50+ offices to do this. That's expensive: their revenue model requires 55% to come from university commissions to sustain that headcount.
- AI can now process unstructured data (university websites, visa policy PDFs, Reddit threads, loan terms) and generate personalized comparisons. IDP, Cialfo, Studyportals, and Global Study have all launched AI counseling tools in 2025-2026. ([source](https://datarootlabs.com/blog/ai-platforms-for-students-abroad))
- GradRight's algorithm already parses 8 million data points across 40,000 programs to generate admit probabilities and salary projections. ([source](https://gradright.com/how-gradright-stands-out-in-university-shortlisting-tools/))
- But AI doesn't solve the data availability problem. You can have the best LLM in the world — if job outcome data for international students doesn't exist, AI can't conjure it.

---

## 2. Competitive Deep Dive — Who's Tried and What Happened

### 2.1 The "Full Stack" Attempts

**Leap (Leap Scholar + Leap Finance + GeeBee + Yocket)**

The closest thing to a one-stop platform today. Valued at ~$750M after a $65M Series E in January 2025. Total funding: $152M+. Revenue: $48.6M (FY2025). Secured $100M debt facility from HSBC in March 2025. Operates across 11 countries, 10,000+ students placed annually. ([source](https://www.ajuniorvc.com/leap-higher-education-case-study-unicorn-india-tech-startup-learning))

**What Leap reveals about the "full stack" challenge:**
- They got here through four acquisitions (Leap Finance, Leap Scholar, GeeBee, Yocket), not by building one integrated platform. The products remain somewhat siloed.
- Their revenue is still primarily commission-based (university placements + loan facilitation). They haven't solved the honest-data problem.
- Tariff tensions and US visa policy changes have forced them to "recalibrate projections and tighten US exposure." Geographic concentration risk remains.
- They're expanding into 11 source countries (Philippines, Vietnam, Nigeria, etc.) — a sign that India alone may not sustain growth given the outbound market decline.

**GradRight (SelectRight + FundRight)**

Raised $6.04M Series A (August 2023) from IvyCap Ventures. Valued at ~INR 168 Cr (~$20M). ([source](https://www.crunchbase.com/organization/gradright))

**What GradRight reveals:**
- They built the most technically ambitious product: AI-driven university matching using 8M data points + a loan bidding marketplace where 15+ lenders compete for each student.
- FundRight is genuinely innovative — it's the only platform where lenders bid for students rather than students shopping for lenders.
- But they raised only $6M in Series A and haven't announced follow-on funding in 2.5 years. At ~INR 168 Cr valuation, they're 1/37th the size of Leap.
- The gap between GradRight's vision (ROI-based matching + transparent loan comparison) and their scale suggests the market hasn't rewarded the "honest data" approach — yet. Commission-funded models scale faster because universities pay for distribution.

### 2.2 The Pivots and Retreats

**Shiksha (Info Edge / Naukri)**

In Q3 FY26 (February 2026), Info Edge revealed during earnings that Shiksha is pivoting to domestic counseling because AI (ChatGPT-like models) is disrupting content-driven segments. Study abroad billings grew only 3.7% YoY to INR 46 Cr, with an operating loss of INR 1 Cr. Domestic billing grew 14% YoY. ([source](https://www.medianama.com/2026/02/223-shiksha-domestic-counselling-ai-disruption-info-edge-q3/)) ([source](https://harro.com/2026/02/24/info-edge-q3-fy26-earnings-ai-disruption-pushes-shiksha-to-pivot-business-model/))

**What Shiksha's retreat signals:**
- A well-funded incumbent (Info Edge market cap: ~$7B) with massive distribution (Naukri, 99acres) couldn't make study-abroad work as a standalone business.
- AI is specifically cited as the disruptive threat — students can now get information from ChatGPT that they previously got from Shiksha's content pages.
- The pivot away creates a vacuum in the market. Shiksha had significant brand recognition among Indian students.

**Leverage Edu**

Revenue doubled to $20M in FY2025. Turned profitable for the first time (INR 120-130M PAT). On track for ~$45M revenue in FY2026. 800 employees, 50+ offices, 27 countries. ([source](https://techcrunch.com/2025/10/01/visa-crackdowns-are-blocking-students-study-abroad-dreams-so-indias-leverage-edu-is-rerouting-them/))

**What Leverage Edu's model reveals:**
- They proved the market exists and is profitable — but through a human-heavy model (800 employees for 10,000 students/year = 12.5 students per employee).
- Their response to the Canada/US visa crackdown was to reroute students to Germany and help Canadian universities recruit from Nigeria. This agility comes from human judgment, not technology.
- 60% of customer acquisition costs zero — organic/referral. This is strong but depends on maintaining reputation.
- At $45M revenue with 800 employees, the model works but doesn't scale like software. A tech-first competitor with similar trust could undercut their cost structure.

### 2.3 The Broader Edtech Graveyard

- 2,780 Indian edtech startups shut down between 2015-2024. 2,150 of those closures happened between 2020-2024. Edtech saw a 60% failure rate in 2025 as pandemic demand collapsed. ([source](https://analyticsindiamag.com/ai-startups/is-indian-edtech-still-worth-the-bet-after-2150-failed-startups/))
- India's outbound student market shrank 15% in 2024, with study-abroad-specific startups like AdmitKard and others facing "severe revenue pressure." ([source](https://the-captable.com/2025/05/study-abroad-slowdown-indias-startups/))
- iSchoolConnect (Mumbai, 2017) raised only $800K total and has annual revenue of just INR 1.17 Cr (~$140K). Never achieved meaningful scale. ([source](https://tracxn.com/d/companies/ischoolconnect/__feZ93vdF-sEdfsvkVWvSTZK_DM_zwxbRKhgkl1v1E6I))
- No YC-funded startup has specifically cracked the India study-abroad "full stack" platform. YC has funded 105 education startups globally, but none appear to have targeted this specific intersection. ([source](https://www.ycombinator.com/companies/industry/education))

---

## 3. Why Now? What's Changed

Five forces are converging simultaneously. No single one is sufficient, but together they create a window.

### 3.1 AI Can Now Replace 80% of Human Counseling

**What's launched in 2025-2026:**

- **IDP** launched an AI assistant "built specifically for international students" — 24/7, leveraging their institutional expertise. ([source](https://www.idp.com/blog/ai-support-for-study-abroad/))
- **Studyportals** launched "Sophia," an AI advisor trained on validated program data from educational institutions. ([source](https://studyportals.com/meet-ai-student-advisor/))
- **Cialfo** deployed "Sage," a chatbot that generates Uni-Fit scores matching students to universities. ([source](https://datarootlabs.com/blog/ai-platforms-for-students-abroad))
- **Global Study** launched "Julia," a customizable AI chatbot trained on each partner's data — websites, FAQs, PDFs, policy documents. ([source](https://datarootlabs.com/blog/ai-platforms-for-students-abroad))
- **AIDO** (built on Perplexity) is designed specifically for international education recruitment. ([source](https://monitor.icef.com/2025/12/ai-tools-in-action/))

**What this means for StudyHub:**

Info Edge explicitly cited AI as the reason Shiksha's content model is breaking. If AI makes information-layer platforms obsolete, the value shifts to the data layer (proprietary outcome data, real-time cost calculations, loan comparisons) and the trust layer (peer validation, transparent incentives). A new entrant can skip the human-heavy model entirely and invest in data + AI + community.

### 3.2 Policy Volatility Is Driving Demand for Data-Driven Decisions

The traditional "pick a country, pick a university" approach is breaking down because policies change faster than counselors can track:

- **US**: F-1 visa issuances to Indian students dropped 44% in H1 2025. Social media vetting for visa applicants introduced. Travel restrictions for 19 countries. Up to 150,000 international students could be lost in Fall 2025. ([source](https://shorelight.com/news-and-insights/a-new-policy-landscape-for-international-students))
- **Canada**: Study permit cap reduced to 408,000 for 2026 (down 16% from 2024). Indian study permits plummeted — only 9,955 issued Jan-Aug 2025 vs. 149,875 for the same period in 2023. Financial proof requirement raised to CA$22,895. ([source](https://www.canada.ca/en/immigration-refugees-citizenship/news/notices/2026-provincial-territorial-allocations-under-international-student-cap.html))
- **UK**: 27% reduction in Indian student enrollment. ([source](https://www.universityworldnews.com/post.php?story=20251212085724933))
- **Germany**: Surging as alternative — captured 32.6% of Indian study abroad applications in 2024-25, up from 13.2% in 2022. Indian students in German universities doubled from 28,905 to 59,420 between 2020-2024. ([source](https://learnoverseas.com/germany-surpasses-the-us-and-canada-in-indian-study-abroad-demand/))

**Why this creates demand for StudyHub:** When the "safe" destinations (US, Canada) become unpredictable, families need real-time data across multiple countries to make risk-adjusted decisions. A spreadsheet or a human counselor can't keep up with policy changes across 10+ destination countries. An AI-powered platform that tracks policy changes, recalculates ROI, and shows alternatives in real-time becomes essential.

### 3.3 Cost Consciousness Has Hit a Tipping Point

Indian families are no longer asking "where should I study?" — they're asking "is this worth the money?"

- Total Indian student spending abroad: projected to hit $70 billion by 2026. ([source](https://monitor.icef.com/2023/11/spending-by-indian-outbound-students-could-reach-us70-billion-by-2025/))
- INR depreciation (92.9/USD, 107.3/EUR, 123/GBP in April 2026) makes every foreign cost hurt more. ([source](https://tukkbook.in/study-abroad-costs-for-indian-students-2026-rising-fast/))
- "Students in 2026 prioritize ROI over rankings" is now a headline, not a contrarian take. ([source](https://www.nomadcredit.com/blog/why-students-prioritize-roi-over-rankings-when-choosing-universities-abroad))
- Overall outbound student numbers fell for the third consecutive year: 626,000 in 2025, down from 908,000 in 2023. The students still going are the ones doing the math. ([source](https://www.timeshighereducation.com/news/number-indian-students-travelling-abroad-falls-third-year))
- Germany's rise (32.6% of applications) is specifically because it offers lower costs and transparent post-study work rights. Indian families are making ROI-driven destination switches at unprecedented scale.

**Why this matters for StudyHub:** Cost-conscious families are the ideal users for a data-driven platform. They want the comparison, the calculation, the proof — not a glossy brochure. The shift from "prestige-seeking" to "ROI-seeking" students is a behavioral shift that didn't exist five years ago at this scale.

### 3.4 Trust Vacuum — Shiksha Retreating, Consultants Distrusted

- Shiksha pivoting away from study abroad leaves a gap in the market's largest content platform for this segment.
- 80% of students already rely on peers over consultants. ([source](https://www.jetir.org/papers/JETIR2305634.pdf))
- Reddit and WhatsApp groups have become de facto information sources, but they're unstructured, anecdotal, and biased toward negative experiences (viral posts tend to be complaints).
- The counseling industry in India is essentially unregulated (no licensing requirements outside Punjab), which means students can't distinguish quality providers from commission mills. ([source](https://www.outlookindia.com/international/study-abroad-regulating-education-counsellors-acting-as-agents-need-of-the-hour-news-122374))

**The opportunity:** A platform that is transparently not commission-driven, surfaces peer data alongside institutional data, and makes its incentive structure clear could capture the trust that consultants and content platforms have lost.

### 3.5 Distribution Has Shifted — Students Are Digital-First

- India will have the largest tertiary-aged population globally by 2026: 120 million+. Total tertiary enrollment: 50 million+ in 2024-25. ([source](https://www.educationfair.net/market-reports/asia/india/))
- Students planning for 2026 are expected to have digital literacy and AI tool familiarity. ([source](https://www.admissiongyan.com/post/study-abroad-in-2026-a-complete-roadmap-for-indian-students-from-planning-to-visa))
- The research journey has moved online: Reddit, YouTube, WhatsApp groups, Instagram accounts of current students. Traditional consultants with physical offices are losing relevance to digital-first research.
- Yocket's 1.5M community proves students will adopt digital platforms for peer-to-peer study abroad guidance.

---

## 4. Who Could Build This?

### 4.1 Best-Positioned Incumbents (and Why They Haven't)

| Player | Position | Why They Could | Why They Haven't |
|--------|----------|----------------|------------------|
| **Leap** ($750M, full-stack) | Owns counseling, loans, community (Yocket) | Has all the pieces; highest funding | Commission model conflicts with honest ROI data; four acquired products not deeply integrated |
| **GradRight** ($20M, ROI-focused) | Best tech (8M data points, loan bidding) | Already built the ROI + loan comparison thesis | Underfunded ($6M); hasn't scaled distribution; no follow-on funding in 2.5 years |
| **Leverage Edu** ($45M rev, profitable) | Largest human counseling network | Trust, profitability, 27-country presence | Human-heavy model (800 employees); commission-dependent; scaling requires hiring, not code |
| **Info Edge / Shiksha** | Brand recognition, distribution | Naukri's user base, SEO dominance | Actively retreating from study abroad; cited AI disruption as threat |
| **IDP / British Council** | Global institutional relationships | Direct university partnerships worldwide | Represent universities, not students; structural conflict of interest |

### 4.2 What a New Entrant Needs

1. **A non-commission revenue model.** Subscription (families pay for premium data/tools), freemium with paid personalization, or a marketplace model where the student is the customer, not the product. This is table stakes for trust.

2. **Proprietary outcome data.** Since government data doesn't cover international students, a new entrant must build its own dataset: alumni surveys, LinkedIn scraping, OPT/H-1B public records cross-referenced with university/program, partnerships with employers or career platforms. This is the hardest part — and the deepest moat.

3. **Real-time cost engine.** Not static tuition numbers but a dynamic calculator incorporating exchange rates, city-level living costs, visa fees, insurance, and hidden expenses — updated continuously.

4. **Regulatory compliance for loan comparison.** If showing loan comparisons, must comply with RBI's Digital Lending Directions 2025 (LSP registration, CIMS portal, data localization). This is a barrier to entry but also a moat once cleared.

5. **Community/peer layer.** Students trust peers over platforms. Build structured peer validation (verified alumni reviews, salary/job reports from recent graduates) rather than just a forum. Yocket proved the model but was acquired before it could evolve beyond community into data.

6. **AI-native architecture.** Skip the human counselor model entirely. Use AI for the 80% of queries that are informational (deadlines, requirements, cost comparisons) and reserve human expertise for the 20% that require judgment (profile evaluation, interview prep, visa complications).

### 4.3 Recent Signals of Market Timing

- **Leap's $65M Series E (Jan 2025)** and **$100M debt facility (Mar 2025)**: The biggest player is doubling down, validating the market. But they're expanding geographically, not solving the data/transparency gap.
- **Shiksha's retreat (Feb 2026)**: Creates a vacuum in India's largest study abroad content platform. Their SEO traffic and brand recognition are up for grabs.
- **Nearly half of all EdTech VC funding in Q1 2025** went to study abroad platforms — investors see this as an underserved market. ([source](https://easyvc.ai/blog/top-10-edtech-investors-2025-vcs-shaping-the-future-of-education/))
- **Indian edtech comeback**: After the Byju's-driven crash, edtech investment quintupled in H1 2025, with study-abroad services as a key growth area. ([source](https://www.outlookbusiness.com/start-up/investors/indian-edtech-start-ups-make-a-comeback-with-5x-funding-surge-in-h1-2025))
- **Outbound student decline**: Numbers are falling (908K in 2023 to 626K in 2025), but this is a feature, not a bug. The students still going are higher-intent, more cost-conscious, and more willing to pay for quality data. The market is concentrating, not disappearing.

---

## Key Takeaway

Nobody has cracked this because the business model that scales (commissions from universities) directly conflicts with the product that students need (honest ROI data and transparent loan comparison). The platforms that tried honest data (GradRight) couldn't scale distribution. The platforms that scaled distribution (Leverage, Shiksha, IDP) couldn't offer honest data without cannibalizing their revenue.

**What's different now:**

1. AI collapses the cost of personalized counseling from "800 employees" to "one engineering team"
2. Policy volatility across US, Canada, and UK makes data-driven decision tools essential, not optional
3. Indian families have shifted from prestige-seeking to ROI-seeking behavior
4. Shiksha's retreat + consultant distrust creates a trust vacuum
5. RBI's digital lending framework, while complex, creates a regulated path to loan comparison that didn't exist before 2025

The window is open because the structural barriers (data, trust, regulation) are all becoming solvable at the same time — but only for someone willing to build a non-commission business model from day one.
