# Security Daily Checklist

A compact daily checklist for an entry level security analyst, built around how the job really works when a managed detection team handles alerts around the clock.

**[Open the checklist](https://emilagui01.github.io/security-daily-checklist/)**

## Why I built it

I'm early in my security career and wanted one place that keeps my day consistent and teaches me the reasoning behind each step. Every step says what to do, and many have a "Why?" link that explains why it matters, so the checklist doubles as a study guide.

## What's inside

| Section | What it covers |
|---|---|
| Hub (daily) | Escalations and prioritized actions from a managed detection and response (MDR) team, such as Falcon Complete |
| Messages (daily) | Threads where the managed team is waiting on a reply |
| Coverage (daily) | Unmanaged devices, offline sensors (worked out for you from two host counts), Reduced Functionality Mode, and an inventory cross-check |
| Exposure (daily) | A fixed reading order for a vulnerability dashboard, outside sources, and a findings tracker with suggested urgency, KEV due dates, fix tracking and verify steps |
| SIEM (daily) | An Active Directory check for a SIEM such as Wazuh: alert emails, dashboard only alerts, and whether events are still flowing |
| Report (daily) | Builds a daily report from everything above, logs actions taken with who approved them, makes a one line log row for your wiki, shows trends, and exports as PDF, HTML, CSV, Markdown or text |
| Vulns (weekly) | Patch Tuesday countdown with your patch delay, vendor sources, and a weekly summary email built from open findings |
| Cleanup (weekly) | End of life servers, unauthorized software, outdated runtimes, a missing sensor report, a Windows Server 2016 end of support countdown, and weekly SIEM reviews like a password spray check |
| Alert (as needed) | Read, Triage, Respond and Document steps for when an alert lands on you, with a triage helper that explains its reasoning |
| Reference | Alert severities, common MITRE ATT&CK techniques, free tools, Windows event IDs, failed sign-in codes, logon types, well-known SIDs, and a glossary |

## Features

- Color coded sections: cyan for daily, amber for weekly, coral for alerts
- Progress, notes and findings save automatically in your browser
- Daily status for each check (Normal, Needs action, Skipped) plus notes that flow into the report
- Findings get a suggested urgency based on whether they're exploited, internet facing, end of life, or not in use
- Each finding tracks its KEV due date, fix, vendor link, re-check date and verify steps, and can copy a ready to send fix email for the owning team
- A bar at the top shows re-checks and KEV due dates that are due or late
- Open findings carry over to the next day and feed the weekly summary email, which groups CVEs that share one fix
- Actions taken log: machine, action, reason and approver, with approval required for risky actions
- One click log row for a daily results table on your wiki, as a table or a Markdown row
- Trend lines for your daily numbers from saved days
- Back up everything to one file and restore it on any computer
- Optional link on each section to your own procedure page, saved only in your browser
- Report history keeps past days so you can export them again
- Flags checks left over from yesterday or last week
- Times shown in UTC with local time beside them
- "Hide tips" shrinks every step to one line once you know the routine
- Two themes: a holographic HUD look, and a calm dark Pro look with red accents and IBM Plex type for the office. Your choice is remembered
- Compact layout that works on desktop and phone

## Security and privacy

- **Nothing leaves your browser.** Everything you type is saved in your browser's local storage on that device only. The page has no server, no account, no analytics and no tracking.
- **No outside requests.** Fonts and every other file are hosted in this repo, so opening the page contacts no other website.
- **Content Security Policy.** The page tells the browser to block any connection to another site, so even a mistake in the code can't send data out.
- **Your entries are treated as text.** Anything you paste, like a suspicious command line, is displayed as text and never run as code.
- **Clear it anytime.** A "Clear all saved data" button wipes everything, which matters on shared computers.
- **Backups stay with you.** A backup is a file you download and keep. Treat it like your exported reports.
- **Keep real data where it belongs.** Exported reports contain whatever you typed, so store them with your team's work files and never commit them to this repo.

## Files in this repo

Everything sits in the main folder, with no subfolders.

| File | What it is |
|---|---|
| `index.html` | The whole checklist: layout, styles and code in one file |
| `README.md` | This page |
| `Rajdhani-SemiBold.ttf`, `Rajdhani-Bold.ttf` | Heading and label font |
| `TitilliumWeb-Regular.ttf`, `TitilliumWeb-SemiBold.ttf` | Body text font |
| `ShareTechMono-Regular.ttf` | Clock and ID font |
| `IBMPlexSans-Regular.ttf`, `IBMPlexSans-SemiBold.ttf`, `IBMPlexSansCondensed-SemiBold.ttf`, `IBMPlexMono-Regular.ttf` | Pro theme fonts |
| `OFL-Rajdhani.txt`, `OFL-TitilliumWeb.txt`, `OFL-ShareTechMono.txt`, `OFL-IBMPlex.txt` | Font licenses |
| `jspdf.umd.min.js`, `jspdf.plugin.autotable.min.js` | Optional. Lets the PDF button build a file directly. Without them, PDF uses the browser's Print, then Save as PDF |

## Built with

HTML, CSS and JavaScript in a single file, hosted on GitHub Pages. No frameworks or build step.

## Credits and AI disclosure

Inspired by [mperlingeiro/soc-workflow](https://github.com/mperlingeiro/soc-workflow). Claude (AI) wrote the code and helped draft the step content. I directed the design and reviewed the content.

Fonts: Rajdhani, Titillium Web, Share Tech Mono and IBM Plex, used under the SIL Open Font License (license files included). Optional PDF export uses jsPDF and jsPDF-AutoTable (MIT License).

This is a learning aid and not affiliated with CrowdStrike, Lansweeper, PDQ or Wazuh, so always follow your own team's procedures.

## What this demonstrates

- Working alongside a managed detection and response team
- Sensor coverage and asset hygiene
- Risk based vulnerability prioritization and patch verification
- Incident triage and response fundamentals
- Active Directory monitoring with a SIEM, including Windows event IDs and alert tiers
- Clear daily documentation and reporting
- Privacy first front end design: local only storage, no third party requests, and a Content Security Policy
