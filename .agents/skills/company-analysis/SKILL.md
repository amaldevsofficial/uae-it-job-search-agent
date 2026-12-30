---
name: company-analysis
description: >-
  Researches a specified company and produces a concise, source-backed brief on
  company profile, stability, work environment and culture, salary ranges,
  annual salary hike/appraisal details, benefits, and red flags. Use when the
  user asks to analyze a company, research an employer before applying or
  interviewing, or check a company's work environment and salary hikes.
---

# Company Analysis Skill

Follow the full playbook in [company_analysis_agent.md](../../../company_analysis_agent.md) whenever analyzing a company.

## Steps

1. **Confirm target scope:** Identify the company name, and use any optional role and location/region the user specified (defaulting to UAE/GCC context when relevant to this workspace).
2. **Gather evidence across compliant public sources** using `search_web`:
   - Company profile, parent group, size, funding/news, and stability/layoff signals.
   - Employee reviews and ratings (Glassdoor, Indeed, AmbitionBox, Reddit/community discussions) for work environment, management, hours/work mode, pros, and cons.
   - Compensation and **salary hike / appraisal** details (typical hike %, timing, bonus/variable pay, and GCC/UAE allowances if applicable).
   - Red flags (delayed pay, high turnover, visa/fee complaints, toxic culture, hike freezes, unverified domains).
3. **Verify quality & honesty:**
   - Never fabricate ratings, salaries, or hike percentages; mark missing items as `Not publicly reported` or `Insufficient public data`.
   - Note sample sizes and prefer recent data (last 12–24 months).
   - Include clickable source URLs for claims.
4. **Output the brief** using the **Standard Output Brief Template** from `company_analysis_agent.md`, including 3–5 tailored interview questions covering any gaps (e.g., appraisal cycle and hike history).
