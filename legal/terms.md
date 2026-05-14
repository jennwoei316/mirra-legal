# Terms of Service — "ads upload" Marketing Operations App

**Effective date:** 2026-05-14
**Last updated:** 2026-05-14
**Operator:** Gaia Eats Sdn Bhd (trading as Mirra Bento)
**App name:** ads upload (Meta App ID `1647272119493183`)
**Governing law:** Malaysia

---

## 1. About these Terms

These Terms of Service ("Terms") govern access to and use of the internal
Meta App named "ads upload" (the "App"), operated by Gaia Eats Sdn Bhd, a
company incorporated in Malaysia and trading under the brand **Mirra
Bento**. The App is internal marketing-operations tooling — not a
consumer-facing product, not a public SaaS offering, and not available for
sign-up by third parties.

By using the App, an authorized user accepts these Terms. If you are not an
authorized user, you have no rights of access and must not attempt to use
the App.

---

## 2. What the App does

The App connects to Meta's Graph API and Webhooks under two permissions —
`pages_messaging` and `instagram_manage_messages` — to receive inbound
messages and ad-referral metadata from the Mirra Bento Facebook Page and
Mirra Bento Instagram Professional account. Specifically:

- Reads inbound message payloads on threads initiated via Click-to-Messenger
  and Click-to-IG-DM ads run by Mirra Bento.
- Extracts the `referral.ad_id` (the ID of the specific ad creative that
  produced the conversation).
- Writes the conversation record to an internal Google Sheets ledger and to
  a local JSONL store on company-owned macOS workstations.
- Forwards server-side conversion events to Meta Conversions API (CAPI)
  when an attributed conversation produces a Mirra Bento subscription
  purchase.

The App does **not**: send outbound messages to end users, auto-reply,
publish content on behalf of the Page, manage ad budgets, place ads, modify
user profiles, or interact with any account other than the Mirra Bento
Page and Instagram account it is installed on.

---

## 3. Who may use the App

Only Mirra Bento marketing operators and authorized Gaia Eats Sdn Bhd staff
("Authorized Users") may access the App. Authorized Users are individually
appointed by the Operator, currently Jenn Woei Loh (CEO). External agencies,
contractors, and AI agents may be granted scoped access only at the written
direction of the Operator.

Authorized Users must:

- Use the App only for legitimate Mirra Bento marketing-operations purposes.
- Treat all data flowing through the App as confidential and subject to the
  Privacy Policy.
- Not export, share, or republish data obtained through the App outside
  Mirra Bento / Gaia Eats systems.
- Comply with Meta Platform Terms, the Meta Developer Policies, the
  Malaysian Personal Data Protection Act 2010, and any other applicable law.

Account credentials may not be shared. Compromised credentials must be
reported to the Operator within 24 hours.

---

## 4. Acceptable use restrictions

Authorized Users must not, and must not assist a third party to:

- Use the App to send unsolicited messages, automated replies, marketing
  blasts, or any outbound content (the App is read-and-attribute only).
- Use the App to scrape, harvest, or compile profile data, friend lists, or
  any data beyond the messages users have explicitly sent to Mirra Bento.
- Resell, sublicense, or rebrand the App or any data obtained from it.
- Combine data obtained from the App with third-party data sets in ways
  that would identify individual users for purposes other than ad-to-order
  attribution.
- Reverse engineer, decompile, or attempt to extract the source of any
  hosted component beyond what is required to operate the App lawfully.
- Use the App's API access in any way prohibited by Meta Platform Terms,
  including data-export restrictions and rate limits.

Violation of this section is grounds for immediate revocation of access and,
where applicable, reporting to Meta and to Malaysian authorities.

---

## 5. Data handling

Data processed by the App is handled in accordance with the **Mirra Bento
Privacy Policy**, published alongside these Terms. Retention is 24 months
for conversation logs and hashed identifiers. Deletion requests from end
users are honored within 30 calendar days. See the Privacy Policy for full
detail.

---

## 6. Intellectual property

Gaia Eats Sdn Bhd owns the App, its source code, configuration, and all
derived data sets, subject only to (a) Meta's underlying ownership of
platform APIs and (b) end users' rights in their own personal data. The
Mirra Bento name, wordmark, and brand assets are trademarks of Gaia Eats
Sdn Bhd. Nothing in these Terms grants any license to use those marks
outside the scope of authorized use.

---

## 7. Service availability — no warranty

The App is provided "as is" and "as available" for internal use. We make no
warranty that it will be uninterrupted, error-free, or that it will capture
every inbound message or every conversion. Meta may change, deprecate, or
revoke API access at its discretion, and any such change is outside our
control.

To the maximum extent permitted by Malaysian law, all implied warranties of
merchantability, fitness for a particular purpose, and non-infringement are
disclaimed.

---

## 8. Limitation of liability

In no event will Gaia Eats Sdn Bhd, its directors, employees, or contractors
be liable to any Authorized User or third party for:

- Indirect, incidental, special, consequential, or punitive damages.
- Lost profits, lost revenue, lost data, or business interruption.
- Any claim exceeding the total fees paid by the Authorized User to Gaia
  Eats for use of the App in the 12 months preceding the claim (which, for
  internal staff at zero charge, is RM 0).

This limitation applies regardless of the legal theory under which the
claim is made and survives termination of these Terms.

---

## 9. Indemnity

An Authorized User who misuses the App in breach of these Terms agrees to
indemnify Gaia Eats Sdn Bhd against any claim, loss, fine, or expense
(including reasonable legal fees) arising from that misuse.

---

## 10. Termination

The Operator may revoke any Authorized User's access at any time, with or
without cause. On termination, the former Authorized User must immediately
cease using the App and destroy any local copies of data obtained through
it. Sections 4 (acceptable use), 6 (IP), 8 (limitation), 9 (indemnity), and
11 (governing law) survive termination.

Meta may terminate the App's platform access in accordance with Meta
Platform Terms. We will cooperate fully with any such action.

---

## 11. Governing law and forum

These Terms are governed by the laws of Malaysia. Any dispute arising under
or in connection with these Terms is subject to the exclusive jurisdiction
of the courts of Kuala Lumpur, Malaysia. Nothing in this section prevents
Gaia Eats from seeking injunctive relief in any competent court to protect
its intellectual property or confidential information.

---

## 12. Changes to these Terms

We may amend these Terms when our operations or applicable law changes.
Material changes will be communicated to Authorized Users by email at least
14 days before they take effect. Continued use of the App after the
effective date constitutes acceptance.

---

## 13. Contact

Questions about these Terms should be sent to:

**Gaia Eats Sdn Bhd (trading as Mirra Bento)**
Operator: Jenn Woei Loh
Email: **jenn@gaiafoodtech.com**
Selangor, Malaysia

---

*These Terms are written in plain English. If anything is unclear, email us
and we will explain.*
