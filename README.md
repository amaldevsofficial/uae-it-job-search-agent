# UAE IT Job Search & Company Analysis Agents

An AI-powered, **ToS-compliant** two-agent career research suite that:
1. **Job Search Agent (`job_search_agent.md`)** — Discovers, filters, deduplicates, and tracks **IT jobs in the UAE (Dubai, Abu Dhabi, Sharjah, Ajman)** for **0–5 years of experience** across leading regional and global portals.
2. **Company Analysis Agent (`company_analysis_agent.md` + `.agents/skills/company-analysis/SKILL.md`)** — Researches target employers for **company stability, work environment & culture, salary bands, annual salary hike/appraisal cycles, GCC benefits, and red flags** before you apply or interview.

> Built to demonstrate practical **agentic workflow design**: structured requirements gathering, multi-source compliant ingestion, reusable Agent Skills (`SKILL.md`), deduplication, safety/scam filtering, transparent evidence-backed reporting, and spreadsheet automation.

---

## Architecture

```mermaid
flowchart LR
    A["Multi-Source Discovery<br/>(Indeed UAE, Bayt, Naukrigulf,<br/>Dubizzle, Tanqeeb, Careerjet)"] --> B["Ingestion Layer<br/>(Web Search & Gmail Job Alerts)"]
    B --> C["Agent 1: Job Search Agent<br/>- Filter: UAE & 0-5 Yrs IT<br/>- Deduplicate across portals<br/>- Scam & fee checks<br/>- Eligibility notes"]
    C --> D["Structured Output<br/>(CSV Snapshot & Google Sheets)"]
    D --> E["Agent 2: Company Analysis Agent<br/>(.agents/skills/company-analysis)<br/>- Culture & ratings<br/>- Salary & annual hike %<br/>- Benefits & red flags<br/>- Tailored interview questions"]
```

---

## What This Project Demonstrates

1. **Compliance-First Design** — Major GCC portals (Bayt, GulfTalent, Naukrigulf, LinkedIn) restrict automated scraping and lack public APIs. This agent explicitly documents those constraints in [`docs/gcc-job-portals-brief.md`](docs/gcc-job-portals-brief.md) and relies on compliant channels (native Gmail job alerts + search-indexed listings).
2. **Domain-Specific Filtering** — Targets entry-to-mid level UAE IT roles:
   - IT Support / Helpdesk / Desktop & Field Support
   - System Administration / Network Engineering
   - Cloud / DevOps / SRE (Azure, AWS, Docker, Kubernetes, CI/CD)
   - Cybersecurity / SOC Analyst (L1/L2, Entra ID, M365 Security, SIEM)
   - Data Analytics / General IT
3. **Data Integrity & Transparency** — Exact published salaries are recorded verbatim. When a listing omits salary, the agent marks it as `Not listed` with an explicit market-benchmark estimate rather than fabricating numbers.
4. **Safety & Localization Checks** — Flags visa/recruitment fee scams, unverified employer domains, *Emiratization* eligibility notes, and Arabic language preferences.
5. **Reusable Playbook & Automation Ready** — [`job_search_agent.md`](job_search_agent.md) encapsulates the schema, prompt instructions, and checklist so the workflow can be run on demand or scheduled daily/weekly.

---

## Repository Structure

```text
.
├── README.md                                  # Project overview, architecture & showcase
├── job_search_agent.md                        # Agent 1: UAE IT job search playbook
├── company_analysis_agent.md                  # Agent 2: Company research & hike analysis playbook
├── .agents/
│   └── skills/
│       └── company-analysis/
│           └── SKILL.md                       # Packaged reusable Antigravity Agent Skill
├── docs/
│   └── gcc-job-portals-brief.md               # Research brief on GCC/UAE job portals & ToS notes
├── data/
│   └── uae_it_jobs_2026-12-30.csv             # Sample run output (25 deduplicated UAE IT roles)
└── .gitignore                                 # Ignores lock files, credentials & local artifacts
```

---

## Agent 2: Company Analysis Agent & Skill

Defined in [`company_analysis_agent.md`](company_analysis_agent.md) and packaged as a reusable skill in [`.agents/skills/company-analysis/SKILL.md`](.agents/skills/company-analysis/SKILL.md):

- **Company Profile & Stability:** Parent group, headquarters/local offices, size, ownership, recent growth/layoffs.
- **Work Environment & Culture:** Ratings (Glassdoor, Indeed, AmbitionBox), work mode/hours, pros & cons, management style, and Emiratization context.
- **Compensation & Annual Salary Hike Details:** Role salary bands, appraisal cycle timing, reported annual hike %, promotion bumps, bonuses, and UAE allowances (housing, transport, flight ticket, medical, gratuity, visa).
- **Legitimacy & Red Flag Check:** Delayed pay, high turnover, visa/passport/fee violations, toxic culture, hike freezes, unverified domains.
- **Output Brief:** Standardized markdown report with source citations, data-confidence rating, and 3–5 tailored interview questions covering gaps or risks.

---

## Output Schema (Google Sheets / CSV)

| Column | Purpose |
| --- | --- |
| `Job Title` | Normalized role title |
| `Company` | Employer or staffing agency name |
| `Category` | IT domain (`IT Support`, `SysAdmin`, `Networking`, `Cloud / DevOps`, `Cybersecurity`, `Data`) |
| `Area / Location` | Emirate & district (e.g., Business Bay, Dubai; Abu Dhabi; Sharjah) |
| `Experience` | Years required (filtered to 0–5 yrs) |
| `Salary (AED/month)` | Published salary or `Not listed` + labeled market benchmark |
| `Source Portal` | Originating job portal |
| `Job Description & Responsibilities` | Concise summary of duties |
| `Key Skills / Details` | Extracted ATS keywords & certifications |
| `Notes / Eligibility` | Scam checks, contract notes & localization flags |
| `Date Checked` | ISO date (`YYYY-MM-DD`) |
| `Portal URL` | Link to the portal listing / search |

---

## Sample Snapshot (`2026-12-30`)

The included dataset [`data/uae_it_jobs_2026-12-30.csv`](data/uae_it_jobs_2026-12-30.csv) captures **25 deduplicated UAE IT roles** across 6 portals:

- **Dubizzle** (listings with published AED ranges: e.g., *IT Support Engineer*, Business Bay — AED 4,000–5,999; *Pre-sales Network Engineer* — AED 4,000–5,999 + commission)
- **Indeed UAE** (e.g., *Junior Azure System Administrator* at Avanza Solutions; *IT Operations & Support* at The Emirates Group; *IT Officer / SysAdmin* in Abu Dhabi)
- **Bayt** (e.g., *IT End User Support*, *IT Field Support Engineer L2*, *Data Analyst | Corporate Services* at Al Futtaim Group)
- **Naukrigulf** (e.g., *IT Support Executive*, *Infrastructure / Service Desk Support*, *DevOps / SRE Engineer*)
- **Careerjet UAE** (e.g., *SOC Analyst L2*, *Cybersecurity Engineer — M365 & Identity*, *Platform Engineer / SRE*)
- **Tanqeeb** (e.g., *Data Analyst* across Sharjah & Abu Dhabi)

---

## How to Use / Extend

1. **Import to Google Sheets:** Upload `data/uae_it_jobs_2026-12-30.csv` or connect the Google Sheets CLI/API to append new runs automatically.
2. **Enable Gmail Alert Ingestion:** Subscribe to daily job alerts on Bayt, GulfTalent, Naukrigulf, LinkedIn, and Indeed, and run the agent playbook to parse, deduplicate, and append new alerts.
3. **Schedule Recurring Runs:** Run the workflow on a daily/weekly schedule using your preferred agent scheduler or CI workflow.

---

## License & Disclaimer

Job listings change frequently — always verify live posting status, salary terms, and employer legitimacy directly on the source portal before applying. Legitimate UAE employers never charge candidates visa or recruitment fees.
