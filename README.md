**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# free-open-source-seo-tools

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

A curated, verified list of free and open source tools for specific SEO
tasks, organized by **task**, not by brand. For each task you get the kind
of feature that paid SEO software usually offers, the open source options
that cover that task, their license (checked in the official repository),
their form (command line, library, web app), the last release or commit
we saw, and an honest note on what each option does not do.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the CC BY 4.0 license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

The goal is simple: if you searched for a free or open source alternative
to a paid SEO tool, this list tells you which open tool covers which job,
and where the gaps are. None of the tools here replaces a paid suite as a
whole. Each one covers one or a few tasks.

## At a glance

| | |
|---|---|
| What it is | Curated list of free and open source SEO tools, organized by task |
| Who it is for | People looking for a free or open source alternative to a paid SEO tool |
| Problem it solves | Knowing which open tool covers which SEO task, and where the gaps are |
| What it includes | Site crawl and technical audit, internal links, structured data validation, Search Console analysis, log file analysis, AI crawlers, Core Web Vitals |
| Content language | English, with versions in Brazilian Portuguese and Spanish |
| Related surfaces | Google Search Console |
| Limitations | The list is curated, not exhaustive, and recent activity shows a project is alive, not that it fits your case |
| License | CC BY 4.0 |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Tasks at a glance](#tasks-at-a-glance)
- [Site crawl and technical audit](#site-crawl-and-technical-audit)
- [Internal links](#internal-links)
- [Duplicate and near-duplicate content](#duplicate-and-near-duplicate-content)
- [Sitemaps and lastmod](#sitemaps-and-lastmod)
- [robots.txt](#robotstxt)
- [Structured data validation](#structured-data-validation)
- [Search Console analysis and cannibalization](#search-console-analysis-and-cannibalization)
- [Log file analysis](#log-file-analysis)
- [AI crawlers](#ai-crawlers)
- [Page speed and Core Web Vitals](#page-speed-and-core-web-vitals)
- [hreflang](#hreflang)
- [Redirects and broken links](#redirects-and-broken-links)
- [Keyword and n-gram analysis](#keyword-and-n-gram-analysis)
- [SERP snippet](#serp-snippet)
- [HTML validity and heading structure](#html-validity-and-heading-structure)
- [Open Graph and social previews](#open-graph-and-social-previews)
- [A/B test significance](#ab-test-significance)
- [AI search readiness and llms.txt](#ai-search-readiness-and-llmstxt)
- [How to choose](#how-to-choose)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Methodology](#methodology)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Tasks at a glance

| Task | Typical paid-tool feature | Open source options in this list |
|---|---|---|
| Site crawl and technical audit | Site audit crawler of commercial suites (for example Screaming Frog SEO Spider, Sitebulb, or the site audit modules of Semrush and Ahrefs) | 10 |
| Internal links | Internal link reports inside a site audit crawler | 3 |
| Duplicate content | Duplicate and near-duplicate page reports inside a site audit crawler | 3 |
| Sitemaps and lastmod | Sitemap crawl and sitemap issue reports | 3 |
| robots.txt | robots.txt tester and blocked-URL reports | 3 |
| Structured data validation | Structured data reports inside a site audit crawler | 7 |
| Search Console analysis and cannibalization | Dashboards and cannibalization reports built on Search Console data | 3 |
| Log file analysis | Standalone log file analyzers (for example Screaming Frog Log File Analyser) | 4 |
| AI crawlers | AI bot tracking and robots.txt checks for AI agents | 4 |
| Page speed and Core Web Vitals | Page speed monitoring and scheduled performance reports | 5 |
| hreflang | hreflang reports inside a site audit crawler | 2 |
| Redirects and broken links | Broken link and redirect chain reports | 4 |
| Keyword and n-gram analysis | Keyword extraction and term frequency features of content tools | 5 |
| SERP snippet | Title and meta description preview with truncation warning | 2 |
| HTML validity and heading structure | On-page HTML and heading checks | 2 |
| Open Graph and social previews | Social preview checks | 2 |
| A/B test significance | Significance calculators of experimentation platforms | 4 |
| AI search readiness and llms.txt | AI visibility and AI readiness checks | 8 |

A tool can appear under more than one task. The list has 60 distinct
tools: 43 from third parties and 17 by the author of this list, labeled
"by the author" in the tables.

## Site crawl and technical audit

Typical paid-tool feature: a desktop or cloud crawler that fetches every
URL of a site and reports status codes, titles, meta tags, canonicals,
directives and similar on-page signals.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [SEOnaut](https://github.com/StJudeWasHere/seonaut) | MIT | Web app (Go, MySQL) | commit 2026 | An SEO audit tool that reports broken links, redirects, missing or duplicate meta tags and heading order by severity. Self-hosting needs Docker and a database. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Python library | release 2026 | Crawls sites (built on Scrapy) and returns a table with on-page elements, plus helpers for sitemaps, robots.txt and logs. You work in Python or a notebook; there is no ready-made audit report. |
| [python-seo-analyzer](https://github.com/sethblack/python-seo-analyzer) | BSD-3-Clause | CLI, Python library | commit 2026 | Crawls a site and flags common on-page problems, with word counts. The optional LLM analysis needs an API key from a third party. |
| [Unlighthouse](https://github.com/harlan-zw/unlighthouse) | MIT | CLI, web UI (Node.js) | release 2026 | Runs Lighthouse on every page it finds and shows the results in one interface. Measures lab data only, and a large site takes a long time. |
| [Scrapy](https://github.com/scrapy/scrapy) | BSD-3-Clause | Python framework | release 2026 | A mature crawling framework. It gives you the crawler, not the SEO checks: you write the rules. |
| [Crawlee](https://github.com/apify/crawlee) | Apache-2.0 | Node.js library | commit 2026 | Crawling library with plain HTTP and headless browser modes, useful for sites that render with JavaScript. Also a framework, not an SEO report. |
| [Katana](https://github.com/projectdiscovery/katana) | MIT | CLI (Go) | release 2026 | A fast crawler that lists URLs, including ones found in JavaScript. It comes from security reconnaissance and does not check SEO signals. |
| [Apache Nutch](https://github.com/apache/nutch) | Apache-2.0 | Java crawler | release 2026 | A crawler built for very large crawls. Setup and operation are heavy for auditing a single site. |
| [Apache StormCrawler](https://github.com/apache/stormcrawler) | Apache-2.0 | Java crawler | release 2026 | Continuous, distributed crawling on Apache Storm. Built for crawling infrastructure, not for a quick audit. |
| [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit) (by the author) | MIT | CLI (Python) | commit 2026 | Crawls one host and reports internal link problems. It does not execute JavaScript. |

## Internal links

Typical paid-tool feature: inlink and outlink counts, orphan pages, crawl
depth and anchor text reports inside a site audit crawler.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit) (by the author) | MIT | CLI (Python) | commit 2026 | Builds the internal link graph and reports orphan pages, pages with few inbound links and anchor problems. No JavaScript rendering, and main content detection is heuristic. |
| [NetworkX](https://github.com/networkx/networkx) | BSD-3-Clause | Python library | release 2026 | Graph analysis (PageRank, centrality, shortest paths) on a link graph you export from any crawler. It does not crawl. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Python library | release 2026 | Its crawl output includes the links of each page, which you can turn into an edge list. The analysis is up to you. |

## Duplicate and near-duplicate content

Typical paid-tool feature: exact and near-duplicate page reports with a
similarity percentage.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [sitemap-similarity-check](https://github.com/LucasFerrazSEO/sitemap-similarity-check) (by the author) | MIT | CLI (Python) | commit 2026 | Reads a sitemap, downloads the pages and measures similarity page against page and by section. Works from the sitemap, so pages outside it are not compared. |
| [datasketch](https://github.com/ekzhu/datasketch) | MIT | Python library | release 2026 | MinHash and LSH for finding near-duplicates at scale. You feed it text and write the pipeline. |
| [Trafilatura](https://github.com/adbar/trafilatura) | Apache-2.0 | CLI, Python library | release 2026 | Extracts the main text of a page without menu and footer, which makes any duplicate comparison fairer. It extracts; it does not compare. |

## Sitemaps and lastmod

Typical paid-tool feature: sitemap crawl, URLs in the sitemap that are not
indexable, and pages missing from the sitemap.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [sitemap-lastmod-audit](https://github.com/LucasFerrazSEO/sitemap-lastmod-audit) (by the author) | MIT | CLI (Python) | commit 2026 | Checks whether `<lastmod>` dates are plausible and whether the listed URLs belong in a sitemap. It reads what the server returns and cannot know the real edit history of a page. |
| [ultimate-sitemap-parser](https://github.com/GateNLP/ultimate-sitemap-parser) | GPL-3.0 | Python library | release 2026 | Discovers and parses whole sitemap trees, including sitemap indexes. Parsing only, no audit rules. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Python library | release 2026 | `sitemap_to_df` turns a sitemap (or a sitemap index) into a table. The checks are yours to write. |

## robots.txt

Typical paid-tool feature: a robots.txt tester that says whether a URL is
allowed for a given user agent.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [google/robotstxt](https://github.com/google/robotstxt) | Apache-2.0 | C++ library | commit 2026 | The robots.txt parser and matcher that Google published as open source. You need to compile it; it answers allowed or disallowed and nothing else. |
| [Protego](https://github.com/scrapy/protego) | BSD-3-Clause | Python library | release 2026 | A pure Python robots.txt parser, the one Scrapy uses. Library only. |
| [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) (by the author) | MIT | JSON data and CLI (Python) | commit 2026 | Checks a robots.txt against a versioned list of AI bots. Covers AI agents only, not the general rules. |

## Structured data validation

Typical paid-tool feature: extraction of JSON-LD, Microdata and RDFa from
every crawled page, with validation errors and warnings.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [extruct](https://github.com/scrapinghub/extruct) | BSD-3-Clause | Python library | commit 2026 | Extracts JSON-LD, Microdata, RDFa and Open Graph from HTML. It extracts; it does not check Google rich result requirements. |
| [Structured Data Linter](https://github.com/structured-data/linter) | Unlicense | Web app (Ruby) | commit 2025 | Lints schema.org markup against the vocabulary. Slower release pace than the other tools here. |
| [PyLD](https://github.com/digitalbazaar/pyld) | BSD-3-Clause | Python library | release 2026 | A JSON-LD processor (expand, compact, flatten), useful for catching a broken context or graph. It does not know search engine rules. |
| [schema-dts](https://github.com/google/schema-dts) | Apache-2.0 | TypeScript types | release 2026 | Schema.org types for TypeScript, so JSON-LD written in code is checked at compile time. Prevents errors while writing; does not audit live pages. |
| [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check) (by the author) | MIT | CLI (Python) | commit 2026 | Checks the integrity of a JSON-LD `@graph`: missing or duplicate `@id`, references to nodes that do not exist and isolated nodes. Does not validate vocabulary. |
| [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check) (by the author) | MIT | CLI (Python) | commit 2026 | Compares visible FAQ questions with the `FAQPage` JSON-LD in both directions. One schema type only. |
| [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check) (by the author) | MIT | CLI (Python) | commit 2026 | Audits the `sameAs` links of Organization and Person entities and checks whether each profile URL still answers. Some social networks block automated requests, which can show up as a false failure. |

The Schema Markup Validator at validator.schema.org and Google's Rich
Results Test are free to use, but they are services, not open source code,
so they are outside the scope of this list.

## Search Console analysis and cannibalization

Typical paid-tool feature: dashboards on top of Search Console data, with
query and page breakdowns and keyword cannibalization reports.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder) (by the author) | MIT | CLI (Python) | commit 2026 | Reads a Search Console export with query and page together and lists queries where two or more URLs compete. It inherits Search Console gaps, such as anonymized queries. |
| [google-searchconsole](https://github.com/joshcarty/google-searchconsole) | MIT | Python library | release 2025 | A wrapper for the Search Console API that returns data ready for analysis. Needs a Google account with access to the property (free). |
| [searchConsoleR](https://github.com/MarkEdmondson1234/searchConsoleR) | MIT | R package | commit 2026 | Search Console API access from R. Same account requirement. |

## Log file analysis

Typical paid-tool feature: a log analyzer that shows which URLs search
engine bots requested, how often and with which status codes.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [GoAccess](https://github.com/allinurl/goaccess) | MIT | CLI, terminal UI, HTML report (C) | release 2026 | A fast general web log analyzer with a live terminal view and an HTML report. It is not built around search or AI bots, so you filter user agents yourself. |
| [lnav](https://github.com/tstack/lnav) | BSD-2-Clause | Terminal UI (C++) | release 2026 | Navigates and queries logs with SQL from the terminal. General purpose, no SEO reports. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Python library | release 2026 | `logs_to_df` parses logs into a table and `reverse_dns_lookup` helps confirm whether a bot is who it says it is. Analysis happens in your own code. |
| [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser) (by the author) | MIT | CLI (Python) | commit 2026 | Counts hits per known AI bot in Apache or Nginx combined logs. Identifies bots by user agent, which can be spoofed. |

## AI crawlers

Typical paid-tool feature: tracking of AI search and training bots, and
checks of which AI agents a site allows.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) | MIT | Community list with robots.txt and server snippets | release 2026 | A maintained list of AI agents, oriented to blocking. Whether to block or allow each bot is your decision. |
| [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) (by the author) | MIT | JSON data and CLI (Python) | commit 2026 | A versioned list of AI search and training bots, plus a robots.txt check against it. The list needs periodic updates, like any bot list. |
| [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser) (by the author) | MIT | CLI (Python) | commit 2026 | Shows which AI bots actually visited, from your own logs. Needs server log access. |
| [GoAccess](https://github.com/allinurl/goaccess) | MIT | CLI, terminal UI, HTML report (C) | release 2026 | General log view where AI bot traffic can be filtered by user agent. No AI bot list of its own is assumed here. |

## Page speed and Core Web Vitals

Typical paid-tool feature: scheduled performance tests, Core Web Vitals
dashboards and alerts.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [Lighthouse](https://github.com/GoogleChrome/lighthouse) | Apache-2.0 | CLI, Node.js module, built into Chrome DevTools | release 2026 | Lab audits for performance, accessibility, best practices and SEO. Lab data differs from what real users experience. |
| [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) | Apache-2.0 | CLI, server (Node.js) | release 2025 | Runs Lighthouse on each commit and blocks regressions. Lab data only, and the server is yours to host. |
| [web-vitals](https://github.com/GoogleChrome/web-vitals) | Apache-2.0 | JavaScript library | release 2026 | Measures Core Web Vitals in real users' browsers. You need somewhere to send and store the data. |
| [sitespeed.io](https://github.com/sitespeedio/sitespeed.io) | MIT | CLI, Docker | release 2026 | Performance testing and monitoring with browsers, with Grafana dashboards when it sends metrics to Graphite or InfluxDB. More setup than a single Lighthouse run. |
| [Unlighthouse](https://github.com/harlan-zw/unlighthouse) | MIT | CLI, web UI (Node.js) | release 2026 | Lighthouse for the whole site at once. Same lab-data caveat. |

## hreflang

Typical paid-tool feature: hreflang reports with missing return links,
invalid codes and conflicting annotations.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [Lighthouse](https://github.com/GoogleChrome/lighthouse) | Apache-2.0 | CLI, Node.js module | release 2026 | Its SEO category includes an hreflang audit for the page under test. It checks one page at a time and does not verify return links across pages. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Python library | release 2026 | The crawl output includes hreflang data per page, so you can check return links across the site in your own code. No ready report. |

There is a real gap here: we did not find a maintained open source tool
dedicated to site-wide hreflang validation that meets the criteria of this
list. Suggestions are welcome.

## Redirects and broken links

Typical paid-tool feature: broken link reports, redirect chains and loops.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [lychee](https://github.com/lycheeverse/lychee) | Apache-2.0 or MIT | CLI (Rust), GitHub Action | commit 2026 | A fast link checker for sites, Markdown and HTML files, easy to run in CI. It reports link status; it is not a redirect chain mapper. |
| [muffet](https://github.com/raviqqe/muffet) | MIT | CLI (Go) | release 2026 | Recursively checks every link of a site. Output is focused on errors. |
| [LinkChecker](https://github.com/linkchecker/linkchecker) | GPL-2.0 | CLI (Python) | commit 2026 | Checks links in web documents or whole sites, with several output formats. Slower than the compiled options. |
| [SEOnaut](https://github.com/StJudeWasHere/seonaut) | MIT | Web app (Go, MySQL) | commit 2026 | Reports broken links and redirect issues (temporary, permanent, loops) inside its audit. Needs the self-hosted setup. |

## Keyword and n-gram analysis

Typical paid-tool feature: term frequency, keyword extraction and content
scoring in content optimization tools.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report) (by the author) | MIT | CLI (Python) | commit 2026 | Density and coverage of a keyword, plus the most frequent bigrams and trigrams. Tuned for Brazilian Portuguese stopwords. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Python library | release 2026 | `word_frequency` counts words and phrases, optionally weighted by another metric. No search volume. |
| [KeyBERT](https://github.com/MaartenGr/KeyBERT) | MIT | Python library | commit 2026 | Keyword extraction with embeddings. Downloads a language model and does not know what people actually search for. |
| [YAKE](https://github.com/INESCTEC/yake) | AGPL-3.0 (commercial license also offered) | Python library, CLI | release 2026 | Unsupervised keyword extraction from a single document, in several languages. AGPL has obligations if you ship it inside a network service. |
| [spaCy](https://github.com/explosion/spaCy) | MIT | Python library | release 2026 | Tokenization, lemmatization and noun phrases, the base for serious n-gram work. You build the analysis. |

None of these tools has search volume data. Volume comes from search
engine data or from panels that paid tools license or build.

## SERP snippet

Typical paid-tool feature: title and meta description preview with a
truncation warning.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure) (by the author) | MIT | CLI (Python) | commit 2026 | Estimates the pixel width of a title and a meta description. The width table is a heuristic approximation, not the exact font metrics Google uses. |
| [Lighthouse](https://github.com/GoogleChrome/lighthouse) | Apache-2.0 | CLI, Node.js module | release 2026 | Its SEO category flags a missing meta description. It does not measure length or truncation. |

## HTML validity and heading structure

Typical paid-tool feature: on-page checks for missing or multiple H1,
heading order and markup errors.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint) (by the author) | MIT | CLI (Python) | commit 2026 | Checks H1 to H6 hierarchy: skipped levels, more or fewer H1 than expected, empty headings. One HTML file at a time. |
| [Nu Html Checker (vnu)](https://github.com/validator/validator) | MIT | CLI, web service, Java | release 2026 | Validates HTML markup against the specification. Markup validity is not an SEO score, and a valid page can still have a poor heading outline. |

## Open Graph and social previews

Typical paid-tool feature: checks of Open Graph and social card tags.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [og-image-check](https://github.com/LucasFerrazSEO/og-image-check) (by the author) | MIT | CLI (Python) | commit 2026 | Checks whether a URL's `og:image` exists and measures its real size. Each social network has its own cache and rules. |
| [open-graph-scraper](https://github.com/jshemas/openGraphScraper) | MIT | Node.js library | commit 2026 | Fetches Open Graph and other metadata from a URL. Returns data; the checks are yours. |

## A/B test significance

Typical paid-tool feature: significance calculators and experiment
reports in experimentation platforms.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [ab-test-significance](https://github.com/LucasFerrazSEO/ab-test-significance) (by the author) | MIT | CLI (Python) | commit 2026 | Two-proportion z-test with p-value and confidence interval. One test design only; it does not run the experiment. |
| [statsmodels](https://github.com/statsmodels/statsmodels) | BSD-3-Clause | Python library | release 2026 | Proportion tests, power analysis and much more. Requires knowing which test fits your design. |
| [Spotify Confidence](https://github.com/spotify/confidence) | Apache-2.0 | Python library | release 2026 | A/B test analysis with several comparisons and corrections. A library, not a testing platform. |
| [GrowthBook](https://github.com/growthbook/growthbook) | MIT, with enterprise directories under a separate license | Web platform (self-hosted) | release 2026 | Feature flags, experiments and statistical analysis. Open core: some features live in directories under the GrowthBook Enterprise License. |

SEO split tests on groups of pages have their own statistical problems
(pages are not independent users), which none of these tools solves on its
own.

## AI search readiness and llms.txt

Typical paid-tool feature: AI visibility scores and technical checks for
AI search engines and assistants.

| Open source option | License | Form | Last activity seen | What it covers and honest limitation |
|---|---|---|---|---|
| [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check) (by the author) | MIT | CLI (Python) | commit 2026 | A 0 to 100 technical readiness score for being read by AI search engines. It does not measure whether any AI cites the site, and it does not run JavaScript. |
| [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint) (by the author) | MIT | CLI (Python) | commit 2026 | Validates the structure of an `llms.txt` file against the proposed convention. There is no public evidence that every AI engine reads `llms.txt`. |
| [llms-txt](https://github.com/AnswerDotAI/llms-txt) | Apache-2.0 | Proposal repository and Python module | release 2026 | The repository behind the `llms.txt` proposal, with a Python module to parse the file. It is a proposal, not a standard adopted by every engine. |
| [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown) (by the author) | MIT | CLI (Python) | commit 2026 | Shows a page as clean Markdown, an approximation of what a text-based reader extracts. Each AI engine has its own extractor. |
| [Readability.js](https://github.com/mozilla/readability) | Apache-2.0 | JavaScript library | commit 2026 | The library behind Firefox Reader View, useful to see what a main-content extractor keeps. An approximation of AI extraction, not a replica. |
| [Trafilatura](https://github.com/adbar/trafilatura) | Apache-2.0 | CLI, Python library | release 2026 | Main-content and metadata extraction. Same approximation caveat. |
| [MarkItDown](https://github.com/microsoft/markitdown) | MIT | CLI, Python library | release 2026 | Converts files and HTML to Markdown for use with language models. Built for documents; not a page auditor. |
| [Jina Reader](https://github.com/jina-ai/reader) | Apache-2.0 | Self-hostable service | commit 2026 | The code behind a URL-to-Markdown reader service. Self-hosting takes effort; the hosted version is a separate service with its own terms. |

## How to choose

Start from the task, not from the tool you are replacing. If you need one
report for a whole site and do not write code, look at SEOnaut or
Unlighthouse first. If you work in Python or notebooks, advertools plus a
few libraries covers crawling, sitemaps, robots.txt and logs. For a
single, repeatable check (a JSON-LD graph, an FAQ, a heading outline, a
sitemap date), a small command line tool is easier to put in a publishing
checklist or in CI. Check the license before shipping any tool inside a
product: GPL and AGPL carry obligations that MIT, BSD and Apache do not.

## FAQ

**Are these really free?**
The code of every tool in this list is published under an OSI-approved
open source license and can be used without paying. Some need your own
infrastructure (a server, a database, Docker), and a few offer optional
integrations with paid services, such as an LLM API. Where that applies,
the table says so.

**Do they replace paid suites?**
No. They cover specific tasks. Paid suites bundle third-party data that a
local open source tool does not have, such as a backlink index, keyword
search volume, rank tracking history and competitor data, together with an
interface, scheduling and support. An open tool can do one of those tasks
very well, and often gives you more control over the method. It does not
bring the data a suite collects or buys.

**Why are the author's tools in the list?**
Because they cover tasks that we did not find covered by other maintained
open source tools, or cover them in a different way. They are labeled "by
the author" in every table, and they follow the same inclusion criteria as
the third-party tools.

**Will using these tools improve my rankings or get my site cited by AI?**
No tool can promise that. These tools help you find and fix technical and
editorial problems. What search engines and AI assistants do with a page
is outside the control of any tool.

**How often is this list updated?**
The date of the last check is in the Methodology section. Licenses and
maintenance status change, so check the repository before you adopt a
tool.

## Limitations

The list is curated, not exhaustive. "Last activity seen" is the year of
the most recent release or commit we saw on the default branch when we
checked; it says the project is alive, not that it is bug-free or that it
fits your case. The limitation notes are short by design and do not list
every feature of each tool. The typical paid-tool features are described
in generic terms; this list does not compare prices or claim anything
about paid products beyond the obvious category they belong to.

## Methodology

A tool enters the list only if all of these are true:

1. **OSI-approved license**, checked in the official repository (the
   license file, not only the badge). Tools with extra clauses added to an
   open source license are left out.
2. **Public source code.**
3. **Maintained in the last 24 months**: at least one release or commit on
   the default branch within 24 months of the check date.
4. **No mandatory paid account.** A free account for a data source you
   already own (such as Google Search Console) is acceptable.
5. **Covers at least one SEO task** in the list above, in a way we can
   describe honestly.

Last check: 2026-09-28. Each repository was opened live to confirm that it
exists, what it describes, its license and its last release or commit.

Examples of tools considered and left out on that date: Yellow Lab Tools
(no commit in the last 24 months), Greenflare (no commit in the last 24
months), Schemarama (repository archived) and Crawl4AI (Apache 2.0 license
with an added attribution clause, so not a plain OSI license).

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [Ferramentas de SEO e o preço das melhores em 2026](https://lucasferraz.com/blog/melhores-ferramentas-de-seo/) (article on lucasferraz.com): SEO tools by function, what the free version covers and the entry price read on each official page.
- [O que é SEO?](https://lucasferrazseo.com/glossario/seo/) (glossary entry, Lucas Ferraz SEO): what SEO is, how Google indexes and ranks pages, with practical examples.
- [O que é auditoria de SEO?](https://lucasferrazseo.com/glossario/auditoria-de-seo/) (glossary entry, Lucas Ferraz SEO): what an SEO audit covers across technical, on-page and off-page, when to run one and how to read the report.

## Related repositories

Other open source repositories by the same author:

- [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit): Polite internal link crawler: orphans, depth, generic anchors, nofollow and redirects.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Finds Google Search Console queries split across two or more URLs of a site.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI that checks heading hierarchy: single H1, no skipped levels, empty headings.
- [sitemap-lastmod-audit](https://github.com/LucasFerrazSEO/sitemap-lastmod-audit): Audit of sitemap lastmod accuracy: build-time dates, invalid or future values, live date mismatches.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI that scores a site's technical readiness for AI search (llms.txt, AI bots in robots.txt, entity schema).
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 verifiable checklists (307 items) for building and running websites, each item linked to primary documentation.

## Contributing

Suggestions of tools, corrections of licenses or dates, and reports of
broken links are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the
inclusion criteria and the format of a suggestion.

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

The content of this list is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [LICENSE](LICENSE). Each tool listed here has its own license, shown
in the tables.
