# Kuvera Weekly Pulse – M5

An n8n workflow that turns raw Kuvera app reviews into two outputs: an **internal weekly product pulse** and a **ready-to-use customer explanation** for the fee users misunderstand most. Before anything is saved or drafted, a human has to approve it.

*NextLeap Product Manager Fellowship · Milestone 5: RAGs & Context Engineering · Product: Kuvera (same as Milestone 4)*

**Demo video:** [add Google Drive link]

---

## What it does

```mermaid
flowchart TD
  A[Manual trigger] --> B[Google Drive: reviews CSV]
  B --> C[Extract CSV: 406 reviews]
  C --> D[Code: combine into one text]
  D --> E[LLM 1: themes, top 3, quotes, fee issue<br/>structured JSON]
  E --> F[LLM 2: Weekly Pulse ≤250 words]
  F --> G[LLM 3: Fee Explainer ≤6 bullets<br/>grounded in official sources]
  G --> H[Code: prepare record]
  H --> I{{Gmail: approval email<br/>Approve / Decline}}
  I --> J{If approved}
  J -- true --> K[Google Docs: append entry]
  K --> L[Gmail: create draft, not sent]
  J -- false --> M[Stop: nothing saved]
```

| Step | What happens |
|---|---|
| 1. Review intelligence | Gemini clusters 406 reviews into ≤5 themes, picks the top 3, extracts 3 real quotes (with review IDs) and identifies 1 fee/charge users are confused about. A structured output parser forces consistent JSON. |
| 2. Weekly pulse | A ≤250-word internal note: top themes, quotes, key observation, 3 action ideas. |
| 3. Fee explainer | ≤6 neutral, facts-only bullets, 2 official links and "Last checked". The model may only use the verified facts in its prompt. |
| 4. Approval gate | The workflow emails the approver and **pauses**. Nothing is written until they click **Approve**. |
| 5. Actions | Appends `{date, top_themes, weekly_pulse, identified_fee_issue, explanation_bullets, source_links}` to a Google Doc and creates a Gmail draft. Nothing is sent automatically. |

## Fee issue identified from the reviews

**USD–INR currency conversion spread on Kuvera US Stocks.** Users say the dollar rate is higher than the market rate when they deposit and lower when they withdraw, so they "lose money on both sides", and that Kuvera "is charging more" than other apps (reviews R001, R127, plus related wallet complaints R037, R081, R099, R245).

The official sources show the spread is applied by the bank or payment partner during the LRS remittance, not as a separate Kuvera fee line. Kuvera's disclosed fee schedule lists 0.25% brokerage and a $0 USD withdrawal fee. That gap between what users see and what is disclosed is the confusion the explainer addresses.

*Honest note:* only a handful of reviews mention the fee. Login problems and the post-CRED UI dominate. The brief asks for one recurring fee confusion, not the biggest theme, so the pulse reports the big themes and the explainer handles the fee.

## Where the approval (MCP-style gating) happens

At the **"Send message and wait for response"** Gmail node. It emails the pulse and the fee explainer to the approver with **Approve / Decline** buttons and pauses the run. An **If** node then lets only `approved = true` continue to the two tool actions: the Google Docs append and the Gmail draft. If the approver declines, nothing is written.

## How to run

1. Import `Kuvera Weekly Pulse – M5.json` into n8n (Cloud or self-hosted).
2. Connect credentials: **Google Drive**, **Google Docs**, **Gmail** (OAuth) and **Google Gemini** (API key from aistudio.google.com). Credentials are not included in the export.
3. Upload `kuvera_reviews_12wk.csv` to Drive and select it in the **Download file** node.
4. Create a Google Doc for the log and paste its URL into **Update a document**.
5. Set your email in the approval node (**To**) and in **Create a draft** (**To Email**).
6. Click **Execute workflow**, open the approval email, click **Approve**, then check the Doc and Gmail → Drafts.

## Repository contents

| Path | What it is |
|---|---|
| `Kuvera Weekly Pulse – M5.json` | Exported n8n workflow |
| `kuvera_reviews_12wk.csv` | 406 Google Play reviews, 8 Sep – 30 Nov 2026 (no usernames) |
| `weekly_pulse_2026-12-02.md` | Weekly pulse + fee explainer from a real run |
| `doc_log_entry.md` | The entry appended to the Google Doc |
| `email_draft.md` | The Gmail draft text |
| `prompts_and_code.md` | All prompts and Code-node scripts |
| `sources.md` | Source list (5 URLs) |
| `doc_log_entry_1.png` – `_3.png` | Screenshots of the appended Google Doc entry |
| `email_draft_1.png`, `email_draft_2.png` | Screenshots of the Gmail draft (not sent) |

## Design choices

- **Three separate LLM steps instead of one agent**, for controlled, predictable summarisation that is easy to debug.
- **System vs user prompt split**: the role and rules go in the system message, the task and data in the user message.
- **Structured output parser** so every later step can rely on the same JSON fields.
- **Grounded fee explainer**: verified official facts go into the prompt (the retrieval step), and the model is told not to add anything else.
- **Quotes verified against the CSV**: every quoted review ID was checked against the source data.
- **Human in the loop**: no write action happens without explicit approval, and the email is only drafted, never sent.

## Limitations

- LLM clustering varies slightly between runs (theme counts shift). Low temperature and pinned outputs help, but a production version would add evals.
- Reviews were collected once (12-week window). A production version would fetch them on a weekly schedule.
- Official facts are curated manually into the prompt. A production version would retrieve them from an indexed document store.
