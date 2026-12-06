# SubMandate — UK DMCC Act 2024 Compliance Infrastructure for Shopify

**Zero-customer-PII subscription compliance workflows for UK Shopify merchants and agencies** ahead of the UK Digital Markets, Competition and Consumers (DMCC) Act 2024 & Consumer Subscription Contracts (Cancellation and Information) Regulations 2026 (**effective for new UK consumer subscription contracts entered into on or after 1 January 2027**).

### Architecture Principles (Strict Level 0 — Zero Customer PII)
- **Zero billing token migration:** Works natively alongside Recharge, Skio, Appstle, Loop, Seal, and Shopify Subscriptions.
- **Minimal read-only OAuth surface:** `read_products`, `read_themes`, `read_legal_policies`, `read_shipping`, `write_app_proxy` — **zero** `read_customers`, **zero** `read_orders`, **zero** customer PII stored.
- **Built for Agency InfoSec sign-off:** Stateless App Bridge v4 JWT auth, HMAC-SHA256 GDPR webhooks, and SHA-256 hash-chained disclosure snapshots.

### Free Zero-Login Browser Tools & Playbooks
- **60-Second 0–100 UK DMCC Self-Audit:** [submandate.com/audit](https://submandate.com/audit)
- **14-Day Cooling-Off Refund Calculator (Physical / Digital / Services):** [submandate.com/calculator](https://submandate.com/calculator)
- **Shopify Plus vs Basic Checkout Guide:** [submandate.com/guides/shopify-plus-vs-basic-uk-dmcc-checkout-2027](https://submandate.com/guides/shopify-plus-vs-basic-uk-dmcc-checkout-2027)
- **Klaviyo 5-Notice Transactional Reminder Flow Guide:** [submandate.com/guides/klaviyo-uk-dmcc-reminder-flows-2027](https://submandate.com/guides/klaviyo-uk-dmcc-reminder-flows-2027)
- **UK Agency Partner Programme:** [submandate.com/partners](https://submandate.com/partners)

*London, United Kingdom · `support@submandate.com` · Compliance workflow software — not formal UK or US legal advice.*
