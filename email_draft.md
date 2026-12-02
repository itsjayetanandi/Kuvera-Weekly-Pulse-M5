# Email draft (created by the workflow, not sent)

Created by the workflow's **Gmail → Create a draft** node after approval. It sits in Gmail → Drafts for a human to review and send.

**Subject:** Weekly Product Pulse + Customer Clarification — 2026-12-02

```
Hi team,

Here is this week's product pulse and a reusable support snippet.

━━ WEEKLY PRODUCT PULSE ━━
Kuvera Weekly Product Pulse – 02 Dec 2026

Top themes:
1. App Access & Technical Failures: 65 reviews, 1.2 average rating.
2. CRED Acquisition & UI Bloat: 55 reviews, 1.3 average rating.
3. US Stock Market Challenges: 20 reviews, 1.3 average rating.

What users are saying:
• "even after entering OTP , the continue and Enter button is disabled. how are we supposed to login ?" (R164)
• "CRED ruined the app. Took away helpful features and completely messed up the UI... This CRED takeover should be a case study in how to ruin a wonderful app." (R147)
• "When depositing money, the USD-INR rate is higher than the market rate, but when withdrawing, the rate is significantly lower... It feels like users lose money on both sides." (R001)

Key observation:
User sentiment has dropped sharply due to critical login failures and the removal of legacy features like family account views following the CRED merger. Additionally, the US stocks feature is driving distrust due to perceived high currency conversion spreads and deposit delays.

Action ideas:
1. Resolve the high-priority bug in the login flow where the "Continue" button remains disabled after valid OTP entry.
2. Re-evaluate the post-merger UI to restore missing legacy functionality, specifically the family account view, to reduce user friction.
3. Improve transparency regarding USD-INR exchange rate markups and investigate technical delays in the dollar wallet funding process.

━━ SUPPORT SNIPPET: Currency Conversion Spread ━━
Why the dollar rate on Kuvera US Stocks differs from the market rate

- When you invest in US stocks, your funds are sent abroad under the RBI's Liberalised Remittance Scheme (LRS).
- Your money is routed through IFSC GIFT City via authorized dealer banks and payment service providers such as GlomoPay.
- During this process, the bank converts your rupees into dollars and applies a forex spread, which typically ranges from 0.5% to 1.5%.
- This spread is added by the processing banks and is why the exchange rate used for your transaction may differ from the "mid-market" rate seen on news sites.
- Independent of conversion rates, exchange-rate movements can also affect your returns; if the rupee strengthens against the dollar, it may reduce your gains when converting funds back to INR.
- Under LRS, resident individuals can remit up to USD 2,50,000 per financial year for permitted transactions, including overseas investments.

Sources:
- https://kuvera.in/global-access
- https://www.rbi.org.in/scripts/FAQView.aspx?Id=115

Last checked: 02 Dec 2026
```

*Add a screenshot of the draft here: `outputs/email_draft.png`.*
