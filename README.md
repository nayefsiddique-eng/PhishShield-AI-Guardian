<p align="center">
  <img src="assets/branding/banner.svg" alt="PHISHSHIELD AI — BROWSER &amp; URL THREAT DEFENSE" width="100%"/>
</p>

<p align="center">
  <a href="#problem-statement">Problem</a> ·
  <a href="#proposed-solution">Solution</a> ·
  <a href="#core-capabilities">Capabilities</a> ·
  <a href="#system-architecture">Architecture</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#testing--evaluation">Testing</a> ·
  <a href="#security-considerations">Security</a>
</p>

---

**PHISHSHIELD AI** — Origin-only Manifest V3 browser defense & 3-layer phishing detection API.

## Working Product Showcase

<p align="center">
  <img src="assets/demos/demo.gif" alt="PHISHSHIELD AI Live Demonstration" width="92%"/>
</p>

| Extension Popup | Mobile |
| :---: | :---: |
| ![Extension Popup](assets/screenshots/extension-popup.png) | ![Mobile](assets/screenshots/mobile.png) |

| Overview |
| :---: |
| ![Overview](assets/screenshots/overview.png) |

---

## Problem Statement

Cloud URL scanners often leak sensitive query tokens and browsing paths to external backends, while static blocklists miss newly registered lookalike domains.

## Proposed Solution

PhishShield keeps URL paths, queries, and userinfo inside the Chrome Manifest V3 extension, submitting only the page origin to a 3-layer FastAPI service (200-tree Random Forest, typosquatting/entropy heuristics, and WHOIS domain age).

---

## Core Capabilities

- Privacy-preserving origin-only API submission (paths and query strings remain local)
- 15 engineered lexical and Shannon-entropy features evaluated by a 200-tree Random Forest
- Levenshtein typosquatting detection against top brands and high-abuse TLD checks
- Verified via pytest API tests, Node service-worker tests, and Playwright Chromium harness

---

## System Architecture Overview

<p align="center">
  <img src="docs/architecture/system-architecture.svg" alt="PhishShield-AI-Guardian System Architecture" width="100%"/>
</p>

---

## Architecture & Multi-Layer Defense

```mermaid
flowchart TB
    subgraph Browser["Chrome Extension (Manifest V3)"]
        DOM[content.js - DOM Mutation Observer]
        Pop[popup.js - Risk Score Ring UI]
    end

    subgraph Backend["FastAPI Backend (Railway Deployed)"]
        API[server.py - /predict Endpoint]
        
        subgraph Layer1["Layer 1: Random Forest ML (200 Trees)"]
            ML[15 Engineered Lexical Features]
        end

        subgraph Layer2["Layer 2: Heuristic & Typosquatting"]
            Lev[Levenshtein Distance vs Top Brands]
            TLD[Suspicious TLD & Obfuscation Inspection]
        end

        subgraph Layer3["Layer 3: WHOIS Domain Intelligence"]
            Age[Domain Registration Age Check]
        end
    end

    DOM --> API
    Pop --> API
    API --> Layer1 & Layer2 & Layer3
```

---

## 15 Engineered URL Features

| # | Feature Name | Description / Risk Indicator |
|---|---|---|
| 1 | `url_length` | Total character count (phishing URLs tend to be unusually long) |
| 2 | `domain_length` | Length of hostname portion |
| 3 | `is_typosquat` | Levenshtein distance check against top 100 brands (e.g., `paypa1.com`) |
| 4 | `dot_count` | Deep subdomain nesting indicator |
| 5 | `hyphen_count` | Hyphen-separated brand spoofing (e.g., `pay-pal-secure.com`) |
| 6 | `at_symbol` | Presence of `@` symbol in URL redirect |
| 7 | `double_slash` | Path-based redirect obfuscation |
| 8 | `https_count` | Fake HTTPS strings in URL path |
| 9 | `is_ip_address` | Raw IP address instead of registered domain |
| 10 | `domain_entropy` | Shannon entropy indicating randomly generated domain strings |
| 11 | `keyword_in_url` | High-risk terms (`login`, `verify`, `secure`, `update`, `banking`) |
| 12 | `suspicious_tld` | High-abuse TLDs (`.xyz`, `.top`, `.click`, `.site`) |
| 13 | `path_length` | Length of URL path string |
| 14 | `path_depth` | Deep path directory nesting |
| 15 | `digit_sequence` | Consecutive digit sequences in hostname |

---

## Quickstart & Setup

### 1. Installation & Training

```bash
# Clone repository
git clone https://github.com/nayefsiddique-eng/PhishShield-AI-Guardian.git
cd PhishShield-AI-Guardian

# Install Python dependencies
pip install -r requirements.txt

# (Optional) Retrain Random Forest model on 10,000 PhishTank/Tranco samples
python train_model.py
```
*Note: Pre-trained `.pkl` model weights are committed to the repository for instant cold-start.*

### 2. Run Local Backend Server

```bash
uvicorn server:app --reload --port 8000
```
*API docs available at `http://127.0.0.1:8000/docs`.*

### 3. Load Chrome Extension

1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** in the top right.
3. Click **Load unpacked** and select the repository root directory.

---

## API Reference

| Endpoint | Method | Description |
|---|---|---|
| `/` | `GET` | API info and version |
| `/health` | `GET` | Health check endpoint (`{"status": "ok"}`) |
| `/predict` | `POST` | Scores a URL across all 3 defense layers |

### Example Request Body:
```json
{
  "url": "http://paypa1-secure-login.xyz"
}
```

### Example Response:
```json
{
  "status": "DANGER",
  "score": 100,
  "ml_score": 97,
  "heuristic_bonus": 25,
  "flags": [
    "Suspicious TLD: .xyz",
    "Suspicious keyword: secure",
    "Typosquatting detected: paypa1.com"
  ],
  "domain": "paypa1-secure-login.xyz"
}
```

---

## Repository Structure

```
PhishShield-AI-Guardian/
├── manifest.json            # Chrome Manifest V3 configuration
├── content.js               # In-page DOM scanner & MutationObserver
├── background.js            # Extension service worker
├── popup/                   # Extension popup UI (Ring score fill animation)
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
├── server.py                # FastAPI backend server
├── train_model.py           # Random Forest model training pipeline
├── phish_model.pkl          # Trained Random Forest classifier weights
├── requirements.txt
└── railway.toml             # Railway cloud deployment configuration
```

---

## License

The README identifies the intended MIT license; a standalone license file is not included in this checkout. Confirm the applicable terms before redistribution.

### Local API tests and data handling

Install `requirements-dev.txt` to run `python -m pytest -q`. The API tests use
the checked-in classifier and synthetic example URLs with network requests
disabled. Use model artifacts only from a trusted checkout. The extension's
prediction request sends the URL to the configured backend. Avoid using it
with sensitive URLs until you have reviewed the backend and browser settings.
A SAFE classification is a risk estimate and should not be used as an access
control or an assurance that a page is benign.

The extension submits only the page origin to the prediction service.
It evaluates selected path patterns locally and keeps local warnings when the
service is unavailable. Paths, queries, fragments and URL user information
remain in the browser. Origin-only classification changes the inputs to the
existing model. The accuracy impact has not been established on a benchmark.

Run `node --test tests/background.test.cjs` to check service-worker behavior.
For a Chromium smoke test, load the packaged ZIP contents as an unpacked
extension in a test profile and use an isolated backend and synthetic websites.
The production package keeps the configured HTTPS prediction service.

For the installed-extension check, run `npm ci` and
`npx playwright install chromium --no-shell`. In a separate terminal start
`python -m uvicorn server:app --host 127.0.0.1 --port 8758`, then run
`npm run test:browser`. The harness uses a temporary extension profile and
replaces the API address in its test copy. It verifies the shipped model on
loopback. It uses controlled responses for warning and provider failure
scenarios and aborts a stalled provider request. It never calls Railway.

Build the extension ZIP with `python scripts/package-extension.py`. Extract
it, open `chrome://extensions`, enable developer mode, then use **Load unpacked**
and select the extracted directory containing `manifest.json`. The ZIP
contains extension runtime files only. No marketplace publication is required.

---

## Security & Contribution Governance

- Vulnerability reporting: [`SECURITY.md`](SECURITY.md)
- Contribution workflow: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Change history: [`CHANGELOG.md`](CHANGELOG.md)
