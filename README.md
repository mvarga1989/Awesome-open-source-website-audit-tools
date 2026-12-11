# Awesome open-source website audit tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **free and open-source tools** to analyse and audit websites: performance, accessibility, SEO and AI search visibility, security and TLS, technology detection, code validation, broken links and carbon footprint.

#### You wish to assist in making the list more useful, complete and accurate? Contributors are more than welcome. Open an issue or a pull request, or send me an [:e-mail:](mailto:mvarga1989@gmail.com).
#### If this list has added any value to your work, please consider giving it a :star: and/or share it on your professional social networks. Thank you!
#### Other useful lists that I maintain [lists link](https://github.com/mvarga1989#-community-lists-that-i-maintain)

## Legend

| Icon | Meaning |
|---|---|
| 🟢 | **Open source** – source code is public under an open-source licence (licence shown in brackets) |
| 🆓 | **Free** – free to use, no paid plan needed |
| 💎 | **Freemium** – free tier with paid plans for more features or volume |

Open-source tools come first in each section. Free and freemium online services that are not open source are listed after them, because they are often the quickest way to get a first result.

## Table of contents

- [All-in-one website analysers](#all-in-one-website-analysers)
- [Performance](#performance)
- [Accessibility](#accessibility)
- [Security and TLS](#security-and-tls)
- [SEO and AI search visibility](#seo-and-ai-search-visibility)
- [Technology detection](#technology-detection)
- [Traffic and competitor analysis](#traffic-and-competitor-analysis)
- [Code validation and broken links](#code-validation-and-broken-links)
- [Sustainability and carbon footprint](#sustainability-and-carbon-footprint)
- [Related lists](#related-lists)

## All-in-one website analysers

- 🟢 🆓 [Web-Check](https://github.com/Lissy93/web-check) – All-in-one OSINT tool for analysing any website: DNS, SSL, headers, cookies, trackers, technologies and more. Self-hosted or online at [web-check.xyz](https://web-check.xyz). (MIT)
- 🟢 🆓 [SiteOne Crawler](https://github.com/janreges/siteone-crawler) – Cross-platform website crawler and analyser for SEO, security, accessibility and performance, with an HTML report and offline export. (MIT)
- 🟢 🆓 [Scry](https://github.com/meysam81/scry) – Audits a whole website from the terminal: SEO, security, performance and accessibility checks in one Go binary, with SARIF output. (Apache-2.0)
- 🟢 🆓 [SEOnaut](https://github.com/StJudeWasHere/seonaut) – Self-hosted SEO audit tool that crawls a site and reports broken links, redirects, missing tags and duplicate content. (MIT)
- 🟢 🆓 [Unlighthouse](https://github.com/harlan-zw/unlighthouse) – Runs Google Lighthouse on every page of a site and shows the results in one dashboard. (MIT)
- 🆓 [WebAnalyzer](https://webanalyzer.dev/) – Online analyser that scores a single page across SEO, performance, accessibility, AI search readiness, UI/UX, security, code quality and tracking (290+ checks). Free score without sign-up, full report after e-mail; 3 analyses per day.
- 🆓 [UnderTheHood](https://chromewebstore.google.com/detail/underthehood-check-which/knochkahoclkloihogcigilmkdbblppf) – Chrome extension that detects 500+ technologies behind a site and adds security-header grades, cookie flags, Core Web Vitals, DNS records and an on-page SEO audit, with Markdown/JSON/CSV export.

## Performance

- 🟢 🆓 [Lighthouse](https://github.com/GoogleChrome/lighthouse) – Automated audits for performance, accessibility, SEO and best practices; built into Chrome DevTools and available as a CLI. (Apache-2.0)
- 🟢 🆓 [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) – Runs Lighthouse on every commit and blocks performance regressions. (Apache-2.0)
- 🟢 🆓 [sitespeed.io](https://github.com/sitespeedio/sitespeed.io) – Complete toolbox to test, monitor and analyse web performance with real browsers. (MIT)
- 🟢 🆓 [Yellow Lab Tools](https://github.com/YellowLabTools/YellowLabTools) – Web performance and front-end quality testing (JavaScript, CSS, fonts, images). Online at [yellowlab.tools](https://yellowlab.tools). (GPL-2.0)
- 🟢 🆓 [web-vitals](https://github.com/GoogleChrome/web-vitals) – Small library to measure Core Web Vitals (LCP, INP, CLS) on real users. (Apache-2.0)
- 🟢 🆓 [capo.js](https://github.com/rviscomi/capo.js) – Checks the order of elements in the HTML `<head>` for faster loading. (Apache-2.0)
- 🆓 [PageSpeed Insights](https://pagespeed.web.dev/) – Google's online Lighthouse report combined with real-user Core Web Vitals data.
- 💎 [WebPageTest](https://www.webpagetest.org/) – Detailed page-load tests from many locations, browsers and connection speeds.
- 💎 [GTmetrix](https://gtmetrix.com/) – Online performance report with waterfall charts and historical monitoring.

## Accessibility

- 🟢 🆓 [Pa11y](https://github.com/pa11y/pa11y) – Automated accessibility testing from the command line or in CI. (LGPL-3.0)
- 🟢 🆓 [axe-core](https://github.com/dequelabs/axe-core) – Accessibility testing engine used by many browser extensions and test frameworks. (MPL-2.0)
- 🆓 [WAVE](https://wave.webaim.org/) – WebAIM's online accessibility evaluation tool and browser extension.

## Security and TLS

- 🟢 🆓 [HTTP Observatory](https://developer.mozilla.org/en-US/observatory) – Mozilla's (MDN) check of HTTP security headers and best practices, with a grade and fixes. [Source](https://github.com/mdn/mdn-http-observatory). (MPL-2.0)
- 🟢 🆓 [testssl.sh](https://github.com/testssl/testssl.sh) – Tests TLS/SSL configuration, ciphers and vulnerabilities on any port. (GPL-2.0)
- 🟢 🆓 [ZAP](https://github.com/zaproxy/zaproxy) – Web application security scanner (formerly OWASP ZAP). (Apache-2.0)
- 🟢 🆓 [Nuclei](https://github.com/projectdiscovery/nuclei) – Fast, template-based vulnerability scanner with thousands of community checks. (MIT)
- 🟢 🆓 [Nikto](https://github.com/sullo/nikto) – Web server scanner for dangerous files, outdated software and misconfigurations.
- 🆓 [SSL Labs Server Test](https://www.ssllabs.com/ssltest/) – In-depth online analysis of a server's TLS configuration with an A–F grade. Open-source API client: [ssllabs-scan](https://github.com/ssllabs/ssllabs-scan) (Apache-2.0).
- 🆓 [Security Headers](https://securityheaders.com/) – Quick online grade of a site's HTTP security headers.

> Only scan websites that you own or have permission to test.

## SEO and AI search visibility

- 🆓 [AI Crawler Check](https://aicrawlercheck.com/) – Tests whether AI assistants and search engines can read your site: robots.txt, meta robots, X-Robots-Tag and llms.txt checked against 265 bots, with an AI visibility score and copy-paste fixes. Operated by Horatos.ai.
- 🆓 [Rich Results Test](https://search.google.com/test/rich-results) – Google's test of structured data and rich-result eligibility.
- 🆓 [Schema Markup Validator](https://validator.schema.org/) – Validates any schema.org structured data (JSON-LD, Microdata, RDFa).

See also the SEO features of [SiteOne Crawler](#all-in-one-website-analysers), [Scry](#all-in-one-website-analysers), [SEOnaut](#all-in-one-website-analysers) and [Lighthouse](#performance).

## Technology detection

- 🟢 🆓 [WhatWeb](https://github.com/urbanadventurer/WhatWeb) – Identifies CMS, frameworks, servers, analytics and other technologies behind a website. (GPL-2.0)
- 🟢 🆓 [webanalyze](https://github.com/rverton/webanalyze) – Command-line port of Wappalyzer for mass scanning. (MIT)
- 🟢 🆓 [webappanalyzer](https://github.com/enthec/webappanalyzer) – Community-maintained open-source fork of the Wappalyzer technology definitions. (GPL-3.0)
- 💎 [Wappalyzer](https://www.wappalyzer.com/) – Browser extension and service that detects technologies on websites (no longer open source).
- 💎 [BuiltWith](https://builtwith.com/) – Technology profiles and usage statistics for websites.
- See also [UnderTheHood](#all-in-one-website-analysers) and [Web-Check](#all-in-one-website-analysers).

## Traffic and competitor analysis

- 💎 [Similarweb](https://www.similarweb.com/) – Estimates any website's traffic, visitor engagement, traffic sources and audience, and compares it with competitors. The free version shows limited data; full data needs a paid plan.

## Code validation and broken links

- 🟢 🆓 [Nu Html Checker](https://github.com/validator/validator) – The HTML validator behind the W3C online service, also as a CLI and Docker image. Online at [validator.w3.org/nu](https://validator.w3.org/nu/). (MIT)
- 🟢 🆓 [W3C CSS Validator](https://jigsaw.w3.org/css-validator/) – Validates CSS against the W3C specifications. [Source](https://github.com/w3c/css-validator).
- 🟢 🆓 [lychee](https://github.com/lycheeverse/lychee) – Fast link checker for websites, Markdown and HTML; also available as a GitHub Action. (Apache-2.0)
- 🟢 🆓 [LinkChecker](https://github.com/linkchecker/linkchecker) – Recursively checks links in websites and web documents. (GPL-2.0)

## Sustainability and carbon footprint

- 🟢 🆓 [CO2.js](https://github.com/thegreenwebfoundation/co2.js) – The Green Web Foundation's library to estimate carbon emissions of websites and digital services.
- 🆓 [Website Carbon Calculator](https://www.websitecarbon.com/) – Estimates the CO2 produced per page view.

## Related lists

- [awesome-website-testing-tools](https://github.com/coliff/awesome-website-testing-tools) – Web-based testing tools, including commercial services.
- [webperf-toolkit](https://github.com/aliesbelik/webperf-toolkit) – Open-source tools for web performance testing.
- [awesome-wpo](https://github.com/davidsonfellipe/awesome-wpo) – Web performance optimisation resources.
- [awesome-analytics](https://github.com/oxnr/awesome-analytics) – Analytics platforms, including open-source visitor analytics (Matomo, Plausible, Umami).
- [awesome-privacy-friendly-web-analytics](https://github.com/spekulatius/awesome-privacy-friendly-web-analytics) – Privacy-friendly web analytics.

## Licence of this list

Links, descriptions and licence information were checked in December 2026. Licences and pricing change; please open an issue if something is out of date.
