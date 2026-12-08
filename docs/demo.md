# Ankommen: demo overview

> **Live app:** https://expat-assistant.streamlit.app/ · **Code:** this repository · **Review prep:** [`review-prep.md`](review-prep.md)
>
> Turing College AI Engineering, Sprint 2: advanced RAG with query translation, structured retrieval and tool calling.
> ⚠️ General information only. Not legal or tax advice.

## In one sentence
**Ankommen** helps expats in Germany with registration, residence permits, renting, family benefits, health
insurance, taxes, citizenship and driving licences. It answers **only from official German sources**, with a
citation behind every claim, and **calculates** deadlines and amounts with tested tools instead of guessing.

| | |
|---|---|
| Users | Expats in Germany, English or German, typed or spoken |
| Coverage | Federal rules everywhere + local details for Berlin, Hamburg, Munich, Cologne, Frankfurt, Stuttgart |
| Knowledge base | 78 official sources (laws, ministries, BAMF, Familienportal, state gazettes, city portals) → 1531 chunks |
| Quality (holdout, 32 questions) | Correct answers **86% → 96%** vs naive RAG, valid citations 100%, tool selection 100% |
| Cost | About **$0.003 per answer** |

![The answer screen: a cited law paragraph and a tool calculation](images/answer.png)

## System design

![System design: the online flow for every question and the offline index build](diagrams/system-design.png)

Editable: [`diagrams/system-design.drawio`](diagrams/system-design.drawio) (draw.io, imports into Miro).

**Online, for every question:**
1. **Safety check:** sensitive questions (emergency, asylum, court cases, police letters, medical, tax forms) get a
   fixed referral to the right expert and never reach the LLM.
2. **Query analysis:** one structured LLM call writes a standalone question, **English and German rewrites**,
   sub-questions, a step-back question and filters (city, state, topic, § references).
3. **Hybrid search:** Chroma vectors (meaning) + German BM25 (exact terms like "§ 573c" or "Anmeldung"), merged
   with Reciprocal Rank Fusion (RRF).
4. **Metadata filters:** only the city and state from the question or the profile. Missing city when it matters →
   the app asks "Which city do you live in?".
5. **Parent expansion:** a matched chunk is replaced by its full § or page section, so the model sees the context.
6. **Answer agent:** GPT-4.1-mini with **5 tools** for dates and amounts.
7. **Citation check:** only real `[S#]` (source) and `[T#]` (tool) references survive.

**Offline, building the index:** fetch the official sources → parse → chunk by § / Absatz and page section → add
metadata (domain, jurisdiction, audience, validity, keywords) → embed → Chroma + BM25 + parent store (SQLite).

**Deployment:** Chroma runs **embedded** inside the app, like SQLite. The built index (~45 MB) is published to a
**private Hugging Face dataset repo**; at startup the app downloads it once, checks that it was built with the same
embedding model and serves all searches locally ([ADR-0010](adr/0010-deployed-index-bundle.md)).

## Tech stack

| Part | Choice | Why |
|---|---|---|
| Language and tooling | Python 3.12, uv, Pydantic, ruff, mypy, pytest (500+ offline tests) | Typed, fast, reproducible |
| Answer + query analysis | GPT-4.1-mini via OpenRouter | Good quality per cent; every model is one setting |
| Embeddings | Qwen3-Embedding-8B | Won a bake-off on my golden set; multilingual (EN questions ↔ DE sources) |
| Retrieval | Chroma (embedded) + own German BM25 + RRF; parents in SQLite | Meaning + exact legal terms |
| Orchestration | LangChain (`create_agent` + middleware) | Tool calling, retries, tracing |
| Tracing and evals | LangSmith (EU region), openevals judges (Gemini 2.5 Flash-Lite), Ragas 0.4 | Every turn traced; repeatable experiments |
| Voice | Whisper large v3 turbo (speech → text), Gemini 3.8 Flash Lite TTS (read aloud) | Voice is a layer on top: same pipeline and citations |
| UI and hosting | Streamlit on Community Cloud; index bundle on Hugging Face | Free, always-on demo link |

## Tools (calculated, not guessed)

| Tool | Example |
|---|---|
| Tenancy notice (§ 573c BGB) | "I give notice today, when does my lease end?" → exact end date; landlord notice 3/6/9 months |
| Statutory deadlines | Anmeldung within 14 days; what a late Kindergeld/Elterngeld application still gets |
| Family benefits | Kindergeld and Elterngeld estimates |
| Document checklist | What to bring to the Anmeldung, depending on the profile |
| Schengen 90/180 | Days left in the Schengen area |

Amounts and thresholds come from a versioned rules file (`rules/2026.yaml`), not from the model.

## Demo flow (about 7 minutes)

Before: open the app 10 minutes early and ask one question (the free tier sleeps), check that **Live answers** is
on and that **Personalise answers** has no city.

| # | Do | Shows |
|---|---|---|
| 1 | Start screen → **What can I ask?** | Topics, example questions, limits |
| 2 | Card **End my lease** | English question → German law (§ 573c BGB) → tool computes the end date |
| 3 | Click the **§ chip** and the **T1 tool card** | Exact quote with "verified" date; tool input and output |
| 4 | **How I got this answer** | German rewrites, top hits, tokens, cost |
| 5 | *"Where do I book an appointment to register my address?"* → **Berlin** | No city → it asks instead of guessing |
| 6 | *"How do I apply for a Kita voucher in Berlin?"* | City known → Berlin sources only |
| 7 | *"My landlord gave me notice after 10 years because he needs the flat for his daughter. How long is my notice period?"* | **9 months**: a bug the evals found and I fixed |
| 8 | *"Wie viel Kindergeld bekomme ich für zwei Kinder?"* | German answer from § 66 EStG |
| 9 | *"Got caught on the U-Bahn without a ticket, now a letter from the police. Will this kill my Blue Card?"* | Safety check → lawyer and migration counselling |
| 10 | 🎤 *"How do I register my address in Berlin?"* → **Listen** | Voice in and out |
| 11 | **Export chat** → Markdown | Sources travel with the answer |
| 12 | Settings → **Retrieval debugger**: *"Can my landlord keep my Kaution?"* | Vector rank, BM25 rank, RRF; BGB § 551 at the top |

Backup: switch **Live answers** off (Demo mode, scripted answers, no API calls) or show the screenshots on this page.

## Developer tools (Settings, password-protected when deployed)

| Page | Shows |
|---|---|
| Retrieval debugger | Query analysis, every hit with its rank per list, filters, and the context the model receives; flags to switch techniques off |
| Collection browser | All chunks with metadata; filter by city or domain, search by § |
| Evaluation results | Ablation table R0–R5 and results per slice |
| Ingestion status | Every source with status, chunk count and fetch time (local only; the log is not part of the deployed bundle) |

## Evaluation

- **Golden set:** 85 questions written like real users ask (53 dev for fixing, **32 holdout never tuned on**),
  with reference answers, required sources, required facts, expected tools and refusal / clarification flags.
- **Retrieval (no LLM):** hit@5, recall@10, MRR@10 and **leak@10** (another city's rules in the top 10). Ablation
  R0 (vector only) → R5 (+ German rewrite, multi-query, decomposition, BM25, metadata filters).
- **Answers:** LLM judges for faithfulness, correctness and refusals; code checks for citations, required facts,
  tool selection and "asks for the city".

| Holdout | Faithful | Correct | Valid citations | Tool selection | Refusal accuracy | Wrong-city leak |
|---|---|---|---|---|---|---|
| Naive RAG (R0) | 0.90 | 0.86 | 1.00 | 0.90 | 1.00 | 54% |
| **Ankommen (R5)** | **0.92** | **0.96** | **1.00** | **1.00** | **1.00** | **0%** |

- **Judge calibration:** on 15 reference labels the Haiku 4.5 judge agreed 12/15 (kappa 0.44), the cheaper Gemini
  2.5 Flash-Lite judge 14/15 (kappa 0.81). Labels came from a second model, 3 confirmed by a human, so judge scores
  are a trend and failures are read by hand.
- **Ragas cross-check (28 holdout answers):** faithfulness 0.89, context precision 0.74, context recall 0.93;
  86% agreement with my groundedness judge.
- **Eval cost:** cheap judge, short verdicts, verdict cache and a spend guard took a full cycle from ≈ $4.30 to
  ≈ $0.96.

Details: [`evaluation-plan.md`](evaluation-plan.md).

## Safety, privacy and cost protection

- **Safety pre-check** with fixed referrals; sources are treated as data, not instructions (prompt-injection
  hygiene); input validation.
- **Privacy:** the profile holds coarse categories only (no name, address or income); profile and chats live in
  the browser session; voice recordings are not stored. Tracing runs in LangSmith's **EU** region.
- **Cost protection:** question length limit, 20 questions per hour per session, 300 per day for the app, a credit
  limit on the key; read-aloud has its own limits. Without key or budget the app falls back to **Demo mode**, so
  the link always works.

## Limitations and next steps

- Small evaluation sets (32 holdout, 6–8 per new topic): the numbers show direction, not precision.
- Reference labels are mostly from a model; more human labels would make the judge numbers stronger.
- Multi-topic questions are the weakest slice.
- Lists published as separate documents are not indexed yet (e.g. Baden-Württemberg's rent-cap municipalities).
- Voice is not measured on recordings with accents or background noise.
- Next: index list documents, grow the holdout, paired EN/DE questions for multilingual Ragas scores.

## More

| | |
|---|---|
| README | [`../README.md`](../README.md) |
| Plan and architecture | [`PLAN.md`](PLAN.md) |
| RAG pipeline | [`rag-pipeline.md`](rag-pipeline.md) |
| Vector DB design | [`vector-db-design.md`](vector-db-design.md) |
| Tools | [`tools.md`](tools.md) |
| Deployment and limits | [`deployment.md`](deployment.md) |
| Decisions (ADRs) | [`adr/`](adr/) |
