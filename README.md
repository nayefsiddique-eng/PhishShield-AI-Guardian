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

## System Architecture

<p align="center">
  <img src="docs/architecture/system-architecture.svg" alt="PHISHSHIELD AI System Architecture" width="100%"/>
</p>

```mermaid
flowchart LR
  Ext[Chrome MV3 Extension] -->|Origin Only| API[FastAPI /predict]
  API --> L1[200-Tree Random Forest]
  API --> L2[Levenshtein & Entropy]
  API --> L3[WHOIS Domain Age]
  L1 & L2 & L3 --> Verdict[Risk Score 0-100]
```

---

## Technology Stack

Python 3.10+, FastAPI, Scikit-Learn, Chrome Manifest V3, Node.js, Playwright

---

## Installation

```bash
git clone https://github.com/nayefsiddique-eng/PhishShield-AI-Guardian.git
cd PhishShield-AI-Guardian && pip install -r requirements.txt
uvicorn server:app --reload --port 8000
```

See [`.env.example`](.env.example) for required environment variables and [`CONTRIBUTING.md`](CONTRIBUTING.md) for development guidelines.

## API & Interactive Documentation

When running locally, interactive OpenAPI / Swagger documentation is served at `http://127.0.0.1:8000/docs`.

---

## Testing & Evaluation

- **API & Worker Tests:** `python -m pytest -q` and `node --test tests/background.test.cjs`.
- **Browser Harness:** `npm run test:browser` runs Playwright Chromium against an isolated loopback server.

---

## Security Considerations

Origin-only submission prevents query/token leakage; `SAFE` verdicts are risk estimates and must not replace authentication or access controls.

See [`SECURITY.md`](SECURITY.md) for vulnerability reporting and disclosure practices.

## Known Limitations

Origin-only classification alters the input feature distribution relative to full-URL training sets; benchmark impact on origin-only inputs is unestablished.

## Roadmap

- Local ONNX/WebAssembly model inference inside the service worker
