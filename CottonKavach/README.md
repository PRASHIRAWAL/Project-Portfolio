# CottonKavach

**AI-assisted cotton disease detection and seasonal farming companion**

CottonKavach is a final-year research and engineering project developed at Vidyalankar Institute of Technology, Mumbai. It brings crop disease screening, agricultural guidance and farm management together in a mobile-first Progressive Web App (PWA), designed for cotton farmers in English, Marathi and Hindi.

The disease-screening and pest-risk modules are restricted to Maharashtra. Other supported farm management and advisory tools cover a broader range of cotton-growing regions in India.

## Application Preview

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./screenshots/02-dashboard-english.png" width="220" alt="Farmer dashboard" /><br />
      <sub>Farmer dashboard</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/06-scan-result-cottonnet.png" width="220" alt="CottonNet disease screening result" /><br />
      <sub>CottonNet disease screening</sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/10-kapas-sahayak.png" width="220" alt="Kapas Sahayak agricultural guidance" /><br />
      <sub>Kapas Sahayak assistant (search mode)</sub>
    </td>
  </tr>
</table>

## Problem Statement

Cotton farmers make time-sensitive decisions about crop health, pest pressure, spraying, weather, market prices and farm expenses. These tasks often require several separate tools, and AI-based disease predictions can be unreliable when field photographs differ from training data.

CottonKavach addresses these challenges by combining disease screening, guided symptom verification, source-grounded agricultural assistance and practical seasonal tools in a single multilingual application. Rather than treating AI predictions as definitive diagnoses, it communicates uncertainty and routes uncertain cases for expert review.

## Key Features

| Feature | Functionality |
|---|---|
| CottonNet disease screening | Custom CNN classifies four cotton diseases and a healthy-leaf category, with confidence calibration, alternative predictions and image-quality checks. |
| Guided symptom verification | Voice or text symptom checks provide a second opinion. Disagreement and uncertain cases are referred for expert review. |
| Kapas Sahayak | BM25-based retrieval and Gemini tool calling support agricultural Q&A using official guidance and farm-specific information, with retrieval-only fallback when the API is unavailable. |
| Multilingual voice support | English, Marathi and Hindi interfaces, voice navigation, dictation and read-aloud assistance. Browser-supported voice features depend on device capabilities. |
| Weather and pest monitoring | Weather forecasts, spray suitability windows, crop-stage guidance, pest-risk warnings and district-level outbreak visualization. |
| Market and farm planning | Cotton mandi prices, MSP comparison, yield estimation, selling assistance, farm diary and calendar. |
| Farmer support | Community Q&A, government scheme information, crop-damage reporting workflows and grievance drafting. |
| Expert review | Agricultural experts can review flagged cases and provide feedback for subsequent evaluation. |

All AI outputs and advisory information are decision-support tools. The application communicates uncertainty, prioritizes non-chemical practices and directs farmers to appropriate agricultural experts when needed.

## AI and Machine Learning

### CottonNet

CottonNet is a compact residual convolutional network trained from scratch in PyTorch. It uses Squeeze-and-Excitation blocks, image-quality screening, flip-averaged inference and calibrated confidence scores.

**Classification categories:** bacterial blight, leaf curl virus, Fusarium wilt, Verticillium wilt and healthy leaf.

| Evaluation | Reported result |
|---|---|
| Internal held-out test set (220 images) | 95.0% accuracy; macro-F1 0.948 |
| Held-out synthetic background families (210 masked test leaves) | 81.4% accuracy |
| Small, unvalidated external photo sample (17 images from modelled classes) | 8/17 correct (47%) |

These results describe the project team's recorded experiments, not independent field validation. The external sample is small, and the results highlight an important domain gap between the internal dataset and unfamiliar photographs. Region gating reflects the application's intended deployment scope; it does not establish real-world diagnostic accuracy.

The application combines photo-based predictions with structured symptom verification and expert referral to reduce the risk of overconfident responses.

### Explainable AI

Grad-CAM was used during model evaluation to investigate whether the network attends to disease-relevant regions; the results varied by class. Live Grad-CAM overlays are **not implemented** in the mobile application. The current app explains decisions through confidence scores, alternative predictions, quality-check feedback, matched symptoms and guidance citations.

### Retrieval-Augmented Generation and Tool Calling

Kapas Sahayak uses BM25 retrieval over official cotton IPM guidance and curated multilingual content. With the Gemini API configured, it can call tools to retrieve farm profiles, weather, pest-risk indicators, market prices, schemes, yield estimates and farm accounts.

The assistant cites retrieved guidance and farm information, restricts chemical advice, and returns relevant source passages directly if the language model is unavailable.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS, React Router, Leaflet, Web Speech API, PWA |
| Backend | Python, FastAPI, Uvicorn, Pydantic, SQLAlchemy |
| Database | SQLite; PostgreSQL supported through configuration |
| Computer vision | PyTorch, TorchVision, CottonNet, Grad-CAM (research evaluation) |
| Generative AI | BM25 retrieval, Google Gemini API, tool calling |
| External data | Open-Meteo, Agmarknet, OpenStreetMap, official agricultural guidance |
| Authentication | Session tokens, PIN-based login, optional SMS OTP |

## System Architecture and Workflow

```text
Farmer-facing PWA (English / Marathi / Hindi)
                  |
                  v
             FastAPI API
                  |
     +------------+-------------+----------------+
     |                          |                |
 CottonNet + symptom       Kapas Sahayak     Farm services
 verification              BM25 + Gemini     weather, market,
     |                          |            pest, diary, schemes
     v                          v                |
 Expert referral          Grounded guidance      |
 when uncertain                 |                |
     +--------------------------+----------------+
                                |
                       SQL database / data APIs
```

**Disease screening workflow**

1. The farmer captures or uploads a cotton leaf image.
2. Image-quality checks reject unclear or unsuitable inputs.
3. CottonNet returns a calibrated prediction and alternatives.
4. A symptom questionnaire can provide a second opinion.
5. The system reconciles the two results, recommends appropriate next steps and refers uncertain cases for expert review.

## Additional Application Screenshots

<details>
<summary><strong>Multilingual dashboards and onboarding</strong></summary>

<table>
  <tr>
    <td align="center" width="33%"><img src="./screenshots/01-landing.png" width="220" alt="Landing screen" /><br /><sub>Landing screen</sub></td>
    <td align="center" width="33%"><img src="./screenshots/03-dashboard-marathi.png" width="220" alt="Marathi dashboard" /><br /><sub>Marathi dashboard</sub></td>
    <td align="center" width="33%"><img src="./screenshots/04-dashboard-hindi.png" width="220" alt="Hindi dashboard" /><br /><sub>Hindi dashboard</sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>Disease screening, symptom verification and advice</strong></summary>

<table>
  <tr>
    <td align="center" width="50%"><img src="./screenshots/05-scan.png" width="240" alt="Leaf scan" /><br /><sub>Leaf scan</sub></td>
    <td align="center" width="50%"><img src="./screenshots/07-symptom-check.png" width="240" alt="Symptom questionnaire" /><br /><sub>Guided symptom check</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./screenshots/08-second-opinion.png" width="240" alt="Second opinion and expert referral" /><br /><sub>Second opinion and expert referral</sub></td>
    <td align="center"><img src="./screenshots/09-cure-advice.png" width="240" alt="Non-chemical guidance" /><br /><sub>Non-chemical IPM guidance</sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>Voice assistance and farm input safety</strong></summary>

<table>
  <tr>
    <td align="center" width="50%"><img src="./screenshots/11-weekly-bulletin.png" width="240" alt="Weekly voice bulletin" /><br /><sub>Weekly voice bulletin</sub></td>
    <td align="center" width="50%"><img src="./screenshots/12-label-check.png" width="240" alt="Agricultural input label check" /><br /><sub>Input label verification</sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>Weather and pest monitoring</strong></summary>

<table>
  <tr>
    <td align="center" width="33%"><img src="./screenshots/13-weather-spray.png" width="220" alt="Weather and spray suitability" /><br /><sub>Weather and spray windows</sub></td>
    <td align="center" width="33%"><img src="./screenshots/14-pest-watch.png" width="220" alt="Pest risk monitoring" /><br /><sub>Pest risk monitoring</sub></td>
    <td align="center" width="33%"><img src="./screenshots/15-pest-outbreak-map.png" width="220" alt="District-level pest outbreak map" /><br /><sub>District-level outbreak map</sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>Market intelligence, yield and farm management</strong></summary>

<table>
  <tr>
    <td align="center" width="50%"><img src="./screenshots/16-market-prices.png" width="240" alt="Mandi prices" /><br /><sub>Cotton mandi prices</sub></td>
    <td align="center" width="50%"><img src="./screenshots/17-yield-estimate.png" width="240" alt="Yield estimate" /><br /><sub>Yield estimation</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./screenshots/18-farm-diary.png" width="240" alt="Farm diary" /><br /><sub>Farm diary</sub></td>
    <td align="center"><img src="./screenshots/19-farm-calendar.png" width="240" alt="Farm calendar" /><br /><sub>Farm calendar</sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>Community, government schemes and farmer support</strong></summary>

<table>
  <tr>
    <td align="center" width="50%"><img src="./screenshots/20-community.png" width="240" alt="Farmer community" /><br /><sub>Farmer community</sub></td>
    <td align="center" width="50%"><img src="./screenshots/21-schemes.png" width="240" alt="Government schemes" /><br /><sub>Government schemes</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./screenshots/22-crop-damage-claim.png" width="240" alt="Crop damage report" /><br /><sub>Crop-damage reporting</sub></td>
    <td align="center"><img src="./screenshots/23-helplines-complaints.png" width="240" alt="Farmer support and complaint drafting" /><br /><sub>Farmer support and grievance drafting</sub></td>
  </tr>
</table>

</details>

## Team Attribution

**Department of Computer Engineering, Vidyalankar Institute of Technology, Mumbai**

- Tanisha Sharma
- Srishti Yadav
- Prashi Rawal
- Purvaj Gaonkar

**Faculty Guide:** Dr. Kavita Shirsat

The project uses cotton-leaf imagery from a public Mendeley Data collection and official agricultural and regulatory references, including the Government of India's IPM Package for Cotton, ICAR-CICR guidance, CIB&RC lists, Open-Meteo and Agmarknet.

## Source Code Availability

This portfolio contains project documentation and application screenshots. The original source code, model weights, datasets, evaluation scripts and research manuscripts remain private. Access or a live demonstration may be discussed upon request, subject to team approval.
