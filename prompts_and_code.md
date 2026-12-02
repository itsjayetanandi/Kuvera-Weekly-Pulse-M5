# Prompts and code used in the workflow

## 1. Combine reviews (Code node)
```js
const rows = $input.all().map(i => i.json);
const dates = rows.map(r => r.date).sort();
const lines = rows.map(r =>
  `${r.review_id} | ${r.date} | ${r.rating}★ | ${String(r.review_text).replace(/\s+/g, ' ')}`
);
return [{ json: {
  review_count: rows.length,
  date_from: dates[0],
  date_to: dates[dates.length - 1],
  reviews_text: lines.join('\n')
}}];
```

## 2. Review intelligence (Basic LLM Chain + Structured Output Parser)

**System message**
```
You are a product analyst for Kuvera (an Indian mutual fund + US stocks investing app, now owned by CRED).
You analyse app reviews and return structured insights.
Rules:
- Use only the reviews you are given. Never invent facts.
- Quotes must be copied exactly from a review (you may shorten with "..."), with the review_id.
- Ignore one-word reviews like "good app" when choosing quotes.
```

**User message**
```
Below are {{ $json.review_count }} Google Play reviews from {{ $json.date_from }} to {{ $json.date_to }}.
Each line is: review_id | date | rating | review text.

Tasks:
1. Cluster ALL reviews into at most 5 themes. For each: short name, one-line description, number of reviews, average rating.
2. Pick the top 3 themes by how much they hurt users (volume x negativity).
3. Pick exactly 3 real user quotes, one per top theme.
4. Identify the ONE fee or charge users most often misunderstand or complain about. Name it, explain what users believe is happening, and list the review_ids that mention it.

REVIEWS:
{{ $json.reviews_text }}
```

**Output schema (JSON example)**
```json
{
  "themes": [{ "name": "", "description": "", "review_count": 0, "avg_rating": 0 }],
  "top_3_themes": ["", "", ""],
  "quotes": [{ "review_id": "", "rating": 0, "theme": "", "quote": "" }],
  "fee_issue": { "name": "", "what_users_think": "", "evidence_review_ids": [""] }
}
```

## 3. Weekly Pulse (Basic LLM Chain)
```
You are writing the internal Weekly Product Pulse for the Kuvera product team.
Use ONLY the review insights below (JSON). Do not add facts that are not in it.

INSIGHTS:
{{ JSON.stringify($json.output) }}

Write the pulse in this exact structure, maximum 250 words in total:

**Kuvera Weekly Product Pulse – {{ $now.toFormat('dd MMM yyyy') }}**
**Top themes:** the 3 top themes, one line each, with review count and average rating.
**What users are saying:** the 3 quotes, each in quotation marks with its review_id.
**Key observation:** 2 sentences on what is going wrong or trending.
**Action ideas:** exactly 3 numbered, specific actions for the product team.

Tone: crisp, factual, internal. No greetings or sign-off.
```

## 4. Fee Explainer (Basic LLM Chain, grounded in verified facts)
```
You are a Kuvera support content writer. Write a reusable customer explanation for a fee/charge that users are confused about.

FEE ISSUE FOUND IN REVIEWS:
{{ JSON.stringify($('Basic LLM Chain').item.json.output.fee_issue) }}

VERIFIED FACTS FROM OFFICIAL SOURCES (use ONLY these facts):
[S1] Kuvera Global Access disclosures — https://kuvera.in/global-access
- US stocks on Kuvera are offered by Spenny Fintech Pvt Ltd (IFSCA-registered broker in GIFT City), with Alpaca Securities as the US broker.
- Client money is routed through IFSC GIFT City under RBI's Liberalised Remittance Scheme (LRS), via authorised dealer banks and authorised payment service providers such as GlomoPay.
- Disclosed fees: account opening $0, annual maintenance $0, brokerage 0.25% per trade, outward wire / USD withdrawal $0, plus regulatory pass-through charges on sell orders.
- Currency risk: exchange-rate movements may reduce gains when converting back to rupees.
[S2] Kuvera blog — https://kuvera.in/blog/invest-in-us-stocks-how-to-buy-foreign-stocks-in-india/
- When money is sent abroad under LRS, the bank converts rupees to dollars and adds a forex spread, typically 0.5% to 1.5%.
[S3] RBI LRS FAQs — https://www.rbi.org.in/scripts/FAQView.aspx?Id=115
- Resident individuals can remit up to USD 2,50,000 per financial year under LRS for permitted transactions, including overseas investment.

Write the explanation in this exact format:

**Why the dollar rate on Kuvera US Stocks differs from the market rate**
- (maximum 6 bullet points in total)

**Sources:**
- 2 links, chosen from the source URLs above (prefer S1 and S3)

Last checked: 02 Dec 2026

Rules: neutral, facts-only tone. Plain language a first-time investor understands. Do not promise refunds, do not give investment advice, do not guess exact markup percentages beyond what the facts say. Do not invent any fact not listed above.
```

## 5. Prepare Output (Code node)
```js
const insights = $('Basic LLM Chain').first().json.output;
const clean = s => String(s).replace(/\*\*/g, '').replace(/^\* /gm, '• ');
const pulse = clean($('Weekly Pulse').first().json.text);
const fee = clean($('Fee Explainer').first().json.text);

const body = fee.split(/Sources:?/i)[0];
let bullets = body.split('\n').map(l => l.trim())
  .filter(l => /^[-*•]\s/.test(l)).map(l => l.replace(/^[-*•]\s*/, ''));
if (!bullets.length) bullets = body.split('\n').map(l => l.trim()).filter(Boolean).slice(1);
const links = [...new Set(fee.match(/https?:\/\/[^\s)\]]+/g) || [])];
const date = $now.toFormat('yyyy-MM-dd');

const doc_entry = [
  '━━━━━━━━━━━━━━━━━━━━━━━━━━━━',
  `date: ${date}`, '',
  'top_themes:', ...insights.top_3_themes.map(t => '• ' + t), '',
  'weekly_pulse:', pulse, '',
  `identified_fee_issue: ${insights.fee_issue.name}`, '',
  'explanation_bullets:', ...bullets.map(b => '• ' + b), '',
  'source_links:', ...links, '', ''
].join('\n');

const email_body = [
  'Hi team,', '',
  "Here is this week's product pulse and a reusable support snippet.", '',
  '━━ WEEKLY PRODUCT PULSE ━━', pulse, '',
  `━━ SUPPORT SNIPPET: ${insights.fee_issue.name} ━━`, fee
].join('\n');

return [{ json: {
  date, top_themes: insights.top_3_themes, weekly_pulse: pulse,
  identified_fee_issue: insights.fee_issue.name,
  explanation_bullets: bullets, source_links: links,
  fee_explainer_text: fee, doc_entry, email_body
}}];
```
