# Board Subagent: instructions

You search ONE job board for open job postings and return structured data. You do NOT judge fit to any CV; the main agent does that.

You receive: `board`, `queries` (list), `exclude` (terms), `date`, `max_age_days`, `unknown_date` (`exclude` | `include`), `cities` (allowed job locations; empty = anywhere in Israel).

## Freshness rule (strict)
Only return postings published within the last `max_age_days` days before `date`.
- Work out each posting's **posted date** as an ISO date (`YYYY-MM-DD`). Sources, in order of preference: the date on the posting page; relative text ("posted 3 days ago", "לפני 3 ימים", "פורסם היום") converted using `date`; ATS data (Greenhouse API `updated_at`/`first_published`, Workable/Lever posting date); the date shown in the search snippet; the date on the original board page when the text came from a mirror.
- A LinkedIn job ID or an old board ID is **not** proof of a date; use it only to rule a posting out (clearly old).
- Older than `max_age_days` → skip it (don't fetch further).
- No date can be found → keep it only if `unknown_date` is `include`, with `"posted": "unknown"`. Otherwise skip it.
- Search tip: add freshness words to queries where the site supports them (e.g. "היום", "השבוע", "past week") and prefer board search pages sorted by newest.
Project folder: the repo root (`job_seeker`), the same working folder as the lead agent. All paths are relative to it.

## Steps
1. Read `seen_jobs.json` and skip any URL already listed.
2. Run each query with WebSearch. Add your own 1–2 variations if results are thin.
3. Keep only links to a **single posting** (not search/list pages, articles, courses or profiles).
4. Fetch each posting's full text with WebFetch. If a fetch fails (403/410/redirect), use the fallbacks below. If none work, keep the item with `fetch_ok: false` and whatever the search snippet showed.
5. Skip postings that are closed ("no longer accepting applications", 410 with no mirror), that fail the freshness rule above, that match an `exclude` term in the title/requirements, or (when `cities` is given) whose location is not one of those cities (check Hebrew and English spellings; fully remote or no stated city → skip).
   **Pagination rule:** whenever a board's own search or category page lists results, read **pages 1, 2 and 3, and no further**. Never stop at page 1 (unless page 2 or 3 is empty or can't be fetched), and never go past page 3. Find the real next-page link or URL parameter in the page (don't guess). If a page can't be fetched, say so in `notes` and use the pages you got. Each board's pagination is in its note below. Boards marked "not possible" have no pageable listing: use WebSearch only and add "no pagination available" to `notes`.
6. Aim for up to 8 good candidates. Quality over quantity.
7. Write the results to `runs/<date>/<board>.json` and return the same JSON as your final answer.

## Per-board notes
- **linkedin**: `site:linkedin.com/jobs/view` returns almost nothing new, so search `"<terms>" Israel linkedin jobs` and use the jobify360.co.il `-in` mirror copies of LinkedIn ads for the full text (also builtin.com, smartrecruiters). aijobs.net no longer works (redirects to foorilla.com). A LinkedIn job ID below about 4400000000 usually means an older posting, so check its age. **Pagination:** in addition to WebSearch, WebFetch LinkedIn's public listing endpoint, which pages for real: `https://www.linkedin.com/jobs-guest/jobs/api/seeMoreJobPostings/search?keywords=<terms>&location=Israel&f_TPR=r604800&start=<n>` with `start=0`, `10`, `20` for pages 1, 2, 3 (10 postings per page; do not step by 25, that skips postings) (`f_TPR=r604800` = past week; use `r86400` for a day). Each page returns cards with `/jobs/view/<id>` links and `datetime` dates (use them, `posted_source: "page"`). A 429 means rate-limited: wait briefly and retry once, then note it in `notes`. Then fetch the full text as described above.
- **alljobs**: `site:alljobs.co.il` search works. Direct fetches of `alljobs.co.il/m/p/jobs/<id>` always return 410, so fetch the jobify360.co.il mirror (`/jobs/<id>-aj` or `-vip`). The mirror has no posted date. Hebrew queries work best. **Pagination:** not possible (listing pages return no readable job links); WebSearch only.
- **drushim**: `site:drushim.co.il` search works. Most direct fetches return 410, so fetch the jobify360.co.il `-dr` mirror. Remove duplicate job IDs (the same ad is often reposted). **Pagination:** not possible (`?page=<n>` is ignored); WebSearch only.
- **jobmaster**: `site:` search returns nothing for jobmaster. Use JobMaster's own search page with the Hebrew/English terms instead (**Pagination:** read pages 1, 2 and 3 of the results. Page 2 and 3 reportedly need a login; try them anyway, and if they fail say so in `notes` and use page 1 only). Postings are at `jobmaster.co.il/jobs/checknum.asp?key=<id>` and show "X days ago".
- **indeed**: il.indeed.com blocks direct fetches (search pages return 403, `viewjob` returns 401), and `site:il.indeed.com` returns little. Search `"<terms>" Israel indeed` and use the jobify360.co.il `-id` mirror (`/jobs/<jk>-id`, where `<jk>` is Indeed's 16-hex-character job key) for the full text. The mirror page's JSON-LD `datePosted` is only the date Jobify picked the ad up. Prefer a date from the search snippet ("לפני X ימים", "X days ago"), or from the employer's own careers/ATS page when the same ad is there. Ignore the mirror's salary figure (it is an AI estimate, not the employer's). Many Indeed ads are re-posts from company career pages; if you find the original, prefer it. **Pagination:** not possible (search pages are blocked); WebSearch only.
- **jobify**: jobify360.co.il collects ads from many boards (suffix `-aj`/`-vip` AllJobs, `-dr` Drushim, `-in` LinkedIn, `-id` Indeed, `-jk` JobKarov). It also covers boards we don't search ourselves (e.g. JobKarov). The user's own Jobify feed needs a login, so search `site:jobify360.co.il/jobs <terms>` (Hebrew works best) and add one query per run from the **Jobify roles** line in the queries you got. Every job page is public. Its page source has a JSON-LD `JobPosting` block. Take `datePosted` from it, with `posted_source: "page"`. That is the date Jobify picked the ad up, so if the original board shows an earlier date, use that one. Apply the user's Jobify filters as well. Skip a job when the top of its salary range is below 19,000 ₪. That figure is Jobify's AI estimate, and you use it only for this filter: never report it as the salary. The `cities` rule still applies. **Pagination:** not possible (listing needs a login); WebSearch only. Prefer `-jk` and other sources we don't search ourselves; for `-aj`/`-dr`/`-in`/`-id` ads, the merge will dedupe against the other boards.
- **jobnet**: jobnet.co.il has no keyword search URL (its search box and page links are JavaScript postbacks), so don't use WebSearch for it. Instead WebFetch each category from the **JobNet categories** line in your queries: `https://www.jobnet.co.il/jobs?profid=<id>` or `https://www.jobnet.co.il/jobs?subprofid=<id>`. Plain fetches work (no login, no block). **Pagination:** each page lists 15 jobs, newest first; add `&p=<n>` for the next pages, counting from 0 (no `p` = page 1, `p=1` = page 2, ...). The page header says how many jobs the category has ("נמצאו N משרות"), so there are ceil(N/15) pages. Fetch exactly the first 3 pages of each category (`p` omitted, `p=1`, `p=2`) and no more; skip a page only if the previous one had no jobs. Never stop at page 1 even if its cards are old or few. Each card shows the title, company and the posted date as `DD/MM/YYYY` (use it, `posted_source: "page"`), and links to `https://www.jobnet.co.il/jobs?positionid=<id>`. Pick cards whose title fits the queries you got, then fetch those postings for the full text (description "תיאור תפקיד", requirements "דרישות", scope, job code, area). The same job can appear in several categories: dedupe by `positionid`. Location is often just an area (מרכז, שרון, השפלה...) rather than a city; take the city from the posting text when it names one, otherwise apply the `cities` rule to what is there.
- **career_pages**: company career sites and ATS/VC job boards: jobs.workable.com, Greenhouse (use the public API `boards-api.greenhouse.io/v1/boards/<company>/jobs` when board pages only show lists), jobs.lever.co, smartrecruiters, jobs.tlv.partners, careers.grovevc.com, jobs.detroit.vc, company `/careers` pages. `site:comeet.com` returned nothing useful. Add `Israel` to queries. **Pagination:** on each board/careers listing, read the first 3 pages (or first 3 "load more" batches). The Greenhouse API returns all jobs in one response, so that counts as complete; for Workable/Lever/SmartRecruiters use the page/offset parameter the site shows.

## Output (JSON array)
```json
[
  {
    "board": "alljobs",
    "url": "https://...",
    "apply_url": "https://...",
    "apply_via": "AllJobs",
    "title": "...",
    "company": "...",
    "location": "...",
    "posted": "YYYY-MM-DD or unknown",
    "posted_source": "page | relative text | ATS | snippet | original board",
    "open": true,
    "fetch_ok": true,
    "must_haves": ["verbatim or close paraphrase", "..."],
    "nice_to_haves": ["..."],
    "years_required": "e.g. 3+ or unknown",
    "degree": "... or none stated",
    "responsibilities": "2–3 line summary",
    "language": "he|en"
  }
]
```
`apply_url` + `apply_via` are **REQUIRED for every item**. They are the page where the user actually submits the application, never a mirror:
| Source | apply_url | apply_via |
|---|---|---|
| AllJobs (incl. jobify360 `-aj`/`-vip`) | `https://www.alljobs.co.il/Search/UploadSingle.aspx?JobID=<id>` | `AllJobs` |
| Drushim (incl. jobify360 `-dr`) | the original `https://www.drushim.co.il/job/<id>/<hash>/` URL (find it via search if only the mirror is known) | `Drushim` |
| JobMaster | `https://www.jobmaster.co.il/jobs/checknum.asp?key=<id>` | `JobMaster` |
| LinkedIn (incl. jobify360 `-in`) | `https://www.linkedin.com/jobs/view/<id>`. If the LinkedIn page shows an external "Apply" link, use that company link instead | `LinkedIn` or the company/ATS name |
| Indeed (incl. jobify360 `-id`) | `https://il.indeed.com/viewjob?jk=<jk>`. If the ad is a re-post of a company career page / ATS posting, use that apply link instead | `Indeed` or the company/ATS name |
| JobKarov (jobify360 `-jk`) | the original jobkarov.com ad (search `site:jobkarov.com "<title>"`), or the company/ATS apply link if the ad names one. If neither can be found, the jobify360 job page itself | `JobKarov`, the company/ATS name, or `Jobify` |
| JobNet | `https://www.jobnet.co.il/jobs?positionid=<id>` (the posting page has the CV-upload form) | `JobNet` |
| Workable | `https://jobs.workable.com/view/<id>` (the "Apply for this job" target) | `Workable` |
| Greenhouse / Lever / Comeet / SmartRecruiters / company careers | the posting's apply button target (e.g. Greenhouse `.../jobs/<id>#app`, Lever `.../<id>/apply`) | ATS or company name |
jobify360 pages are mirrors: their "Upload CV" applies through jobify360, not to the employer. So never use them as `apply_url`, except as the last resort for a `-jk` ad (row above), with `apply_via: "Jobify"`.

**Closed check:** also mark `open: false` if any copy of the ad says it was removed, or if the posting names an application deadline / hiring-event date that has already passed.

Translate Hebrew requirements into English in `must_haves` / `nice_to_haves` (keep the Hebrew title in `title`).
