+++
author = "Lucas Huang"
date = '2026-12-10T15:53:00+08:00'
title = "GapSignal: Pricing Benchmarks & Pain-Point Radar for Notion and Obsidian Makers"
categories = [
    "Other Tech"
]
tags = [
    "GapSignal",
    "Chrome Extension",
    "Notion",
    "Obsidian",
    "Indie Hacker"
]
image = "cover.png"
+++

![GapSignal Interactive Demo](gapsignal-demo.gif)

## Why I Built GapSignal

If you build Shopify apps, you have **Ranksy**. If you build Chrome extensions, you have **CRX Stats**. If you build Figma plugins, you have **PlugStats**.

Yet two of the largest creator and productivity ecosystems—**Notion Marketplace** and the **Obsidian Community Plugins** directory—have lacked a dedicated product-research and review-intelligence tool. As a result, indie makers often spend weeks building templates or plugins only to guess their price blind or ship into an overcrowded niche.

That is why I built **GapSignal**—a Manifest V3 extension now live on both the **Chrome Web Store** and **Microsoft Edge Add-ons** that turns public marketplace listings, update timestamps, reviews, and GitHub issues into clear opportunity signals.

---

## Real Insights from Live Marketplace Scans

To validate the scoring model, I ran live scans across both ecosystems. Even a quick pass uncovered striking supply-and-demand gaps.

### 1. Notion Marketplace: High Paid Adoption, Aging Templates

Scanning Notion’s **Work** category (`38,236` total templates) revealed a healthier paid market—and far more staleness—than most creators assume:

- **Paid conversion reality**: `20,830` free vs. `17,406` paid templates (**45.5% paid rate**).
- **Dominant price band**: **$10–$29 Core Volume** accounts for **41.7%** of paid listings in the sample, with a recommended sweet-spot anchor of **$25**, a Min / Median / Max of **$3 / $16.48 / $129**, a P25–P75 range of **$10–$41.5**, and an average paid price of **$31.85**.
- **Stale paid incumbents**: Many `$15–$49` paid templates have not been updated in **300–500+ days**, predating modern Notion native Charts, Forms, and streamlined mobile views.

![Notion Work Category Pricing Analytics](notion-pricing.png)

Drilling into individual paid listings makes the opportunity even clearer. For example, **RPM Life Planner - Pro Version** is priced at **$27** (`89` installs) and has gone **504 days** without an update—carrying a **4.17★ (6)** rating where 1-star feedback specifically flags cluttered setup and complexity. Instead of competing from scratch, a maker can rebuild a cleaner, mobile-friendly workflow around modern Notion features.

![Notion Paid Template 6D Pain Radar](notion-pain-radar.png)

### 2. Obsidian Community Plugins: 478 "Abandoned Goldmines"

Across **11,392+** official plugins indexed from `obsidianmd/obsidian-releases`, GapSignal surfaces **478 high-demand Abandoned Goldmines** (heavily downloaded plugins unmaintained for 12+ months) alongside **100 Pain Backlogs**:

- **Pandoc Plugin**: **573,248 downloads**, `910 ★`, unmaintained for **1,534 days**, with **164 open GitHub issues**—scoring **95/100** on both Opportunity Score and Pain Index (`30.6%` of issue signals relate to export crashes and broken paths).
- **Calendar**: **3.3M downloads**, unmaintained for **2,057 days**—a massive proven user base waiting for modern maintenance or a clean successor.

![Obsidian Abandoned Goldmines and Pain Clusters](obsidian-goldmines.png)

---

## Core Architecture & Engineering Highlights

### Two-Column Master–Detail Workbench + Side Panel Mode

Traditional 340px extension popups feel cramped the moment you compare charts, issue threads, and template pricing side by side. GapSignal solves this with a dual-mode layout:

- **Full-screen Master–Detail Workbench**: Opens by default with a searchable list on the left and a sticky analytics/radar pane on the right.
- **Responsive Side Panel**: Docks neatly beside Notion Marketplace or the Obsidian directory when you want an inline companion while browsing.
- **Automatic Bilingual UI (`EN` / `简体中文`)**: Automatically adapts via `chrome.i18n` and includes a manual switcher in the top bar.

### Zero-API-Key Local 6-Dimension Pain Radar

You do not need to configure any LLM key to analyze user complaints. GapSignal processes public GitHub Issues (filtering out Pull Requests) and Notion reviews/low-star signals **100% locally in your browser**, clustering friction into 6 actionable themes:

1. **Crashes, Errors & Broken Flows**
2. **Steep Setup & Cluttered Onboarding**
3. **Mobile UX Gaps**
4. **Sync Conflicts & Data Loss Anxiety**
5. **Heavy Databases & Performance Lag**
6. **Missing Features**

For Pro users who want tailored MVP positioning memos, GapSignal also supports **BYOK (Bring Your Own Key)** with any OpenAI-compatible endpoint (OpenAI, DeepSeek, OpenRouter, etc.).

### Cross-Ecosystem Watchlist & One-Click Exports

You can bookmark both Notion templates and Obsidian plugins into a unified **Compare Watchlist** to benchmark pricing, traction, staleness, and top friction signals side by side—and export everything as **UTF-8 BOM CSV** (Excel-ready) or **Markdown** research briefs.

![Cross-Ecosystem Watchlist Comparison](watchlist-compare.png)

### Least-Privilege Manifest V3 Review Practices

Getting approved smoothly on both Chrome Web Store and Microsoft Edge Add-ons came down to stripping away unnecessary permissions:

- **No `"tabs"` permission**: Workspace tab refocusing uses `chrome.runtime.getContexts({ contextTypes: ['TAB'] })` instead of requesting broad browsing-history access.
- **Scoped `host_permissions`**: No `"https://*/*"` or `<all_urls>` wildcards—only Notion templates, Obsidian's directory, GitHub's official `obsidian-releases` / repo APIs, and the license verification endpoint.
- **On-demand `optional_host_permissions`**: When a Pro user configures a custom BYOK AI endpoint, permission for that exact origin is requested only inside the Save click gesture.

---

## Install & Try GapSignal

- **Chrome Web Store**: [Install GapSignal on Chrome](https://chromewebstore.google.com/detail/gapsignal-%E2%80%94-pricing-revie/gknikgedbajaofjnmeclmeejcioleinc)
- **Microsoft Edge Add-ons**: [Install GapSignal on Edge](https://microsoftedge.microsoft.com/addons/detail/bglciboanempnhgoafihehdbominfcfa)
- **Official Website**: [https://gapsignal.top/](https://gapsignal.top/)

### Free Starter & Launch Offer

- **Free Starter (No Sign-Up Required)**: Works immediately out of the box—view category pricing bands, top 15 search results, top 2 pain dimensions, and a 3-item comparison watchlist.
- **Pro Plan**: Unlocks full leaderboards across all 11,392+ Obsidian plugins, complete 6-dimension pain clustering, unlimited comparison watchlists, BYOK AI briefs, and 1-click CSV/Markdown exports:
  - **$4.9 / month**: [Subscribe to Pro Monthly](https://www.creem.io/product/prod_45ZxRRv91yTawkztROqEOa)
  - **$49 one-time lifetime**: [Get Pro Lifetime](https://www.creem.io/product/prod_450wE3uzYE5CvwpaS1Ahhm)
  - 🎉 **Launch Perk**: Use promo code **`LAUNCH50`** at checkout for **50% off**!

---

## Feedback & Support

Which marketplace should GapSignal support next—**Figma Community**, **Framer Templates**, or **Raycast Extensions**? Feel free to leave a comment below or drop a review on the Chrome/Edge store!

If GapSignal helps you discover your next product idea, you can also support ongoing development here:

{{< buymeacoffee >}}
