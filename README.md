# Awesome open-source website audit tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **websites, browser extensions and desktop apps** to check and audit any website: performance, UX/UI and user behaviour, accessibility, security and privacy, SEO and AI search visibility, technology detection, traffic, code validation and carbon footprint. Only tools that you can **really use for free** are listed: fully free, open source, or with a usable free tier.

#### You wish to assist in making the list more useful, complete and accurate? Contributors are more than welcome. Open an issue or a pull request, or send me an [:e-mail:](mailto:mvarga1989@gmail.com).
#### If this list has added any value to your work, please consider giving it a :star: and/or share it on your professional social networks. Thank you!
#### Other useful lists that I maintain [lists link](https://github.com/mvarga1989#-community-lists-that-i-maintain)

## Legend

| Icon | Meaning |
|---|---|
| 🟢 | **Open source** – source code is public under an open-source licence |
| 🆓 | **Free** – completely free to use |
| 💎 | **Freemium** – usable free tier; paid plans add more features or volume (the free limit is described) |
| 🌐 | **Online** – works in the browser: enter a URL and get a report |
| 🧩 | **Browser extension** |
| 💻 | **Desktop app** with a graphical interface |

## Table of contents

- [All-in-one website checks](#all-in-one-website-checks)
- [Performance and speed](#performance-and-speed)
- [UX/UI and user behaviour](#uxui-and-user-behaviour)
- [Accessibility](#accessibility)
- [Security and privacy](#security-and-privacy)
- [SEO and AI search visibility](#seo-and-ai-search-visibility)
- [Technology detection](#technology-detection)
- [Traffic and competitor analysis](#traffic-and-competitor-analysis)
- [Code validation and broken links](#code-validation-and-broken-links)
- [Sustainability and carbon footprint](#sustainability-and-carbon-footprint)
- [For developers: command-line and self-hosted tools](#for-developers-command-line-and-self-hosted-tools)
- [Related lists](#related-lists)

## All-in-one website checks

- 💎 🌐 [Seobility SEO Checker](https://www.seobility.net/en/seocheck/) – Checks one page for technical and on-page SEO issues and exports a PDF. Free without registration (limited checks per day); the free Basic account audits 1 website with up to 1,000 pages.
- 🟢 🆓 🌐 [Web-Check](https://web-check.xyz/) – All-in-one report for any website: DNS, SSL, headers, cookies, trackers, technologies, server location and more. [Source](https://github.com/Lissy93/web-check) (MIT).
- 🆓 🌐 [WebAnalyzer](https://webanalyzer.dev/) – Scores a page from 0 to 100 across SEO, performance, accessibility, AI search readiness, UI/UX, security, code quality and tracking (290+ checks). Free score without sign-up; the full report after entering an e-mail; 3 analyses per day.
- 🆓 🧩 [UnderTheHood](https://chromewebstore.google.com/detail/underthehood-check-which/knochkahoclkloihogcigilmkdbblppf) – Chrome extension: detects 500+ technologies and adds security-header grades, cookie flags, Core Web Vitals, DNS records and an on-page SEO audit, with Markdown/JSON/CSV export. No account needed.
- 🟢 🆓 💻 [SiteOne Crawler](https://crawler.siteone.io/) – Desktop app for Windows, macOS and Linux that crawls a whole website and reports SEO, security, accessibility and performance issues, with an HTML report. [Source](https://github.com/janreges/siteone-crawler) (MIT).

## Performance and speed

- 🆓 🌐 [PageSpeed Insights](https://pagespeed.web.dev/) – Google's Lighthouse report plus real-user Core Web Vitals, for mobile and desktop.
- 🟢 🆓 💻 [Lighthouse in Chrome DevTools](https://developer.chrome.com/docs/lighthouse/overview/) – Built into Chrome (F12 → Lighthouse): audits performance, accessibility, SEO and best practices of any page, also pages behind a login. [Source](https://github.com/GoogleChrome/lighthouse) (Apache-2.0).
- 💎 🌐 [GTmetrix](https://gtmetrix.com/) – Performance report with waterfall and monitoring. A free account is required to see the report, and the free tier is limited (2 test locations, 1 monitored URL).
- 💎 🌐 [WebPageTest](https://www.webpagetest.org/) – Detailed page-load tests with filmstrip, video and waterfall from many locations and browsers. Run a test without registration; the free Starter account gives a monthly allowance of test runs and 13 months of history.
- 🆓 🌐 [DebugBear Website Speed Test](https://www.debugbear.com/test/website-speed) – Free speed test without an account; runs Lighthouse on a real throttled connection and shows a request waterfall and recommendations.
- 🟢 🆓 🌐 [Yellow Lab Tools](https://yellowlab.tools/) – Front-end quality and performance report (JavaScript, CSS, fonts, images, DOM). [Source](https://github.com/YellowLabTools/YellowLabTools) (GPL-2.0).

## UX/UI and user behaviour

- 💎 🌐 [Hotjar by Contentsquare](https://www.hotjar.com/) – Heatmaps, session replay, funnels and surveys. Free plan: 200,000 sessions per month, with replays recorded for 5% of them.
- 🆓 🌐 [Microsoft Clarity](https://clarity.microsoft.com/) – Heatmaps, session recordings, rage-click and dead-click insights. Completely free, no traffic limits, no paid plan. Add a small script to your own website.
- 🟢 💎 🌐 [PostHog](https://posthog.com/) – Open-source product analytics with session replay and heatmaps. Free tier: 1 million events and 5,000 recordings per month. [Source](https://github.com/PostHog/posthog) (MIT).
- 🆓 🌐 [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) – Checks whether text and background colours have enough contrast (WCAG AA/AAA) and helps you find accessible colours.
- 🟢 🆓 💻 [Responsively App](https://responsively.app/) – Desktop browser that shows your website on many phone, tablet and desktop screen sizes side by side, with mirrored scrolling and clicks. [Source](https://github.com/responsively-org/responsively-app) (AGPL-3.0).

## Accessibility

- 🆓 🌐 🧩 [WAVE](https://wave.webaim.org/) – WebAIM's accessibility checker: enter a URL or use the browser extension, and see errors marked directly on the page.
- 🟢 🆓 🧩 [Accessibility Insights for Web](https://accessibilityinsights.io/) – Microsoft's Chrome/Edge extension: a quick automated FastPass check plus a guided WCAG assessment. [Source](https://github.com/microsoft/accessibility-insights-web).
- See also the [WebAIM Contrast Checker](#uxui-and-user-behaviour) and [Lighthouse](#performance-and-speed).

## Security and privacy

- 🆓 🌐 [SSL Labs Server Test](https://www.ssllabs.com/ssltest/) – In-depth analysis of a server's TLS/SSL configuration with an A–F grade.
- 🆓 🌐 [Security Headers](https://securityheaders.com/) – Quick grade of a website's HTTP security headers.
- 🆓 🌐 [Sucuri SiteCheck](https://sitecheck.sucuri.net/) – Free remote scan for known malware, blacklisting, website errors and out-of-date software. No account needed.
- 🟢 🆓 🌐 [HTTP Observatory](https://developer.mozilla.org/en-US/observatory) – Mozilla's (MDN) grade of a website's HTTP security headers, with explanations and fixes. [Source](https://github.com/mdn/mdn-http-observatory) (MPL-2.0).
- 🟢 🆓 🌐 [Internet.nl](https://internet.nl/) – Tests whether a website and its e-mail use modern standards: IPv6, DNSSEC, HTTPS/TLS, security headers, RPKI and more, with clear explanations. Source code under Apache-2.0.
- 🆓 🌐 [Blacklight](https://themarkup.org/blacklight) – The Markup's privacy inspector: shows third-party trackers, cookies, session recording, keylogging and tracking pixels on any website.
- 🆓 🌐 [FarSec Website Security Checker](https://farsec.com.pk/security-check.html) – Passive check of a domain: HTTPS, security headers, SPF, DKIM, DMARC, MTA-STS and registered look-alike domains, with a grade and plain-English fixes. No account needed.

## SEO and AI search visibility

- 🆓 🌐 [Google Search Console](https://search.google.com/search-console/) – For your own (verified) website: indexing, search queries, Core Web Vitals and page experience reports from Google.
- 🆓 🌐 [Bing Webmaster Tools](https://www.bing.com/webmasters/) – Bing's equivalent for your own website, including a site scan for SEO issues.
- 💎 🌐 [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools) – Free for your own verified websites (now called "Ahrefs Free"): site audit of 170+ technical SEO issues with 5,000 crawl credits per month per project, backlinks and keywords.
- 💎 💻 [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) – Desktop SEO crawler for Windows, macOS and Linux: broken links, redirects, titles, meta data, duplicates. Free up to 500 URLs per crawl.
- 🆓 🌐 [Rich Results Test](https://search.google.com/test/rich-results) – Google's test of structured data and rich-result eligibility.
- 🆓 🌐 [Schema Markup Validator](https://validator.schema.org/) – Validates any schema.org structured data (JSON-LD, Microdata, RDFa).
- 🆓 🌐 [AI Crawler Check](https://aicrawlercheck.com/) – Tests whether AI assistants and search engines can read your site: robots.txt, meta robots, X-Robots-Tag and llms.txt against 265 bots, with an AI visibility score and copy-paste fixes.
- 🆓 🌐 [CrawlerCheck](https://crawlercheck.com/) – Checks whether Googlebot, Bingbot and AI crawlers such as ChatGPT-User, ClaudeBot and PerplexityBot can access a URL, based on robots.txt, meta robots and X-Robots-Tag, and lists which bots are allowed or blocked.

## Technology detection

- 💎 🧩 🌐 [Wappalyzer](https://www.wappalyzer.com/) – Browser extension that shows the CMS, frameworks, analytics and other technologies of any website you visit; free lookups with paid plans for bulk use.
- 💎 🌐 [BuiltWith](https://builtwith.com/) – Free technology profile of any website; paid plans for lead lists and history.
- See also [UnderTheHood](#all-in-one-website-checks) and [Web-Check](#all-in-one-website-checks).

## Traffic and competitor analysis

- 💎 🌐 [Similarweb](https://www.similarweb.com/) – Estimates any website's traffic, visitor engagement, traffic sources and audience, and compares it with competitors. The free version shows limited data; full data needs a paid plan.

## Code validation and broken links

- 🟢 🆓 🌐 [W3C Markup Validation Service](https://validator.w3.org/) – Checks HTML for errors against the web standards. [Source](https://github.com/validator/validator) (MIT).
- 🟢 🆓 🌐 [W3C CSS Validator](https://jigsaw.w3.org/css-validator/) – Checks CSS against the W3C specifications. [Source](https://github.com/w3c/css-validator).
- 🟢 🆓 🌐 [W3C Link Checker](https://validator.w3.org/checklink) – Finds broken links and anchors on a page or recursively on a whole site.

## Sustainability and carbon footprint

- 🆓 🌐 [Website Carbon Calculator](https://www.websitecarbon.com/) – Estimates the CO2 produced per page view and checks for green hosting.
- 🆓 🌐 [Ecograder](https://ecograder.com/) – Mightybytes' sustainability score for a web page (performance, design, hosting and estimated emissions), with tips to improve it.

## For developers: command-line and self-hosted tools

<details>
<summary>Open-source tools without an online interface: run them in a terminal, in CI or on your own server</summary>

- 🟢 🆓 [axe-core](https://github.com/dequelabs/axe-core) – Accessibility testing engine. (MPL-2.0)
- 🟢 🆓 [ZAP](https://github.com/zaproxy/zaproxy) – Web application security scanner. (Apache-2.0)
- 🟢 🆓 [Nuclei](https://github.com/projectdiscovery/nuclei) – Template-based vulnerability scanner. (MIT)
- 🟢 🆓 [web-vitals](https://github.com/GoogleChrome/web-vitals) – Measures Core Web Vitals on real users. (Apache-2.0)
- 🟢 🆓 [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) – Runs Lighthouse on every commit and blocks regressions. (Apache-2.0)
- 🟢 🆓 [lychee](https://github.com/lycheeverse/lychee) – Fast link checker, also as a GitHub Action. (Apache-2.0)
- 🟢 🆓 [Nikto](https://github.com/sullo/nikto) – Web server scanner.
- 🟢 🆓 [testssl.sh](https://github.com/testssl/testssl.sh) – TLS/SSL configuration testing on any port. (GPL-2.0)
- 🟢 🆓 [sitespeed.io](https://github.com/sitespeedio/sitespeed.io) – Web performance testing and monitoring with real browsers. (MIT)
- 🟢 🆓 [Pa11y](https://github.com/pa11y/pa11y) – Automated accessibility testing. (LGPL-3.0)
- 🟢 🆓 [WhatWeb](https://github.com/urbanadventurer/WhatWeb) – Technology detection. (GPL-2.0)
- 🟢 🆓 [LinkChecker](https://github.com/linkchecker/linkchecker) – Recursive link checker. (GPL-2.0)
- 🟢 🆓 [Unlighthouse](https://github.com/harlan-zw/unlighthouse) – Runs Lighthouse on every page of a site and shows a dashboard. (MIT)
- 🟢 🆓 [CO2.js](https://github.com/thegreenwebfoundation/co2.js) – Estimates carbon emissions of digital services.
- 🟢 🆓 [webanalyze](https://github.com/rverton/webanalyze) – Wappalyzer port for mass scanning. (MIT)
- 🟢 🆓 [webappanalyzer](https://github.com/enthec/webappanalyzer) – Open-source fork of the Wappalyzer technology definitions. (GPL-3.0)
- 🟢 🆓 [SEOnaut](https://github.com/StJudeWasHere/seonaut) – Self-hosted SEO audit tool with a web interface. (MIT)
- 🟢 🆓 [Scry](https://github.com/meysam81/scry) – Site audit for SEO, security, performance and accessibility in one Go binary. (Apache-2.0)

> Only scan websites that you own or have permission to test.

</details>

## Related lists

- [awesome-website-testing-tools](https://github.com/coliff/awesome-website-testing-tools) – Web-based testing tools, including commercial services.
- [webperf-toolkit](https://github.com/aliesbelik/webperf-toolkit) – Open-source tools for web performance testing.
- [awesome-wpo](https://github.com/davidsonfellipe/awesome-wpo) – Web performance optimisation resources.
- [awesome-analytics](https://github.com/oxnr/awesome-analytics) – Analytics platforms, including open-source visitor analytics (Matomo, Plausible, Umami).
- [awesome-privacy-friendly-web-analytics](https://github.com/spekulatius/awesome-privacy-friendly-web-analytics) – Privacy-friendly web analytics.

## Notes

Within each category, tools are ordered from the most to the least widely used (estimate, December 2026).

Free tiers, limits and licences were checked in December 2026. They change often; please open an issue if something is out of date.
