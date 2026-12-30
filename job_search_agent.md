# UAE IT Job Search Agent (0–5 Years Experience)

Reusable playbook for searching leading UAE job portals, filtering IT roles for **0–5 years of experience**, deduplicating results, flagging scams/eligibility rules, and updating Google Sheets.

## Target Profile
- **Location:** UAE (Dubai, Abu Dhabi, Sharjah, Ajman, Northern Emirates)
- **Experience:** 0–5 years (Entry-level, Junior, Associate, Mid-level)
- **Focus Areas:**
  - IT Support / Helpdesk / Desktop Support / Field Support
  - System Administration / Network Engineering / Infrastructure
  - Cloud / DevOps / SRE (Azure, AWS, Docker, Kubernetes, CI/CD)
  - Cybersecurity / SOC Analyst (L1/L2, Entra ID, M365 Security, SIEM)
  - Data Analyst / General IT

## Sources & Ingestion Strategy (aligned with `local.md`)
1. **Email Job Alerts (Recommended compliant channel):**
   - Set up daily/weekly alerts on **Bayt.com**, **GulfTalent**, **Naukrigulf**, **LinkedIn Jobs**, **Indeed UAE**, and **foundit Gulf** sending to Gmail.
   - This avoids anti-scraping/ToS blocks while capturing direct job URLs and full descriptions.
2. **Web Search / Aggregator Discovery:**
   - Query `ae.indeed.com`, `bayt.com/en/uae/jobs`, `naukrigulf.com`, `founditgulf.com`, `tanqeeb.com`, `dubai.dubizzle.com/jobs`, `careerjet.ae`, and `linkedin.com/jobs`.
   - Government/semi-gov portals: **Dubai Careers**, **UAE Government Portal (`u.ae`)**.

## Google Sheet Schema
| Column | Description |
| --- | --- |
| `Job Title` | Exact or normalized role title |
| `Company` | Employer or recruitment agency name |
| `Category` | IT Support / SysAdmin / Networking / Cloud / DevOps / Cybersecurity / Data |
| `Area / Location` | Emirate & district (e.g., Business Bay, Dubai; Abu Dhabi; Sharjah) |
| `Experience` | Required years (filtered to 0–5 yrs) |
| `Salary (AED/month)` | Listed salary if published, otherwise `Not listed` with optional benchmark note |
| `Source Portal` | Portal where the listing was found |
| `Job Description & Responsibilities` | Concise summary of duties |
| `Key Skills / Details` | Extracted ATS keywords & certifications (e.g., AD, M365, CCNA, Azure, SIEM) |
| `Notes / Eligibility` | Emiratization/Arabic/visa/scam check notes |
| `Date Checked` | ISO date (`YYYY-MM-DD`) |
| `Portal URL` | Direct link to listing or portal search |

## Quality & Safety Checklist
- **Deduplicate** on normalized `(company, title, location)` across portals (Bayt / Indeed / Tanqeeb frequently mirror the same job).
- **Scam Check:** Flag any listing requesting visa, processing, or recruitment fees, or using suspicious personal email domains.
- **Eligibility Check:** Note if a role specifies *Emiratization (UAE Nationals only)*, *Arabic fluency*, or *in-country visa required*.
- **No Fabricated Salaries:** Only record exact salaries from listings; clearly label estimates as market benchmarks.

## How to Re-Run or Automate
- **Manual run:** Ask in chat: *"Run my UAE IT job search agent and append new 0–5 year jobs to my Google Sheet."*
- **Gmail alert ingestion:** Ask to scan Gmail job-alert emails from Bayt/GulfTalent/Naukrigulf/Indeed/LinkedIn and append new roles.
- **Scheduled automation:** Use `/schedule` (or `/automation`) to run this workflow daily or weekly automatically.
