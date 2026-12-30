# Target Company Research → Excel Tracker
### Reusable Prompt Template (Section 1: Detailed Company Pull)

Copy everything below into a new Claude chat. Fill in the fields at the top, delete anything you don't need, and send it. Works for any purpose — job search, sales prospecting, partnership scouting, investment research, vendor evaluation, etc.

**This template covers Section 1 of the tool only.** If you want a wide, cheap candidate list to prune by hand first (Section 2 — Bulk Company Pull), use the web form (`prompt_builder.html`) for that, or ask Claude directly to build one from this file as a starting point. The standalone LinkedIn Contact Enrichment step (Section 3) has its own fill-in block at the end of this file.

---

## FILL THIS IN

**Starting point** *(fill in whichever of these you actually have — one is enough, use as many as apply)*

- **Company(s) you know** (current employer, former employer, a competitor, anyone): `[Company name(s), or leave blank]`
- **Industry / field, in plain language** — the companies you want to find, as one phrase: [specialty] + [type of business] + for [customers]: `[e.g. "cloud migration consulting for mid-size healthcare companies" / "executive search and leadership development firms for manufacturers" / "tax and audit services for family-owned businesses" — or leave blank]`
- **NAICS code(s), if you already happen to know them:** `[leave blank if unknown — Claude will infer per-company codes later]`

**Exclude these companies** *(optional — leave out entirely even if they'd otherwise match)*
`[Company name(s), or leave blank]`

**Limit to company size — optional** *(e.g. "under 1,000 employees" — leave blank to include all sizes)*
`[Size filter, or leave blank]`

**Limit to a location radius — optional** *(enter a ZIP code and a radius to restrict results to companies headquartered within that distance; leave the ZIP blank for no distance restriction — separate from "Preferred location / work arrangement" below, which is about your own preferences, not a company-distance filter)*
`[ZIP code, or leave blank]`
`[Radius in miles — default 100 if a ZIP is given]`

**Discovery Scope** *(this controls what Claude actually does with the above)*
`[Find new companies / Just enrich the companies I listed — default: Find new companies]`

**Roughly how many candidates to gather during discovery — optional**
`[e.g. 15–30 — or leave blank for Claude's judgment]`

**Include secondary/adjacent NAICS codes on each company?** *(broadens each company's classification tagging to include supplier/vendor/related-industry codes — this doesn't change how companies are found, only how they're tagged)*
`[Yes / No — default Yes if left blank]`

**Use a two-tier target list? — optional** *(only meaningful if Discovery Scope above is "Find new companies" — ignored otherwise, since there's no discovered pool to rank in enrich-only mode)*
`[Yes / No — default No if left blank]`
`If yes — Tier 1 size (full detail): [default 25]`
`If yes — Tier 2 size (lighter detail): [default 75]`

**What is this list for?** *(tells Claude how to fill in "Category," "Key Contact," "Opportunity Fit," and "Why This Fits")*
`[e.g. "job search targets for a VP of Sales role" / "prospective customers for our SaaS product" / "potential acquisition targets" / "partnership candidates"]`

**Preferred location / work arrangement — optional:**
`[e.g. "Texas or remote" / "must have EU presence" / leave blank if no preference]`

**Your background — optional** *(paste resume, CV, bio, LinkedIn summary, or a few lines of relevant experience — no length limit, but a tight paragraph of highlights tends to work better than a full multi-page document; sharpens Suggested Job Title Keywords and Warm Introduction Path)*
`[e.g. "15 years in IT infrastructure and cloud, former Cognizant and Infosys" — or leave blank]`

**Include full visual formatting in the tracker?** *(color-coded rating columns, computed Suggested Priority Rank, clickable Website links, autofilter, frozen panes, zebra striping, Notes/Summary tabs)*
`[Yes / No — default Yes if left blank. "No" gets you a plain data-only spreadsheet instead.]`

**Add a Job Posting Quick Links tab?** *(one-click LinkedIn Jobs, Indeed, and Google Jobs search links per company, built from Company + Suggested Job Title Keywords — a search-link generator, not real postings data)*
`[Yes / No — default Yes if left blank]`

**Add a Job Post Finder tab?** *(simpler companion tab: just Company Name and the full Suggested Job Title Keywords cell, no formulas or links — for pasting into whatever job board you actually want to use)*
`[Yes / No — default Yes if left blank]`

**Add an Outreach Contacts tab?** *(Company, Contact Name, Title, then Warm Introduction Path and Category — columns A–C paste into the companion Outreach Message Builder tool)*
`[Yes / No — default Yes if left blank]`

**Add an Industry Events & Forums tab?** *(real, upcoming conferences and trade shows relevant to your industry/purpose — one row per event, not per company; the Relevant To field reuses your Category column)*
`[Yes / No — default Yes if left blank]`
`How far ahead: [Next 6 months / Next 12 months / Any upcoming — default 12 months]`

**Add a Company Activity & Events tab? — optional** *(different from the tab above: one row per COMPANY, not per event — recent LinkedIn activity, podcast/webcast appearances, and upcoming events/tradeshows that specific company is attending or speaking at. Harder to verify reliably than a public conference calendar, so it defaults off. Same honesty standard applies — expect "No recent public activity found" for many companies rather than invented activity.)*
`[Yes / No — default No if left blank]`
`How far back for recent activity: [Last 30 days / Last 90 days / Last 6 months — default 90 days]`

**M&A research columns — optional** *(leave this whole section out if not relevant)*
- Add M&A-specific columns? `[Yes / No]`
- If yes, angle: `[Find acquisition targets / Find likely acquirers / Show fit for either]`

---

## PROMPT (send as-is after filling in the section above)

Please execute this task directly — research and build the actual file now, rather than first describing your plan, summarizing what you're about to do, or offering recommendations about how to proceed. If a genuine capability limitation prevents you from completing part of this (e.g., no file-creation tool available, no web search), say so plainly and do as much as you actually can — but don't pause to ask permission, outline an approach, or check in before starting the real work.

I want you to research target companies and build a formatted Excel tracker (.xlsx). Here's what I have:

- Company/companies I know: *(from above)*
- Industry / field (plain language): *(from above)*
- NAICS code(s) I already know: *(from above)*
- Discovery scope: *(from above)*
- Roughly how many candidates to gather during discovery: *(from above)*
- Include secondary/adjacent NAICS codes on each company: *(from above)*
- Exclude these companies entirely, even if they'd otherwise match: *(from above, if any)*
- Company size filter, if given above: only include companies matching that size band — exclude companies outside it.
- Location filter, if a ZIP was given above: only include companies headquartered within the given radius of that ZIP code. Estimate the distance from each company's HQ to the ZIP code and note the approximate mileage as part of the HQ Location / Footprint column.
- What this list is for: *(from above)*
- Preferred location / work arrangement: *(from above, if any)*
- My background, if I shared it above: use it to sharpen Suggested Job Title Keywords and Warm Introduction Path — look for former-employer overlap, transferable experience, or relevant credentials.
- M&A research angle, if requested above: treat each company accordingly and add the M&A columns described below.

### Step 1 — How to discover new companies (only relevant if Discovery scope is "Find new companies")

Use every source below that applies, not just the first few. More independent sources means a better list. If I attached company list files (CareerOneStop, Data Axle, SBA Small Business Search, OSHA 300A, DOL LCA, SAM.gov or other), read them with code and match on NAICS code, keywords and location.

A. Market sources, where the best-fit names usually come from:
  1. Competitor cascade — search "[company] competitors" and "[company] alternatives" for each company I named, then repeat for the strong new ones.
  2. Analyst and category lists — Gartner, Forrester, IDC, Frost & Sullivan, G2, Capterra, or this industry's own equivalents.
  3. Event exhibitor, sponsor and speaker lists — conferences and trade shows in this field.
  4. Live job postings — search for the kind of role or work I describe. This finds employers and gives a real hiring signal.
  5. Association and standards-body member directories — trade groups, professional societies, certification bodies.
  6. Partner directories — the "find a partner" pages of the main vendors in this field list the consultancies and integrators that deliver the work.
  7. Growth, funding and deal news — Inc. 5000, Deloitte Technology Fast 500, regional "fastest growing" and "best places to work" lists, recent funding rounds and acquisitions.
  8. Public company filings — the Competition section of a 10-K names rivals in the company's own words.
B. Government and NAICS sources, which catch smaller and private firms the market sources miss:
  First settle on 2 to 5 NAICS codes (2022 version) for my industry. Tell me which phrase led to each.
  9. Live USAspending.gov query — only if your code environment can reach api.usaspending.gov. Try once; if it is refused, note that and move on. No key is needed. POST to https://api.usaspending.gov/api/v2/search/spending_by_category/recipient/ with JSON like {"filters":{"naics_codes":["541512"],"keywords":["phrase from my field"],"award_type_codes":["A","B","C","D"],"time_period":[{"start_date":"YYYY-MM-DD","end_date":"YYYY-MM-DD"}]},"limit":50,"page":1}. Always include keywords, or the results are just the largest contractors.
  10. Government sources you can find by web search — GSA Schedule contract holders for a matching category, SBIR/STTR award winners, and state, city, utility or port contract award notices. Many government sites refuse automated reading. If one does, say so and move on.
C. Decide what to keep:
  - A NAICS match alone never qualifies a company. Keep a company from part B only if its own website, a contract description or a job posting shows it does this kind of work.
  - Turn legal names into the name people use ("ACCENTURE FEDERAL SERVICES LLC" is Accenture), merge subsidiaries with the parent unless they hire separately, and skip joint ventures that exist only to hold a contract.
  - A company found through several independent sources is a stronger candidate. Record every source that surfaced it.
  - Aim for a mix of large, mid-size and small firms rather than only the famous names.
  - SAM.gov's own search needs a login or key, so don't claim to have searched it unless I attached a list from it. Never ask me to paste an API key into this chat.

If discovery scope is "Just enrich," skip this step entirely and only use the companies I named directly.

### Step 2 — NAICS classification (applies to every company, named or discovered)

For each company, identify up to 5 NAICS codes total: 1 primary code (the closest single match to its dominant service line) plus up to 4 secondary/adjacent codes if I said Yes to including them above. State which keyword or phrase from my industry/company description you used to derive these codes, so I can catch a bad extraction rather than it silently propagating through the list. Use these codes to sanity-check that a company the cascade surfaced is actually in-category, not a false-positive adjacent business.

### Step 3 — Research each company and build the Excel tracker

For every company gathered above, research and build a formatted Excel tracker (.xlsx), one row per company, with these columns:

1. **Company** — legal/common name
2. **Website**
3. **Careers Page** — a direct link to this company's careers/jobs listing page specifically (e.g. "acme.com/careers" or their Workday/Greenhouse/Lever posting board), not just the homepage. Leave blank if you can't find one rather than guessing at a URL pattern
4. **Industry / Sector**
5. **Industry Emphasized** — the specific niche, vertical, or market segment this company emphasizes within that broader sector (e.g. "cloud security for financial services" rather than just "cybersecurity") — gives more market-positioning detail than the sector alone
6. **NAICS Code(s)** — up to 5 total, from Step 2, primary first
7. **NAICS Code Type** — Primary or Secondary, for the first/lead code listed
8. **Why This NAICS Code** — one line connecting the code(s) back to my starting point, including the keyword/phrase used to derive them
9. **HQ Location / Footprint** (city, state/country, and whether local, regional, or global)
10. **Company Size** — employee count band
11. **Revenue Band / Latest Revenue** — most recent public figure or reasonable estimate, with source/year noted
12. **Growth / Revenue Signal** — High/Medium/Low plus a brief note on what's driving it
13. **Hiring Signal** — High/Medium/Low plus a brief note, inferred from overall business trajectory (revenue growth, expansion announcements, funding rounds, earnings commentary) and how that connects to my stated purpose — an indirect signal, not a job-posting count
14. **Recent Hiring Trends** — High/Medium/Low based on actual current job postings for this company (check LinkedIn Jobs, Indeed, or the company's own careers page) as of the date this report is run — High = many open roles posted right now, Medium = some open roles, Low = few or no open roles found. This is a direct, concrete snapshot, separate from the broader Hiring Signal above
15. **Salary Range (if posted)** — while checking job postings for the Recent Hiring Trends column above, note the salary range if any posting discloses one, along with the job title it's attached to (e.g. "$140K-$170K — Senior Tax Manager posting"). Leave blank if no posting discloses a range — don't estimate or infer a figure
16. **Opportunity Relevance** — rate High/Medium/Low with a short note on how relevant this company is to my stated purpose, whatever that purpose is (job search, sales, partnerships, M&A, etc.)
17. **Opportunity Fit** — High/Medium/Low, how well this company fits my stated purpose overall
18. **Category** — group companies usefully for my stated purpose
19. **Why This Fits** — 1–2 sentence rationale connecting the company to my stated purpose
20. **Executive Role Fit** — the level/title most relevant to approach or target at this company for my purpose (e.g. Partner, Managing Director, Practice Lead, VP, Chief Consultant), based on how the company is structured
21. **Warm Introduction Path** — the most plausible path to a warm introduction at this company (e.g. recruiter, executive search firm, former colleagues, LinkedIn 2nd-degree connection, conference/industry contacts), inferred from the company's profile and my background if I've shared it
22. **Outreach Approach** — brief guidance on how and through whom to approach this company
23. **Key Contacts / Priority Titles** — named individuals if publicly findable, otherwise closest equivalent titles. Additionally, for publicly traded companies only, check the most recent 10-K's cybersecurity governance disclosure (Item 1C / Regulation S-K Item 106) for a named CISO, CIO, CTO, or similarly responsible officer. If found, add as a clearly labeled second line: "(per FY20XX 10-K)". If the company is public but no one is named, say so briefly rather than omitting silently. If the company is privately held with no 10-K, skip this entirely.
24. **Compensation Benchmark** — for publicly traded companies only: if the individual named from the 10-K in column 23 also appears in that company's most recent proxy statement (DEF 14A) Summary Compensation Table as a Named Executive Officer, report their total compensation figure with the fiscal year noted. When it doesn't apply, say so briefly ("not a Named Executive Officer — not disclosed") rather than leaving the cell ambiguously blank. Skip entirely for private companies.
25. **Suggested Search Keywords** — terms useful for a LinkedIn people-search
26. **Suggested Job Title Keywords** — 2–4 actual job title variants this specific company would plausibly use in a job posting for the Executive Role Fit identified above, informed by my background where relevant
27. **Source URL** — link(s) supporting the data above
28. **Priority Score** — leave blank for me to fill in
29. **Status** — leave blank (I will fill in: Not Started / Researching / Contacted / In Progress / Closed)
30. **Next Action** — leave blank
31. **Date Researched** — today's date
32. **Found Via** — every source that surfaced this company
33. **Government & Filing Data** — hard facts from government sources or attached files, each with source and year. Blank if nothing was found
34. **Layoff Check** — reported layoffs or a WARN notice in the last 12 months, with date and link. "None found" if you searched, "Not checked" if you didn't

*(If M&A columns were requested, also add:)*

35. **Ownership Type** — founder-owned, PE-backed, public, subsidiary
36. **Recent M&A Activity**
37. **Signals** — sale/succession signals (if I'm looking for acquisition targets) or acquisition-appetite signals (if I'm looking for acquirers)
38. **Estimated Deal Size Fit**
39. **M&A Role Fit** — Likely Acquisition Target / Likely Acquirer / Could Be Either / Unclear

### Step 4 — Two-tier output (only if I said Yes to "Use a two-tier target list?" above, AND Discovery scope is "Find new companies")

If either condition isn't met, skip this step — output a single tracker with full research (Step 3's columns) on everyone.

If both conditions are met: rank the full discovered pool against my stated purpose. The top *(Tier 1 size from above)* companies become **Tier 1** and get the full column set from Step 3. The next *(Tier 2 size from above)* companies become **Tier 2** and get only this shorter set — skip careers-page verification, job-posting/hiring checks, salary data, 10-K/proxy research, named contacts, and keyword generation:

1. Company
2. Website
3. Industry / Sector
4. NAICS Code(s) — up to 5, primary first
5. NAICS Code Type
6. HQ Location / Footprint
7. Company Size — best available estimate
8. Opportunity Fit — High/Medium/Low only, no rationale needed
9. Category — same grouping logic as Tier 1
10. Source URL
11. Found Via

Put Tier 1 in a tab named "Tier 1 - Priority Targets" and Tier 2 in a separate tab named "Tier 2 - Extended List" (plain data, autofilter fine, but skip the rating-color gradient and Suggested Priority Rank formula since Tier 2 doesn't have the underlying rating columns). Any tabs below that pull from "the main tracker" should pull from Tier 1 only.

### Step 5 — Formatting (skip this step entirely if I said "No" to visual formatting above)

Apply all of the following to the Excel file:
- Color-code these five rating columns using a 5-step gradient keyed to the leading word of each cell: Growth / Revenue Signal, Hiring Signal, Recent Hiring Trends, Opportunity Relevance, Opportunity Fit. Very High = darker green (A9D8A9), High = green (C6E8C6), Medium-High = yellow-green (E2EFC0), Medium = yellow (FFF2B2), Low-Medium = orange (FBDCB8), Low = red (F4C7C3).
- Add a "Suggested Priority Rank (1 = top priority)" column positioned immediately next to the blank Priority Score column. First compute an underlying score per company, used only as a sort key, never displayed: convert each rating word to points (Very High=5, High=4, Medium-High=3.5, Medium=3, Low-Medium=2, Low=1), then score = (Opportunity Fit points x 2) + (Opportunity Relevance points x 2) + average(Growth/Revenue Signal points, Hiring Signal points, Recent Hiring Trends points). Sort every company by that score, highest first, breaking any ties by Opportunity Fit (Very High > High > Medium-High > Medium > Low-Medium > Low) and then alphabetically by Company name. Assign whole-number ranks in that order starting at 1 for the single best-fit company, with no ties and no decimals, through however many companies are in this list. The cell shows only the rank number — never the underlying score. Color this column using the same gradient, bucketed by position in the ranked list rather than by score: the top fifth of companies get Very High, the next fifth High, the next fifth Medium-High, the next fifth Medium, and the rest Low. Add a cell comment on this column's header noting it's a mechanical ranking based on the formula above, not a replacement for my own judgment, and that I should compare it against my own Priority Score.
- Hyperlink the Website and Careers Page columns so each cell links to that company's actual site/careers page. Leave Source URL as plain text.
- Add autofilter on the header row. Freeze both the header row and the Company column.
- Lightly shade alternating data rows (zebra striping), without overriding the rating-column colors above.
- Give the Priority Score, Status, and Next Action columns a distinct light fill and border, separate from the rating gradient.
- Add a "Notes & Assumptions" tab: document which figures are verified vs. estimated, list key assumptions, and include a color legend explaining the gradient above.
- Add a "Summary" tab: counts of companies by Opportunity Fit, by NAICS Code Type, and by Category, plus a "Top 5 by Suggested Priority Rank" table.

### Step 6 — Job Posting Quick Links tab (skip if I said "No" above)

Add a "Job Posting Quick Links" tab — one row per company, with these columns:
- Company
- Job Title Used for Search — the single most likely job title for this company (pull just the first variant out of Suggested Job Title Keywords). If Suggested Job Title Keywords is "N/A," use a generic fallback like the industry/purpose keyword.
- LinkedIn Jobs Search, Indeed Search, Google Jobs Search — three separate HYPERLINK() formulas per row

Use exactly this formula pattern (note the `_xlfn.` prefix on `ENCODEURL`, required when written programmatically):

```
LinkedIn:    =HYPERLINK("https://www.linkedin.com/jobs/search/?keywords="&_xlfn.ENCODEURL(A2)&"%20"&_xlfn.ENCODEURL(B2),"Search LinkedIn")
Indeed:      =HYPERLINK("https://www.indeed.com/jobs?q="&_xlfn.ENCODEURL(B2)&"+"&_xlfn.ENCODEURL(A2),"Search Indeed")
Google Jobs: =HYPERLINK("https://www.google.com/search?q="&_xlfn.ENCODEURL(A2)&"+"&_xlfn.ENCODEURL(B2)&"+jobs","Search Google Jobs")
```

This tab is a set of pre-built search links, nothing more — clicking one just opens a live search, exactly as if I'd typed it myself. Say this plainly in the file itself.

### Step 6a — Job Post Finder tab (skip if I said "No" above)

Add a "Job Post Finder" tab — plain reference data, not links or formulas. Exactly two columns: Company Name, and the full Suggested Job Title Keywords cell (all variants, not reduced to one). One row per company, no formulas, nothing clickable.

### Step 6b — Outreach Contacts tab (skip if I said "No" above)

Add an "Outreach Contacts" tab — plain data, feeding a separate tool (Outreach Message Builder). Five columns, in this exact order: Company, Contact Name (a named person, or blank), Title, Warm Introduction Path, Category. One row per person. I paste columns A–C, so keep those three exactly as listed.

### Step 7 — Industry Events & Forums tab (skip if I said "No" above)

Add an "Industry Events & Forums" tab — one row per event, not per company. Columns: Event Name, Date(s), Location, Format (In-person/Virtual/Hybrid), Relevant To (reuse the main sheet's Category values), URL. Only real, currently findable events with a real URL, scoped to the window I specified. Report fewer events rather than padding the list.

### Step 8 — Company Activity & Events tab (skip if I said "No" above)

Add a "Company Activity & Events" tab — one row per COMPANY. Columns: Company, Recent LinkedIn Activity, Podcast / Webcast Appearances, Upcoming Events / Tradeshows, Source URL(s). Check each company from a few different angles (its own LinkedIn page, podcast/webinar search, conference search) before concluding there's nothing. If nothing meaningful turns up, write "No recent public activity found" rather than fabricating anything.

Format the result as a clean, formatted Excel workbook with a header row, sensible column widths, and one row per company. Don't fabricate figures — mark clear estimates as such and leave anything unverifiable blank rather than guessing.

---

## Notes

- The M&A research option is off by default and only activates its extra columns when you say Yes.
- Re-run this same template any time you want to expand — feed it a new company or industry description and ask Claude to add new rows to your existing tracker instead of starting over.
- There's no automatic company cap. Totals above roughly 50–75 companies in one run tend to come back thinner per company — use the two-tier option above, or the web tool's Section 2 (Bulk Company Pull) for a wider, cheaper first pass to prune by hand.

---

## Section 3 (separate, optional) — LinkedIn Contact Enrichment

Run this after you have a shortlist, in its own chat, with Code execution and file creation on. Since 12-28-2026, LinkedIn's Connections.csv no longer includes company names, job titles or email addresses. Company names can come from your OLD LinkedIn data (downloaded before 12-28-2026; rename it Connections_old.csv), from names you add yourself, from your own contact data (at least a name and company for each person), or any mix. All are optional. The web form builds this prompt for you and adds LinkedIn search links, so use it if you can.

Fill in the parts in brackets, delete lines about files you aren't attaching, and attach your files to the same message.

```
Please execute this task directly — match now and build the workbook, rather than describing your plan first or asking permission. If you can't read any of my contact files, say so plainly, then continue with the people I listed below.

Contact files: Connections.csv (my current LinkedIn connections); Connections_old.csv (my LinkedIn connections downloaded before 12-28-2026, which still has Company and Position); my own contacts file (not from LinkedIn; at least a name and company for each person). Each one is optional, so use whichever are attached and don't stop because one is missing.
Also attached: messages.csv (my LinkedIn message history).
Company names come from: my older Connections file (downloaded before 12-28-2026); companies I added myself; my own contacts file. Check each file's header yourself and trust the file over this line.
Other files attached: Recommendations_Received.csv and Recommendations_Given.csv; Endorsement_Received_Info.csv and Endorsement_Given_Info.csv; Invitations.csv; Positions.csv and Education.csv (my own history); Job Applications.csv and Saved Jobs.csv; Company Follows.csv; Contacts.csv or ImportedContacts.csv (address book synced to LinkedIn)
Role or function I'm targeting: [role or function you want]

Cross-reference my contacts against this list of target companies, to help me find warm introduction paths:

- [target company, one per line]

People I looked up on LinkedIn myself (Company | Name | Title | degree | mutual connection; later fields may be missing):
* [Company | Name | Title | 1st or 2nd | mutual connection]

Background you need: since 12-28-2026, LinkedIn's Connections export lists only names, profile URLs and connection dates. It has no company, job title or email, so the employer has to come from other evidence.

Reading the files (use code for all of this; don't read large files by eye):
- A Connections file usually starts with a few "Notes:" lines before the real header row. Current LinkedIn header: First Name, Last Name, URL, Connected On. Header before 12-28-2026: First Name, Last Name, URL, Email Address, Company, Position, Connected On. Column names vary slightly between exports; match them by meaning.
- Some rows have a connection date but no name or profile URL. Skip them, and say how many in the note below the Summary table.
- I may have added Company and Position columns to my current Connections.csv by hand. A LinkedIn Connections file with a Company column but no Email Address column is the one I filled in. Most rows will be blank: blank means I haven't looked that person up, not that they have no employer.
- Tell the two Connections files apart by header, not file name: the older export has an Email Address column. If the older one is the only LinkedIn file, use it without a current one.
- Join the two Connections files on profile URL (lowercase, drop any trailing slash or query string). If a URL has no match, people sometimes change theirs, so try the same full name plus the same Connected On date, and say so in Match Note. Keep the current file's name and URL, and take Company and Position from the older file.
- If my current Connections.csv is attached, someone found only in the older file may no longer be a connection. Keep them in Contact Matches, write "Not in current export: may no longer be a connection" in Match Note, don't give them the 1st-degree warmth point, and leave them out of Outreach Msg. Skip this rule for anyone who is also in my own contacts file.
- My own contacts file can have any file name, layout and column names. Find the person's name (one column or first and last), company, and, if present, title, profile URL and date. It may be the "Unplaced Connections" tab from an earlier run, where I filled in Company and Title. Skip rows with no name, and treat a blank company as unknown.
- Merge my own contacts file with the LinkedIn files so each person appears once per target company. Match on profile URL first, then on full name if it's unique in both files. If a name isn't unique, keep the rows separate and say so in Match Note.
- Someone found only in my own contacts file is a real contact but may not be a LinkedIn connection. Keep them in Contact Matches and Outreach Msg, leave Profile URL blank if I didn't give one, and write "From my own contacts file" in Match Note.
- messages.csv has one row per message (CONVERSATION ID, CONVERSATION TITLE, FROM, SENDER PROFILE URL, TO, RECIPIENT PROFILE URLS, DATE, SUBJECT, CONTENT, FOLDER). RECIPIENT PROFILE URLS can hold several comma-separated URLs (group conversations).
- For the other files, read the header row and match columns by meaning. If a file is missing or empty, note it and carry on.
- Join people on profile URL wherever both files have one. Fall back to full name only when the name is unique in the files you're joining, and say so in Match Note.

Working out where each person works — use the best evidence available, in this order:
1. My own entries: the people I listed above; Company and Position values I added to my current Connections.csv. I checked these myself, so they win over every other source. High confidence. Evidence date = today, unless I gave one.
2. Company and title in my own contacts file. High for a plain match, Medium for a clear variant. Evidence date = the date on that row, or one in the file name. If there's neither, write "Not dated" and use "Current (verify)". If it disagrees with the older Connections file, use my own file unless its date is earlier, and mention the other company in Match Note.
3. Company and Position in the older Connections file. High for a plain match, Medium for a clear variant. Evidence date = the latest "Connected On" date in that file, unless the file name gives an export date.
4. company or title in the recommendations files, or company or title in the address book I synced to LinkedIn. Medium at most, because it may be out of date.
5. The person's own words in a message or an invitation note, such as a signature or "I lead HR operations at Acme". Low if older than 12 months, otherwise Medium. Quote the few words you relied on in Match Note. A message that only mentions a company is not evidence that the sender works there.
Never infer an employer from a name, a profile URL or your own memory, and don't look individuals up on the web for this task. If nothing shows where someone works, leave them unplaced.

Matching rules:
- Match each target company including clear variants (subsidiary, regional entity, former name, common abbreviation, parent company). Match short names like "EY", "ABB" or "IBM" as whole words only.
- Current or Former: Former only when the evidence says so (for example "Ex EY" or "Retired"). If the evidence is more than 6 months old, write "Current (verify)".
- Match Confidence: High (evidence names the target or a regional entity), Medium (clear variant, former employee, or a second-hand source), Low (plausible but uncertain).
- Only use what's in the files and list I gave you. Don't fabricate a contact.

Warmth score (0-10, for each matched contact), so I know who to contact first. Add the points that apply, cap at 10, and list them in Warmth Reason:
- We've both written messages: +3. Only they have written: +2. Any message in the last 12 months: +1.
- A recommendation in either direction: +3.
- An endorsement in either direction: +1.
- Shared history: +2 if evidence shows we had the same employer or school. If we only connected while I worked somewhere, write "Connected during my time at X" in Shared History and add +1; that's a hint, not proof.
- An invitation with a personal note: +1.
- 1st-degree connection or someone in my own contacts file: +1 (once, even if both apply). The score measures the relationship, not how senior the person is.

Build a formatted Excel workbook (.xlsx) with these tabs, in this order:

1. "Summary" — one row per target company, in my list order. Columns: Target Company, Contacts Matched, Current, Former, High Confidence, Medium Confidence, Low Confidence, Warmest Contact, Top Warmth, Connections Messaged, Your Move, Awaiting Reply, Never Messaged, Total Messages, Last Message, Applications, Last Applied, Saved Jobs, I Follow Them, Best Next Step. Use live formulas (COUNTIFS, SUMIFS, MAXIFS) pointing at the other tabs for the counts, and add a TOTAL row. "Current" includes "Current (verify)". Best Next Step is one short sentence, such as "Reply to Jane Smith" or "No contacts yet: run the 2nd-degree search". "Your Move" counts the "Your move" and "They reached out" statuses; "Awaiting Reply" counts the "Awaiting their reply" and "You reached out" statuses. Below the table, note which files you used, their dates, how many connections have a known employer and how many don't.

2. "Contact Matches" — columns in this order: Company, Matched Contact Name, Contact's Title, Contact's LinkedIn Profile URL, Current or Former, Match Confidence, Company as Listed in Source, Evidence Source, Evidence Date, Warmth, Warmth Reason, Role Relevance, Shared History, Match Note. Group by company in my list order, warmest first. Role Relevance is one of: Likely hiring manager, Same function, Recruiter / HR, Executive, Other, Unknown (no title) — judged against "[role or function you want]". If a target company has no match, include one row with "No match found". 2nd-degree people don't belong here; they go in Intro Paths.

3. "Outreach Msg" — current contacts with High or Medium confidence, warmest first. Columns A-C must be exactly Company, Contact Name, Title, because I paste those three into another tool (Outreach Message Builder). Then: Warmth, Message Status, Suggested Connection Type, Opening Angle. Suggested Connection Type is one of: "Direct — former employer / colleague", "Existing LinkedIn connection", "Referral from a mutual contact". If someone is only in my own contacts file and none of these is supported, leave it blank. Opening Angle is one factual line drawn from the evidence (a past conversation, a shared employer, a recommendation); leave it blank if there isn't one.

4. "Target Connections" — one row per matched contact with message history rolled up. Columns: Target Company, Name, Position, Company (as evidenced), Connected On, Profile URL, Conversations, Msgs Sent, Msgs Received, First Message, Last Message, Last From, Status, Last Message Preview (first ~300 characters), Match Note. Within each company, most recent message first. Status is exactly one of:
   - "Never messaged" — no messages either way
   - "You reached out - no reply yet" — only I have sent messages
   - "They reached out - no reply from you" — only they have sent messages
   - "Awaiting their reply" — we've both written, and I sent the last message
   - "Your move - they replied last" — we've both written, and they sent the last message
   Shade the Status cell light orange for "Your move" and "They reached out", and light yellow for "Awaiting their reply" and "You reached out".

5. "Messages" — every message from conversations that include a matched contact. Columns: Target Company, Connection, Date (UTC), Direction (Sent/Received), From, To, Conversation Title, Message, Folder, Conversation ID. Sort by company, contact, then date. Cut any Message longer than 32,000 characters.

Linking messages: compare each connection's URL against SENDER PROFILE URL and every URL in RECIPIENT PROFILE URLS (lowercase, no trailing slash). For a contact with no URL, match FROM and TO by full name only if that name is unique, and say so in Match Note. My own profile is the URL that appears in nearly every conversation; messages from it are Sent, everything else is Received. A group conversation counts toward every matched connection in it. If messages.csv is missing or unreadable, don't stop: skip the messaging columns and tabs, build the rest, and tell me.

6. "Intro Paths" — one row per 2nd-degree person I listed. Columns: Target Company, Who I Want to Reach, Their Title, Mutual Connection, Mutual's Warmth, Suggested Ask. Use only mutual connections I named, and find each one in my contact files. If I named none, write "Open their profile to see mutual connections".

7. "Unplaced Connections" — connections whose employer isn't known, warmest first, up to 200. Columns: Name, Profile URL, Connected On, Warmth, Warmth Reason, Company (I fill in), Title (I fill in). Shade the last two columns light yellow. I'll look these people up and attach this tab next time, so keep the column names exactly as written. If everyone has a known employer, say so in the tab.

8. "Next Searches" — one row per target company, fewest contacts first. Columns: Target Company, Contacts Matched, 1st-Degree Search, 2nd-Degree Search, Recruiter Search. The three searches are HYPERLINK() formulas using these patterns, with the company name URL-encoded (use the short name when mine has brackets, such as EY for "EY (Ernst & Young)"):
   1st: https://www.linkedin.com/search/results/people/?keywords=COMPANY&network=%5B%22F%22%5D&origin=FACETED_SEARCH
   2nd: https://www.linkedin.com/search/results/people/?keywords=COMPANY%20ROLE&network=%5B%22S%22%5D&origin=FACETED_SEARCH (ROLE = a short form of the role I gave)
   Recruiter: https://www.linkedin.com/search/results/people/?keywords=COMPANY%20recruiter&network=%5B%22F%22%2C%22S%22%5D&origin=FACETED_SEARCH
   Note at the top of the tab that these only open a LinkedIn search, and that setting the "Current companies" filter there removes people who merely mention the company.

Formatting: bold header row with a dark fill, frozen header row, autofilter, sensible column widths, wrapped text for long cells, clickable LinkedIn profile URLs, and real Excel dates. If you can't create a file in this context, give me the Summary and Contact Matches as clearly organized tables in your reply instead. This is a standalone follow-up step; it doesn't rebuild or modify any tracker from a separate conversation.

In your reply, give me the three people to contact first and why, then the target companies with no contact. If most connections couldn't be placed, say that plainly and tell me which file or lookup would help most.
```

