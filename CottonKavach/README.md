# CottonKavach

AI-assisted cotton disease detection and seasonal farming companion built for Indian cotton farmers in English, Marathi, and Hindi.

CottonKavach is a final-year undergraduate research and engineering project developed at the Department of Computer Engineering, Vidyalankar Institute of Technology, Mumbai. Initially scoped for Maharashtra (Vidarbha) for region-validated disease and pest models, most farm management, market, and advisory modules support cotton farmers across India.

> **Advisory Disclaimer:** Every AI output, price signal, and pest warning in CottonKavach is advisory. The application explicitly communicates uncertainty, cites official sources, and prioritizes farmer judgement and Krishi Vigyan Kendra (KVK) guidance before any chemical intervention.

---

## Problem Statement

Indian cotton farmers make time-sensitive decisions across an entire growing season—identifying leaf diseases, deciding when to spray, monitoring pest pressure, tracking expenses, navigating crop insurance claims, and timing mandi sales. Existing tools are often fragmented, English-only, reliant on black-box predictions without confidence calibration or regional validation, or prone to unsafe chemical recommendations. Furthermore, plant-disease classifiers trained on laboratory-style datasets frequently exploit background shortcuts and fail silently on unfamiliar field photographs.

## Proposed Solution

CottonKavach brings disease screening, guided symptom verification, source-grounded agricultural Q&A, weather-aware spraying advice, pest early warning, market intelligence, and record-keeping into a single mobile-first Progressive Web App (PWA) accessible in **English**, **Marathi**, and **Hindi** with built-in voice navigation and read-aloud support.

Key design principles enforced in the codebase:
- **Region gating:** Disease detection, pest risk warnings, and treatment guidance are restricted to Maharashtra, where the models and thresholds were validated (`regions.py`).
- **Two-opinion verification:** Photo-based classification is paired with a structured symptom-check questionnaire; anything short of a confident agreement is routed to a KVK expert review queue.
- **No unverified chemical prescriptions:** The assistant never names pesticides or doses. Gated cure guidance displays non-chemical IPM practices first and only unlocks CIB&RC-registered options when a condition is confirmed by dual agreement, a KVK expert, or a strong description match for non-photo pest/nutrient conditions.
- **Honest abstention:** Low-quality images and low-confidence predictions trigger a retake prompt with a specific reason rather than forcing a disease label.

---

## Key Features

### Disease Screening and Verification
- **CottonNet Leaf Scan:** Classifies five classes (*bacterial blight*, *leaf curl virus*, *Fusarium wilt*, *Verticillium wilt*, and *healthy leaf*) with calibrated confidence, top-3 alternatives, and a quality-gate / reject option.
- **Guided Symptom Check (Second Opinion):** Farmers describe symptoms via voice or text (or select visual categories) and answer adaptive yes/no follow-up questions covering 11 conditions from the Government of India IPM Package for Cotton—including conditions CottonNet does not model, such as grey/powdery mildew, Alternaria, root rot, sucking pests, and leaf reddening. Symptom extraction uses Gemini when configured, or a multilingual EN/MR/HI keyword fallback.
- **Photo + Description Reconciliation:** Combines CottonNet and symptom-check outputs into structured verdicts (*agree*, *partial*, *disagree*, *photo_blind*, *photo_only*, *symptoms_only*). Anything other than a confident agreement is flagged for KVK expert review.
- **KVK Expert Review Portal:** Web interface (`/expert`, access-code protected) where agricultural experts review pending cases with the leaf photo, farm profile, crop stage, model outputs, and farmer description, then submit answers and export labelled CSV datasets for future evaluation.
- **Gated Cure Advice:** Lists non-chemical IPM practices for every likely condition and checks CIB&RC *Major Uses of Pesticides* registrations against banned and restricted lists before showing any approved chemical or bio option.

### CottonNet Disease Classification Model
CottonNet is a custom, compact convolutional neural network trained from scratch (no ImageNet pre-training) in PyTorch:

| Property | Specification |
|---|---|
| Architecture | Residual network with Squeeze-and-Excitation (SE, reduction 8), SiLU, ResNet-D downsampling shortcuts, and linear stochastic depth (0 to 0.15) |
| Stage widths / depths | Stem (32, 48); 4 stages: widths `(48, 96, 192, 384)`, depths `(2, 3, 4, 2)` |
| Size and compute | 7.92 M parameters, 3.13 GMACs at `320 x 320` input |
| Dataset | 1,470 cotton-leaf images across 5 classes (audited and near-duplicate-filtered from a 6-class Mendeley Data collection; split into 1,028 train / 222 validation / 220 test with group-aware, leak-free splits) |
| Preprocessing and inference | EXIF orientation, resize/centre-crop to `320 x 320`, ImageNet normalization, 4-view flip averaging (original + horizontal, vertical, and combined flips), temperature calibration (`T = 0.375`) |
| Quality gate & reject option | Checks brightness, contrast, low-frequency structure, and HSV leaf-coloured pixel fraction; optional Mahalanobis feature-distance check; refuses unclear inputs and asks for a retake |
| Runtime | Runs on CPU without a GPU (median 82.5 ms forward pass and 425 ms full service call on an Intel Core i3-1305U laptop; 7.3 ms on RTX 4090 at batch size 1) |

**Evaluation Results (Internal Test Set, n = 220):**

| Metric | Value |
|---|---|
| Test accuracy | 95.0% (95% CI 92.0–97.8%) |
| Macro-F1 | 0.948 |
| Matthews Correlation Coefficient (MCC) | 0.937 |
| Validation accuracy / macro-F1 | 96.4% / 0.965 |

**Per-class Test Performance:**

| Class | Precision | Recall | F1 | Specificity |
|---|---|---|---|---|
| Bacterial blight | 1.000 | 0.946 | 0.972 | 1.000 |
| Curl virus | 0.894 | 0.967 | 0.929 | 0.956 |
| Fusarium wilt | 1.000 | 1.000 | 1.000 | 1.000 |
| Healthy leaf | 0.879 | 0.806 | 0.841 | 0.978 |
| Verticillium wilt | 1.000 | 1.000 | 1.000 | 1.000 |

**Shortcut & Domain-Gap Audit:**
- **Statistics-only baseline:** A random forest trained on 13 global image statistics (no image content) reached **86.4%** accuracy (macro-F1 0.847), confirming that photo style carries substantial class signal in the source collection.
- **Leaf-aware augmentation & held-out background swap:** Using GrabCut leaf masks and synthetic background replacement during training, accuracy on 210 masked test leaves was 93.3% (original), 88.6% (in-family backgrounds), and **81.4%** (95% CI 75.6–86.1%) on *held-out* background families never seen in training—showing background reliance was reduced but not eliminated.
- **Non-leaf reject test:** The quality gate and confidence threshold refused 8 of 10 synthetic non-leaf inputs (solid frames, noise, checkerboard, blobs) and answered 0% falsely rejected on internal test photos.
- **External photos (domain gap):** On 22 small, unvalidated author-collected external images (17 belonging to modelled classes plus 5 powdery mildew), CottonNet predicted 8 of 17 correctly (47%; Wilson 95% CI 26–69%), frequently confusing healthy, wilt, whole-plant, and powdery-mildew images with curl virus. In a semi-synthetic second-opinion benchmark combining these external photos with simulated farmer descriptions, combining photo + description caught 15/15 wrong photo predictions (routing them to an expert) and produced 0/23 unverified wrong answers without expert review.

### Explainable AI and Grad-CAM
Explainability in CottonKavach is addressed at two levels:

1. **Grad-CAM in Model Evaluation (Research Audit):** During the CottonNet research evaluation, Grad-CAM was run as a **pointing game** on test images to check whether the highest-activation pixel fell inside manually annotated lesion masks:

   | Class | Test images (`n`) | Hit rate | Chance | Lift over chance |
   |---|---|---|---|---|
   | Bacterial blight | 37 | 0.000 | 0.006 | 0.0 |
   | Curl virus | 60 | 0.433 | 0.152 | 2.9 |
   | Fusarium wilt | 46 | 0.848 | 0.161 | 5.3 |
   | Verticillium wilt | 40 | 0.125 | 0.029 | 4.3 |

   Evidence was mixed: lift exceeded chance for curl virus, Fusarium wilt, and Verticillium wilt, while bacterial blight scored zero due to very small lesions. Because of this honesty-first scope, **live Grad-CAM heatmap overlay is not yet displayed in the deployed mobile app** and remains planned future work.

2. **Decision-Level Explainability in the App:** Every prediction and advisory screen shows *why* an answer was given—calibrated confidence and top-3 probabilities, specific quality-gate failure reasons (*too dark*, *too bright*, *no structure*, *noise*, *no leaf*), inline source citations (`[S1]`, `[F1]`) on assistant answers, matched symptom checklists on symptom checks, official ICAR-CICR/NIPHM economic thresholds on pest warnings, and CIB&RC list status on label checks.

### RAG-Based Agricultural Assistance (Kapas Sahayak)
Kapas Sahayak is a tool-calling agricultural assistant answering in English, Marathi, and Hindi:
- **Retrieval (RAG):** Uses a lightweight, GPU-free **BM25 keyword search index** (with Devanagari-aware tokenization and English plural folding) over the Government of India *IPM Package for Cotton* (NCIPM / DPPQ&S / NIPHM, 2014) and CottonKavach's curated EN/MR/HI guidance corpus. Pesticide product and dose tables are intentionally excluded from the retrieval index.
- **Agentic Tool Calling:** Powered by the **Google Gemini API** (default `gemini-2.5-flash`) via direct HTTPS function calling. The agent can invoke 8 tools: `search_cotton_guidance`, `get_my_farm`, `get_weather_and_spray_times`, `get_pest_risk`, `get_cotton_prices`, `get_my_schemes`, `get_my_yield_estimate`, and `get_my_farm_accounts`.
- **Grounding & Safety Guardrails:** Every claim must cite a tool result using `[S1]` (guidance passage) or `[F1]` (farm data); hallucinated citation IDs are stripped automatically. System prompts enforce plain language, prohibit naming pesticides or doses, handle pesticide poisoning emergencies immediately (108 / 1800-116-117), and route unsure questions to the Kisan Call Centre (1800-180-1551) or local KVK.
- **Graceful Fallback:** When `GEMINI_API_KEY` is unavailable or fails, Kapas Sahayak falls back to *search mode*, returning the top matching official guidance passages directly.

### Multilingual and Voice Assistance
- **Three full UI languages:** All screens are localized across English (`en`), Marathi (`mr`), and Hindi (`hi`) via structured translation modules (`frontend/src/i18n/`), with automatic fallback to English for any missing key.
- **Voice navigation & dictation:** Uses the browser **Web Speech API** (`SpeechRecognition` / `webkitSpeechRecognition`) for hands-free navigation commands (e.g., opening Market, Scan, or Weather), dictating symptom descriptions, logging diary notes, asking Kapas Sahayak questions, and speaking written complaints. Unrecognized voice commands route automatically to Kapas Sahayak.
- **Read-aloud (TTS):** Uses `window.speechSynthesis` with sentence-by-sentence playback (avoiding browser truncation limits), stripping markdown and citation markers, with Hindi voice fallback on devices lacking a Marathi TTS voice.
- **Weekly Voice Bulletin:** Compiles a farm-specific weekly summary (crop stage tasks, 7-day rain/heat, spray days, pest risk, local price change, and calendar tasks) with zero AI key requirement, playable aloud and shareable via WhatsApp.

### Other Verified Functionalities
- **Crop Stage Guide:** Calculates days after sowing and current growth stage with weekly field tasks.
- **Weather & Spray Windows:** 7-day forecast, hour-by-hour spray suitability windows (rain, wind, gusts, temperature, daylight rules), alerts, and spray-safety checklist via Open-Meteo.
- **Pest Early Warning (Maharashtra):** Pink bollworm, whitefly, and jassid risk combining crop stage, weather, and farmer trap/field counts against ICAR-CICR / NIPHM economic threshold levels (ETL: 8 moths/trap/night for pink bollworm, 8/leaf for whitefly, 2/leaf for jassid).
- **Pest Outbreak Map (Maharashtra):** Interactive OpenStreetMap/Leaflet map showing privacy-preserving *district-level* aggregates of farms counting near or above action level over the past 14 days (never exposing individual farms or villages).
- **Mandi Prices, MSP & Alerts:** Live Agmarknet 2.0 cotton prices across 11 cotton-growing states, 90-day backfill and 6-hour sync schedule, trend chart, sell/hold signal, earnings calculator, price alerts, and Google News RSS cotton headlines cached hourly.
- **Yield Estimate & Selling Help:** Estimates seed-cotton yield (quintals/acre and farm total) from plant spacing, gaps, boll counts, and boll weight; compares nearby mandis against MSP, calculates storage break-even costs, and provides CCI/WDRA selling guidance.
- **Pesticide & Seed Label Check:** Checks spoken or typed active ingredients against CIB&RC registered, restricted, and banned lists (as of 2026) and flags unapproved HTBt / BG-III cotton seed packets with official verification guidance.
- **Farm Diary & Calendar:** Season cost/revenue tracking, profit per acre, voice notes, task scheduling with repeats, crop-stage milestones, and diary-linked calendar entries.
- **Farmer Community & Moderation:** District (*Near me*), state, and national Q&A posts with photo uploads, replies, useful marks, auto-hide after 3 reports, live new-post polling, and an access-code-protected moderator dashboard (`/moderate`).
- **Government Schemes, PMFBY Claims & Helplines:** Central and Maharashtra schemes ranked by relevance, 72-hour PMFBY crop-damage claim tracker with GPS- and time-stamped photo evidence packs, 17 verified emergency/agri helplines with tap-to-call/WhatsApp, and voice-to-written grievance drafting.
- **Notifications & Auth:** Unified in-app notification feed with optional browser/periodic background notifications; mobile + salted-hash 4-digit PIN login (with lockout after 5 wrong tries), optional SMS OTP (`console`, 2Factor.in, or Twilio Verify), and SHA-256-hashed session tokens guarding every farmer-scoped API endpoint.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite 8, Tailwind CSS 3.4, React Router 7, Leaflet 1.9 (OpenStreetMap), Web Speech API, PWA Web Manifest & Service Worker |
| Backend | Python 3.13, FastAPI 0.141, Uvicorn, Pydantic 2.9, SQLAlchemy 2.0, HTTPX, Pillow, NumPy, PyJWT, pypdf |
| Database | SQLite by default (configurable via `DATABASE_URL` for PostgreSQL) |
| Deep Learning | PyTorch 2.13 (CPU wheel for deployment), TorchVision 0.28 — custom CottonNet CNN |
| AI / RAG | BM25 retrieval index (`passages.json`), Google Gemini API (`gemini-2.5-flash` via REST function calling) |
| External Data Sources | Agmarknet 2.0 (mandi prices & MSP), Open-Meteo (weather), NIPHM/DPPQ&S Cotton IPM Package (2014), CIB&RC pesticide registration & ban lists, Google News RSS (cotton headlines) |
| SMS / Auth (optional) | Twilio Verify, 2Factor.in, console OTP mode, local salted-hash PIN, bearer session tokens |

---

## System Architecture and Workflow

```text
+-----------------------------------------------------------------------+
|  Frontend (React + Vite + Tailwind PWA)                               |
|  English / Marathi / Hindi UI | Voice Input & TTS | Leaflet Map       |
|  Lazy-loaded screens | Local session token | Camera & GPS capture     |
+----------------------------------+------------------------------------+
                                   | REST / JSON (Bearer token)
                                   v
+-----------------------------------------------------------------------+
|  Backend (FastAPI)                                                    |
|  - routes/     auth, farmer, scan, symptoms, cures, expert, weather,  |
|                pests, outbreaks, labels, diary, calendar, harvest,    |
|                community, claims, complaints, schemes, bulletin,      |
|                notifications, sahayak                                 |
|  - market/     Agmarknet sync job, prices, MSP, signal, alerts, news  |
|  - services/   CottonNet inference, second-opinion combiner,          |
|                region gating, IPM/CIB&RC cure & label checks,         |
|                yield/selling calculators, crop stage, pest risk,      |
|                Kapas Sahayak (BM25 + Gemini tool-calling agent)       |
|  - database/   SQLAlchemy ORM -> SQLite (or PostgreSQL via env)       |
+-----------+---------------------------+--------------------+----------+
            |                           |                    |
            v                           v                    v
+---------------------+   +------------------------+   +----------------+
|  ML & Knowledge     |   |  External APIs         |   |  Human Review  |
|  - final_cottonnet  |   |  - Open-Meteo Weather  |   |  - /expert     |
|    (PyTorch CPU)    |   |  - Agmarknet 2.0       |   |    KVK Portal  |
|  - BM25 index       |   |  - Google Gemini API   |   |  - /moderate   |
|  - CIB&RC JSON      |   |  - Google News RSS     |   |    Community   |
+---------------------+   +------------------------+   +----------------+
```

**Disease Screening Workflow:**
1. Farmer uploads or captures a cotton leaf photo (Maharashtra farms only).
2. The quality gate validates brightness, contrast, structure, and leaf colour before running CottonNet (4-view average + temperature calibration).
3. Unclear or low-confidence scans return *retake* with a specific reason; valid scans display the predicted class, confidence, top-3 alternatives, and non-chemical next steps.
4. Farmer optionally completes a voice/text symptom check; the app reconciles photo + description verdicts (*agree*, *partial*, *disagree*, *photo_blind*, etc.).
5. Non-chemical IPM guidance is shown immediately; CIB&RC-registered options unlock only when confirmed. Anything short of confident agreement routes to the KVK expert review portal.

---

## Project Screenshots

### Landing and Multilingual Dashboard

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/01-landing.png" width="240" alt="Landing screen" /><br />
      <sub>Landing screen introducing seasonal cotton support across English, Marathi, and Hindi.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/02-dashboard-english.png" width="240" alt="English dashboard" /><br />
      <sub>Updated English dashboard with weather, spray window, crop day, voice button, Kapas Sahayak, and weekly bulletin.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/03-dashboard-marathi.png" width="240" alt="Marathi dashboard" /><br />
      <sub>Fully localized Marathi dashboard with mandi price alert and voice navigation prompt.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/04-dashboard-hindi.png" width="240" alt="Hindi dashboard" /><br />
      <sub>Fully localized Hindi dashboard with identical seasonal tools and navigation.</sub>
    </td>
  </tr>
</table>

### Disease Detection, Second Opinion, and Cure Advice

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./screenshots/05-scan.png" width="220" alt="Crop scan screen" /><br />
      <sub>Leaf scan screen with camera/upload controls and photo-quality tips.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/06-scan-result-cottonnet.png" width="220" alt="CottonNet scan result" /><br />
      <sub>CottonNet result showing predicted disease, confidence bar, other possibilities, and safe next steps.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/07-symptom-check.png" width="220" alt="Symptom check question in Marathi" /><br />
      <sub>Guided yes/no symptom-check question in Marathi with extracted symptoms and read-aloud button.</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/08-second-opinion.png" width="240" alt="Photo and description second opinion" /><br />
      <sub>Combined photo and description verdict paired with the Ask a KVK Expert referral form (Marathi).</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/09-cure-advice.png" width="240" alt="Non-chemical IPM cure advice" /><br />
      <sub>Matched symptom checklist and non-chemical IPM guidance displayed prior to any chemical option (Marathi).</sub>
    </td>
  </tr>
</table>

### Assistant, Weekly Bulletin, and Input Safety

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./screenshots/10-kapas-sahayak.png" width="220" alt="Kapas Sahayak guidance search" /><br />
      <sub>Kapas Sahayak in search fallback mode returning official IPM guidance with numbered citation.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/11-weekly-bulletin.png" width="220" alt="Weekly voice bulletin" /><br />
      <sub>Personalized weekly bulletin with read-aloud playback and WhatsApp sharing.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/12-label-check.png" width="220" alt="Pesticide label check" /><br />
      <sub>Label check flagging restricted (Monocrotophos) and banned (Phorate) chemicals against CIB&amp;RC lists.</sub>
    </td>
  </tr>
</table>

### Weather, Pest Watch, and Outbreak Map

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./screenshots/13-weather-spray.png" width="220" alt="Weather and spray advice" /><br />
      <sub>Current conditions, 7-day warning status, and recommended pesticide spray windows.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/14-pest-watch.png" width="220" alt="Pest watch screen" /><br />
      <sub>Pest risk card explaining pink bollworm status using crop stage and trap count vs. economic threshold.</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/15-pest-outbreak-map.png" width="220" alt="Pest outbreak map" /><br />
      <sub>Privacy-preserving district-level pest outbreak map built with Leaflet and OpenStreetMap.</sub>
    </td>
  </tr>
</table>

### Market, Harvest, and Farm Management

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/16-market-prices.png" width="240" alt="Cotton mandi prices" /><br />
      <sub>Live Agmarknet cotton prices compared with MSP alongside a quantity earnings calculator.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/17-yield-estimate.png" width="240" alt="Yield estimate" /><br />
      <sub>Boll-count seed-cotton yield estimator showing per-acre and total farm projections.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/18-farm-diary.png" width="240" alt="Farm diary and profit" /><br />
      <sub>Season farm diary summarizing expenses, earnings, profit per acre, and category breakdown.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/19-farm-calendar.png" width="240" alt="Farm calendar" /><br />
      <sub>Monthly farm calendar combining scheduled tasks, crop-stage milestones, and diary entries.</sub>
    </td>
  </tr>
</table>

### Community, Schemes, and Farmer Support

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/20-community.png" width="240" alt="Farmer community" /><br />
      <sub>District, state, and national farmer Q&amp;A feed with advisory notice and topic filters.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/21-schemes.png" width="240" alt="Government schemes" /><br />
      <sub>Government schemes ranked by seasonal relevance, highlighting PMFBY 72-hour damage reporting.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/22-crop-damage-claim.png" width="240" alt="Crop damage claim report" /><br />
      <sub>PMFBY crop-damage reporting workflow for creating time- and GPS-stamped photo evidence packs.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/23-helplines-complaints.png" width="240" alt="Helplines and complaints" /><br />
      <sub>Emergency/agri helplines and voice-to-text complaint drafting with photo proof support.</sub>
    </td>
  </tr>
</table>

---

## Team Attribution

CottonKavach is a collaborative final-year project from the **Department of Computer Engineering, Vidyalankar Institute of Technology, Mumbai**.

**Project Team:**
- Tanisha Sharma
- Srishti Yadav
- Prashi Rawal
- Purvaj Gaonkar

**Faculty Guide:**
- Dr. Kavita Shirsat

Dataset imagery used to train and audit CottonNet originates from the public cotton-leaf image collection on Mendeley Data. Official agronomic and regulatory references include the NCIPM / DPPQ&S / NIPHM *IPM Package for Cotton* (2014), CIB&RC pesticide registration and ban lists, ICAR-CICR thresholds, Open-Meteo, and Agmarknet 2.0.

---

## Source Code Availability

This portfolio entry presents project documentation, verified technical details, and application screenshots only. The full source code, trained model weights, datasets, evaluation scripts, and research manuscripts remain in a private repository. Access and live demonstrations can be discussed upon request, subject to collaborator approval.
