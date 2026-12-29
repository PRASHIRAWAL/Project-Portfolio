# Parakh

Voice-first consumer protection and label compliance platform for Indian shoppers, built to verify product claims, online orders, and warranties against official Indian regulations in 13 languages.

Parakh (*"to test or assess"*) reads packaged-product labels, quick-commerce invoices, product listings, and warranty cards, compares what sellers promise against printed evidence and Indian regulatory rules, explains findings aloud with numbered source citations, and prepares structured, evidence-backed complaints with digitally signed evidence packs.

> **Advisory Disclaimer:** Parakh provides consumer information, not legal or medical advice. It never declares a product "illegal" or a brand "fraudulent"—every finding is phrased as a *potential concern to verify* alongside the printed evidence and cited regulation. Parakh does not automatically submit complaints to government portals.

---

## Application Preview

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./screenshots/01-landing.png" width="230" alt="Parakh landing screen" /><br />
      <sub>Landing screen introducing label, bill, and warranty checks across FSSAI, Legal Metrology, Consumer Protection Act 2019, and E-Commerce Rules in 13 languages.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/03-label-claim-check.png" width="230" alt="Product label claim analysis" /><br />
      <sub>Synthetic test pack (<i>TestCo Digestive Marie Biscuits</i>) flagging <i>&ldquo;NO ADDED SUGAR&rdquo;</i> as a potential concern after finding Liquid Glucose and Maltodextrin in the ingredients list.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/05-evidence-explanation-hindi.png" width="230" alt="Hindi evidence-backed explanation" /><br />
      <sub>Hindi evidence-backed explanation with 3 detail levels, read-aloud button, inline <code>[1][2]</code> rule citations, and expandable source passages.</sub>
    </td>
  </tr>
</table>

*All screenshots use synthetic demonstration profiles and sample products (e.g., TestCo, FreshFarm, Demo). No personal information or private customer bills are shown.*

---

## Problem Statement

Indian shoppers regularly encounter front-of-pack marketing claims (such as *"No Added Sugar"*, *"High Fibre"*, or *"100% Natural"*), complex quick-commerce checkout bills with layered fees, missing e-commerce disclosures, and dense English-only warranty terms. Although relevant laws exist—FSSAI regulations, Legal Metrology rules, the Consumer Protection Act 2019, E-Commerce Rules 2020, and CCPA Dark Patterns Guidelines 2023—they are difficult for everyday consumers, regional-language speakers, and senior citizens to apply to a product in hand. When a discrepancy occurs, shoppers also lack structured evidence, clear drafting assistance, and guidance on which authority handles the issue.

---

## Key Features

Parakh combines deterministic rule checks, exact arithmetic, retrieval-augmented generation (RAG), and multimodal AI inside a mobile-first Progressive Web App (PWA). One design principle governs the codebase: **anything that must be exact—prices, rule thresholds, dates, signatures, and security—is implemented in code, not delegated to an LLM.**

| Feature | Description |
|---|---|
| **Product Label & Claim Check** | Scans front and back pack photos to extract brand, MRP, net quantity, dates, claims, ingredients, and nutrition rows. Evaluates each claim against ingredient lexicons and FSSAI Schedule I limits, issuing one of five non-accusatory verdicts (*Supported*, *Qualified*, *Potential concern*, *Contradictory*, *Insufficient evidence*) plus expiry warnings. Uses Open Food Facts as a clearly labelled crowd-sourced barcode fallback when ingredients are missing. |
| **Online Order & Bill Check** | Parses bills/cart screenshots from Zepto, Swiggy Instamart, Blinkit, Amazon, and Flipkart. Uses pure Python arithmetic to flag charges above printed MRP, unexplained differences in the total, fee types with percentage shares, and checkout dark-pattern heuristics (drip pricing prompt, possible basket sneaking, false urgency). Supports cross-checking delivered item photos for missing, wrong, or near-expiry items. |
| **Check Before You Buy (Listing)** | Audits product-page screenshots against a 10-item checklist derived from the Consumer Protection (E-Commerce) Rules 2020 (`rules/listing_info.yaml`), reads listed price and MRP, flags above-MRP pricing, and computes price per 100 g. |
| **Warranty Check** | Compares headline warranty promises on cards/bills against printed exclusions, conditions, deadlines, and service terms, answering whether a described issue appears covered with Consumer Protection Act citations. |
| **Best Deal Comparison** | Deterministic price-comparison calculator across shopping apps using `data/deals/catalog.yaml`, factoring in delivery, handling, platform, and small-cart fees, card/cart offers, and trust signals (rating, returns, seller, warranty). |
| **Complaint Preparation & Evidence Pack** | Generates formal complaint letters via slot filling with code-enforced facts and signatures, tracks weighted complaint readiness, routes to the appropriate channel (`rules/routing.yaml`), and bundles photos, extracted text, and verdicts into an **Ed25519-signed** tamper-evident evidence pack. Users submit complaints themselves using guided step-by-step instructions (no fake portal filing). |
| **Saathi Voice Assistant** | Context-aware assistant with function-calling tools that queries only the signed-in profile's scans/orders, official regulatory passages, and an internal 32-section app guide (`data/app_guide/guide.md`). Includes fuzzy-matched fixed demo FAQ answers (`demo_faq.py`) for common questions across 5 languages. |
| **Senior Mode & Family Profiles** | Large-text, simplified interface with a prominent press-and-speak voice button, slower spoken replies, family helper links, and isolated multi-user profiles protected by optional 4-digit PINs (PBKDF2-SHA256, 200,000 rounds). |
| **Household Safety & Advisory Watch** | Flags allergens (11 types), dietary preferences/conditions (6 health conditions, vegetarian/eggetarian/vegan/Jain), and custom avoided ingredients on scanned packs. Includes a mechanism matching scans against curated recall entries (`data/advisories.yaml`, currently seeded with one labelled demo entry). |
| **Comply (Brands) & Insights** | Pre-print label review checking claims plus 13 mandatory label declarations (`rules/declarations.yaml`). Insights aggregates anonymized scan counts by brand and region once sufficient scans exist. |

---

## AI and Machine Learning

### Multimodal Reading and Offline OCR (PaddleOCR via RapidOCR)
Parakh supports two document-reading pipelines:
- **Primary Online Engine:** Uses **Google Gemini** (`gemini-3.5-flash-lite` by default, with configured fallbacks `gemini-3.1-flash-lite`, `gemini-3.6-flash`, and `gemini-3.8-flash`) via the `google-genai` SDK with strict Pydantic JSON-schema decoding to extract brand, MRP, net quantity, dates, claims, ingredients, nutrition tables, and bill lines. An Anthropic Claude provider (`anthropic`) is implemented behind the same abstraction (`llm.py`) but unused unless configured.
- **Offline Fallback Engine (`OFFLINE_FALLBACK=1`):** When API keys are absent, exhausted, or offline, `backend/app/offline.py` runs **RapidOCR (`rapidocr_onnxruntime==1.2.3`)**, which executes **PaddleOCR's PP-OCR models** locally on CPU via ONNX Runtime (DBNet text detection, angle classification, and CRNN recognition). Custom layout reconstruction groups scattered bounding boxes into reading-order lines using vertical centers and heights, followed by regex-based entity extraction for MRP, net quantity, 14-digit FSSAI license numbers, Indian and relative date formats (e.g., *"best before 9 months from packing"*), ingredients, and nutrient rows. Every offline result is labelled `engine: "basic"`.

### YOLO Object Detection Status
Model weight files (`package_detector_best.pt` and `yolo26n.pt`) exist in the source repository's `backend/model/` directory; however, **no Python module in `backend/app/` currently imports `ultralytics` or loads either file in the live pipeline.** Fine-tuned YOLO-based packaging layout detection (for cropping ingredient panels, nutrition tables, MRP blocks, FSSAI logos, and claim banners prior to OCR) is documented as **planned future work** rather than deployed runtime functionality.

### Natural Language Processing and Rule-Based Compliance Validation
- **Claim-Evidence Verification (`rules.py`, `rules/claims.yaml`):** Evaluates 20 structured claim rules covering whole-word, normalized ingredient-lexicon checks (e.g., *no added sugar*, *sugar free*, *no preservatives*, *gluten free*, *no palm oil*, *no maida*, *natural*) and numeric FSSAI Schedule I thresholds per 100 g / 100 ml (*high/source of protein*, *high/source of fibre*, *low sugar*, *low fat*, *fat free*, *trans fat free*, *low sodium*, *low calorie*). Protein thresholds assume an adult allowance of 46 g/day (ICMR-NIN 2020), because FSSAI Schedule I expresses protein requirements as a percentage of RDA rather than grams.
- **Safety Guardrail (`pipeline.merge_verdicts`):** AI reasoning handles claims without deterministic rules, but the model is never permitted to issue a more lenient verdict than a strong rule-engine hit.
- **Misleading Claim & Dark-Pattern Detection (`orders.py`):** Flags discrepancies between front-of-pack claims and printed evidence, plus deterministic order-level checks for checkout dark patterns referenced in the CCPA 2023 guidelines (drip-pricing prompt for checkout-only fees, possible basket sneaking, and false urgency).
- **Controlled & Fact-Preserving Generation (`action.py`, `llm.py`):** Generates claim explanations at three selectable depths (*one line*, *short*, *detailed*) with script-explicit prompts (e.g., specifying Devanagari for Hindi). Complaint generation uses code-constructed facts (`complaint_facts`), verifies retention of rupee amounts—including Indian numerals—and order IDs (`ensure_facts`), checks for layout/gendered-verb issues with a single retry (`letter_problems`), and appends user contact signatures in code (`action.sign`).

### BM25 Retrieval and Evidence-Backed RAG
Parakh implements lightweight, GPU-free **BM25Okapi** keyword retrieval (`rank-bm25==0.2.2`, `backend/app/rag.py`) with **no embeddings or vector database**:
- **Regulatory Corpus (`data/regs/chunks.jsonl`):** **195 passages** across **7 Indian regulatory sources**:
  1. FSS (Advertising and Claims) Regulations, 2018 — Compendium Version IV (`2022-12-14`)
  2. FSS (Labelling and Display) Regulations, 2020 — Compendium Version II (`2021-12-29`)
  3. Consumer Protection Act, 2019 — Gazette of India (`2019-08-09`)
  4. Legal Metrology (Packaged Commodities) Rules, 2011 — Maharashtra excerpts (`2025-01-29`)
  5. Legal Metrology Act, 2009 — Maharashtra excerpts (`2025-01-29`)
  6. Consumer Protection (E-Commerce) Rules, 2020 *(OCR transcription of supplied scan)*
  7. CCPA Guidelines for Prevention and Regulation of Dark Patterns, 2023 *(unofficial annotated copy; definitions quoted)*
- **App Guide Corpus (`data/app_guide/guide.md`):** **32 sections** indexed with the same BM25 retriever (`rag.search_guide`) so Saathi answers questions about Parakh itself instead of hallucinating features or privacy claims.
- **Grounded Citations:** Retrieved passage IDs are passed to generation and mapped to inline `[1]`, `[2]` citations displaying source title, agency, and version date.

### Complaint Generation and Routing
- **Weighted Readiness & Self-Submission:** Scores complaint completeness live (product photo, bill/invoice, purchase date/place, seller/platform name, linked evidence, rule citation, desired remedy, prior seller contact). Users edit missing fields inline and regenerate the letter (`POST /api/complaints/{id}/redraft`). An earlier mock sandbox submission endpoint (`POST /submit`) was removed in favor of honest step-by-step self-submission instructions (copy letter, copy English version, call `1915`, open official portal, mark as sent with optional ticket number and E-Commerce Rules Rule 6(4)(b) 48-hour acknowledgment / 1-month resolution tracking).
- **Routing (`rules/routing.yaml`):** Recommends escalation order across 5 channels (Seller/Platform Support, National Consumer Helpline `1915`, FSSAI Food Safety Connect, State Legal Metrology, District Consumer Commission) across 8 issue categories.

### Multilingual and Voice Functionality
- **13 Languages:** English (`en`), Hindi (`hi`), Marathi (`mr`), and Tamil (`ta`) are marked `tested: true` in `languages.py`; Bengali (`bn`), Telugu (`te`), Gujarati (`gu`), Urdu (`ur`), Kannada (`kn`), Odia (`or`), Malayalam (`ml`), Punjabi (`pa`), and Assamese (`as`) are supported as beta. UI translation modules exist for all 13 languages (`frontend/src/i18n.ts` and `frontend/src/locales/*.ts`), though newer non-English strings still require native-speaker review.
- **Voice Input (STT):** Browser Web Speech API by default, with fallback recording (16 kHz WAV with silence gate and speech-vs-noise check) transcribed by `gemini-3.5-flash-lite` via `/api/stt`.
- **Voice Output (TTS):** Device `speechSynthesis` by default, with server-side fallback via `gemini-3.8-flash-tts` (10 of 13 languages; excludes Urdu, Odia, and Assamese) or optional Sarvam AI (`bulbul:v2`) if `SARVAM_API_KEY` is configured.

### Implemented vs. Planned Functionality

| Area | Implemented Today | Planned Future Work |
|---|---|---|
| **Document Reading** | Gemini multimodal vision (schema-constrained JSON) + offline RapidOCR (PaddleOCR PP-OCR ONNX models) with regex entity extraction | Fine-tuned YOLO layout detector (`.pt` files exist but unused in code); PaddleOCR Indic-script recognizers |
| **Entity Extraction & NLP** | YAML rule base (20 claim rules), FSSAI Schedule I numeric checks, regex/lexicon matching, LLM reasoning with guardrails | Fine-tuned IndicBERT NER for multi-script/noisy labels |
| **Retrieval (RAG)** | BM25Okapi keyword search over 195 regulatory passages + 32 app-guide sections | Multilingual dense embeddings + BM25 hybrid retrieval with reranking |
| **Indian Language Voice** | Web Speech API, Gemini STT/TTS fallback (10/13 TTS languages), optional Sarvam AI integration | Self-hosted AI4Bharat IndicConformer, IndicTrans2, Indic Parler-TTS, Bhashini APIs |
| **Complaint Filing** | Formal letter drafting, readiness checklist, Ed25519 evidence pack, guided self-submission | Authorized NCH / e-Daakhil portal integrations |
| **On-Device Execution** | Server-side ONNX Runtime CPU fallback for offline OCR | Quantized on-device detection, OCR, and speech models |
| **Evaluation** | Automated backend `pytest` suite and `eval_claims.py` script | Hand-labelled Indian packaging claim benchmark (no measured accuracy reported yet) |

> **Honest Limitations:** No end-to-end model accuracy metrics are quoted because hand-labelling of the claim evaluation dataset is not yet complete. BM25 retrieval matches exact keywords and can miss synonymous phrasing. Part of the regulatory corpus relies on an OCR transcription (E-Commerce Rules 2020), an unofficial annotated copy (Dark Patterns Guidelines 2023), and state-published excerpts (Legal Metrology).

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19.2, React Router 7.18, TypeScript 6.0, Vite 8.3, oxlint 1.81, custom CSS design system (no UI framework), PWA Web Manifest & Share Target, Web Speech / MediaRecorder / Web Audio APIs |
| **Backend** | Python 3.13 (3.11+ supported), FastAPI 0.142, Uvicorn 0.54, Pydantic 2.13, HTTPX 0.28, PyYAML 6.0, `pypdf` 6.19, `python-dotenv`, `python-multipart` |
| **Database & Security** | SQLite (`parakh.db`), `PyNaCl` 1.6.2 (Ed25519 evidence signing), PBKDF2-SHA256 PIN hashing (200,000 rounds), HMAC-signed session tokens, per-profile data isolation |
| **AI & Offline OCR** | Google Gemini API via `google-genai` 2.28 (`gemini-3.5-flash-lite`, fallback models, `gemini-3.8-flash-tts`), `anthropic` 1.11 (switchable provider, unused without key), `rapidocr_onnxruntime` 1.2.3 (PaddleOCR PP-OCR ONNX models on CPU) |
| **Retrieval / RAG** | `rank-bm25` 0.2.2 (`BM25Okapi`) over 195 regulatory chunks (`data/regs/chunks.jsonl`) + 32 app-guide sections (`data/app_guide/guide.md`) |
| **External Data / Services** | Open Food Facts API (barcode fallback, crowd-sourced), Google Fonts, optional Sarvam AI TTS (`bulbul:v2`, unused without key) |
| **Testing & Tooling** | `pytest` 9.1 (automated backend tests), GitHub Actions CI, Cloudflare quick tunnel (`cloudflared`) for mobile demos |

---

## System Architecture and Workflow

```text
+-------------------------------------------------------------------------+
|  Frontend (React 19 + TypeScript + Vite PWA)                            |
|  13-language UI | Senior Mode | Share Target | Voice Input & Read-Aloud |
|  Pages: Landing, Home, Scan, Order, Listing, Deals, Complaint,          |
|         Evidence, Locker, Profiles, Settings, Comply, Insights          |
+------------------------------------+------------------------------------+
                                     | REST / JSON (HMAC session token)
                                     v
+-------------------------------------------------------------------------+
|  Backend (FastAPI - backend/app/)                                       |
|  - pipeline.py   Scan, order, listing, warranty, comply, complaint flow |
|  - rules.py      20 claim rules, FSSAI Schedule I limits, declarations  |
|  - orders.py     Fee classification, MRP/total math, dark-pattern flags |
|  - rag.py        BM25 index (195 law passages + 32 app-guide sections)  |
|  - action.py     Readiness score, facts/signature, routing, Ed25519     |
|  - assistant.py  Saathi tool-calling agent + demo_faq.py exact answers  |
|  - offline.py    RapidOCR (PP-OCR ONNX) + regex + 13-lang templates     |
|  - deals.py      Best Deal catalog price/fee comparison                 |
|  - voice.py      Gemini TTS / optional Sarvam AI TTS + audio caching    |
|  - profiles.py   Family profiles, PBKDF2 PIN hashing, helper links      |
+-----------+------------------------+-------------------------+----------+
            |                        |                         |
            v                        v                         v
+-----------------------+  +-------------------+  +-----------------------+
|  Local Data & Storage |  |  AI / OCR Engines |  |  External Services    |
|  - SQLite (parakh.db) |  |  - Gemini Vision, |  |  - Open Food Facts    |
|  - chunks.jsonl (195) |  |    Text, STT, TTS |  |    (barcode fallback) |
|  - guide.md (32)      |  |  - RapidOCR ONNX  |  |  - Sarvam AI TTS      |
|  - rules/*.yaml       |  |    (offline CPU)  |  |    (optional)         |
+-----------------------+  +-------------------+  +-----------------------+
```

**Seven-Stage Pipeline:**
1. **Capture** — Photo of a pack, warranty card, listing/order screenshot (including mobile Share Target), or spoken query.
2. **Read** — Gemini vision extracts structured JSON matching Pydantic schemas; offline mode uses RapidOCR (PP-OCR ONNX) + line grouping + regex parsing.
3. **Check** — Deterministic rule engine validates claims against ingredient lexicons and FSSAI Schedule I thresholds; pure Python audits bills, fees, MRP overcharges, and dark patterns.
4. **Retrieve** — BM25 keyword search pulls the most relevant passages from the 195-chunk regulatory corpus (and 32-section app guide for Saathi).
5. **Explain** — Generates concise, citation-backed explanations (`[1]`, `[2]`) at three detail levels in the user's chosen language; AI cannot downgrade strong rule hits.
6. **Act** — Builds fact-checked complaint letters, calculates readiness score, recommends official routing channels, and signs tamper-evident Ed25519 evidence packs.
7. **Speak** — Reads results aloud and supports hands-free voice navigation through Saathi and Senior Mode.

---

## Additional Application Screenshots

The remaining five existing captures from the repository are grouped below by workflow. Additional pages present in the codebase (*Check before you buy*, *Warranty*, *Best Deal*, *Comply*, *Insights*, *My Items*, and *Saathi* overlay) do not yet have pre-captured screenshots in the source repository.

<details>
<summary><strong>Dashboard, Family Profiles, and Senior Mode (3 screenshots)</strong></summary>
<br />
<table>
  <tr>
    <td align="center" width="33%">
      <img src="./screenshots/02-home-dashboard.png" width="220" alt="Home dashboard in English" /><br />
      <sub>Home dashboard with quick actions for product checks, online order checks, pre-buy listing checks, My Items, and voice mic.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/08-senior-mode-hindi.png" width="220" alt="Senior Mode in Hindi" /><br />
      <sub>Hindi Senior Mode dashboard with larger typography, simplified action cards, and a labelled press-and-speak voice button.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/07-family-profiles.png" width="220" alt="Family profiles switcher" /><br />
      <sub>Family profile picker isolating each member&rsquo;s scans, orders, and complaints, with optional PIN lock (shown on <i>Amma</i>).</sub>
    </td>
  </tr>
</table>
</details>

<details>
<summary><strong>Online Order Check and Complaint Readiness (2 screenshots)</strong></summary>
<br />
<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/04-order-check-hindi.png" width="240" alt="Online order check in Hindi" /><br />
      <sub>Hindi online order check flagging a ₹45.00 charge against ₹40.00 printed MRP and highlighting an unchecked delivery item (<i>FreshFarm Sunflower Oil 1 L</i>).</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/06-complaint-readiness-hindi.png" width="240" alt="Complaint readiness checklist in Hindi" /><br />
      <sub>Hindi complaint readiness score (90/100) showing weighted checks for photos, bill, purchase date, seller name, linked evidence, rule citation, remedy, and prior seller contact.</sub>
    </td>
  </tr>
</table>
</details>

---

## Team Attribution

Parakh is a collaborative student Natural Language Processing (NLP) project developed as an independent consumer-protection prototype (not affiliated with any government agency, FSSAI, or CCPA).

**Project Team:**
- Prashi Rawal
- Tanisha Sharma
- Aryan Racha
- Manan Chalal

**Faculty Guide:**
- Dr. Suja Jayachandran

Regulatory source texts referenced by the retrieval corpus include publications from FSSAI, the Ministry of Law and Justice (Gazette of India), Maharashtra Legal Metrology, the Department of Consumer Affairs (E-Commerce Rules 2020), and CCPA (Dark Patterns Guidelines 2023). Optional crowd-sourced product barcode lookups use Open Food Facts.

---

## Source Code Availability

This portfolio entry presents project documentation, verified technical details, and existing demonstration screenshots only. The source code, regulatory corpus files, model weights, evaluation scripts, and internal project documents remain in a private repository (`tanishasharma1827/nlpproj26`). Access and live demonstrations can be discussed upon request, subject to collaborator approval.
