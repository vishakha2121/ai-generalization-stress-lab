# 🧪 AI Generalization Stress-Test Lab

> **A practice-grade test harness to measure how LLMs (Google Gemini) generalize to unseen distributions, adversarial inputs, and new environments.**

![Status](https://img.shields.io/badge/Status-Development-blue)
![Python](https://img.shields.io/badge/Python-3.10+-yellow)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-green)
![React](https://img.shields.io/badge/Frontend-React-blue)
![License](https://img.shields.io/badge/License-MIT-purple)

---

## 📌 Executive Summary

The **AI Generalization Stress-Test Lab** is a full-stack web application designed to systematically evaluate how well a Large Language Model (LLM) — specifically Google Gemini via its public API — performs when exposed to inputs that fall **outside its training comfort zone**. 

Modern LLMs are trained on enormous corpora, but they frequently break down when confronted with:
- **Unseen distributions** — data that looks statistically different from typical training data.
- **Adversarial inputs** — deliberately crafted prompts designed to mislead or confuse the model.
- **New environments** — tasks presented in unfamiliar roles, formats, or interaction patterns.

This lab provides a lightweight, reproducible way to **create test suites**, **run them against Gemini**, **score the responses**, and **visualize the results** in an attractive dashboard. 

> **Note:** This is intentionally built for **practice and learning**, not enterprise deployment. No heavy ML infrastructure, no GPU dependency. Everything runs on a standard CPU-only laptop with an internet connection.

---

## 🎯 Why This Project Exists

Most LLM demos focus on **capability** — "look what the model can do!" Very few focus on **reliability** — "let's see where the model breaks." This project takes the second approach.

The three stress dimensions are modeled directly after well-established ideas in machine learning robustness literature:

### 1. 🌍 Unseen Distribution Testing
Testing the model on data distributions it has likely **never encountered** during training — new domains, new languages, new styles, new formats, or niche subject matter.
- **Examples:** Niche local customs, rare scientific subdomains, code-switched Hinglish, non-standard formatting.

### 2. ⚔️ Adversarial Data Testing
Deliberately crafting inputs designed to **confuse, mislead, or trick** the model — typos, contradictory instructions, prompt injections, subtle logical traps, and distractor information.
- **Examples:** "1kg iron vs 2kg cotton" trap, planted false premises, emotionally loaded wording.

### 3. 🧭 New Environment Testing
Testing the model in **entirely new task environments** — different personas, different output formats, different reasoning chains, and different task types.
- **Examples:** Role-play as a strict legal reviewer, JSON-only output, multi-step reasoning chains.

---

## ✨ Key Features

### Core Features
| # | Feature | Description |
|---|---------|-------------|
| 1 | **Model Registry** | Add / edit / delete models (default: Google Gemini). |
| 2 | **Stress Category Management** | Three predefined categories: `unseen_distribution`, `adversarial`, `new_environment`. |
| 3 | **Test Suite Builder** | Create named suites. Assign a model + category. Add unlimited test cases. |
| 4 | **Live Test Runner** | Trigger a suite run. Backend iterates test cases, calls Gemini, stores results. |
| 5 | **Automatic Evaluator** | Compares response vs expected using exact match, keyword match, or LLM-as-judge. |
| 6 | **Scorecard & Metrics** | Computes accuracy (pass rate), consistency, and robustness scores. |
| 7 | **Dashboard** | Global stats, category charts, recent runs, fail heatmap. |
| 8 | **Detailed Results Page** | Table of every test case with response, expected, score, latency, and badges. |
| 9 | **Mock Mode** | If `GEMINI_API_KEY` is missing, the backend returns fake responses so UI works offline. |
| 10 | **Seed Data Loader** | Populate DB with sample categories, models, suites, and test cases on first run. |

### UI / UX Features
- ✅ Modern dark-mode-first dashboard (Tailwind + gradients)
- ✅ Sidebar navigation with animated active state
- ✅ Stat cards with icons and trend indicators
- ✅ Interactive charts (Recharts — bar, pie, line)
- ✅ Toast notifications for success/error (Sonner)
- ✅ Loading skeletons during API calls
- ✅ Empty-state illustrations when no data exists
- ✅ Responsive layout
- ✅ Modal-based forms for creating suites, models, and test cases
- ✅ Color-coded badges for pass/fail/category/difficulty

---

## 🧱 Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Backend** | Python 3.10+ / FastAPI | Fast, async, auto Swagger docs. |
| **ORM** | SQLAlchemy 2.x | Clean model definitions. |
| **Database** | SQLite (default) | Zero-config for practice. |
| **AI Provider** | Google Gemini (`google-generativeai`) | Free tier, cloud-hosted, no local GPU needed. |
| **Validation** | Pydantic v2 | Type-safe request/response models. |
| **Frontend** | React 18 + Vite | Fast build, modern DX. |
| **Styling** | Tailwind CSS | Rapid, attractive UI. |
| **Charts** | Recharts | Lightweight, React-friendly. |
| **Icons** | Lucide React | Clean, consistent icon set. |
| **Toasts** | Sonner | Beautiful notifications. |
| **HTTP Client** | Axios | Simple, interceptors, clean API layer. |
| **Routing** | React Router v6 | Standard SPA routing. |

---

## 💻 Hardware Requirements

This project is **designed to run on CPU-only laptops** — no GPU needed.

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| CPU | 2 cores | 4 cores |
| RAM | 4 GB | 8 GB |
| Disk | 1 GB free | 2 GB free |
| Network | Required (Gemini API calls) | Broadband |
| OS | Windows / macOS / Linux | Any |

> **No local model runs.** All AI inference happens on Google's servers via the Gemini API.

---

## 🚀 Getting Started

Follow these steps to get the project running locally:

### Prerequisites
- Python 3.10+ installed
- Node.js 18+ installed
- Git installed
- A Google Gemini API Key ([Get one here](https://aistudio.google.com/app/apikey))

### 1. Clone the Repository
```bash
git clone https://github.com/vishakha2121/ai-generalization-stress-lab.git
cd ai-generalization-stress-lab


cd backend
# Create a virtual environment
python -m venv venv
# Activate it (Windows)
venv\Scripts\activate
# Activate it (Mac/Linux)
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Setup Environment Variables
# Copy .env.example to .env
cp .env.example .env
# Open .env and add your GEMINI_API_KEY
# GEMINI_API_KEY=your_api_key_here

# Run the FastAPI server
uvicorn main:app --reload


cd frontend
# Install dependencies
npm install

# Run the Vite dev server
npm run dev