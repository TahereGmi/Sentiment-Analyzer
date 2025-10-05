# 🎯 Sentiment & Moderation System

This project is designed to **analyze user comments** automatically — detecting **sentiment**, **toxicity**, and **policy violations** such as insults, threats, or sexual content.  
It uses **Google Gemini 1.5 Flash** for fast and cost-efficient natural language understanding, and is structured as a **modular service** that can be integrated into multiple company products (e.g., Aparat, Blog, Community).

---

## 🧩 Project Goals

- Detect user **sentiment**: `positive`, `neutral`, or `negative`
- Identify **toxic behaviors**: `insult`, `threat`, `sexual`, `hate`
- Assign a **severity level (0–3)** and an **action recommendation**:
  - `allow` → visible normally
  - `soft-block` → limited visibility or warning
  - `hide` → automatically hidden
  - `escalate` → needs manual review by support team
