# Target Company Research Prompt Builder

A free, browser-based tool that turns a form into ready-to-paste prompts for Claude — the prompts ask Claude to research target companies and build a fully formatted Excel tracker, for job search, sales prospecting, partnerships, or M&A research.

**No installation needed.** Open `prompt_builder.html` in any modern browser. Fill in what you know, copy or download the generated prompt(s), and paste into a Claude conversation (with web search and code execution enabled) to generate the actual workbook. The page builds text locally in your browser. The one exception is the optional government lookup, which sends your search words, NAICS codes, keywords and states to USAspending.gov, only when you click.

## How it works

The page is organized into **Shared Inputs** plus four linked, independently-runnable prompt sections:

1. **Shared Inputs** — company names you already know, an industry description, and/or NAICS codes; optional exclude list, company-size filter, and location-radius filter. Fill this in once; Sections 1 and 2 read from it. Under it, **Government & NAICS Sources** looks up NAICS codes, pulls federal contractor names from USAspending.gov, and lists free company databases you can download and attach.
2. **Section 1 — Detailed Company Pull** — the main tool. Choose Discovery scope: "Find new companies" (Claude does its own modest discovery, bundled into full research) or "Just enrich these" (research only the exact companies you typed — the right choice if you pasted a pruned Section 2 list into Shared Inputs). Describe what the list is for — this is the single most important field, since it drives how Claude judges fit, category, and contacts for every company. Toggle optional add-ons and, if using "Find new companies," an optional manual two-tier output.
3. **Section 2 — Bulk Company Pull** *(optional)* — a fast, wide, low-detail prompt: turns your Shared Inputs into a large flat list of candidate companies (Company, Website, Inferred NAICS Code, one-line description, Location / Size, Source), using exactly Section 1's discovery method for you to prune by hand. No per-company research cost, so it can go wider than Section 1's practical ceiling. Use it when you want a large candidate pool to review and prune, then feed the survivors back into Section 1 with "Just enrich these."
4. **Section 3 — LinkedIn Contact Enrichment** *(optional, standalone)* — finds who you know at up to 25 target companies, scores how warm each contact is, and tells you who to contact first. Since 12-28-2026, LinkedIn's Connections export no longer includes company names, job titles or email addresses, so company names come from your OLD LinkedIn data (downloaded before 12-28-2026), names you add yourself (Manual), your own contact data, or any mix. All three are optional, and so are messages.
5. **Section 4 — Department Contact Finder** *(optional, standalone)* — finds named hiring managers, recruiters and peers through public web research, with dated evidence and a coverage report.

Each section has its own Copy prompt / Download .txt buttons and its own live-updating output panel — they're four separate prompts meant to run as separate Claude conversations or messages, not one combined prompt.

## How companies get discovered

Sections 1 and 2 use the same method:

- **Market sources:** competitor cascade, analyst and category lists, event exhibitors and speakers, live job postings, association directories, vendor partner directories, growth and funding lists, 10-K competition sections.
- **Government and NAICS sources:** USAspending.gov (pulled live by the page), plus any lists you attach from CareerOneStop, Data Axle (library card), SBA Small Business Search, OSHA 300A data, DOL LCA data or SAM.gov.

A NAICS code is broad, so a code match alone never qualifies a company. Claude also needs evidence that it does the work you described. Every source that surfaced a company is recorded in Found Via.

## Key features

- **Bulk Company Pull (Section 2)** — cheap, wide-net discovery for pruning by hand before committing to full research; feeds back into Section 1 via its Company column
- **Manual, adjustable two-tier output (Section 1, optional)** — turn on "Use a two-tier target list?" and set your own Tier 1 / Tier 2 sizes to get a fully-researched Tier 1 plus a lighter Tier 2 for a larger discovered pool. Only takes effect when Discovery scope is "Find new companies" — it's inert in "Just enrich these" mode, since there's no discovered pool to rank
- **Company size filter** *(optional)* — e.g. "under 1,000 employees"; leave blank to include all sizes
- **Location radius filter** *(optional)* — a ZIP code and a radius in miles (default 100); leave the ZIP blank for no distance restriction. Separate from "Preferred location / work arrangement," which is about your own job-search preferences, not a company-distance filter
- **M&A research columns** *(optional)* — ownership type, recent M&A activity, deal-size fit, and acquisition/acquirer role fit
- **Job Posting Quick Links tab** *(optional, on by default)* — one row per company with live HYPERLINK() search links to LinkedIn Jobs, Indeed, and Google Jobs
- **Job Post Finder tab** *(optional, on by default)* — a simpler tab: Company Name and the full Suggested Job Title Keywords cell, no formulas or links, for pasting into whatever job board you actually want to use
- **Outreach Contacts tab** *(optional, on by default)* — Company, Contact Name, Title in columns A-C, ready to paste into the companion Outreach Message Builder, then Warm Introduction Path and Category
- **Industry Events & Forums tab** *(optional, on by default)* — real, currently findable conferences and trade shows relevant to your industry, one row per event
- **Company Activity & Events tab** *(optional, off by default)* — one row per *company*: recent LinkedIn activity, podcast/webcast appearances, upcoming events. A harder, less reliable research task than Industry Events, so it's opt-in and carries an explicit "leave it blank rather than fabricate" instruction
- **LinkedIn Contact Enrichment workbook (Section 3)** — Summary, Contact Matches, Outreach Msg, Unplaced Connections and Next Searches, plus Target Connections and Messages when you attach `messages.csv`, and Intro Paths when you list 2nd-degree people
- **Department Contact Finder workbook (Section 4)** — Contacts, Outreach Msg and Coverage tabs
- **Load .txt to edit** — reload any prompt you downloaded, including ones from earlier versions
- **34 research columns per company** in the Section 1 tracker (39 with M&A columns on), including a direct careers-page link alongside the website, up to 5 NAICS codes per company with keyword-extraction transparency, a salary range column pulled from current job postings where disclosed, growth/hiring signals, opportunity fit, warm introduction paths, and (for public companies) named CISO/CIO/CTO disclosures pulled from 10-K cybersecurity governance sections and executive compensation from proxy statements where applicable

## Files in this repo

| File | Purpose |
|------|---------|
| `prompt_builder.html` | The tool itself — open it in a browser |
| `Prompt_Builder_User_Guide.md` / `.docx` | Full user guide, same content in both formats |
| `Target_Company_Research_Prompt_Template.md` | Fill-in-the-blank plain-text alternative to the web form for Section 1 — paste directly into Claude |
| `sample_bulk_company_pull_prompt.txt` / `sample_bulk_company_pull_output.xlsx` | Real example of Section 2 — 25 named companies in, 74-company flat candidate list out |
| `sample_find_new_companies_prompt.txt` / `sample_find_new_companies_output.xlsx` | Real example of Section 1 in "Find new companies" mode with two-tier output on |
| `sample_just_enrich_these_prompt.txt` / `sample_just_enrich_these_output.xlsx` | Real example of Section 1 in "Just enrich these" mode — 25 named companies, full 9-tab tracker |
| `sample_linkedin_contact_enrichment_prompt.txt` / `sample_linkedin_contact_enrichment_output.xlsx` | Example of Section 3 from v5, using OLD LinkedIn data (before 12-28-2026) that still had a Company column — 15 target companies, 4-tab workbook. It doesn't show the newer tabs. Built from **fictional** contacts and messages so no one's real network or private conversations are published |

## Important notes

- **Section 3 and your privacy:** `messages.csv` contains your private LinkedIn conversations, and the workbook's Messages tab copies them. Treat the output as personal — don't commit it to a public repo or share it as-is. Choose "Connections only" if you'd rather not share your message history with Claude at all.

- This tool **generates prompts** — it does not itself call any AI model or produce the Excel file. You paste the output into a separate Claude conversation to get the actual workbook.
- For best results, use a Claude conversation with **web search** and **code execution and file creation** both enabled, since the generated prompts ask Claude to research real, current information and build a real .xlsx.
- Company size and location filters are instructions to Claude, not a guaranteed hard filter against a live database — spot-check a sample of results.
- There's no automatic company cap. As a practical guide, totals above roughly 50–75 companies in one Section 1 run tend to come back thinner per company — use Section 2 (Bulk Company Pull) plus "Just enrich these" for anything larger, or set an explicit two-tier split.
