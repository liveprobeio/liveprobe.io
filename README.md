<p align="center">
  <img src="https://github.com/liveprobeio.png" width="120" alt="LiveProbe logo — teal pulse line on a dark background">
</p>

<h1 align="center">LiveProbe Website Health Checker, Launch Checks and Uptime Monitoring</h1>

<p align="center">
  <strong>Catch silent breaks before your users do.</strong><br>
  Website health checks, launch readiness scanning and uptime monitoring for indie founders, agencies and SaaS teams.
</p>

<p align="center">
  <a href="https://liveprobe.io/?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio"><img src="https://img.shields.io/badge/Website-liveprobe.io-0f766e?style=for-the-badge" alt="LiveProbe website"></a>
  <a href="https://liveprobe.io/tools?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio"><img src="https://img.shields.io/badge/Free_tools-10_checks-134e4a?style=for-the-badge" alt="LiveProbe free website diagnostic tools"></a>
  <a href="https://liveprobe.io/pricing?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio"><img src="https://img.shields.io/badge/Pricing-Free_to_Team-0f766e?style=for-the-badge" alt="LiveProbe pricing"></a>
  <a href="https://liveprobe.io/status?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio"><img src="https://img.shields.io/badge/Status-liveprobe.io%2Fstatus-134e4a?style=for-the-badge" alt="LiveProbe status page"></a>
  <a href="https://www.youtube.com/watch?v=NNFsBBb_Hr8"><img src="https://img.shields.io/badge/YouTube-Watch_the_video-991b1b?style=for-the-badge" alt="Watch LiveProbe on YouTube"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licence-MIT-334155?style=for-the-badge" alt="MIT licence"></a>
</p>

| [Features](#features) | [Six check suites](#the-six-website-health-check-suites) | [Free tools](#free-website-diagnostic-tools-and-utilities) | [How it works](#how-liveprobe-works) | [Use cases](#who-liveprobe-is-for-and-common-use-cases) | [Pricing](#pricing) | [FAQ](#frequently-asked-questions-about-website-health-checks) | [Roadmap](#roadmap) |
|---|---|---|---|---|---|---|---|

**LiveProbe is a website health checker, launch readiness scanner and uptime monitoring platform that finds silent website breakages — leftover `noindex`, expiring SSL certificates, broken links, DNS and email-authentication problems, missing social cards and security-header gaps — from a single URL, then turns them into clear, actionable fixes.** Start free at [liveprobe.io](https://liveprobe.io/?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio), try the [free diagnostic tools](https://liveprobe.io/tools?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio), read the [guides on the blog](https://liveprobe.io/blog?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio), or work through the companion [website launch checklist](https://github.com/liveprobeio/website-launch-checklist).

![LiveProbe homepage website scanner with a URL health-check form](assets/11-homepage-scanner.jpg)

## What is LiveProbe?

LiveProbe checks whether a website is genuinely ready to be found, shared and trusted — not just whether it returns a `200` status code. Enter a URL and LiveProbe inspects the things that quietly break after a launch or a deploy: search-indexing signals, SSL certificate expiry, DNS and email authentication, broken links, Open Graph social cards, favicons, security headers and response latency. Each finding comes with a plain-English explanation and a fix you can apply, and continuous uptime monitoring keeps checking after launch day so regressions are caught early.

## Features

| 🔍 Launch readiness scan | 📡 Uptime monitoring | 🛠️ Actionable fixes |
|---|---|---|
| Six passive check suites from one URL, with a 0–100 Launch Score. | Scheduled Pulse checks on monitored sites, with latency and uptime history. | Every finding explained in plain English, with the fix to apply. |

| 🔐 SSL and DNS watch | 🔗 Broken-link checks | 📣 Social card previews |
|---|---|---|
| Certificate expiry, DNS records and SPF/DMARC email authentication. | Internal and external link integrity, so visitors never hit dead ends. | Open Graph and Twitter/X card checks, so shared links render properly. |

![LiveProbe dashboard showing a monitored site, health score and recent checks](assets/01-site-detail-hero.jpg)

## The six website health check suites

| Suite | What it checks | Why it matters |
|---|---|---|
| Security headers | CSP, HSTS, frame and content-type protections, cookie flags | Protects visitors and signals a well-run site |
| TLS, DNS and email | SSL certificate validity and expiry, DNS records, SPF and DMARC | Prevents browser warnings and broken email |
| SEO and AEO | Indexing signals including accidental `noindex`, canonicals, titles and metadata | Keeps pages findable in search and answer engines |
| Social and OG cards | Open Graph and Twitter/X title, description and image | Shared links look right everywhere they are posted |
| Favicon and branding | Icons and branding assets across templates | No missing-icon embarrassment on error pages |
| Link integrity | Broken internal and external links | Visitors and crawlers never reach dead ends |

![LiveProbe six-suite website health report with grouped check results](assets/02-six-suite-report.jpg)

## Free website diagnostic tools and utilities

Seven focused checks and three utilities, free at [liveprobe.io/tools](https://liveprobe.io/tools?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio):

| Tool | What it does |
|---|---|
| [OG Card Preview](https://liveprobe.io/tools/og-card-preview?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | Preview how a link renders on X, LinkedIn, Facebook, WhatsApp and Slack |
| [SSL & TLS Checker](https://liveprobe.io/tools/ssl-checker?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | Certificate expiry, protocol support and chain health |
| [Security Headers Checker](https://liveprobe.io/tools/security-headers-checker?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | CSP, HSTS, frame and content-type header coverage |
| [DNS & Email Auth Checker](https://liveprobe.io/tools/dns-email-auth-checker?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | MX, SPF and DMARC validation |
| [SEO & AEO Checker](https://liveprobe.io/tools/seo-aeo-checker?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | Title, description, canonical, indexing and structured-data signals |
| [Broken Link Checker](https://liveprobe.io/tools/broken-link-checker?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | Link status codes and dead ends |
| [Favicon Checker](https://liveprobe.io/tools/favicon-checker?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | Icon presence, sizes and manifest coverage |
| [Cron Expression Parser](https://liveprobe.io/tools/cron-parser?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | Translate cron schedules into plain English |
| [UTM Link Builder](https://liveprobe.io/tools/utm-builder?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | Build campaign URLs with UTM parameters |
| [HTTP Status Codes Reference](https://liveprobe.io/tools/http-status-codes?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) | What each HTTP status code means and when to use it |

## How LiveProbe works

```mermaid
flowchart TD
    A[Enter your website URL] --> B[Six passive check suites run]
    B --> C[Launch Score and grouped findings]
    C --> D[Apply the actionable fixes]
    D --> E[Re-run the check to confirm]
    E --> F{Keep monitoring?}
    F -->|Yes| G[Continuous uptime and health monitoring]
    G --> H[Alerts when something breaks]
    H --> D
    F -->|Not yet| I[Launch with confidence]
```

1. Enter your website URL on [liveprobe.io](https://liveprobe.io/?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) or start with the [free tools](https://liveprobe.io/tools?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio).
2. Review the launch-readiness findings, grouped by suite, with fixes for each issue.
3. Fix the problems, re-run the check, and keep continuous monitoring switched on so new breakages are spotted after every deploy.

## Who LiveProbe is for, and common use cases

| Audience | Typical use |
|---|---|
| Indie founders | Pre-launch checks so a new product is indexable, shareable and secure from day one |
| Agencies | Repeatable launch-readiness checks and readable health reports at client handover |
| SaaS teams | Ongoing uptime, SSL expiry and broken-link monitoring across production sites |
| Developers and DevOps/SRE | An outside-in view of production, separate from internal dashboards |

- **Pre-launch:** run the [website launch checklist](https://github.com/liveprobeio/website-launch-checklist) alongside a LiveProbe scan before announcing.
- **Post-deploy:** verify indexing, social cards and security headers after a release or migration.
- **Client handover:** give clients a readable health report instead of raw findings.
- **Ongoing operations:** monitor uptime, SSL expiry and broken links, with alerts to a channel your team watches.

## Pricing

Simple, predictable pricing — start free, upgrade when you want continuous monitoring. Full details at [liveprobe.io/pricing](https://liveprobe.io/pricing?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio).

|  | Free | Builder | Pro | Team |
|---|---|---|---|---|
| Price (monthly) | $0 | $9.99/mo | $19.99/mo | $29.99/mo |
| Monitored sites | On-demand checks | 3 | 15 | 60 |
| Pulse check cadence | On-demand | Every 30 min | Every 5 min | Every 60 sec |
| Latency and uptime history | — | 15 days | 90 days | 180 days |
| Public status pages | — | 1 | 3 | 10 |
| Alert channels | — | Email | Email, Slack, Discord, webhooks | Email, Slack, Discord, webhooks |
| Best for | Trying a launch check | Solo founders | Growing products | Agencies and larger fleets |

Annual billing is available at a discount; see the [pricing page](https://liveprobe.io/pricing?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) for current terms.

## Guides, video and checklist

- 📝 Guides: [liveprobe.io/blog](https://liveprobe.io/blog?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio)
- 🎬 Video: [Watch LiveProbe on YouTube](https://www.youtube.com/watch?v=NNFsBBb_Hr8) · Channel: [@liveprobeio](https://www.youtube.com/@liveprobeio)
- ✅ Checklist: [liveprobeio/website-launch-checklist](https://github.com/liveprobeio/website-launch-checklist)
- 🧰 Free tools: [liveprobe.io/tools](https://liveprobe.io/tools?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio)
- 📊 Status: [liveprobe.io/status](https://liveprobe.io/status?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio)

## Frequently asked questions about website health checks

<details>
<summary><strong>What is a website health checker?</strong></summary>

A website health checker inspects a live website for problems that affect whether people can find, open, share and trust it — such as `noindex` tags, expiring SSL certificates, broken links, DNS errors and missing social cards — and reports them with fixes. LiveProbe runs six check suites from a single URL.

</details>

<details>
<summary><strong>How do I check whether my site is accidentally set to noindex?</strong></summary>

Scan the URL with LiveProbe, or check the page source and response headers for a `noindex` meta tag or `X-Robots-Tag` header. A leftover `noindex` from staging is one of the most common reasons a launched site does not appear in search results.

</details>

<details>
<summary><strong>Why does SSL certificate expiry matter if my site is already on HTTPS?</strong></summary>

Certificates expire on a fixed date. If renewal fails, visitors see browser security warnings and many will not continue. Monitoring expiry in advance turns an emergency into a routine renewal.

</details>

<details>
<summary><strong>What is the difference between uptime monitoring and website health checks?</strong></summary>

Uptime monitoring answers “is the site responding?”. Website health checks answer “is the site correct?” — indexable, shareable, secure and free of broken links. LiveProbe covers both, because a site can be up and still be losing traffic silently.

</details>

<details>
<summary><strong>Who should run launch checks before going live?</strong></summary>

Anyone shipping a public website: indie founders, agencies delivering client sites, and SaaS teams releasing marketing pages or product updates. The free [website launch checklist](https://github.com/liveprobeio/website-launch-checklist) is a good companion to a LiveProbe scan.

</details>

<details>
<summary><strong>How much does LiveProbe cost?</strong></summary>

The launch check and free tools cost nothing. Continuous monitoring plans are Builder at $9.99/mo, Pro at $19.99/mo and Team at $29.99/mo, with annual discounts — see [pricing](https://liveprobe.io/pricing?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) for current details.

</details>

## Roadmap

Honest and deliberately short — no dates are promised here:

- Multi-seat workspace access is on the roadmap; today each workspace has a single owner.
- More free diagnostic tools and launch guides, driven by user feedback.
- Continued improvements to check coverage, reporting and alerting based on what monitored sites actually break.

Suggestions are welcome via [hello@liveprobe.io](mailto:hello@liveprobe.io) or GitHub issues on this repository.

## Contact and founders

|  |  |
|---|---|
| 🌐 Website | [liveprobe.io](https://liveprobe.io/?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) |
| ✉️ Email | [hello@liveprobe.io](mailto:hello@liveprobe.io) |
| 📊 Status | [liveprobe.io/status](https://liveprobe.io/status?utm_source=github&utm_medium=repo&utm_campaign=liveprobeio) |
| 🐦 X | [@liveprobeio](https://x.com/liveprobeio) |
| ▶️ YouTube | [@liveprobeio](https://www.youtube.com/@liveprobeio) |
| 📷 Instagram | [@liveprobe.io](https://www.instagram.com/liveprobe.io/) |
| 📍 Location | Pakistan / Remote |
| 👥 Founders | Sikander Ali Kumbhar and Majid Kumbhar |

## Licence

MIT — see [LICENSE](LICENSE).


## Follow LiveProbe

| Platform | Profile |
|---|---|
| YouTube | [@liveprobeio](https://www.youtube.com/@liveprobeio) |
| Instagram | [@liveprobe.io](https://www.instagram.com/liveprobe.io/) |
| Threads | [@liveprobe.io](https://www.threads.net/@liveprobe.io) |
| X | [@liveprobeio](https://x.com/liveprobeio) |
| Pinterest | [liveprobe](https://www.pinterest.com/liveprobe/) |
| Bluesky | [liveprobe.io](https://bsky.app/profile/liveprobe.io) |
| Mastodon | [liveprobe@mastodon.social](https://mastodon.social/@liveprobe) |
| DEV | [liveprobeio](https://dev.to/liveprobeio) |
| Hashnode | [liveprobe.hashnode.dev](https://liveprobe.hashnode.dev) |
| Medium | [liveprobe](https://medium.com/liveprobe) |
| daily.dev | [liveprobe](https://app.daily.dev/liveprobe) |
| Reddit | [u/liveprobe](https://www.reddit.com/user/liveprobe/) |
| Substack | [liveprobe](https://liveprobe.substack.com) |
| Indie Hackers | [product/liveprobe](https://www.indiehackers.com/product/liveprobe) |
| Crunchbase | [liveprobe](https://www.crunchbase.com/organization/liveprobe) |
| AlternativeTo | [liveprobe](https://alternativeto.net/software/liveprobe/about/) |
| SaaSHub | [liveprobe](https://www.saashub.com/liveprobe) |
| npm | [liveprobe](https://www.npmjs.com/org/liveprobe) |
| GitHub | [liveprobeio](https://github.com/liveprobeio) |
