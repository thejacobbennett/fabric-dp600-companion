# Fabric Learning Hub

**A mobile-first hub for keeping up with Microsoft Fabric and learning it properly: a daily feed of feature news, a guided DP-600 study track in prerequisite order, and a searchable reference, all linked back to Microsoft Learn.**

[**Live site → thejacobbennett.github.io/fabric-dp600-companion**](https://thejacobbennett.github.io/fabric-dp600-companion/) · Reviewed daily · No sign-up · No cookies · [RSS feed](https://thejacobbennett.github.io/fabric-dp600-companion/feed.xml)

![The Latest page: Fabric feature news with topic and status filters, and a post with its timeline, sources and related study steps](https://raw.githubusercontent.com/thejacobbennett/fabric-dp600-companion/main/docs/screenshots/home.png)

## Why it exists

Microsoft Fabric changes every week, and the official material is spread across Microsoft Learn courses, docs, two product blogs, conference keynotes and community posts. Two problems follow. The news is hard to follow: the same feature is announced as a sneak peek, then a preview, then generally available, often under different names, so most feeds repeat it three times. And the main certification course, DP-600, is long and assumes skills it never teaches, in an order that sometimes uses an idea before introducing it.

Fabric Learning Hub fixes both. The news feed keeps **one post per feature** and adds new developments to that post's timeline instead of posting it again. The study track walks the whole DP-600 course in an order where **every prerequisite comes first**, with short primers for the gaps. Both point back to the exact Microsoft Learn pages, and to each other.

## What it does

| Area | What you can do |
| --- | --- |
| **Latest** (home page) | Read Fabric feature news, one post per feature, with a dated timeline of every development (sneak peek → preview → GA), sources, and a "For learners" note on why it matters. Filter by topic (Claude & agents, Apps, Power BI, Fabric IQ, Databases and more) and by status. Reviewed every morning for verified developments. |
| **Fabric at a glance** | Ten areas of Fabric (OneLake, Data Factory, Data Engineering, Data Warehouse, Real-Time Intelligence, Power BI, Fabric IQ, AI and Claude, Apps and databases, Security and governance), each linked to the step that teaches it and to its news. |
| **DP-600 track** | All 5 learning paths and 21 modules of Microsoft Learn course DP-600T00, plus 5 bridge primers, as one 26-step journey of about 25 hours, with time estimates per step and per part. |
| **Study steps** | Each step has the point, why it matters, objectives, every unit linked on Microsoft Learn, key concepts with docs links, copyable SQL, KQL, DAX, PySpark or M code, a "Try this" exercise, a 2–4 question quick check, the exam skills it covers, and related news. |
| **Browse** | One search across 6 comparison guides (stores, storage modes, transform tools, query languages, security layers, workspace roles), a 177-term glossary, every news post and all 41 DP-600 exam skills. |
| **Exam skills** | The DP-600 skills outline (effective 19 October 2026) by domain and weight, each skill linked to the steps that teach it and ticked off as you finish them. |
| **Notifications** | An RSS feed (`feed.xml`) where each new or updated feature becomes an item, ready for Microsoft Teams through Power Automate's "Post a channel message when a new RSS feed is published" template. |

<table>
<tr>
<td width="33%"><img src="https://raw.githubusercontent.com/thejacobbennett/fabric-dp600-companion/main/docs/screenshots/mobile-latest.png" alt="Latest on a phone: topic filters, a Continue learning card and a Fabric IQ news post"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/thejacobbennett/fabric-dp600-companion/main/docs/screenshots/mobile-track.png" alt="The DP-600 track on a phone: Part 3 with completed steps, news counts and time estimates"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/thejacobbennett/fabric-dp600-companion/main/docs/screenshots/mobile-browse.png" alt="The query languages guide on a phone: the same question in SQL, KQL and DAX"></td>
</tr>
<tr>
<td colspan="3"><img src="https://raw.githubusercontent.com/thejacobbennett/fabric-dp600-companion/main/docs/screenshots/step.png" alt="Desktop study step: colored header, the point, why it matters, objectives, unit links to Microsoft Learn and the track contents panel"></td>
</tr>
<tr>
<td colspan="3"><img src="https://raw.githubusercontent.com/thejacobbennett/fabric-dp600-companion/main/docs/screenshots/learn.png" alt="The Learn page: Fabric at a glance, ten colored areas each linked to a step and its news"></td>
</tr>
</table>

More: [DP-600 track](docs/screenshots/track.png) · [Key concepts](docs/screenshots/step-concepts.png) · [Browse](docs/screenshots/browse.png) · [Study step on a phone](docs/screenshots/mobile-step.png)

*Screenshots show sample progress through step 15.*

## How the news feed works

The feed lives in [`feed.json`](feed.json). A scheduled research task in Jacob's personal ChatGPT account reviews official announcements every morning at 5:40 am Central. When substantive developments are verified, it updates `feed.json` and `feed.xml` together in this repository using the personal GitHub account. GitHub Pages then publishes the changes. If nothing has changed, no new commit is needed.

- **One post per feature.** Every post has a stable id (for example `fabric-apps` or `claude-fabric-iq-mcp`). News about a feature that is already in the feed becomes a new timeline entry on that post, and the post moves to the top. It is never posted twice.
- **Multifaceted topics get separate posts** when the facets are different features: Claude integration has three (the Fabric IQ connector, the Fabric IQ MCP server, and model authoring with the Power BI Authoring MCP), and Fabric apps and Power BI data apps are separate.
- **Microsoft decides the status.** Microsoft news, the Fabric and Power BI blogs, and Microsoft Learn are authoritative for whether something is GA or in preview and when. Popular community blogs and public LinkedIn posts help surface news and add detail; they are labelled "community" and never set a status on their own.
- **Emphasis:** Claude and Anthropic integrations with Fabric and Power BI, Fabric apps and Rayfin, Power BI modern reports and data apps, and Fabric IQ (ontology, graph, planning, data agents, Copilot).
- **Learning links:** each post lists the DP-600 steps it relates to, and each step lists its news.

## How the study track is ordered

The track follows the official course with two kinds of change, both shown in the app:

- **Five bridge primers** cover prerequisites the modules list but the course never teaches: facts, dimensions and SQL basics (before the warehouse module), Power Query, PySpark, Power BI models and DAX basics, and Git.
- **One module moves one step earlier:** *Understand Microsoft Fabric IQ fundamentals* comes before *Prepare semantic models for AI*, because the AI module asks when to extend a model with Fabric IQ.

The app checks the order every time it loads: every step's prerequisites must appear before it. Times come from Microsoft Learn for the 9 modules that list one; the rest are estimated from their unit counts (about 8 minutes per unit, the average of the listed ones) and marked *est.*

## How it's built

A deliberately simple stack: **static files, no server, no database, no framework, no build step at runtime.** Hosted on GitHub Pages.

- **One page:** `index.html` holds the styles, the course content as plain data arrays, and the app in vanilla JavaScript. Views render from the data, so adding a module, guide or glossary term means adding data, not code.
- **News as data:** the page loads `feed.json` on every visit (no cache), falling back to the copy built into the page if it can't.
- **Every view has an address:** the hash names the view (`#latest`, `#learn`, `#dp600`, `#m12` for a step, `#news-fabric-apps` for a post, `#guide-modes` for a guide), so any screen can be shared or bookmarked and Back works.
- **On-device progress:** finished steps and quiz answers are saved in `localStorage` on your device. No accounts. Progress doesn't sync between devices, and an iPhone Home Screen shortcut keeps its own copy separate from Safari.
- **Installable:** an app icon and web app manifest so the site can be added to the iPhone or Android Home Screen as "Fabric Hub".
- **Type:** Sora for headings, Inter for text and JetBrains Mono for code, from Google Fonts.

### Quality practices

- **Tested on every change** in headless Chrome at phone (390 px) and desktop (1440 px) widths, plus dark mode, checking for script errors and page overflow and reviewing screenshots.
- **Links are data:** about 170 Microsoft Learn unit links are built from each module's unit list, so every unit opens directly.
- **Accessible by default:** 44 px touch targets, real buttons with `aria-pressed` and `aria-current`, visible focus, color never the only signal, and motion turned off for people who ask for reduced motion.
- **Small, descriptive commits.** See [CHANGELOG.md](CHANGELOG.md).

### Sources and reproducibility

Use each feature's dated source links and the official Microsoft Learn skills outline to verify release status and learning coverage. The ordering and bridge primers are editorial decisions, and time estimates are explicitly distinguished from published durations. News may lag official announcements; the checked-in `feed.json` and `feed.xml` are reproducible snapshots, not proof of uninterrupted daily collection. The scheduled research task is external to this repository, so its full collection process cannot be independently rerun here. This is not an official certification resource or a guarantee of exam readiness.

### Content principles

Plain language, the point first. Study notes, primers, quiz questions and news summaries are written for this hub in its own words; objectives and unit titles come from Microsoft Learn. Preview features are labelled as preview, and anything reported only by the community says so.

## Project structure

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: page shell, styles, DP-600 course data, comparison guides, exam skills and logic |
| `feed.json` | News feed data, one post per feature, reviewed daily |
| `feed.xml` | RSS 2.0 version of the feed, regenerated with each update |
| `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `favicon-32.png` | Home Screen icon, web app manifest and favicon |
| `docs/screenshots/` | Images used in this README |
| `CHANGELOG.md` | Notable changes, newest first |

## Run it locally

The page loads `feed.json` over HTTP, so open it through a local server rather than from disk:

```bash
git clone https://github.com/thejacobbennett/fabric-dp600-companion.git
cd fabric-dp600-companion
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

GitHub Pages publishes the `main` branch root. A push to `main` goes live in a minute or two. The daily news task only changes `feed.json` and `feed.xml`.

## Roadmap

- Copy and paste progress between devices
- Teams channel notifications from the RSS feed
- More tracks, starting with DP-700 (Fabric Data Engineer)
- Offline support (service worker)

## Credits and licenses

- **Design, content and development:** [Jacob Bennett](https://github.com/thejacobbennett), with historical coding and research assistance from [Claude](https://claude.ai) (Anthropic). Ongoing news-feed maintenance is scheduled through ChatGPT.
- **Course structure, objectives and unit titles:** [Microsoft Learn course DP-600T00](https://learn.microsoft.com/en-us/training/courses/dp-600t00) and the [DP-600 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-600). This is an independent learning aid, not affiliated with or endorsed by Microsoft.
- **Fonts:** Sora, Inter and JetBrains Mono, SIL Open Font License, served by Google Fonts.

© 2026 Jacob Bennett.
