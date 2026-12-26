# Privacy Policy — Mirra Bento Marketing Operations App

**Effective date:** 2026-05-14
**Last updated:** 2026-12-26 (names our service providers, the Pinxin Vegan brand and the reading of ad results)
**Operator:** Gaia Eats Sdn Bhd (trading as Mirra Bento), Selangor, Malaysia
**App name:** ads upload (Meta App ID `1647272119493183`)
**Contact for privacy requests:** jenn@gaiafoodtech.com

---

## 1. Who we are

Gaia Eats Sdn Bhd ("Gaia Eats", "we", "us") operates **Mirra Bento**, a Malaysian
plant-based meal subscription service, and **Pinxin Vegan**, a vegan food brand
that sells in Malaysia and Singapore. This privacy policy explains how our
internal marketing-operations Meta App (display name "ads upload") collects,
uses, stores, and disposes of data that flows through the Meta Platform when
prospective and existing Mirra Bento customers interact with our
Click-to-Messenger and Click-to-Instagram-DM advertisements.

The App is **internal tooling** for the marketing team of Gaia Eats. It is not a
consumer-facing product. End users (the people whose data the App processes)
are members of the public who choose to message Mirra Bento on Facebook
Messenger or Instagram Direct after clicking one of our paid advertisements.

This policy is published to satisfy Meta Platform Terms, the Meta Developer
Policies, the Malaysian Personal Data Protection Act 2010 (PDPA), and the
expectations of users who land in a conversation with Mirra Bento.

---

## 2. What data we collect through Meta Platform APIs

When you click a Mirra Bento Click-to-Messenger or Click-to-IG-DM ad and
send us a message, the App receives the following from Meta Platform APIs
(via the `pages_messaging` and `instagram_manage_messages` permissions):

| Data field | Source | Purpose |
|---|---|---|
| **Page-scoped User ID (PSID) / Instagram-scoped User ID (IGSID)** | Messenger / IG Messaging webhook | Conversation threading only — never resolved to a real-world identity |
| **Message text content** | Inbound message payload | To read the user's question and route a human reply via Meta Business Suite |
| **`referral.ad_id`** (the ad creative ID attached to the inbound conversation) | Click-to-Messenger / Click-to-IG-DM referral object | The single most important field — used to attribute the conversation back to the ad creative that produced it |
| **`referral.source` / `referral.type`** | Same referral object | Distinguishes ads vs organic vs m.me link |
| **Conversation timestamp** | Webhook envelope | Time-window matching to subsequent purchase |
| **Phone number (only if the user voluntarily provides it in conversation)** | Free-text message body | SHA-256 hashed before storage; used for Meta Conversions API (CAPI) matching when the same user later places an order |

**Ad results.** The App also reads the results of our own ad accounts, including
Pinxin Vegan, through the Meta Marketing API (`ads_read` and `ads_management`
permissions): spend, impressions, clicks, number of conversations and number of
purchases per ad, and the text, picture and settings of our own ads. These are
totals per ad. They do not name any person.

We **do not** collect: profile photos, friends lists, email addresses other
than what a user voluntarily types into the chat, location data, payment
data, or any data from accounts other than the Facebook Pages, Instagram
Professional accounts and ad accounts of our own brands.

We **do not** read messages on threads that were not initiated by clicking a
Mirra Bento ad, beyond the minimum necessary for human operators to reply.

---

## 3. Why we collect it (lawful basis & purpose limitation)

We process this data for one purpose: **ad-to-order attribution and
conversion measurement for our own marketing campaigns.** Specifically:

1. **ROAS attribution** — When a user who DM'd us via an ad later completes a
   subscription purchase on `mirra.eats` (Shopify) or via WhatsApp, we link
   the order back to the originating ad creative using the captured
   `referral.ad_id` and (optionally) the hashed phone number.

2. **Meta Conversions API (CAPI) reporting** — We send server-side conversion
   events to Meta CAPI with the hashed phone number as the matching key, so
   Meta's algorithm can optimize delivery and our reporting reflects DM-
   originated purchases that the browser pixel would otherwise miss.

3. **Internal performance review** — Aggregated, non-identifying counts (e.g.
   "Ad X drove 42 DMs and 6 purchases this week") feed into our internal
   marketing dashboards.

4. **Managing our own ads** — We use the ad results to create ads, to change
   budgets and to pause ads in our own ad accounts.

Lawful bases under PDPA: legitimate interest (running our own advertising)
and, where phone numbers are voluntarily provided in conversation, the user's
implicit consent to be contacted/served by Mirra Bento.

We do not sell data. We do not use the data for advertising third-party
products. We do not build look-alike audiences from this data outside of
Meta's own optimization within our ad account.

---

## 4. How we store the data

| Storage location | Contents | Encryption | Access |
|---|---|---|---|
| **Google Sheets (Google Workspace)** via WAHA workflow processor | Conversation logs, `referral.ad_id`, timestamps, hashed phone | At rest: Google-managed encryption. In transit: HTTPS. | Restricted to two named Mirra/Gaia staff with Google Workspace 2FA. |
| **JSONL ledger** at `~/.openclaw/production/capi/logs/` on company-owned macOS workstations | Server-side CAPI event payloads, hashed phone, ad_id, timestamps | At rest: macOS FileVault full-disk encryption. In transit: HTTPS. | Restricted to authorized Mirra/Gaia staff with macOS account password. |
| **Meta Conversions API** | We push events to Meta; this interface returns no personal data to us | Meta-managed | Meta's CAPI endpoint only |
| **n8n workflow processor** (self-hosted) | Transient routing of webhook → Sheets/JSONL | In transit: HTTPS. No long-term storage in n8n itself. | Restricted to the marketing operator. |

Phone numbers are **SHA-256 hashed at the earliest possible point in the
pipeline** (immediately on receipt, before being written to any persistent
store). The raw phone number is never stored. We retain only the hash.

---

## 5. How long we keep it (retention)

| Data class | Retention |
|---|---|
| Conversation logs + `referral.ad_id` | **24 months** from message timestamp, then deleted |
| Hashed phone numbers used for CAPI | **24 months** from creation, then deleted |
| Aggregated, non-identifying performance metrics | Indefinite (no PII) |

After 24 months, records are purged from Google Sheets and the JSONL ledger
on a quarterly cleanup run. Deletion is irreversible.

---

## 6. Third parties we share with

We share only what is technically necessary, only with the following parties:

| Third party | What they receive | Purpose |
|---|---|---|
| **Meta Platforms, Inc. (Conversions API)** | Hashed phone, `ad_id`, event timestamp, event name | Server-side conversion measurement and ad optimization for our own ad account |
| **Google LLC (Google Workspace / Sheets)** | Conversation logs as described above | Data store under our paid Workspace contract |
| **n8n GmbH (self-hosted workflow software)** | Transient webhook payloads | In-flight routing only — n8n does not retain |
| **DigitalOcean, LLC (server hosting)** | The data that passes through our own n8n server, which runs on a server we rent from them | Hosting of our server |
| **Anthropic, PBC (Claude)** | Ad results, ad texts and pictures; where a sale must be matched to an ad, the order and conversation records needed for that | AI assistant used by our team to read results, prepare ads and check that sales are counted correctly |
| **OpenAI (ChatGPT / Codex)** | The same as for Anthropic | AI assistant used by our team for the same work |

We do **not** share data with advertisers other than ourselves, data
brokers, analytics aggregators, AI training providers, or marketing
agencies. The providers named above run their services in several countries,
so data may be processed outside Malaysia, under their respective data
protection agreements.

---

## 7. Your rights

If you have messaged the Facebook Page or Instagram account of one of our brands after
clicking one of our ads and you would like to:

- **Know what we have** about your conversation
- **Delete** all records associated with your messages
- **Correct** anything we have on you
- **Withdraw consent** for future processing

email **jenn@gaiafoodtech.com** with the subject line "Privacy request" and
the Facebook / Instagram handle you messaged us from. We will respond within
30 calendar days. There is no charge for the first request in any 12-month
period.

You may also revoke the App's access to your Meta data at any time at:
**Facebook → Settings & privacy → Settings → Apps and Websites** or
**Instagram → Settings → Apps and Websites**.

---

## 8. Children

Mirra Bento is marketed exclusively to adults (urban professional women aged
25-45). We do not knowingly process the data of anyone under 18. If we learn
that a record relates to a minor, we will delete it promptly.

---

## 9. Security incidents

In the event of a security incident affecting personal data we hold, we will:
(a) contain the incident within 24 hours of discovery, (b) notify affected
users by email or DM within 72 hours where contact is feasible, (c) notify
the Malaysian Personal Data Protection Commissioner where the law requires,
and (d) publish a remediation summary at the contact email above.

---

## 10. Changes to this policy

We will revise this policy when our data practices change. Material changes
will be posted at the URL where this policy is hosted at least 30 days
before they take effect, with the new effective date at the top.

---

## 11. Contact

**Gaia Eats Sdn Bhd (trading as Mirra Bento)**
Selangor, Malaysia
Privacy contact: **jenn@gaiafoodtech.com**
Operator: Jenn Woei Loh

---

*This policy is published in plain English to be readable by the people whose
data we process. If anything here is unclear, please email us — we will
explain in plain language.*
