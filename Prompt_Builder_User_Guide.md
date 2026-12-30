**SALE FISH**

MARKETING AND CONSULTING

# Target Company Research Prompt Builder

User Guide

**Live Tool:** [https://tjackson8817.github.io/Target-Company-Prompt-Builder/](https://tjackson8817.github.io/Target-Company-Prompt-Builder/)

Created By: Tom Jackson
Updated: December 30, 2026 — v6.2 (Section 3: upload your own contact data)

## About This Tool & Cross-Platform Compatibility

### Built for Claude

The Target Company Prompt Builder was designed, built, and tested for use with Claude (Anthropic). The prompts it generates are written to match how Claude interprets instructions, structures research, and formats output — including building formatted .xlsx trackers directly in the conversation.

### Using the Output Prompts with Other AI Tools

Every prompt this tool generates is plain text, so none of them are locked to Claude — you're free to paste them into other generative AI apps (ChatGPT, Gemini, Copilot, etc.). A few things to expect if you do:

- Some apps will run it as-is and return comparable results.
- Some may need minor edits — for example, a tool without built-in spreadsheet-creation ability might return the same research as a formatted table or CSV text instead of a downloadable .xlsx file.
- Some may offer their own suggestions for how to restructure or run the prompt based on that platform's particular strengths or limitations.

One concrete example worth knowing: in ChatGPT, web browsing and Code Interpreter (its file-building tool) are separate capabilities, and the Code Interpreter sandbox has no internet access. That means a single unified pass — live research and a live-built Excel file in the same response — isn't guaranteed the way it is in a Claude session with both Web search and Code execution and file creation enabled. Expect either a plain-text/table result, or a two-step process.

None of this means a prompt is broken elsewhere — it just means results, formatting, and follow-up behavior may vary by platform.

### The Overall Goal

However you run it, the goal of this tool stays the same: make it easy to enter your key target-company attributes — a company you know, an industry, a NAICS code, your purpose — and generate a clear, complete prompt that's easy for you to read, edit, and adapt before you run it anywhere.

### What Changed in v6.2

- **Section 3 now has three ways to supply company names, all optional.** Use your OLD LinkedIn data (downloaded before 12-28-2026), add Company names yourself (Manual), or upload your own contact data. You can combine them. Your current Connections.csv is no longer required. See Section 20.

### What Changed in v6.1

- **Section 3 asks one simpler question: where will company names come from?** Tick that you have an older Connections file, that you'll add company names yourself, or both. It also handles changed profile links, flags people who may no longer be connections, skips blank rows, and marks job information older than 6 months as "Current (verify)". See Section 20.

### What Changed in v6

- **New: Government & NAICS Sources.** A card under Shared Inputs that looks up NAICS codes, pulls real company names from USAspending.gov, and lists free company databases you can download and attach. It feeds both Section 1 and Section 2. See Section 5 of this guide.
- **Section 1 and Section 2 now use the same discovery method, word for word.** Section 2 is Section 1's discovery step on its own, without the deep research.
- **Three new tracker columns:** Found Via, Government & Filing Data, and Layoff Check.
- **Section 3 rebuilt for LinkedIn's export change.** Since 12-28-2026, Connections.csv no longer includes company, job title or email. Section 3 now works out employers from other evidence, scores how warm each contact is, and tells you who to look up next. See Section 20.
- **Section 4 searches harder and checks more.** It learns each company's own name for the team, covers hiring managers, recruiters and peers, and records how recent the evidence is. See Section 21.
- **Outreach tabs match Outreach Message Builder.** The Outreach Contacts tab (Section 1) and the Outreach Msg tabs (Sections 3 and 4) all put Company, Contact Name, Title in columns A-C.

### Earlier versions

- **v5 (October 2026):** Section 3 added message history.
- **v4 (August 2026):** Section 4, Department Contact Finder, added.
- **v3 (August 2026):** Bulk Company Pull added, and tiering became a manual setting.

## Claude Settings You'll Need Before You Start

These prompts ask Claude to do two things: research live, and build a real .xlsx file. Both depend on settings that aren't always on by default.

| Setting | Why you need it / Where to find it |
|---|---|
| Web search | Without it, Claude can't do the actual live company research these prompts depend on. Click the + (or slider) icon in the chat input, find Web search, toggle it on. |
| Code execution and file creation | This is what lets Claude build and hand you a downloadable .xlsx. Settings → Capabilities, toggle it on. |
| Additional allowed domains (optional) | Lets Claude run its own USAspending.gov searches. Settings → Capabilities → Allow network egress → add `api.usaspending.gov`. Paid plans only; on Team and Enterprise an admin sets it. You don't need this if you use the page's own Pull companies button. |

## 1. Opening the Tool

- Locate prompt_builder.html (wherever your browser saved it) or open the live hosted version, which needs no download at all.
- Double-click it. It opens in your default browser like any web page.
- If it opens as plain text/code instead of a working page, right-click the file → Open with → choose your browser explicitly.

The page builds text on your own machine. The only thing it ever sends is a search to USAspending.gov, a public government site, and only when you click Look up codes or Pull companies.

## 2. How the Page Is Organized

The tool is one page, top to bottom:

1. **Shared Inputs** — companies you know, industry, NAICS codes, exclusions, size and location filters.
2. **Government & NAICS Sources** (optional) — code lookup, federal contractor pull, and company lists to attach.
3. **Section 1 — Detailed Company Pull** — the main tool, producing the full research tracker.
4. **Section 2 — Bulk Company Pull** (optional) — a fast, wide candidate list to prune by hand, then feed back into Section 1.
5. **Section 3 — LinkedIn Contact Enrichment** (optional) — finds who you already know at your target companies.
6. **Section 4 — Department Contact Finder** (optional) — finds named people through public web research.

Each section has its own Copy prompt / Download .txt / Load .txt buttons. They are separate prompts, meant to be run as separate Claude conversations.

## 3. Shared Inputs

You only need one of these filled in — fill in more than one if you have them, and the tool will combine them.

| Field | What to put in it |
|---|---|
| Company(s) you know | A current employer, former employer, competitor — any real company name(s), one per line or comma-separated. A live hint tracks how many you've listed: 5-10 tends to give the cleanest results, past 20 the discovery cascade runs noticeably slower, and past 50 the tool suggests Anthropic's dedicated Research feature instead |
| Industry / field, plain language | The companies you want to find, as one phrase: **[specialty] + [type of business] + for [customers]**. Examples: "cloud migration consulting for mid-size healthcare companies" (IT), "executive search and leadership development firms for manufacturers" (HR), "tax and audit services for family-owned businesses" (CPA). Single words like "consulting" are too broad. The job you want goes in "What is this list for?", not here. For wording ideas, use the [Census NAICS Search](https://www.census.gov/naics/) |
| NAICS code(s), if known | 2 to 5 codes. Use the lookup in Government & NAICS Sources if you don't know them, or leave blank and Claude will choose |

There's also an **Exclude these companies** field (optional) — anything you list there is left out entirely, even if it would otherwise match.

Two more optional narrowing fields: **Limit to company size** (e.g. "under 1,000 employees") and **Limit to a location radius** (a ZIP code plus a radius in miles, default 100) — both are instructions to Claude's research judgment, not a guaranteed hard filter against a live database.

**A note on NAICS codes in this tool.** NAICS (North American Industry Classification System) is how the U.S. and Canadian governments sort businesses by industry. The tool uses codes two ways: to pull company names from government data, and to classify every company on your list. A code is broad, so a code match alone never puts a company on your list. Claude also has to find evidence that the company does the kind of work you described.

## 4. Section 2 — Bulk Company Pull (Optional)

A separate, cheap prompt for building a wide candidate list fast, before you commit to full research on anyone. Skip this section entirely if you already know exactly which companies you want researched — go straight to Section 1 with Discovery scope set to "Just enrich these."

**What it asks Claude for:** a flat list of candidate companies using your Shared Inputs as seeds, with only six columns per company — no deep verification, no per-company career-page/job-posting/filing checks:

1. Company
2. Website
3. Inferred NAICS Code — single best guess, or blank if Claude can't confidently guess one
4. What They Do — one line
5. Location / Size — only when a source already shows it
6. Source — every search, page or file that surfaced this company, so you can spot-check quality

**Target list size** (default 75-100) — since there's no per-company research cost here, this can go wider than Section 1's practical ceiling. Claude is instructed to say so and give you fewer companies rather than pad the list if your seed/industry genuinely can't support the target size.

**Discovery method** — exactly the same as Section 1 (see Section 5 of this guide), including the government pull and any files you attach.

**What to do with the result:** open the .xlsx Claude builds, delete the rows that aren't relevant, then copy just the **Company** column from what's left. That's the only column Section 1 actually reads back in — paste those names into "Company(s) you know" in Shared Inputs, then set Section 1's Discovery scope to "Just enrich these" so the full research pass only spends effort on companies you've already vetted.

## 5. How Discovery Works

This applies whenever new companies are being found: always in Section 2, and in Section 1 when Discovery scope is "Find new companies." Claude uses two groups of sources, then decides what to keep.

**Market sources** usually supply the best-fit names: competitor cascade, analyst and category lists, event exhibitors and speakers, live job postings, association member directories, vendor partner directories, growth and funding lists, and the Competition section of public companies' 10-K filings.

**Government and NAICS sources** catch smaller and private firms those lists miss.

### Step 1: Find your NAICS codes

Type an industry phrase and click **Look up codes**. The lookup matches official wording, so "computer systems design" works and "cybersecurity" returns nothing. Click a result to add it.

### Step 2: Pull federal contractors

Add **contract keywords**, then click **Pull companies**. The page asks USAspending.gov for firms paid on federal contracts under your codes in the last 3 years. No account or key is needed. Delete any names you don't want, and the rest go into your prompt.

Keywords matter. In testing, code 541611 (management consulting) alone returned the giants: Deloitte, Booz Allen, Guidehouse. Adding code 541612 and the keywords "leadership development, executive coaching" returned specialists instead, such as Flatter, Inc., LDSS and Human Technology Inc.

### Step 3: Attach company lists

| Source | Best for | Notes |
|---|---|---|
| CareerOneStop Business Finder | Private and public employers near you | Free, from the U.S. Department of Labor. Searches 13 million businesses by NAICS code and location, with a Download button. Start here |
| Data Axle Reference Solutions | The richest detail: size, sales, executives | Free with many public library cards. Each library limits how many records you can download at once |
| SBA Small Business Search | Boutiques, veteran-owned and small firms | Only firms registered to sell to the government |
| OSHA 300A Summary Data | Manufacturing, utilities, hospitals, warehousing | Includes employee counts. Weak for consulting and software. Large file, so filter it first |
| DOL LCA disclosure file | Who hires for a role, and what they pay | Only employers that filed for H-1B, H-1B1 or E-3 workers. Large file, so filter it first |
| SAM.gov or any other list | Federal registrants, association or chamber members | Claude can't search SAM.gov itself. It needs a login or an API key. Never paste an API key into a chat |

### What gets kept

- A NAICS match alone is never enough.
- Legal names are converted to everyday names, subsidiaries are merged, and contract-only joint ventures are dropped.
- Every source that surfaced a company is recorded. The tracker's Notes tab shows which sources worked, and which were blocked or came back empty.

**Limits.** Federal contract data only covers firms that have sold to the government. Many government sites also refuse automated reading, which is why the page and the attached files do that job.

## 6. Section 1 — Full Research Tracker: Scope & Purpose Fields

| Field | What it does |
|---|---|
| Discovery scope | "Find new companies" = Claude does its own moderate discovery (the method in Section 5) bundled into the full research pass. "Just enrich these" = Claude only researches the exact company names you typed — no new companies added. Switching to "Just enrich these" also hides the three fields below it (candidate count, secondary NAICS codes, two-tier toggle) since none of them apply without a discovery pass to act on. |
| Roughly how many companies to find | A loose volume dial for this discovery pass — the Section 1 equivalent of Section 2's "Target list size." Unlike Section 2, every company found here gets full research, so totals above ~50–75 tend to come back thinner per company. Only visible when Discovery scope is "Find new companies." |
| Include secondary/adjacent NAICS codes? | "Yes" (default) broadens each company's NAICS tagging to include supplier/vendor/related-industry codes. "No" keeps tagging tightly scoped to the primary code only. |
| Use a two-tier target list? | See Section 8. Only takes effect when Discovery scope is "Find new companies." |
| What is this list for? | The most important field — it tells Claude how to judge fit, category, and contacts for every company. |
| Preferred location / work arrangement | Optional. Adds a column rating each company against this preference. |
| Your background | Optional. Paste resume/CV/bio text directly. Sharpens Suggested Job Title Keywords and Warm Introduction Path. |
| Include full visual formatting in the tracker? | "Yes" (default) bakes color-coding, Suggested Priority Rank, hyperlinks, autofilter, and Notes/Summary tabs into the prompt itself. |
| Add a Job Posting Quick Links tab? | "Yes" (default) adds pre-built LinkedIn/Indeed/Google Jobs search links per company. See Section 13a. |
| Add a Job Post Finder tab? | "Yes" (default) adds a simpler Company + full Suggested Job Title Keywords reference tab. See Section 14. |
| Add an Outreach Contacts tab? | "Yes" (default) adds a tab whose first three columns (Company, Contact Name, Title) paste straight into Outreach Message Builder. See Section 15. |
| Add an Industry Events & Forums tab? | "Yes" (default) adds real, upcoming events relevant to your industry. See Section 16. |
| Add a Company Activity & Events tab? | "No" by default — a harder research task, one row per company. See Section 17. |
| Add M&A-specific columns? | See Section 7. |

## 7. M&A Research Columns (Optional)

A separate fieldset lets you turn on M&A-specific columns for any list.

- Set Add M&A-specific columns? to Yes. A second option — M&A angle — appears.
- **Find acquisition targets** — you're the buyer.
- **Find likely acquirers** — you want to know who might buy a company like yours.
- **Show fit for either** — rates each company both ways.

This adds Ownership Type, Recent M&A Activity, a Signals column, Estimated Deal Size Fit, and M&A Role Fit.

*Honest limits: these columns only draw on public information — news, filings, press releases. Claude is instructed not to treat silence as evidence a company isn't open to a deal.*

## 8. The Two-Tier Output System

Off by default, and now fully manual — this replaced an earlier automatic 25-company cap.

**When it's active.** Only when both of these are true: Discovery scope is "Find new companies," **and** Use a two-tier target list? is set to Yes. The tiering toggle and its Tier 1/Tier 2 size fields are hidden entirely whenever Discovery scope is "Just enrich these," so this shouldn't come up in normal use — but the underlying rule holds regardless: in every other case, you get one flat tracker with full research on everyone, and no Tier 2 tab logic runs at all.

**Tier 1 size / Tier 2 size.** Two plain number fields (defaults 25 and 75) — you set them directly, there's no automatic qualification pass, no dedup logic, and no ranking bonus for named companies baked into the mechanism. Claude ranks the discovered pool against your stated purpose and puts the top N (Tier 1 size) in full research; the next N (Tier 2 size) get a lighter pass.

**Tier 1 columns.** The full column set in Section 12.

**Tier 2 columns.** Exactly eleven: Company, Website, Industry / Sector, NAICS Code(s), NAICS Code Type, HQ Location / Footprint, Company Size, Opportunity Fit, Category, Source URL, Found Via. No revenue, no hiring signals, no contacts, no careers-page verification.

**Output structure.** Two tabs — "Tier 1 - Priority Targets" and "Tier 2 - Extended List." Tabs that depend on Tier-1-only columns (Job Posting Quick Links, Job Post Finder, Outreach Contacts) pull from Tier 1 only.

**Closing the loop.** If you want a Tier 2 company researched at full depth, copy its name and run the tool again with Discovery scope set to Just enrich these.

## 9. Reading the Live Prompt Panels

Each section's output panel updates instantly as you type — there's no "Generate" button.

- Copy prompt copies that section's prompt to your clipboard.
- If your browser blocks clipboard access, click Download .txt instead.
- Paste it into a new Claude chat and send it as-is.

## 10. Typical Workflow, Start to Finish

- Open prompt_builder.html.
- Fill in Shared Inputs.
- **Wide net first?** Run Section 2, prune the result down to the companies you actually want, and paste the survivors' Company column back into Shared Inputs.
- Set Section 1's Discovery scope to "Just enrich these" if you used Section 2, or "Find new companies" if you're skipping straight to a modest, bundled discovery pass.
- Set purpose, tiering (if using Find new companies), and any optional tabs or M&A columns.
- Copy the Section 1 prompt and paste it into a new Claude chat.
- Download the .xlsx tracker Claude produces.
- If you want a follow-up on any Tier 2 company, copy its name and re-run in "Just enrich these" mode.

## 11. Quick Troubleshooting

| Problem | Fix |
|---|---|
| The file opens as code/text instead of a page | Right-click → Open with → your browser |
| "Copy prompt" doesn't seem to do anything | Some browsers silently block clipboard access — use Download .txt instead |
| A prompt panel just shows placeholder text | You need at least one Shared Input field filled in (Sections 1 and 2) or a companies list (Section 3) |
| "No current codes use that wording" | Use official wording, such as "engineering services", or type part of a code, such as 5415 |
| Pull companies finds nothing | Use fewer or broader keywords, a 4-digit code, or no state |
| USAspending.gov didn't answer | Wait a minute and try again. The prompts work without it |
| Section 3 can't place most of my connections | Expected if the only file you attach is a current LinkedIn export, because it has no company names. Use your OLD LinkedIn data, add Company names yourself, or upload your own contact data |
| Section 3 shows "Never messaged" for someone I've messaged | Messages sent after your export date aren't in the file. Request a fresh export and re-run |
| Tiering didn't apply even though the checkbox says Yes | Check Discovery scope — tiering only activates in "Find new companies" mode (Section 8) |
| Output rows feel thin/generic | If tiering is active, check whether a company landed in Tier 2 — that tab is basic-info-only by design, not a research shortfall |

## 12. What's in the Output Tracker

The prompt asks Claude to research and fill in these 34 columns for every Tier 1 (or single-tier) company, 39 with M&A columns on:

Company, Website, Careers Page, Industry / Sector, Industry Emphasized, NAICS Code(s), NAICS Code Type, Why This NAICS Code, HQ Location / Footprint, Company Size, Revenue Band / Latest Revenue, Growth / Revenue Signal, Hiring Signal, Recent Hiring Trends, Salary Range (if posted), Opportunity Relevance, Opportunity Fit, Category, Why This Fits, Executive Role Fit, Warm Introduction Path, Outreach Approach, Key Contacts / Priority Titles, Compensation Benchmark, Suggested Search Keywords, Suggested Job Title Keywords, Source URL, Priority Score, Status, Next Action, Date Researched, Found Via, Government & Filing Data, and Layoff Check — plus a formula-computed Suggested Priority Rank column (see Section 13).

**Additions worth knowing about specifically**

- **Found Via** lists every source that surfaced the company. More independent sources means a stronger lead.
- **Government & Filing Data** holds hard facts such as federal contract dollars, small-business status or filed wages, each with its source and year.
- **Layoff Check** reports layoffs or WARN notices from the last 12 months. "Not checked" means exactly that.
- **NAICS Code(s)** now holds up to 5 codes per company (primary first), and **Why This NAICS Code** states the keyword used to derive them — see Section 3.
- **Careers Page** sits right next to Website — the company's own jobs/careers listing page specifically, not the homepage.
- **Industry Emphasized** adds the market-positioning detail a broad sector label misses.
- **Salary Range (if posted)** rides along with the Recent Hiring Trends check — reported only when a posting actually discloses one.
- **Hiring Signal** vs **Recent Hiring Trends**: the first is inferred from business trajectory, the second is a direct, concrete snapshot of current job postings.
- **Opportunity Relevance** is deliberately generic, so the same tool works for a job search, sales prospecting, or M&A.
- **Suggested Search Keywords** finds people; **Suggested Job Title Keywords** finds postings — tailored per company.
- **Key Contacts / Priority Titles** can carry a second line for public companies — a named cybersecurity executive sourced from the 10-K. See Section 18.

## 13. Reading the Formatted Tracker

- **Color-coded ratings.** Five rating columns shaded on a 5-step gradient, green (High) to red (Low). Legend on the Notes & Assumptions tab.
- **Suggested Priority Rank (1 = top priority).** A mechanical starting point next to the blank Priority Score column, computed from the five rating columns — compare the two and overrule where you disagree.
- **Website and Careers Page are clickable.** Source URL stays plain text on purpose.
- **Autofilter and frozen panes** on the header row and Company column.
- **Zebra striping** on alternating rows.
- **Priority Score, Status, and Next Action** get a distinct pale-yellow fill — your inputs, visually separate from Claude's research.
- **A Summary tab** with counts by Opportunity Fit, NAICS Code Type, and Category, plus a Top 5 by Suggested Priority Rank table.

## 13a. The Job Posting Quick Links Tab (and Its Limits)

If Add a Job Posting Quick Links tab? is Yes, the tracker gets a sheet with three HYPERLINK() formulas per company — LinkedIn Jobs, Indeed, and Google Jobs searches, pre-filled with company name and one job title.

*Say this plainly: this tab does not contain jobs, it contains links. Clicking one just opens a live search — exactly as if you'd typed it yourself.*

This is the cheap, safe option — it costs no extra research, pure string templating from data already generated in the main tracker.

## 14. The Job Post Finder Tab

If Add a Job Post Finder tab? is Yes, the tracker gets a minimal sheet: Company Name and the full Suggested Job Title Keywords cell (all variants, not reduced to one), nothing else — no formulas, no hyperlinks.

Different moment than Quick Links: that tab gives pre-built links to three platforms using one title; this tab gives the raw ingredients — company plus all keyword variants — to paste into whatever job board or search tool you actually want to use.

## 15. The Outreach Contacts Tab

If Add an Outreach Contacts tab? is Yes, the tracker gets a five-column sheet: Company, Contact Name, Title, Warm Introduction Path, Category. Copy columns A-C into Outreach Message Builder's bulk-paste box. When no one is named yet, Contact Name is blank and Title shows who to look for. Section 4 can find the name.

## 16. The Industry Events & Forums Tab (and How Category Drives It)

If Yes, adds a tab of real, upcoming conferences and trade shows — one row per event, not per company. The Relevant To column reuses your main sheet's Category values directly, so it stays connected to however your companies are already grouped.

Same honesty standard as everywhere else: only real, currently findable events with a real URL. Thin coverage is reported directly rather than invented.

## 17. The Company Activity & Events Tab

Off by default. One row per company instead of per event — recent LinkedIn activity, podcast/webcast appearances, upcoming events that company is attending or speaking at.

A meaningfully harder research task than Industry Events. Claude checks each company from a few different angles (LinkedIn page directly, podcast/webinar search, conference/sponsor search) before concluding there's nothing. Expect real unevenness — many rows will legitimately read "No recent public activity found" or, for a large batch, "not individually checked this pass," which is the honest result, not a sign something's broken.

## 18. Key Contacts and 10-K Filings

For publicly traded companies specifically, a second data point is layered on top of the practice-level Key Contact: a check of the company's most recent 10-K for a named individual responsible for cybersecurity governance (SEC Regulation S-K Item 106 / Item 1C). When found, added as a clearly labeled second line: "(per FY20XX 10-K)."

- Only applies to companies that file a 10-K at all — most pure-play vendors are privately held.
- It's the enterprise-wide security executive, not necessarily someone in your target department.
- Not every public company names someone — when that happens, the tracker says so directly.
- It's only as current as the filing.

## 19. Compensation Benchmark

If the named 10-K individual also appears in the company's proxy statement (DEF 14A) as a Named Executive Officer, their disclosed total compensation is reported alongside them.

*This will genuinely apply to a minority of companies — proxy statements only disclose compensation for the top handful of executives, and a security-specific role is rarely among them.*

## 20. Section 3 — LinkedIn Contact Enrichment

**What it does:** finds who you know at each target company, scores how warm each relationship is, and tells you who to contact first.

**LinkedIn changed its data file.** Since 12-28-2026, the Connections file you download no longer includes your contacts' company names, job titles or email addresses. It lists only names, profile links and connection dates, so the company names have to come from somewhere else. If you have a file from before 12-28-2026, keep it.

### Where will company names come from?

Every option is optional. Use any one, or combine them.

| You have | Do this |
|---|---|
| OLD LinkedIn data (downloaded before 12-28-2026) | Tick "Use my OLD LinkedIn data." Rename the file `Connections_old.csv` and attach it. If you also have a current file, attach both and Claude matches them by profile link |
| No file with company names | Tick "Add Company names myself (Manual)." Type people into the page, or add Company and Position columns to your current Connections.csv |
| More than one of these | Tick every box that applies. If they disagree, names you add yourself win, then your own contact data, then your OLD LinkedIn data. An OLD LinkedIn file with a later date than your own contact data wins over it |
| Your own contact data (a spreadsheet, CRM export, or Google or Outlook contacts) | Tick "Upload my own contact data" and attach the .csv or .xlsx file. It needs each person's name and company. Job title, profile link and a date help |

### Adding Company names yourself (Manual)

- Tick **Add Company names myself (Manual)** and enter your target companies. Three LinkedIn links appear for each: **People I know**, **One step away** and **Recruiters**.
- Click one, then set LinkedIn's **Current companies** filter. Without it, results include people who only mention the company.
- Record the people you find, either in the file or on the page. In the file, add columns named **Company** and **Position** to your current Connections.csv. On the page, use **People you found**, one per line: `Company | Name | Title | 1st or 2nd | mutual connection`.
- Don't try to fill in everyone. Only people at your target companies matter, and blank rows are fine.

**Messages stay optional.** Choose **Connections + Messages** to see who you've talked to and who's waiting on a reply, or **Connections only** to keep your conversations private. Messages rarely show where someone works, so they don't replace a source of company names.

### Other files worth attaching

| File | What it adds |
|---|---|
| messages.csv | Who you've talked to, and who's waiting on whom |
| Recommendations_Received / _Given.csv | Your strongest allies |
| Endorsement_Received_Info / _Given_Info.csv | People who vouched for your skills |
| Invitations.csv | Personal notes sent with a connection request |
| Positions.csv, Education.csv | Your own history, to spot former colleagues and classmates |
| Job Applications.csv, Saved Jobs.csv | Target companies you've already applied to |
| Company Follows.csv | Target companies you follow |
| Contacts.csv, ImportedContacts.csv | The address book you synced to LinkedIn, if you ever did. May include company and title |

These come in LinkedIn's larger archive (Me → Settings & Privacy → Data privacy → Get a copy of your data). Your archive may not have every file.

### What you get back

| Tab | What's in it |
|---|---|
| Summary | One row per company: matches, confidence, warmest contact, best next step |
| Contact Matches | Each match with its evidence, evidence date, 0-10 warmth score, role relevance and shared history |
| Outreach Msg | Columns A-C paste into Outreach Message Builder, warmest first |
| Target Connections | Message history and status for each match (needs messages) |
| Messages | The full conversations (needs messages) |
| Intro Paths | Who could introduce you to whom (needs 2nd-degree people) |
| Unplaced Connections | Your warmest connections with no known employer. Fill in Company and Title, then attach it next time under "Upload my own contact data" |
| Next Searches | LinkedIn search links, thinnest coverage first |

In Target Connections, orange rows are your move and yellow rows are waiting on them. Start with orange.

**Your list improves each time.** Every row you fill in on Unplaced Connections is kept for the next run.

**Limits**

- "Current (verify)" means the job information is more than 6 months old. Check the profile before you write.
- "May no longer be a connection" means the person is in your OLD LinkedIn data but not your current file. They're left off the Outreach Msg tab.
- A message that only mentions a company is not treated as proof that the sender works there.
- The warmth score measures your relationship, not how senior or useful the person is.
- The Messages tab copies your private conversations. Treat the workbook as personal, or choose "Connections only."
- The sample Section 3 workbook in the repo was made with v5 and an OLD LinkedIn file (before 12-28-2026), so it doesn't show the new tabs.

## 21. Section 4 — Department Contact Finder

**What it does:** finds named people at a target company through public web research, for when you don't know anyone there. It fills the gap when the tracker's Key Contacts column only has a title.

**How to use it**

- Paste 15 companies or fewer. Each one needs its own set of searches.
- Enter the **target role or department** as a team name, not a full job title: "Internal Audit" rather than "Managing Director, Internal Audit."
- Add **other names for this role**. Companies call the same team different things, and this is the biggest single help to coverage.
- Choose **who you want to find**: likely hiring managers, recruiters, peers, executive sponsors.
- Add your **past employers, schools and associations**, and Claude flags anyone who shares one.
- Ran Section 3 first? Tick the box and attach that workbook. Claude marks people you already know and suggests who could introduce you.
- Paste the prompt into a new Claude chat with Web search on.

**What Claude does.** It first learns what each company calls the team, then searches at least five angles: LinkedIn results, company pages, conference speakers, authors and podcasts, press releases, associations, and recruiters. It then checks that each person still works there.

| Tier | Definition |
|---|---|
| 1 — Exact | Title or team name matches the target directly |
| 2 — Adjacent | Same general practice area, broader scope |
| 3 — Umbrella | Parent practice likely overseeing the target area |

**What you get back**

- **Contacts** — each person with contact type, tier, evidence date, confidence, sources and a conversation hook.
- **Outreach Msg** — columns A-C paste into Outreach Message Builder.
- **Coverage** — what was searched at each company, what's missing, and a LinkedIn search link to fill gaps by hand.

**Limits.** Claude usually can't open LinkedIn profiles, so it relies on what public search shows. "Verify first" means the evidence is old. Claude won't guess email addresses or collect personal contact details.

## 22. A Faster Way to Fill This Out (Reverse Note)

If you'd rather not use the web form at all, there's a companion plain-text template — Target_Company_Research_Prompt_Template (.md) — with the same fields laid out as fill-in-the-blank text you can paste directly into a Claude chat. Use whichever format is more convenient in the moment; both produce the same result. (Note: the template covers Section 1 and Section 3. Use the web form for Sections 2 and 4, the NAICS lookup and the federal contractor pull.)
