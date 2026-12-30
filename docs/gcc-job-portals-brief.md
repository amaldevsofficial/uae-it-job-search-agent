# Gulf (GCC) Job Websites — Brief for Job Search Agent

Brief overview of the major job portals, aggregators, classifieds, and government platforms serving the Gulf Cooperation Council (**UAE, Saudi Arabia, Qatar, Kuwait, Oman, Bahrain**), along with practical considerations for designing a job-search agent.

---

## 1. Major Regional Job Portals (All GCC)

### Bayt.com
- **URL:** `https://www.bayt.com`
- **Best for:** Broadest coverage across all industries, nationalities, and experience levels in MENA/GCC.
- **Key features:** Largest homegrown regional portal; supports English and Arabic CVs; salary reports; native email/app job alerts.
- **Agent notes:** No open public API or public RSS feeds; enterprise APIs are restricted. Uses aggressive bot mitigation (e.g., Cloudflare challenges, browser fingerprinting) and disallows bulk scraping of search pages in `robots.txt`/ToS.

### GulfTalent
- **URL:** `https://www.gulftalent.com`
- **Best for:** Mid-to-senior professionals, executives, engineering, IT, finance, and management roles.
- **Key features:** Strong recruiter network with multinational corporations and top-tier local firms; detailed search filters; salary indicators and market trends.
- **Agent notes:** Explicitly prohibits automated scripts and mass data harvesting in ToS. No public API; relies on user-configured email job alerts.

### Naukrigulf
- **URL:** `https://www.naukrigulf.com`
- **Best for:** Expats relocating to the GCC (especially South Asian professionals) and high-volume roles in IT, engineering, sales, oil & gas, and construction.
- **Key features:** Gulf-focused subsidiary of Naukri.com; large volume of technical and operational openings; regional recruiter outreach tools.
- **Agent notes:** Strict anti-scraping Terms of Service; no public API/RSS. Best monitored via email job alerts or sanctioned feeds.

### foundit Gulf (formerly Monster Gulf)
- **URL:** `https://www.founditgulf.com`
- **Best for:** IT, engineering, sales, and corporate support roles across all six GCC countries.
- **Key features:** Regional branch of foundit; standard profile matching and job alerts.

### Tanqeeb
- **URL:** `https://www.tanqeeb.com`
- **Best for:** Broad discovery across smaller local boards and company career pages.
- **Key features:** Job aggregator/search engine pulling listings across Saudi Arabia, UAE, Qatar, Kuwait, Oman, and Bahrain into a single index.
- **Agent notes:** Useful reference for seeing which smaller boards and employers are actively hiring across GCC markets.

---

## 2. Global Platforms with Heavy GCC Presence

### LinkedIn Jobs
- **Best for:** White-collar, corporate, tech, and multinational roles — especially in the UAE, Saudi Arabia, and Qatar.
- **Key features:** Primary sourcing platform for regional recruiters (*LinkedIn Recruiter*); direct company postings and Easy Apply.
- **Agent notes:** Strict anti-automation policies; avoid automated scraping or unauthorized auto-applying to protect user accounts.

### Indeed (UAE / GCC)
- **Best for:** Mix of entry-level, hospitality, retail, and corporate positions.
- **Key features:** Aggregates employer career pages and agency postings; company reviews; salary comparisons; daily job alerts.

---

## 3. Local Classifieds & Community Portals

### Dubizzle (UAE & Regional Equivalents)
- **Best for:** Local, immediate-start roles including admin, retail, hospitality, drivers, and blue-collar positions.
- **Agent notes:** High volume of SME listings; requires stronger spam/scam filtering than enterprise boards.

### Qatar Living Jobs
- **URL:** `https://www.qatarliving.com` (Jobs section)
- **Best for:** Local job listings, corporate openings, and freelance roles in Doha and across Qatar.

---

## 4. Official Government & Public-Sector Portals

Many public-sector, semi-government, and nationalization-quota roles are posted exclusively on official portals or directly on corporate career pages.

| Country | Key Portals & Hiring Notes |
| --- | --- |
| **UAE** | **Dubai Careers** (Dubai gov & semi-gov entities); **UAE Government Portal** (`https://u.ae`) links to federal (FAHR) and emirate-level portals (Abu Dhabi, Sharjah, Ajman *Kawader*). |
| **Saudi Arabia** | **Jadarat** (`https://jadarat.sa`) — Unified National Employment Platform managed by MHRSD & HRDF for public and private sectors. Nationalization (*Saudization / Nitaqat*) rules affect eligibility for many roles. |
| **Qatar** | Semi-government leaders (e.g., QatarEnergy, Hamad Medical Corporation, Qatar Foundation, Qatar Airways) strongly favor direct applications on their own corporate career sites. |
| **Kuwait, Oman & Bahrain** | Private-sector online listings concentrate on Bayt, GulfTalent, Naukrigulf, and Tanqeeb; government/large banking/aviation firms prefer direct portals. |

---

## 5. Design Considerations for the Job Search Agent

1. **Prefer compliant ingestion channels:**
   - Because Bayt, GulfTalent, and Naukrigulf block automated scraping and lack public APIs/RSS, the most reliable and low-risk ingestion pattern is **parsing native email job alerts** sent to a dedicated inbox (Gmail/IMAP).
   - Complement alerts with **direct monitoring of target companies' official career pages / ATS feeds** (which are often structured and public).
2. **Deduplication:**
   - GCC listings frequently appear simultaneously on Bayt, Indeed, Tanqeeb, and the employer's site. Deduplicate on normalized `(company, title, location, posted_date)` or fuzzy-matched job descriptions.
3. **Eligibility & localization filtering:**
   - Track nationality/nationalization restrictions (*Emiratization*, *Saudization / Nitaqat*), Arabic language requirements, visa/relocation status (in-country vs. overseas), and license/certification requirements.
4. **Scam detection:**
   - Flag any listing or recruiter message that asks for visa, recruitment, or processing fees, or uses unverified email domains that don't match the employer. Legitimate GCC employers never charge candidates recruitment fees.
5. **ATS & keyword alignment:**
   - GCC employers screen heavily with keyword-based ATS filters; store extracted required skills/keywords per role so the agent can rank fit and suggest tailored CV updates.
