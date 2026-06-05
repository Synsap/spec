# RFC-0007 — Monetisation & Payouts

| Field | Value |
|---|---|
| RFC | 0007 |
| Title | Monetisation & Payouts |
| Status | **Draft** |
| Depends on | RFC-0001, RFC-0003, RFC-0004 |
| Created | May 2026 |
| Discussion | [github.com/synsap/spec/discussions/7](https://github.com/synsap/spec/discussions/7) |

---

## Abstract

This RFC specifies the complete monetisation model for `synsap.ai`: the four pricing tiers, the creator economy (paid package listings, payout mechanics, Stripe integration), dispute and refund handling, enterprise billing, and the incentive structures designed to attract and retain high-quality creators.

---

## Design philosophy

Three things must be simultaneously true:

1. **Open source stays free.** Free packages are always free. No paywalls on OSS. The open ecosystem is the moat.
2. **Creators earn fairly.** 80% of every paid sale goes to the creator. Transparent, weekly, no 60-day holds.
3. **Registry is sustainable.** The 20% platform fee + team/enterprise subscriptions fund operations and security scanning.

> **No dark patterns.** No surprise charges. No freemium features disappearing without warning. Pricing changes require 90-day notice to existing subscribers.

---

## Pricing tiers

### Free — £0/month

**Audience:** Individuals, hobbyists, open-source contributors

- Unlimited public package publishing (OSS licenses)
- Up to 3 private packages (cloud-hosted)
- Full `synsap` CLI access
- Community ratings and reviews
- GitHub OAuth login
- 30-day download analytics
- Community support (GitHub Discussions)

### Creator — £12/month

**Audience:** Prompt engineers, professional AI consultants, indie developers

- Everything in Free
- Publish paid packages (one-time or subscription pricing)
- Verified creator badge
- Unlimited private packages
- Full 12-month download analytics
- Priority in search results (within same relevance band only)
- Revenue dashboard with payout history
- Email support

### Team — £49/month (up to 10 seats)

**Audience:** Small teams, agencies, startups

- Everything in Creator
- Org namespace (`@yourcompany` scope claim)
- Team workspace with shared packages
- Role-based access (owner / member / viewer)
- Private registry (Model A, cloud-hosted, up to 50 packages)
- Audit log (90 days)
- Slack/webhook notifications
- Priority email support
- Additional seats: £4/month each

### Enterprise — Custom (annual contract)

**Audience:** Large organisations, regulated industries

- Everything in Team, unlimited
- Self-hosted private registry (Model B/C)
- Unlimited seats and private packages
- SSO (SAML 2.0, OIDC)
- Audit log (unlimited retention, exportable)
- SLA: 99.9% API uptime, 4-hour incident response
- Dedicated customer success manager
- Custom security scan policies
- On-premise deployment option

---

## Creator economy

### Paid package listing types

| Type | Description | Platform fee |
|---|---|---|
| One-time purchase | Buyer pays once, installs forever | 20% |
| Monthly subscription | Recurring monthly fee | 20% |
| Annual subscription | Recurring annual, discounted vs monthly | 20% |
| Free (OSS) | No charge | 0% |
| Freemium | Free base + paid premium version | 20% on paid tier only |

### Creator verification

Required before listing a first paid package:

1. **Identity:** Government ID or verified company registration (via Stripe Identity)
2. **Banking:** Bank account for payouts (via Stripe Connect)
3. **Tax:** W-9 (US), W-8BEN (non-US), or local equivalent
4. **Agreement:** Creator terms of service

> Tax documentation is required before any payout, not before listing. A creator can accumulate a balance before completing tax docs, but payouts are held until complete.

---

## Payout mechanics

Powered by Stripe Connect.

### Payout schedule

| Schedule | Trigger | Minimum |
|---|---|---|
| Weekly (default) | Every Monday for prior week | £10 |
| Monthly | 1st of month | £5 |
| On-demand | Creator initiates | £25 |

### Payout calculation

```
Buyer pays:                    £9.99
Stripe processing fee:        -£0.44  (£0.29 + 1.5%)
Net after Stripe:              £9.55
Platform fee (20%):           -£1.91
Creator payout (80%):          £7.64

Note: Platform fee is on net-after-Stripe, not gross.
```

### Payout dashboard

- Gross sales by package, by day / week / month
- Stripe fees and platform fees deducted itemised
- Net earnings available for payout
- Pending payout (scheduled next Monday)
- Full payout history with Stripe transfer IDs (CSV export for tax)
- Year-to-date earnings

---

## Disputes & refunds

### Refund policy

| Scenario | Outcome | Who initiates |
|---|---|---|
| Package doesn't function as described (within 7 days) | Full refund | Buyer via dashboard |
| Security advisory issued for purchased package | Full refund, automatic | Registry (automatic) |
| Package yanked within 72h of purchase | Full refund, automatic | Registry (automatic) |
| Buyer change of mind (> 7 days) | No refund (discretionary review) | Buyer via support |
| Subscription cancelled mid-period | No partial refund; access until period ends | Buyer via dashboard |

When a refund is issued, the creator's payout is debited. Automatic refunds triggered by security advisories are absorbed by the platform — not debited to the creator — unless the creator's own misconduct caused the trigger.

### Dispute resolution

```
1. Buyer opens dispute (within 7 days for "not as described")
2. Creator notified — 48 hours to respond / provide a fix
3. If creator provides a fix:
   → Buyer given 48 hours to test
   → If satisfied: dispute closed, no refund
   → If unsatisfied: full refund issued
4. If creator does not respond within 48 hours:
   → Full refund issued automatically
5. Creator with refund rate > 15% over 30 days: warning
   → Paid listing suspended if > 25%
```

---

## Enterprise billing

- **Base fee:** Negotiated annually, seat-based
- **Overage:** Seats above contract volume billed quarterly
- **Payment:** Wire transfer, ACH, BACS accepted (Net-30 / Net-60 with credit check)
- **Invoice features:** PO numbers, custom billing entity, VAT/GST registration, digital signatures

---

## Incentive design

| Mechanism | Description | Cost | Goal |
|---|---|---|---|
| Creator Grant Programme | Quarterly grants (£500–£2,000) for quality packages in underserved categories | £10,000/quarter | Seed catalog gaps |
| Verified Creator Badge | Shown on all packages; boosts search within relevance band. Requires identity verified, ≥ 3 packages, ≥ 100 installs, zero unresolved reports | Operational only | Quality signal |
| Milestone Notifications | 100, 500, 1k, 5k, 10k, 50k, 100k installs. Public Hall of Fame at > 10k | Zero | Recognition and motivation |
| Featured Collections | Curated lists on homepage. Selected on quality merit, never paid | Editorial time | Discovery for high-quality packages |
| Creator Referral | Referrer gets 3 months free Creator on each referred subscriber (30-day window) | Revenue deferral | Word-of-mouth acquisition |
| Open Source Donations | "Accept donations" button on packages > 10k monthly installs. 100% passes through | Zero | Allow community support of free creators |

---

## Unresolved questions

1. **Should the platform fee be flat 20% or sliding-scale by volume?** Flat 20% for v1 — revisit at scale.
2. **What is the prohibited content policy for paid packages?** Open — legal review required.
3. **How do we handle VAT/GST for digital goods sold to EU/UK buyers?** Platform collects and remits via Stripe Tax — open for confirmation.
4. **Should there be a free trial for paid packages?** 7-day refund window instead — aligns with existing policy, simpler.

---

*RFC-0007 · Monetisation & Payouts · Draft · May 2026*
