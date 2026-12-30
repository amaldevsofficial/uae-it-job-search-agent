# Company Analysis Agent

Reusable playbook for researching a specified company and producing an evidence-backed brief covering **company overview, work environment & culture, compensation & salary hike details, benefits, stability, and red flags** — designed as a companion to [`job_search_agent.md`](./job_search_agent.md).

## Inputs
- **Company Name** *(required)* — e.g., *Al Futtaim Group*, *Avanza Solutions*, *The Emirates Group*
- **Target Role / Department** *(optional)* — narrows salary, team culture, and hike benchmarks (e.g., *IT Support*, *SOC Analyst L2*, *Azure SysAdmin*)
- **Location / Region** *(optional, default: UAE / GCC)* — focuses reviews, labor policies, and pay ranges on the relevant office/country

## Information to Gather

### 1. Company Profile & Business Stability
- Official website, legal/trading name, headquarters, UAE/GCC office locations
- Industry, core products/services, parent group or ownership (private, public, government/semi-gov)
- Approximate headcount, years in operation, recent growth, expansion, funding, or layoff news
- Key clients/partners and market reputation

### 2. Work Environment & Culture
- Overall employee ratings (Glassdoor, Indeed, AmbitionBox, Blind/Reddit where available)
- Work-life balance, working hours, weekend policy, and shift/on-call expectations
- Work mode: on-site, hybrid, or remote policy
- Management style, hierarchy, team collaboration, and learning/growth opportunities
- Attrition, job security, and common **pros** vs. **cons** cited by current/former employees
- Diversity, inclusion, and localization/nationalization context (e.g., Emiratization environment where relevant)

### 3. Compensation & Salary Hike Details
- Reported salary bands for the target role (or company-wide IT/corporate bands if no role is given), clearly tagged with currency and period (e.g., `AED/month`, `INR/year`)
- **Annual appraisal / hike cycle:** frequency (annual, bi-annual, or irregular), typical timing (e.g., Q1/April)
- **Reported hike percentages:** average annual increment, high-performer range, promotion hike range (or note explicitly if hikes are *frozen*, *inconsistent*, or *not publicly reported*)
- Variable pay, annual bonuses, performance incentives, commissions, and overtime pay policies
- **GCC / UAE-specific allowances** (when applicable): housing, transport, annual flight ticket, medical insurance (self vs. family), schooling, gratuity/end-of-service terms, visa & relocation coverage

### 4. Legitimacy & Red Flag Check
- Verify official domain, career page, and physical office address
- Flag patterns in employee reviews or news:
  - Delayed salaries or unpaid overtime
  - High turnover / sudden restructurings / recent layoffs
  - Visa holding / passport retention / recruitment fee reports (illegal in UAE/GCC)
  - Toxic management, micromanagement, or weak HR support
  - Poor hike history (e.g., 0–3% hikes or multi-year freezes)
  - Mismatched/unverified recruiter email domains

## Compliant Sources Strategy
Use public, search-indexed sources and official disclosures (do **not** bypass logins, paywalls, CAPTCHAs, or anti-scraping controls):
1. **Official Sources:** Company website, career page, press releases, LinkedIn public company page, investor/annual reports (if public).
2. **Employee Reviews & Ratings:** Glassdoor, Indeed Company Reviews, AmbitionBox, Payscale, Levels.fyi, Comparably, Fishbowl/Blind snippets.
3. **Regional & Community Signals:** GulfTalent/Bayt/Naukrigulf public company profiles and salary pages, Reddit (`r/dubai`, `r/UAE`, `r/cscareerquestions`, etc.), news articles (Gulf News, Khaleej Times, Arabian Business, TechCrunch, etc.).
4. **Legitimacy & Registry Checks:** Domain check, corporate group linkage, verified office locations, recent layoff/legal news.

## Standard Output Brief Template

Return the final report in this structure:

```markdown
# Company Brief: <Company Name>
**Location:** <Primary HQ / Target Office> | **Industry:** <Industry> | **Date Checked:** <YYYY-MM-DD>
**Overall Verdict:** <Strong Fit / Proceed with Caution / Mixed / High Risk> — <1-line summary>

## 1. Quick Snapshot
| Field | Details |
| --- | --- |
| Full Name / Parent Group | ... |
| Headquarters & Local Offices | ... |
| Size & Founded | ... |
| Ownership Type | Public / Private / Semi-Gov / Startup |
| Recent News / Stability | Hiring, growth, funding, or layoff signals |
| Official Website | URL |

## 2. Work Environment & Culture
- **Ratings Summary:** Glassdoor `X.X/5` (`N` reviews) | Indeed `X.X/5` (`N` reviews) | AmbitionBox `X.X/5` (`N` reviews) *(only include ratings found)*
- **Work Mode & Hours:** On-site / Hybrid / Remote; typical hours / shifts
- **Management & Growth:** ...
- **Common Pros:**
  - ...
- **Common Cons:**
  - ...

## 3. Salary, Benefits & Hike Details
- **Role Salary Range (<Role or General>):** <Reported range or "Not publicly listed">
- **Annual Hike / Appraisal Cycle:** <Reported typical % range, timing, promotion bump, or "Insufficient public data">
- **Bonuses & Variable Pay:** ...
- **Benefits & Allowances:** Medical, housing/transport, flights, leave, gratuity/visa *(note what is verified vs. typical)*

## 4. Red Flags & Risks
- <Bullet list of verified risks, or "No major public red flags found">

## 5. Questions to Ask in the Interview
- <3–5 tailored questions based on gaps/risks found, e.g., appraisal cycle, on-call pay, team tenure>

## 6. Sources & Data Confidence
- **Confidence:** High / Medium / Low *(based on review volume, recency, and source diversity)*
- **Sources:**
  - [Source Title](URL)
```

## Quality & Transparency Rules
- **Never fabricate numbers:** If salary ranges, ratings, or annual hike percentages are not publicly available, write `Not publicly reported` / `Insufficient public data` rather than guessing.
- **Label estimates clearly:** Separate exact reported figures from industry/regional benchmarks.
- **Prioritize recency:** Prefer reviews, news, and salary data from the last 12–24 months and note the date/period when older data is cited.
- **Cite every key claim:** Include links to the specific review pages, news articles, or official pages used.
- **Flag review bias:** Note small sample sizes (e.g., `< 10` reviews) or unusually polarized reviews (possible fake positive reviews or single disgruntled team).

## How to Run
- **Single company:** Ask in chat: *"Analyze `<Company Name>` for `<Role>` in `<Location>`."*
- **Batch from your job sheet:** Ask: *"Analyze the top companies from `uae_it_jobs_2026-12-30.csv` and compare their work environment and salary hike details."*
