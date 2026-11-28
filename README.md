# FakeShield

> **AI-powered fake social media account detection, reporting, and immutable blockchain audit platform.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-fake--shield.vercel.app-00C853?style=for-the-badge&logo=vercel&logoColor=white)](https://fake-shield.vercel.app/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Python](https://img.shields.io/badge/Python-Flask%20%7C%20ML-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://flask.palletsprojects.com/)
[![Solidity](https://img.shields.io/badge/Blockchain-Hardhat%20%7C%20Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)](https://hardhat.org/)

**Live Application:** [https://fake-shield.vercel.app/](https://fake-shield.vercel.app/)

---

## About the Project

**FakeShield** helps users and moderation agencies identify fraudulent social media profiles, impersonators, and bot networks. Users can submit profile metadata across platforms (Instagram, Facebook, Twitter/X, and others) to receive an instant machine-learning authenticity score and verdict, formally report suspicious accounts, and track case resolution.

Authorized agency officers use a dedicated dashboard to review incoming reports, update investigation statuses, and record escalated or resolved verdicts onto an Ethereum smart contract (`FakeAccountRegistry`) for a tamper-proof audit trail.

---

## Key Features

- **AI-Powered Profile Analysis:** Evaluates profile metadata, activity ratios, and platform-specific signals via a Python/Flask ML service (`scikit-learn` & `LightGBM`) to output a `0–100` fake probability score, confidence, and verdict.
- **Role-Based Dashboards:**
  - **User Dashboard:** Analyze profiles, view breakdown cards, submit formal reports, and track report history and status.
  - **Agency Dashboard:** Filter and review all user-submitted reports, inspect AI results, and update case statuses (`pending`, `under_review`, `escalated`, `resolved`, `rejected`).
- **Immutable Blockchain Audit Trail:** Agency actions are logged to the `FakeAccountRegistry` Solidity smart contract via `ethers.js`, providing verifiable, append-only on-chain records.
- **Multi-Platform Support:** Supports profile analysis for Instagram, Facebook, Twitter/X, and general social profiles.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend (`client/`)** | React 19, Vite, React Router, React Hook Form, Recharts, Axios, Lucide React |
| **Backend (`server/`)** | Node.js, Express 5, MongoDB (Mongoose), JWT Authentication, `ethers.js` |
| **AI Service (`ai-service/`)** | Python, Flask, `scikit-learn`, `LightGBM`, `pandas`, `numpy`, `joblib` |
| **Blockchain (`blockchain/`)** | Solidity, Hardhat |

---

## High-Level Architecture

FakeShield is organized into four decoupled services:

1. **Client (`client/`)** — React + Vite SPA serving both the User and Agency dashboards.
2. **Backend API (`server/`)** — Express REST API handling JWT authentication, MongoDB persistence, AI service orchestration, and smart-contract logging.
3. **AI Microservice (`ai-service/`)** — Flask API (`/predict`, `/health`, `/models`) running feature extraction and trained ML classifiers.
4. **Blockchain (`blockchain/`)** — Hardhat project containing `FakeAccountRegistry.sol` for immutable on-chain verdict logging.

---

## Getting Started (Local Development)

### Prerequisites
- Node.js (v18+)
- Python (3.10+)
- MongoDB instance (local or Atlas)

### 1. Clone the Repository
```bash
git clone https://github.com/MeerAzmaanAli/FakeShield.git
cd FakeShield
```

### 2. Start the AI Service
```bash
cd ai-service
pip install -r requirements.txt
python app.py
```

### 3. Start the Backend Server
```bash
cd server
npm install
npm run dev
```

### 4. Start the Frontend Client
```bash
cd client
npm install
npm run dev
```

### 5. (Optional) Local Blockchain Node
```bash
cd blockchain
npm install
npx hardhat node
```
