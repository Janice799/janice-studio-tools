# Janice Studio — Free Web Tools

[![NoLogin Verified](https://nologin.tools/badges/flat.svg)](https://nologin.tools/badge/janice799-github-io-janice-studio-tools-quote-maker "Verified by NoLoginTools.org")

Three free, browser-only tools for KDP self-publishers and online sellers.
No sign-up, no server, no API keys — every calculation runs in the visitor's browser.

**Live site:** https://janice799.github.io/janice-studio-tools/

| Tool | Path | What it does |
| --- | --- | --- |
| Free Quote &amp; Estimate Maker | `/quote-maker/` | Line items, discount and tax calculated live, A4 preview, print or save as PDF. Four currencies. Free version carries a one-line credit and links to the paid kit. |
| KDP Cover &amp; Royalty Calculator | `/kdp-calculator/` | Spine width, 300 DPI full-wrap size, 2026 royalty rates and a pre-flight checklist for Amazon KDP paperbacks. |
| Korean Benefit Calculator (지원금 1분 계산기) | `/kr-benefit-calc/` | Severance pay, unemployment benefit and the National Employment Support program in one screen. |
| Seller Copy Studio (판매글 스튜디오) | `/seller-copy-studio/` | Drafts second-hand listings, blog reviews and SNS promo posts from a few item details. |

The landing page (`/`) also links the Janice Studio digital store on Payhip
([store](https://payhip.com/JaniceStudio) · [QuoteCraft Studio $29](https://payhip.com/b/V4whE) · [Learn Hangul workbook $6.99](https://payhip.com/b/TB6Q3) · [The Cozy Collection $9.99](https://payhip.com/b/9eBY5)).

Both the hub and the quote maker carry a "Need a custom calculator or web tool?" link to the
Fiverr gig ([fiverr.com/s/VroV4Nm](https://www.fiverr.com/s/VroV4Nm)) and share images in `og/`
(1200×630, referenced by Open Graph and Twitter card tags). The hub's Fiverr section also carries a
second card for the web-scraping gig ([fiverr.com/s/Q2NLaw1](https://www.fiverr.com/s/Q2NLaw1)):
clean HTML/Excel data extraction from public web pages.

## Structure

```
index.html               landing page / tool hub
quote-maker/             tool 0 — free quote &amp; estimate maker (funnel to QuoteCraft Studio)
kdp-calculator/          tool 1
kr-benefit-calc/         tool 2
seller-copy-studio/      tool 3
landing-sample/          demo landing page (Kite) — hand-coded sample for the Fiverr landing-page gig
og/                      Open Graph / Twitter share images (1200x630)
.nojekyll                serve files as-is on GitHub Pages
```

Each tool page is a single self-contained HTML file (inline CSS and JS) with a
"← Janice Studio 홈" link back to the hub. Static hosting only: `main` branch,
repository root.

## License

Tool code: free to use as-is. Store products (PDFs) are sold separately under
their own personal-use license.
