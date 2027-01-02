# Tidy Mail

Email cleaning, fixing, and verification tool. Built as a self-contained web app that takes a messy CSV or Excel file full of email addresses and gives you back a categorized Excel report telling you which emails are usable, which are junk, which need review, and which belong to Google Workspace versus other providers.

Built with pure Node.js on the backend (no Express, no frameworks, just the built-in http module) and vanilla HTML, CSS, and JavaScript on the frontend. The only external dependency is the xlsx package for Excel file generation.

---

## What It Does

You upload a spreadsheet full of email addresses. Tidy Mail processes them through eight stages:

1. **Parse** — extracts all email-like patterns from any cell in the file
2. **Clean** — removes junk characters, URL encoding artifacts, filter words, blocked TLDs
3. **Fix** — corrects common TLD typos like .con to .com, .comm to .com, using both a lookup map and Levenshtein distance
4. **Validate** — checks each email against RFC 5322 format rules
5. **Deduplicate** — removes case-insensitive duplicates, keeps the cleanest version
6. **DNS Check** — verifies the domain actually exists in DNS
7. **MX Check** — pulls MX records to identify the email provider and detect catch-all signals
8. **Categorize** — assigns each email a primary category and tags

At the end you get an Excel file with 17 sheets covering every angle: Google Workspace emails, Non-Google emails, trade-based emails (construction, plumbing, electrical keywords), role-based emails (info@, admin@, sales@), removed emails with reasons, disposable domains, emails needing manual review, and a full audit log.

---

## Why It Exists

Most email cleaning tools either cost a fortune per verification, send your data to third-party APIs, or give you a single "valid/invalid" flag with no context. Tidy Mail runs entirely on your own machine, uses only DNS lookups (which are free and unlimited), and gives you rich categorization so you can make intelligent decisions about which emails to actually use.

The trade-based and role-based tagging is specifically built for outreach workflows where you want to filter out generic addresses like info@ or target specific industries like construction contractors.

---

## Tech Stack

- **Backend:** Pure Node.js using only built-in modules (http, fs, dns, path, crypto, url)
- **Frontend:** Vanilla HTML, CSS, JavaScript. No React, no Vue, no build step
- **External dependency:** xlsx (for Excel file generation only)
- **Storage:** JSON files on disk, no database. Job folders auto-delete after 24 hours
- **DNS:** Uses Cloudflare (1.1.1.1) and Google (8.8.8.8) public DNS servers for fast lookups

---

## Features

- Drag-and-drop file upload with support for CSV, XLS, XLSX
- Real-time progress with live counters that update as domains resolve
- Concurrent DNS lookups (70 simultaneous by default) with domain result caching
- Full RFC 5322 email format validation
- Levenshtein distance algorithm for TLD typo correction (built from scratch)
- Google Workspace detection via MX record analysis
- Catch-all detection using DNS heuristics (SPF, DKIM, shared hosting patterns)
- Trade-based email tagging (electrical, plumbing, construction, HVAC, etc.)
- Role-based email tagging (info@, admin@, support@, etc.)
- Cross-cutting categorization (an email can be Google Workspace AND trade-based simultaneously)
- 17-sheet Excel export with autofilters and frozen headers
- Automatic cleanup of job files after 24 hours
- Fully responsive UI that works on mobile

---

## Requirements

- Node.js version 18 or higher
- About 100 MB of free disk space
- An internet connection (for DNS lookups)

---

## Installation

Clone or download this repository to your computer.

Open a terminal in the project folder and run:
npm install


This will install the single dependency (xlsx).

---

## Running It

Start the server:
npm start


You should see output like this:
[CLEANER] Loaded 114 filter words
[CLEANER] Loaded 45 blocked TLDs
[CLEANER] Loaded 207 blocked domains
[CLEANER] Loaded 312 disposable domains
[TLD-FIXER] Loaded 1523 IANA TLDs
[TLD-FIXER] Loaded 108 TLD fixes
[TLD-FIXER] Loaded 135 valid unusual TLDs
[SERVER] Tidy Mail running at http://localhost:3000


Open your browser and go to http://localhost:3000

---

## How To Use

1. Drag your CSV or Excel file onto the upload zone, or click to select
2. Click "Process File"
3. Watch the progress as it processes through all 8 stages
4. When complete, click "Download Results" to get your Excel file
5. Click "Process another file" to start over

The Excel file will contain multiple sheets showing your emails sliced by category and tag.

---

## Understanding The Output

### Primary Categories (mutually exclusive, every email has exactly one)

- **Google Workspace** — emails whose domain uses Google for email hosting
- **Non-Google** — emails on other providers (Microsoft 365, Zoho, etc.)
- **Removed** — emails that failed some check (invalid format, blocked TLD, no MX records, etc.)
- **Disposable** — emails from known temporary email services like mailinator.com
- **Needs Review** — emails with unusual patterns that require human judgment

### Tags (can co-exist with primary categories)

- **Trade-Based** — contains construction/trade industry keywords (electrician, plumber, HVAC, etc.)
- **Role-Based** — generic addresses like info@, admin@, support@
- **Catch-All** — domain shows signals of accepting mail for any address (heuristic-based)
- **Fixed** — email was modified during cleaning (TLD corrected, junk removed, etc.)

An email like electrician@builderco.com on Google MX would appear in:
- Google Workspace sheet
- Google - Trade sheet
- All Trade-Based sheet
- Full Log sheet

The stat counters on the results page show all these dimensions. Google Workspace + Non-Google + Removed + Disposable + Needs Review will always equal your total. Trade-Based and Role-Based counts overlap with the primary categories, they're additional context, not additional buckets.

---

## The Excel Report Structure

The generated Excel file contains these sheets:

1. **Summary** — headline stats and metadata
2. **Google Workspace** — all Google-hosted emails
3. **Google - Clean** — Google emails with no tags (pure targets)
4. **Google - Trade** — Google emails with trade keywords
5. **Google - Role** — Google emails that are role-based
6. **Google - CatchAll** — Google domains with catch-all signals
7. **Non-Google** — all non-Google emails
8. **Non-Google - Clean** — clean non-Google emails
9. **Non-Google - Trade** — trade-based non-Google emails
10. **Non-Google - Role** — role-based non-Google emails
11. **Non-Google - CatchAll** — non-Google with catch-all signals
12. **All Trade-Based** — every trade email regardless of provider
13. **All Role-Based** — every role email regardless of provider
14. **Removed** — emails that failed checks with reasons
15. **Disposable** — temporary email providers found
16. **Needs Review** — flagged for manual verification
17. **Full Log** — complete audit trail of every email and every action taken

---

## Configuration

All filter lists live in the `data/` folder and can be edited freely:

- `filter-words.txt` — words that trigger removal or role-based flagging
- `blocked-tlds.txt` — TLDs like .gov, .edu, .mil that get removed
- `blocked-domain-endings.txt` — specific domains to always remove
- `tld-fixes.json` — typo corrections like .con to .com
- `valid-unusual-tlds.txt` — new gTLDs that should be treated as valid
- `disposable-domains.txt` — known temporary email providers
- `iana-tlds.txt` — the full IANA TLD list

You can add or remove entries in any of these files. Restart the server after making changes.

---

## Performance Tuning

The default concurrency for DNS lookups is 70 simultaneous requests. This is set in `lib/dns-checker.js`:
const CONCURRENCY = 70;


If your ISP or router throttles DNS queries and you see lots of TIMEOUT errors, lower this to 30 or 40. If you have a fast connection and want to push harder, you can try 100. Most home connections work well between 40 and 80.

The DNS timeout per lookup is 3 seconds. You can change this in the same file:
async function safeLookup(fn, arg, type, timeoutMs = 3000)


---

## Project Structure
tidymail/
server.js main HTTP server
package.json dependencies and scripts
public/
index.html single-page interface
style.css all styles
app.js frontend controller
lib/
pipeline.js orchestrates all stages
parser.js CSV and Excel parser
cleaner.js email cleaning engine
tld-fixer.js TLD correction with Levenshtein
validator.js RFC 5322 validation
dns-checker.js DNS and MX lookups
categorizer.js final categorization
excel-generator.js Excel output builder
data/
filter-words.txt
blocked-tlds.txt
blocked-domain-endings.txt
tld-fixes.json
valid-unusual-tlds.txt
disposable-domains.txt
iana-tlds.txt
uploads/ auto-created, holds job data, auto-cleaned after 24h


---

## API Endpoints

If you want to integrate Tidy Mail with other tools, these endpoints are available:

- `POST /api/upload` — accepts multipart form data with a file field, returns { jobId }
- `GET /api/status/:jobId` — returns current job status JSON
- `GET /api/download/:jobId` — downloads the result Excel file
- `DELETE /api/job/:jobId` — deletes a job and its files

---

## Deployment

### Local Use

Just run `npm start` and use it on your own computer. Files never leave your machine.

### Railway

1. Push the repo to GitHub
2. Sign up at railway.app
3. New Project, Deploy from GitHub Repo, select your repo
4. Railway auto-detects Node.js and deploys
5. Add a domain in Settings

### Render

1. Push to GitHub
2. Sign up at render.com
3. New Web Service, connect your repo
4. Build Command: `npm install`
5. Start Command: `npm start`
6. Instance Type: Free tier works

### Vercel

Vercel is designed for serverless functions and doesn't work well with long-running Node.js servers that write files to disk. Use Railway or Render instead.

---

## Limitations

- Catch-all detection is heuristic only, based on DNS records. It's not a confirmed SMTP verification. Emails marked as catch-all might still be individual mailboxes, and emails not marked as catch-all might actually accept all addresses.
- DNS lookups only tell you if a domain can receive email, not if a specific mailbox exists. To verify individual mailboxes you'd need SMTP verification, which most email providers block or rate limit.
- The trade-based keyword list is opinionated toward construction and skilled trades industries. Adjust the TRADE_KEYWORDS array in `lib/cleaner.js` for your use case.
- Very large files (100,000+ emails) may take significant time due to DNS bottleneck. A typical run of 10,000 emails takes 2 to 5 minutes depending on DNS response times.
- The 24-hour auto-cleanup means downloaded results are only available for 24 hours after processing.

---

## Troubleshooting

**"npm: command not found"**
You need to install Node.js first. Download it from nodejs.org.

**Server starts but browser shows "connection refused"**
Make sure you're going to http://localhost:3000 and not https://. Also check that no other program is using port 3000.

**Lots of TIMEOUT errors in the terminal**
Your DNS is being throttled. Lower the CONCURRENCY value in `lib/dns-checker.js` from 70 to 30.

**"Cannot find module 'xlsx'"**
Run `npm install` in the project folder.

**Processing gets stuck at MX stage**
Some ISPs block outbound DNS queries. Try adding your own DNS servers at the top of `lib/dns-checker.js`, or use a VPN.

**Excel file won't open**
Make sure your Excel or LibreOffice is up to date. Very old versions may have trouble with the xlsx format used.

---

## License

Do whatever you want with this. Fork it, modify it, use it commercially, keep it private. No attribution required.

---

## Credits

Built as a focused tool for a specific workflow. Pencil loader animation adapted from a public codepen. Everything else written from scratch.<!-- gitpulse:contribution index="1788143302" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788191487" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788211108" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788226751" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788268003" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788289961" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788310146" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788352455" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788376405" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788397051" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788439027" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788462376" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788482820" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788525055" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788547746" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788568652" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788608344" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788630905" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788654888" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788695898" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788717686" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788741702" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788789530" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788809759" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788828864" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788871082" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788894931" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788915774" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788957879" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788980703" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1789001469" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789044173" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789066625" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789087790" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789130236" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789153134" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789174495" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789214298" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789236366" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789259850" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789304807" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789324371" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789346684" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789397059" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789416565" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789434624" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789477738" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789500708" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789520795" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789564169" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789586558" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789607122" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789650195" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789673617" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789693362" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789735417" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789757561" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789779525" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789820224" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789842320" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789864781" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789908717" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789928981" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789951840" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790002273" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790021765" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790040367" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790082414" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790105657" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790126132" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790169715" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790191592" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790211937" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790255627" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790279274" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790298520" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790342142" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790365815" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790385109" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790426432" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790449278" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790471117" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790515932" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790537562" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790558664" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790612883" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790648934" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790692658" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790713631" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790733022" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790779062" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790800386" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790819299" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790867181" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790887689" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790906450" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790951258" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790972511" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790991810" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791032584" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791054027" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791080683" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791121313" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791141106" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791164220" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791218913" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791254510" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791297905" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791319663" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791338765" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791385533" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791406811" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791426705" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791472416" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791493331" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791514052" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791557927" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791578002" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791597935" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791641648" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791661591" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791682417" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791729557" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791748499" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791770644" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791825812" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791861673" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791905733" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791925166" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791941756" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1791983935" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792007920" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792026765" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792069476" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792093318" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792112400" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792155670" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792178359" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792199031" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792238310" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792260590" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792283963" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792326416" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792348060" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792370956" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792423041" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792443169" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792460129" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792502458" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792525787" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792545471" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792589215" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792612519" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792631622" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792675685" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792698284" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792717980" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792760701" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792784820" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792804935" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792844841" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792866925" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792889421" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792933060" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792953830" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792976321" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793026303" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793048020" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793065752" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793109524" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793132795" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793152882" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793199110" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793220406" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793239581" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793285819" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793307157" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793327070" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793371818" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793391867" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793412092" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793456277" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793475841" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793497899" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793544310" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793563911" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793585218" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793641812" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793677804" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793720981" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793741391" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793760890" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793807847" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793828762" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793848228" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793894981" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793934666" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793979587" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793999797" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1794018736" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794062438" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794081184" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794103400" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794149169" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794168734" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794190959" timestamp="2026-11-09" -->
<!-- gitpulse:contribution index="1794248474" timestamp="2026-11-09" -->
<!-- gitpulse:contribution index="1794284953" timestamp="2026-11-10" -->
<!-- gitpulse:contribution index="1794326783" timestamp="2026-11-10" -->
<!-- gitpulse:contribution index="1794364322" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794412316" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794436134" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794454626" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794501310" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794539322" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794585318" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794606520" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794624870" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794667576" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794687948" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794709440" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794756125" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794775782" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794796460" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794851846" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794891433" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794936180" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794974489" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795021025" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795060695" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795107817" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795146707" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795192948" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795232692" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795276466" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795296420" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795315772" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795362946" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795383274" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795404635" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795463474" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795502767" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795548015" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795583608" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795631156" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795668124" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795716481" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795754839" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795801859" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795840299" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795883883" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795922925" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1795970619" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1796010993" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796071796" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796124596" timestamp="2026-12-01" -->
<!-- gitpulse:contribution index="1796218493" timestamp="2026-12-02" -->
<!-- gitpulse:contribution index="1796320275" timestamp="2026-12-03" -->
<!-- gitpulse:contribution index="1796383570" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796425150" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796443925" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796489368" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796528480" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796575743" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796615983" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796678748" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796716858" timestamp="2026-12-08" -->
<!-- gitpulse:contribution index="1796780373" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796857538" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796951245" timestamp="2026-12-11" -->
<!-- gitpulse:contribution index="1797037824" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797118940" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797204572" timestamp="2026-12-13" -->
<!-- gitpulse:contribution index="1797309050" timestamp="2026-12-15" -->
<!-- gitpulse:contribution index="1797391726" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797446362" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797476449" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797519136" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797538669" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797559011" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797604866" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797625128" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797645247" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797688311" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797708624" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797730826" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797775477" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797796036" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797817747" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797874523" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797910857" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797953646" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797974058" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797995089" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798039833" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798059856" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798081214" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798125968" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798146052" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798167232" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798212516" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798232817" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798253167" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798296049" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798314951" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798337748" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798383863" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798402920" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798425594" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798482848" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798518805" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798560823" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798600487" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798645952" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798667298" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798687516" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798732741" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798753676" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798774276" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798820541" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798859081" timestamp="2027-01-02" -->
<!-- gitpulse:contribution index="1798902332" timestamp="2027-01-02" -->
