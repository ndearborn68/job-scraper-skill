---
name: job-scraper
description: Multi-source job scraper pipeline. Searches Apify LinkedIn Jobs, Apify Career Site, and LeadMagic APIs based on user-provided ICP criteria, filters, deduplicates, enriches with LinkedIn applicant counts, company data, hiring managers (with email & mobile), and delivers to a Clay webhook. Use when the user needs to find job postings for any client or vertical.
allowed-tools:
  - mcp__apify__call-actor
  - mcp__apify__get-actor-output
  - Bash
  - Write
  - Edit
  - Read
  - WebFetch
  - WebSearch
---

# Job Scraper Pipeline

Reusable multi-source job search, filtering, enrichment, and delivery skill. Works for any client, any vertical, any ICP. **Every variable is collected per-run — nothing is hardcoded.**

---

## PHASE 0: CLIENT INTAKE FORM

Before running the pipeline, have the client (or user acting on behalf of client) fill out this form. Every answer maps directly to a pipeline variable. **All fields are required unless marked optional.**

### Client Intake Form

```
===============================================================
                    JOB SCRAPER — CLIENT INTAKE
===============================================================

1. CLIENT INFO
   ---------------------------------------------------------
   Client Name: _______________________________________________
   Client Industry/Vertical: __________________________________
   (e.g., Life Sciences Executive Search, IT Staffing, etc.)

2. TARGET ROLES — LEVELS
   ---------------------------------------------------------
   Check ALL seniority levels to include in the search:

   [ ] C-Level (CEO, CMO, CSO, CTO, COO, CHRO, CFO, etc.)
   [ ] President
   [ ] EVP (Executive Vice President)
   [ ] SVP (Senior Vice President)
   [ ] VP (Vice President)
   [ ] Head of ___
   [ ] Executive Director
   [ ] Senior Director
   [ ] Director
   [ ] Associate Director
   [ ] Senior Manager
   [ ] Manager
   [ ] Lead
   [ ] Fellow / Principal
   [ ] Other: _______________________________________________

3. TARGET ROLES — FUNCTIONAL AREAS
   ---------------------------------------------------------
   Check ALL functional areas to search for.
   These will be COMBINED with levels above to generate search titles.

   CLINICAL & MEDICAL:
   [ ] Clinical Development        [ ] Clinical Operations
   [ ] Clinical Research            [ ] Clinical Safety
   [ ] Clinical Pharmacology        [ ] Clinical Data Management
   [ ] Clinical Trial Management    [ ] Clinical Program Management
   [ ] Medical Affairs              [ ] Medical Science Liaisons (MSLs)
   [ ] Medical Writing              [ ] Medical Communications
   [ ] Medical Information          [ ] Drug Safety
   [ ] Pharmacovigilance (PV)       [ ] Biostatistics / Biometrics
   [ ] Translational Medicine       [ ] Epidemiology
   [ ] Outcomes Research            [ ] Evidence Based Medicine
   [ ] Risk Management              [ ] Experimental Medicine

   REGULATORY & QUALITY:
   [ ] Regulatory Affairs (Strategy)  [ ] Regulatory Affairs (CMC)
   [ ] Regulatory Affairs (Labeling)  [ ] Regulatory Affairs (Operations)
   [ ] Regulatory Affairs (International) [ ] Regulatory Affairs (Ad/Promo)
   [ ] Regulatory Affairs (CDX/Companion Dx) [ ] Quality Assurance (Corporate)
   [ ] Quality Assurance (GCP)        [ ] Quality Assurance (GLP)
   [ ] Quality Assurance (GMP)        [ ] Quality Control
   [ ] Compliance                     [ ] Microbiology

   COMMERCIAL & OPERATIONS:
   [ ] Commercial / Sales             [ ] Marketing
   [ ] Product Development            [ ] Manufacturing
   [ ] Supply Chain                   [ ] Technical Operations
   [ ] R&D / Research                 [ ] Bioprocess / Process Development
   [ ] Engineering                    [ ] Analytical Development

   HOSPITAL / HEALTHCARE PROVIDER:
   [ ] Physician                      [ ] Radiologist / Radiology
   [ ] Medical Director               [ ] Physician Recruiter
   [ ] Nursing Leadership             [ ] Hospital Administration

   OTHER: ___________________________________________________

4. THERAPEUTIC AREAS (optional — narrows search if provided)
   ---------------------------------------------------------
   [ ] Oncology / Immuno-Oncology   [ ] Hematology
   [ ] Immunology / Autoimmune      [ ] Rheumatology
   [ ] Neurology / CNS              [ ] Cardiovascular
   [ ] Infectious Disease           [ ] Respiratory / Pulmonology
   [ ] Ophthalmology                [ ] Rare Disease
   [ ] Cell / Gene Therapy          [ ] Metabolic
   [ ] Urology                      [ ] OB/GYN
   [ ] Dermatology                  [ ] Gastroenterology
   [ ] Pain / Migraine              [ ] Consumer Health
   [ ] Medical Devices              [ ] Diagnostics
   [ ] Biosimilars                  [ ] Other: ______________

5. TARGET INDUSTRIES
   ---------------------------------------------------------
   Include:
   [ ] Biotechnology                [ ] Pharmaceutical
   [ ] Medical Device               [ ] Diagnostics
   [ ] Health Tech                  [ ] Hospitals / Health Systems
   [ ] Consumer Health              [ ] CRO / CDMO
   [ ] Other: _______________________________________________

   Hard-Exclude:
   [ ] Staffing / Recruiting        [ ] IT Consulting
   [ ] Software / SaaS              [ ] Financial Services
   [ ] Other: _______________________________________________

6. COMPANY SIZE (employee headcount range)
   ---------------------------------------------------------
   Minimum: ________    Maximum: ________
   ABSOLUTE MINIMUM: 50 (no companies under 50 employees, ever)
   (Can specify different ranges per segment if needed)

   Segment-specific sizes (optional):
   Segment: _____________ Min: ______ Max: ______
   Segment: _____________ Min: ______ Max: ______

7. LOCATIONS (MANDATORY — STRICT ENFORCEMENT)
   ---------------------------------------------------------
   Country: _______________________________________________
   Allowed States/Regions (list ALL — jobs outside these are REMOVED):
   ____________________________________________________________
   ____________________________________________________________

   Remote jobs policy:
   [ ] Include remote jobs (no state required)
   [ ] Exclude remote jobs unless state is verifiable
   [ ] Exclude all remote jobs

8. SEARCH PARAMETERS
   ---------------------------------------------------------
   Time range (how recent): ________________________________
   Target total job count: _________________________________

9. SEGMENTS (optional — for categorizing results)
   ---------------------------------------------------------
   Segment 1: _________________ Target count: _____
   Segment 2: _________________ Target count: _____
   Segment 3: _________________ Target count: _____
   Segment 4: _________________ Target count: _____

10. TITLE EXCLUSIONS
    ---------------------------------------------------------
    Keywords to EXCLUDE from titles:
    ____________________________________________________________
    (e.g., Finance, Legal, IT, HR, Software, Sales)

    Exceptions to exclusions:
    ____________________________________________________________
    (e.g., "CHRO is allowed even though HR is excluded")

11. SALARY OVERRIDE (optional)
    ---------------------------------------------------------
    Keep jobs if salary >= $_________ regardless of title filters

12. DELIVERY
    ---------------------------------------------------------
    Clay Webhook URL: _________________________________________
    CSV backup location: ~/Desktop/ (default)

13. API KEYS
    ---------------------------------------------------------
    Apify: ___________________________________________________
    LeadMagic: _______________________________________________
    Explorium (optional): ____________________________________

14. HIRING MANAGER LOOKUP (optional)
    ---------------------------------------------------------
    Find hiring managers? [ ] Yes  [ ] No
    If yes, target HM titles:
    ____________________________________________________________
    (e.g., VP, SVP, President, C-level, Director HR/TA)
    HM departments to match:
    ____________________________________________________________

    Enrich HMs with email & mobile? [ ] Yes  [ ] No

15. SPECIFIC TITLE OVERRIDES (optional)
    ---------------------------------------------------------
    If you have exact titles to search (instead of level x function combos):
    ____________________________________________________________
    ____________________________________________________________
    ____________________________________________________________

===============================================================
```

### How Form Maps to Pipeline Variables

| Form Field | Pipeline Variable | Used In |
|-----------|------------------|---------|
| Client Name | `CLIENT_NAME` | CSV filename, reporting |
| Levels | `TITLE_LEVELS[]` | Title generation, filtering |
| Functional Areas | `FUNCTIONAL_AREAS[]` | Title generation, segment classification |
| Therapeutic Areas | `THERAPEUTIC_AREAS[]` | Title generation (optional narrowing) |
| Industries (Include) | `INCLUDE_INDUSTRIES[]` | Phase 4a filter |
| Industries (Exclude) | `EXCLUDE_INDUSTRIES[]` | Phase 4a filter |
| Company Size | `MIN_EMPLOYEES`, `MAX_EMPLOYEES` | Phase 2 search params, Phase 4d filter |
| Segment Sizes | `SEGMENT_SIZES{}` | Phase 4d per-segment size filter |
| Allowed Locations | `ALLOWED_LOCATIONS[]` | Phase 2 search params, Phase 4e filter |
| Remote Policy | `REMOTE_POLICY` | Phase 4e filter |
| Time Range | `TIME_RANGE` | Phase 2 search params |
| Target Count | `TARGET_COUNT` | Phase 9 selection |
| Segments | `SEGMENTS{}` | Phase 9 classification and selection |
| Excluded Keywords | `EXCLUDED_TITLE_KEYWORDS[]` | Phase 4c filter |
| Title Exceptions | `TITLE_EXCEPTIONS[]` | Phase 4c filter |
| Salary Override | `SALARY_THRESHOLD` | Phase 4f filter |
| Clay Webhook | `WEBHOOK_URL` | Phase 10 delivery |
| API Keys | `APIFY_KEY`, `LEADMAGIC_KEY`, `EXPLORIUM_KEY` | All API calls |
| HM Titles | `HM_TARGET_TITLES[]` | Phase 8c Explorium lookup |
| HM Departments | `HM_DEPARTMENTS[]` | Phase 8c Explorium lookup |
| Specific Titles | `OVERRIDE_TITLES[]` | Phase 2 (used instead of generated combos) |

---

## PHASE 1: GENERATE SEARCH TITLES

**If client provided `OVERRIDE_TITLES[]`:** Use those directly.

**Otherwise, generate titles by combining:**

```
SEARCH_TITLES = TITLE_LEVELS x FUNCTIONAL_AREAS
```

Example: If levels = [Director, VP] and areas = [Clinical Development, Regulatory Affairs], generate:
- Director Clinical Development
- Director Regulatory Affairs
- VP Clinical Development
- VP Regulatory Affairs

**If `THERAPEUTIC_AREAS[]` provided, also generate narrowed variants:**
- Director Clinical Development, Oncology
- VP Regulatory Affairs, Cardiovascular

**Title generation rules:**
- Generate the full cross-product but cap at ~50 unique search terms
- Prioritize the most common/searchable combinations
- Some titles have specific formats (e.g., "Head of Medical Affairs" not "Head Medical Affairs")
- Hospital/physician roles don't need level prefixes (e.g., just "Radiologist")

---

## PHASE 2: SEARCH — Run All API Sources

### Source A: Apify Advanced LinkedIn Job Search

**Actor ID:** `vIGxjRrHqDTPuE6M4`

Build the input from pipeline variables:
```json
{
  "titleSearch": ["<SEARCH_TITLES>"],
  "locationSearch": ["<ALLOWED_LOCATIONS as state names>"],
  "organizationEmployeesGte": "<MIN_EMPLOYEES>",
  "organizationEmployeesLte": "<MAX_EMPLOYEES>",
  "timeRange": "<TIME_RANGE>",
  "includeAi": true,
  "removeAgency": true,
  "descriptionType": "text",
  "limit": 200
}
```

**If many titles:** Split into multiple runs by segment/function group (max ~30 titles per run). Run in parallel.

**Time range mapping:** "24 hours" -> `"24h"`, "7 days" -> `"7d"`, "14 days" -> `"14d"`

### Source B: Apify Career Site Job Listing API

**Actor ID:** `s3dtSTZSZWFtAVLn5`

Same input structure but uses `liOrganizationEmployeesGte` / `liOrganizationEmployeesLte` for size filters.

### Source C: LeadMagic Jobs Finder API

**Endpoint:** `POST https://api.leadmagic.io/v1/jobs/jobs-finder`
**Auth:** `X-API-Key` header
**Response field:** `results` (not `data` or `jobs`)

```json
{
  "job_title": "<SINGLE_TITLE>",
  "country_id": "<COUNTRY_CODE>",
  "posted_within": "<DAYS>",
  "min_employees": "<MIN_EMPLOYEES>",
  "max_employees": "<MAX_EMPLOYEES>",
  "per_page": 50
}
```

**LeadMagic only accepts ONE title per request.** Pick 6-10 representative titles from `SEARCH_TITLES` and run sequentially.

### Execution Order

1. Start all Apify runs in parallel (up to 5 runs)
2. While Apify runs are processing, run LeadMagic calls sequentially
3. Poll Apify runs every 10 seconds until all SUCCEEDED
4. Fetch all datasets

---

## PHASE 3: NORMALIZE

Merge results from all sources into a common schema. Field mapping:

| Standard Field | Apify LinkedIn/Career Site | LeadMagic |
|---------------|---------------------------|-----------|
| Job URL | `url` | `application_url` |
| Title | `title` | `title` |
| Company Name | `organization` | `company.name` |
| Company Website | `linkedin_org_website` | `company.website_url` |
| Company LinkedIn URL | `https://linkedin.com/company/{linkedin_org_slug}` | `company.linkedin_url` |
| Industry | `linkedin_org_industry` | (not provided — look up via Phase 8a) |
| Date Posted | `date_posted` | `published_at` |
| Location | `locations_derived` | `location` / `states[].name` |
| Description | `description_text` | `description` |
| Salary Min | `ai_salary_minvalue` | `salary_min` |
| Salary Max | `ai_salary_maxvalue` | `salary_max` |
| # of Employees | `linkedin_org_employees` | (from Phase 8a enrichment) |
| Source | "linkedin" / "careersite" | "leadmagic" |

**Employee Count Source Priority:**
1. **Apify `linkedin_org_employees`** — matches what users see on LinkedIn (preferred)
2. **LeadMagic `employeeCount`** — systematically ~20-25% lower than LinkedIn, use as fallback only
3. **WebFetch on Company LinkedIn URL** — manual fallback if both above are missing

**Preserve ALL raw Apify `ai_` fields as nested data** for the final payload (see Phase 10).

---

## PHASE 4: FILTER

Apply filters in this order using pipeline variables:

### 4a. Industry Filter
- Include ONLY jobs where industry matches `INCLUDE_INDUSTRIES[]`
- Hard-exclude any job where industry matches `EXCLUDE_INDUSTRIES[]`
- If industry field is blank and company name doesn't contain excluded keywords, KEEP it

### 4b. Title Validation
Parse each title for:
- **Level term:** Match against `TITLE_LEVELS[]`
- **Function term:** Match against `FUNCTIONAL_AREAS[]`

Both must be present unless salary override applies.
Hospital/physician roles (Radiologist, Physician, etc.) are exempt from level requirement.

### 4c. Excluded Title Keywords
Remove jobs where title contains any keyword from `EXCLUDED_TITLE_KEYWORDS[]`.
Apply exceptions from `TITLE_EXCEPTIONS[]`.

### 4d. Company Size
- **ABSOLUTE MINIMUM: 50 employees.** No company under 50 employees is ever included, regardless of segment or other overrides.
- Remove jobs outside `MIN_EMPLOYEES` / `MAX_EMPLOYEES`.
- If `SEGMENT_SIZES{}` defined, apply per-segment size ranges (but never below 50).

### 4e. Location (STRICT ENFORCEMENT)
- Remove all jobs not in `ALLOWED_LOCATIONS[]`
- Every job MUST have a verifiable state/location that matches the allowed list
- Jobs listed as just "United States" or "Remote" with no specific state: handle per `REMOTE_POLICY`
- Jobs in locations NOT on the allowed list are removed — no exceptions, no "close enough"
- This filter applies to ALL segments equally
- **When running API searches:** Use `ALLOWED_LOCATIONS` in the `locationSearch` parameter to pre-filter at the API level

### 4f. Salary Override
If `SALARY_THRESHOLD` set, keep any job meeting that threshold regardless of title filter results.

### 4g. Staffing/Agency Filter
Always exclude companies with these keywords in the name: Staffing, Recruiting, Talent Acquisition, Recruitment, Placement, Personnel.

Also exclude known staffing firms: Randstad, Adecco, Robert Half, ManpowerGroup, Kelly Services, Aerotek, TEKsystems, Insight Global, Kforce, Hays, CyberCoders, Collabera, Beacon Hill.

---

## PHASE 5: DEDUPLICATE

1. **By Job URL** — exact match, keep first occurrence
2. **By Company Name + Job Title** — catches same posting across sources, keep the one with more data (salary, employees, etc.)

---

## PHASE 6: PARSE "REPORTS TO"

Scan each job description for reporting relationship patterns:
```
reports to the [TITLE]
reporting to the [TITLE]
report directly to the [TITLE]
reporting into the [TITLE]
supervised by the [TITLE]
this role reports to [NAME], [TITLE]
under the direction/supervision of the [TITLE]
```

Extract into `Reports To (from JD)` column. Leave blank if not found.

**VALIDATION RULES — apply after extraction:**
- Must contain at least one recognized title keyword (VP, Director, President, Chief, Head, Manager, Officer, SVP, EVP, CMO, CSO, etc.)
- Must be under 60 characters
- Must NOT contain sentence/action words (ensure, manage, maintain, support, develop, responsible, oversight, resolution, compliance, coordinate, collaborate)
- If extraction fails validation, set to blank — garbage data is worse than no data

---

## PHASE 7: ENRICH — LinkedIn Applicant Counts

For every job with a `linkedin.com/jobs/view` URL:

1. **WebFetch** the LinkedIn URL (or use requests with User-Agent)
2. Search response for applicant count patterns
3. If response has a specific count (e.g., "83 applicants") -> use that number
4. If response says "Be among the first 25 applicants" -> record as `<25`
5. If raw count is exactly `25` -> convert to `<25` (LinkedIn threshold)
6. Non-LinkedIn URLs -> leave blank

Process in batches of 10 parallel calls.

**KNOWN LIMITATION:** Unauthenticated scraping only sees the threshold message ("Be among the first 25 applicants"), not the real count. Logged-in users see the actual number (e.g., 38). For accurate counts, use a Claygent with browser MCP (see Appendix A).

---

## PHASE 8: ENRICH COMPANIES

### Phase 8a: LeadMagic Company Search

**For EVERY unique company, call the LeadMagic Company Search API.**

**Endpoint:** `POST https://api.leadmagic.io/v1/companies/company-search`
**Auth:** `X-API-Key` header with `LEADMAGIC_KEY`
**Cost:** 1 credit per company found (free if not found)

**Input priority:** Use `company_domain` first (most accurate), fall back to `profile_url` (LinkedIn slug), then `company_name`.

**Extract from response:**

| Field Needed | Response Field |
|-------------|---------------|
| # of Employees | `employeeCount` (fallback only — prefer Apify `linkedin_org_employees`) |
| Industry | `industry` |
| HQ City | `headquarter.city` |
| HQ State | `headquarter.geographicArea` |
| HQ Country | `headquarter.country` |
| Company Website | `websiteUrl` |
| Company LinkedIn URL | `url` |
| Revenue | `revenue_formatted` |
| Total Funding | `total_funding` |
| Founded | `foundedOn.year` |

**CRITICAL RULES:**
- `# of Employees` must NEVER be blank. Prefer `linkedin_org_employees` from Apify. Fall back to LeadMagic `employeeCount`. Last resort: WebFetch the Company LinkedIn URL.
- `Company Website` — map from LeadMagic `websiteUrl`. If missing, try WebSearch.
- `Company LinkedIn URL` — map from LeadMagic `url` field as fallback if not found from Apify.
- Dedupe API calls: if same company appears in multiple rows, call the API once and reuse.
- Cache results to avoid duplicate credit spend.
- After enrichment, RE-FILTER with verified industry and size data.

### Phase 8b: Company HQ Phone Number

For each unique company, find the main HQ phone number:

1. **WebSearch** for "{company name} headquarters phone number" (faster and more reliable than website scraping)
2. **Extract phone number** matching US format: (XXX) XXX-XXXX or XXX-XXX-XXXX or +1XXXXXXXXXX
3. If WebSearch fails, **WebFetch the company website** — look for phone numbers on main page, /contact, /about, /contact-us
4. Record in `Company HQ Phone` column. Leave blank only if truly not findable.

### Phase 8c: Hiring Manager Lookup via Explorium (if enabled)

**Only run if client provided `EXPLORIUM_KEY` and requested HM lookup.**

**Endpoint:** `POST https://api.explorium.ai/v1/prospects`
**Auth:** `api_key` header (NOT Bearer token): `headers={"api_key": "<EXPLORIUM_KEY>"}`
**OpenAPI docs:** `GET https://api.explorium.ai/openapi.json`

For each unique company, look up up to 10 potential hiring managers:

```json
{
  "mode": "full",
  "size": 10,
  "page_size": 10,
  "filters": {
    "company_name": {"values": ["<CLEANED_COMPANY_NAME>"]},
    "job_level": {"values": ["vp", "cxo", "director", "senior manager"]},
    "job_department": {"values": ["<DEPARTMENTS matched to segment>"]}
  }
}
```

**CRITICAL: COMPANY NAME SUFFIX STRIPPING**

Before querying Explorium, ALWAYS strip legal suffixes from company names. This is the single most impactful data quality step — without it, ~40-50% of companies will return zero results.

```python
import re

def clean_company_name(name):
    """Strip legal suffixes for Explorium queries."""
    suffixes = [
        r',?\s*Inc\.?$',
        r',?\s*LLC\.?$',
        r',?\s*Ltd\.?$',
        r',?\s*Corp\.?$',
        r',?\s*Corporation$',
        r',?\s*P\.?C\.?$',
        r',?\s*L\.?P\.?$',
        r',?\s*PLC\.?$',
        r',?\s*Co\.?$',
        r',?\s*Company$',
        r',?\s*Incorporated$',
        r',?\s*Limited$',
        r',?\s*Group$',
    ]
    cleaned = name.strip()
    for suffix in suffixes:
        cleaned = re.sub(suffix, '', cleaned, flags=re.IGNORECASE).strip()
    return cleaned
```

**Department mapping by segment:**
- Hospital -> `["healthcare"]`
- Clinical -> `["healthcare", "r&d"]`
- Commercial -> `["operations", "r&d", "manufacturing"]`

**Two-pass strategy for maximum coverage:**
1. First pass: Query with department filter (matches relevant HMs)
2. Second pass: For companies with <10 results, re-query WITHOUT department filter to fill gaps

**Extract per prospect:**

| Field | Source | IMPORTANT |
|-------|--------|-----------|
| Name | `full_name` | |
| Current Title | `job_title` | **USE `job_title`, NOT `experience[0]`!** |
| LinkedIn URL | `linkedin` | Prefix with `https://www.` if missing protocol |

**WARNING:** The `experience` field is a career history array (e.g., `["Senior scientist", "Research associate"]`). Using `experience[0]` returns a past/generic title, NOT their current role. Always use `job_title` for the real current title (e.g., "Chief Scientific Officer").

### Phase 8d: Hiring Manager Email & Mobile Enrichment (if enabled)

**Only run if client requested HM email/mobile enrichment.**

For each hiring manager found in Phase 8c, enrich with work email and mobile number.

#### Email: LeadMagic Email Finder

**Endpoint:** `POST https://api.leadmagic.io/email-finder`
**Auth:** `X-API-Key` header with `LEADMAGIC_KEY`
**Cost:** 1 credit per successful find (0 if not found)

```python
# Split full_name into first/last
parts = full_name.strip().split()
first_name = parts[0]
last_name = parts[-1] if len(parts) > 1 else ""

# Get domain from company website (strip protocol/www)
domain = company_website.replace("https://", "").replace("http://", "").replace("www.", "").split("/")[0]

resp = requests.post("https://api.leadmagic.io/email-finder",
    headers={"X-API-Key": LEADMAGIC_KEY, "Content-Type": "application/json"},
    json={"first_name": first_name, "last_name": last_name, "domain": domain})

data = resp.json()
email = data.get("email", "")
email_status = data.get("status", "")  # "valid", "catch_all", or "not_found"
```

**Only keep emails where `status` is `"valid"` or `"catch_all"`.** Discard `"not_found"`.

#### Mobile: LeadMagic Mobile Finder

**Endpoint:** `POST https://api.leadmagic.io/mobile-finder`
**Auth:** `X-API-Key` header with `LEADMAGIC_KEY`
**Cost:** 5 credits per successful find (0 if not found)

```python
resp = requests.post("https://api.leadmagic.io/mobile-finder",
    headers={"X-API-Key": LEADMAGIC_KEY, "Content-Type": "application/json"},
    json={"profile_url": linkedin_url})

data = resp.json()
mobile = data.get("mobile_number", "")
```

**Requires a LinkedIn URL.** Skip HMs without LinkedIn profiles.

**Typical results:** Expect ~45-55% email hit rate. Mobile hit rate is very low (~1-5%) for these seniority levels.

**Rate limiting:** Add 0.3s delay between calls to avoid throttling. Process sequentially per HM.

---

## PHASE 9: CLASSIFY & SELECT

### If `SEGMENTS{}` defined:
- Categorize each job into segments based on title/function keywords mapped to `FUNCTIONAL_AREAS[]`
- Select the target count per segment as specified
- **Priority for selection:** Has salary > Has "Reports To" > Has applicant count > Most recent

### If no segments:
- Select up to `TARGET_COUNT`
- Same priority ordering

---

## PHASE 10: DELIVER

### Clay Webhook
**Send each job as an INDIVIDUAL POST request — never a bulk array.**

```python
for job in final_jobs:
    requests.post(WEBHOOK_URL, json=payload, headers={"Content-Type": "application/json"})
    time.sleep(0.1)
```

### Payload Structure

Each webhook POST includes ALL of the following. Nested arrays/objects are sent as-is (not flattened):

**Core Fields:**
- Job URL
- Job Posting Title
- Job Posting Level (parsed)
- Job Posting Functional Title (parsed)
- Company Name
- Company Website
- Company LinkedIn URL
- Industry (verified via LeadMagic Company Search)
- Date Posted
- Job Posting Age (Days)
- Location
- Reports To (from JD)
- Salary Min
- Salary Max
- # of Employees (verified — never blank)
- Segment
- Source

**Enrichment Fields:**
- # Applicants (LinkedIn) — exact number or `<25`
- Company HQ Phone
- Total Funding

**Nested AI Data (from Apify — sent as arrays/objects, not strings):**
- AI Benefits — `[array of benefits]`
- AI Key Skills — `[array of skills]`
- AI Core Responsibilities — `string`
- AI Requirements Summary — `string`
- AI Experience Level — `string`
- AI Work Arrangement — `string`
- AI Work Arrangement Office Days — `string or null`
- AI Working Hours — `number or null`
- AI Education Requirements — `string or null`
- AI Visa Sponsorship — `boolean or null`
- AI Keywords — `[array of keywords]`
- AI Taxonomies — `[array]`
- AI Job Language — `string`

**Nested Hiring Managers Array (if Explorium enabled):**

```json
"Hiring Managers": [
  {
    "Hiring Manager Name": "James Richardson",
    "Hiring Manager Title": "Head of Medical Affairs",
    "Hiring Manager LinkedIn": "https://www.linkedin.com/in/...",
    "Hiring Manager Work Email": "jrichardson@sarepta.com",
    "Hiring Manager Email Status": "valid",
    "Hiring Manager Mobile": "",
    "Company Name": "Sarepta Therapeutics",
    "Company Website": "www.sarepta.com",
    "Company LinkedIn URL": "https://linkedin.com/company/sarepta",
    "Job URL": "https://linkedin.com/jobs/view/...",
    "Job Posting Title": "Associate Director, Clinical Operations",
    "Job Posting Level": "Associate Director",
    "Job Posting Functional Title": "Clinical Operations",
    "Industry": "Biotechnology",
    "# of Employees": 905,
    "Location": "Cambridge, MA",
    "Segment": "Clinical",
    "Company HQ Phone": "617.274.4000",
    "Total Funding": "2.5B",
    "Salary Min": "",
    "Salary Max": "",
    "# Applicants (LinkedIn)": "<25",
    "Date Posted": "2026-02-05",
    "Job Posting Age (Days)": 3,
    "Source": "linkedin",
    "Reports To (from JD)": ""
  },
  { "...next HM with same core data..." }
]
```

**Each HM object carries ALL core fields** so it can be written directly to a separate Clay table without cross-referencing.

### CSV Backup
Always save to: `~/Desktop/{CLIENT_NAME}_jobs_{YYYY-MM-DD}.csv`

### Report to User
After delivery, print:
- Total rows delivered
- Breakdown by segment (if applicable)
- Count with salary data
- Count with "Reports To"
- Count with applicant data
- Count with HQ phone
- Count with funding data
- Count with hiring manager data (if Explorium used)
- Total HM records (nested across all jobs)
- HMs with work email / valid email count
- HMs with mobile number
- Any rows with missing headcount (should be zero)
- Success/failure count for webhook delivery
- LeadMagic credits consumed and remaining balance

---

## PHASE 11: VERIFICATION

Confirm with user:
- [ ] Correct number of rows delivered
- [ ] All titles match ICP criteria (levels x functional areas)
- [ ] Zero excluded industries/companies
- [ ] All within headcount range (per-segment if applicable)
- [ ] **No companies under 50 employees — ever**
- [ ] All locations in `ALLOWED_LOCATIONS` — zero exceptions
- [ ] `# of Employees` filled for every row
- [ ] `# Applicants` uses `<25` notation where applicable
- [ ] No excluded function keywords in titles
- [ ] Nested AI data present in webhook payload
- [ ] Company HQ Phone populated where findable
- [ ] Company Website populated for every row
- [ ] Company LinkedIn URL populated for every row
- [ ] Hiring Manager names and titles look accurate (if Explorium used)
- [ ] HM work emails included in nested array (if email enrichment enabled)
- [ ] "Reports To" values are clean — only legitimate title references

---

## QUICK MODES

### Refresh Applicant Counts Only
If user says "just refresh applicant counts":
1. Read existing CSV
2. WebFetch each LinkedIn URL for fresh counts
3. Update CSV
4. Push all rows to provided webhook with all columns

### Add More Jobs
If user says "add more jobs" or "find more":
1. Ask what's missing (more of a segment, different titles, etc.)
2. Run only the needed API calls
3. Filter against existing CSV to avoid duplicates
4. Append new rows to CSV and push to webhook

### Re-run for New Client
If user says "run for a new client":
1. Present the Client Intake Form (Phase 0)
2. Collect all responses
3. Map to pipeline variables
4. Execute Phases 1-11 from scratch

---

## REFERENCE: TITLE TAXONOMY

This is a reference library of known title patterns across life sciences verticals. **Not all will apply to every client** — use only the levels and functional areas selected in the intake form.

### Level Terms (hierarchical)
```
C-Level: Chief Medical Officer, Chief Scientific Officer, Chief Commercial Officer, etc.
President
EVP (Executive Vice President)
SVP (Senior Vice President)
VP (Vice President)
Head of ___
Executive Director (Exec Dir)
Senior Director (Sr Dir)
Director (Dir)
Associate Director (Assoc Dir)
Senior Manager (Sr Mgr)
Manager (Mgr)
Lead
Fellow / Principal
```

### Functional Area Keywords (for title matching)
```
CLINICAL & MEDICAL:
  clinical development, clinical operations, clinical ops, clinical research,
  clinical safety, clinical pharmacology, clinical data management,
  clinical trial, clinical program, clinical supply, clinical affairs,
  medical affairs, medical science liaison, MSL, medical writing,
  medical communications, medical information, medical director,
  drug safety, pharmacovigilance, PV, drug surveillance,
  biostatistics, biometrics, translational medicine, translational development,
  epidemiology, outcomes research, evidence based medicine,
  risk management, experimental medicine, DMPK

REGULATORY & QUALITY:
  regulatory affairs, regulatory strategy, regulatory operations,
  regulatory science, regulatory submissions, RA,
  quality assurance, QA, quality control, QC,
  GCP, GLP, GMP, GxP, compliance, microbiology

COMMERCIAL & OPERATIONS:
  commercial, product development, manufacturing, supply chain,
  technical operations, tech ops, R&D, research, bioprocess,
  process development, engineering, analytical, formulation,
  drug delivery, operations

HOSPITAL / PROVIDER:
  radiologist, radiology, physician, interventional, neuroradiology,
  diagnostic imaging, nuclear medicine, radiation, oncology,
  medical director, physician operations, physician relations
```

### Therapeutic Area Tags (for narrowed searches)
```
oncology, immuno-oncology, I/O, hematology, immunology, autoimmune,
rheumatology, neurology, CNS, neurodegenerative, cardiovascular, CV,
infectious disease, respiratory, pulmonology, ophthalmology,
rare disease, cell therapy, gene therapy, metabolic, urology,
OB/GYN, dermatology, gastroenterology, GI, pain, migraine,
consumer health, medical devices, diagnostics, biosimilars
```

---

## NOTES & LESSONS LEARNED

### API Behavior
- **Every variable comes from the intake form** — never hardcode to a specific client
- Never hardcode API keys in scripts — accept from user at runtime
- Always overshoot the search (2-4x target count) to have enough after filtering
- LeadMagic does NOT return industry — cross-reference with Apify data or look up via LeadMagic Company Search
- LeadMagic Jobs Finder: response data is in the `results` field, not `data` or `jobs`
- LeadMagic: don't pass `null` for optional params — omit them entirely
- LeadMagic: only accepts ONE title per request
- LeadMagic: `experience_level` filter is too restrictive — avoid using it
- Apify runs take 1-5 minutes to complete — poll every 10s, don't wait blindly
- Clay webhooks: individual POST per row, not bulk. Creates new rows, cannot update existing. Need a fresh webhook URL for each new push.

### Data Quality
- `# of Employees` must NEVER be blank — always verify/fill via Apify `linkedin_org_employees` (preferred) or LeadMagic Company Search (fallback)
- **Employee count: Apify `linkedin_org_employees` matches LinkedIn. LeadMagic `employeeCount` is systematically ~20-25% lower.** Always prefer Apify.
- Applicant count of exactly 25 from LinkedIn = `<25` (threshold notation)
- **Unauthenticated LinkedIn scraping only shows "Be among the first 25 applicants" — real counts require authenticated session**
- Preserve and deliver ALL nested AI data from Apify (arrays, objects) — don't flatten to strings
- **Company Website must be populated for every row** — map from LeadMagic `websiteUrl`, fall back to Apify `linkedin_org_website`
- **Company LinkedIn URL must be populated for every row** — map from Apify `linkedin_org_slug`, cross-reference with LeadMagic `url` field
- Shell scripts: don't use `status` as a variable name in zsh (it's read-only)

### Explorium-Specific
- **ALWAYS strip legal suffixes** (Inc., LLC, Ltd., Corp., P.C., etc.) from company names before querying. Without this, ~40-50% of companies return zero results.
- **Use `job_title` for current title, NOT `experience[0]`.** The `experience` field is a career history array — `experience[0]` often returns a past or generic title. `job_title` returns the actual current role.
- LinkedIn URL: if `linkedin` field doesn't start with `http`, prefix with `https://www.`
- Two-pass strategy: first with department filter, second without for companies with <10 results
- Minimum 10 HMs per company target — re-query without filters if initial query returns fewer

### Hiring Manager Enrichment
- LeadMagic email-finder: 1 credit per successful find, 0 if not found. Expect ~45-55% hit rate.
- LeadMagic mobile-finder: 5 credits per successful find, 0 if not found. Expect ~1-5% hit rate for executive-level contacts.
- Need a valid company domain for email lookup — extract from Company Website field
- Split `full_name` into first/last: `parts[0]` = first, `parts[-1]` = last
- Only keep emails with status "valid" or "catch_all"

### Reports To Validation
- Regex extraction is aggressive — always validate extracted values
- Must contain a title keyword (VP, Director, President, Chief, Head, Manager, Officer, etc.)
- Must be under 60 characters
- Must not contain action/sentence words (ensure, manage, maintain, responsible, oversight, etc.)
- Garbage data is worse than blank — when in doubt, leave blank

---

## APPENDIX A: CLAYGENT PROMPT FOR LINKEDIN APPLICANT COUNTS

**Future enhancement:** For accurate LinkedIn applicant counts (beyond the `<25` threshold), use a Claygent with browser MCP that can access authenticated LinkedIn sessions.

**Prompt template for Claygent:**
```
Navigate to the LinkedIn job posting URL: {Job URL}
Look for the applicant count on the page. It may appear as:
- "X applicants" near the top of the job posting
- "Be among the first 25 applicants" (record as "<25")
- A number next to an applicant icon

Return ONLY the number (or "<25" if threshold message shown).
If the page is unavailable or the count cannot be found, return "N/A".
```

This requires a browser MCP server with an authenticated LinkedIn session. The Claygent approach bypasses the unauthenticated scraping limitation that always returns the threshold message.
