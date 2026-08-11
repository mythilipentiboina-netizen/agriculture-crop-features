# 🌱 AgriSathi AI — AI-Powered Agriculture & Climate Resilience Platform

> **Tagline:** Smarter Farming. Stronger Farms. A Resilient Future.
> **Problem Statement:** Agriculture & Climate Resilience — Build an AI-powered webapp that solves for farmer livelihood and food security by acting as a real-time bridge between raw field conditions and expert agronomic guidance.

---

## 📌 Features Overview

- **Landing Page**: Modern agricultural UI, hero section, problem statement, 7-step solution pipeline diagram, feature cards, and instant demo login.
- **Farmer Dashboard**: Good Morning greeting for demo farmer **Ravi Kumar** (4 acres Rice farm, Vijayawada AP), top metric cards, 7 quick action cards, and 7-day crop health & soil moisture Recharts graphs.
- **AI Crop Doctor**: Crop leaf photo diagnosis, sample image gallery (Tomato Early Blight, Rice Leaf Blast, Chilli Leaf Curl), diagnostic confidence score (84%), symptoms list, recommended actions, and trust & safety disclaimer.
- **Field Condition Scanner**: 3-section input form (Crop Info, Soil & Environment, Farm Management), circular SVG Field Health Score (82/100), 7-dimension risk badges, and prioritized recommendations.
- **Weather Intelligence**: Current micro-climate metrics, 7-day forecast cards, temperature & rainfall Recharts graphs, and contextual AI Weather Insight card.
- **Smart Irrigation Advisor**: Multi-parameter water manager, current water status gauge, AI recommendation, and practical water-saving tips.
- **Climate Risk Monitor**: 62/100 Climate Risk Score, 5 vulnerability index cards (Heat, Heavy Rain, Drought, Flood, Pest), 7-day trend chart, and AI guidance.
- **Ask AgriSathi AI Assistant**: Interactive chatbot with preset quick question chips, typing animation, timestamps, and clear chat option.
- **My Crops**: Registered crop cards (Rice, Maize, Chilli, Tomato, Groundnut, Cotton) with growth stage, planting date, risk status, and detail modal.
- **Farm Records**: Interactive 5-stage crop lifecycle timeline (Planting → Growth → Flowering → Fruiting → Harvest) and field log observation recorder.
- **Alert Center**: Priority-sorted alerts (🔴 High, 🟠 Attention, 🟢 Info) with unread badge counter in the Navbar.
- **Expert Connect**: Submit complex crop issues directly to certified ANGRAU / ICAR agronomists with status tracking (Pending 🟡, Under Review 🔵, Answered 🟢) and mock replies.
- **Multilingual Support**: Language selector supporting **English**, **తెలుగు (Telugu)**, and **हिंदी (Hindi)**.

---

## 🛠️ Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Lucide React, Recharts.
- **Backend**: Node.js, Express.js, CORS, Dotenv.
- **Services**: `aiService`, `weatherService`, `cropService`, `alertService`, `expertService` (with robust zero-config mock drivers).

---

## 🚀 How to Run

1. **Install Dependencies**:
   ```bash
   cd backend && npm install
   cd ../frontend && npm install
   ```

2. **Run Backend API Server**:
   ```bash
   cd backend
   npm run dev
   ```
   *Runs on `http://localhost:5000`*

3. **Run Frontend Dev Server**:
   ```bash
   cd frontend
   npm run dev
   ```
   *Runs on `http://localhost:3000`*

---

## 🔑 Demo Credentials

- **Farmer Name**: ravi kumar
- **Location**: Vijayawada, Andhra Pradesh
- **Farm Area**: 4 acres
- **Main Crops**: Rice & Tomato
- **Zero API Key Setup**: Pre-configured mock AI & Weather drivers allow 100% offline demonstration out-of-the-box.
