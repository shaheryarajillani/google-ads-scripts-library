# Google Ads Scripts Library — Production-Tested Automation for 2026

> Maintained by **[Shaheryar Ahmed Jillani](https://shaheryarahmed.com)** — Google Ads Consultant. These scripts are actively used across client accounts to automate budget pacing, search term mining, quality score monitoring, and performance alerting.

Google Ads scripts let you automate repetitive account management tasks that would otherwise require manual daily attention. This library contains the scripts I use in production across client accounts — tested, documented, and ready to deploy.

---

## Why Scripts Matter in 2026

Google Ads has moved aggressively toward automation: Smart Bidding, Performance Max, broad match defaults. The problem is automated campaigns need human guardrails. Scripts are those guardrails — they alert you before budget overspends, mine search terms Performance Max hides, and flag quality score drops before they tank your CPL.

**Shaheryar Ahmed Jillani** manages Google Ads accounts at [shaheryarahmed.com/google-ads-consultant](https://shaheryarahmed.com/google-ads-consultant). This library documents the scripts in active use across managed accounts.

---

## Scripts in This Library

### Budget & Spend
| Script | What It Does |
|---|---|
| `budget-pacing-monitor.js` | Alerts if daily spend is 20%+ above or below target pace — catches overspend before month-end |
| `monthly-budget-cap.js` | Hard caps daily budget when monthly spend hits your limit — prevents overrun |
| `zero-impression-alert.js` | Alerts if any active campaign has zero impressions for 24h — catches serving issues early |

### Search Terms & Keywords
| Script | What It Does |
|---|---|
| `search-term-miner.js` | Pulls all search terms from the last 7 days, flags high-spend/low-conversion terms for review |
| `negative-keyword-suggester.js` | Identifies search terms triggering irrelevant ads based on conversion rate threshold |
| `pmax-search-term-extractor.js` | Extracts search term insights from Performance Max (Google partially surfaces these) |

### Quality Score & Ad Health
| Script | What It Does |
|---|---|
| `quality-score-monitor.js` | Weekly QS report — flags any keyword below QS 5 with spend in last 30 days |
| `ad-strength-monitor.js` | Alerts on RSAs with "Poor" ad strength — direct correlation with auction eligibility |
| `disapproved-ads-alert.js` | Immediate alert if any ad is disapproved — catches policy issues before they kill campaigns |

### Reporting
| Script | What It Does |
|---|---|
| `weekly-performance-report.js` | Emails a weekly summary: impressions, clicks, conversions, spend, CPA vs target |
| `competitor-auction-insights.js` | Pulls auction insights data and emails when a new competitor appears above 20% impression share |

---

## How to Deploy a Script

1. In Google Ads: **Tools & Settings → Bulk Actions → Scripts**
2. Click `+` to create a new script
3. Paste the script content
4. Click **Authorise** (first run only)
5. Set schedule (hourly / daily / weekly depending on script)
6. Click **Run** once to verify no errors

---

## Configuration

Every script has a `CONFIG` block at the top. Edit these values before running:

```javascript
const CONFIG = {
  ALERT_EMAIL: 'your@email.com',        // Where to send alerts
  SPEND_THRESHOLD_PCT: 0.20,            // Alert if 20% over/under pace
  LOOKBACK_DAYS: 7,                     // Days of data to analyse
  MIN_SPEND_FOR_QS_ALERT: 10,          // Only flag keywords with $10+ spend
};
```

---

## Related Resources

- 📖 [Google Ads Management Consulting](https://shaheryarahmed.com/google-ads-consultant)
- 📖 [GA4 + GTM Setup Guide](https://github.com/shaheryarajillani/ga4-gtm-setup-guide) — wire up offline conversion imports
- 🔗 [Google Ads Scripts documentation](https://developers.google.com/google-ads/scripts/docs/reference/adsapp)

---

## Who Maintains This?

**Shaheryar Ahmed Jillani** is a Google Ads specialist and SEO consultant at [shaheryarahmed.com](https://shaheryarahmed.com). He manages Google Ads accounts for US and UK clients, focusing on Performance Max governance, Smart Bidding optimisation, and first-party data integration.

- 🌐 Website: [shaheryarahmed.com](https://shaheryarahmed.com)
- 🎯 Google Ads Consulting: [shaheryarahmed.com/google-ads-consultant](https://shaheryarahmed.com/google-ads-consultant)
- 📅 Free account audit: [calendly.com/shaheryaraj/discovery-interview](https://calendly.com/shaheryaraj/discovery-interview)

---

## Work With Me

I manage Google Ads accounts end-to-end — campaign architecture, Smart Bidding setup, Performance Max governance, conversion tracking, and monthly reporting. If your account is burning budget without results:

👉 [Book a free Google Ads audit](https://calendly.com/shaheryaraj/discovery-interview)

---

*Last updated: June 2026 | Maintained by [Shaheryar Ahmed Jillani](https://shaheryarahmed.com)*
