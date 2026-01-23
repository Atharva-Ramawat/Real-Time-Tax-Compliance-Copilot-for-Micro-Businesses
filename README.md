# ✈️ TaxPilot: AI-Powered Tax Compliance Suite
### 🏆 Built for GeeksforGeeks (GFG) Hackathon 2025
**Team:** Tech Titans *(Replace if different)*

![TaxPilot Banner](https://img.shields.io/badge/Status-Hackathon_Prototype-success?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit)
![Gemini AI](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=google)

### 🔴 **Live Application:** [https://taxpilot.streamlit.app/](https://taxpilot.streamlit.app/)

---

## 📖 Overview
**TaxPilot** is an intelligent, multilingual financial assistant designed for India's Gig Economy workers (Freelancers) and MSMEs. It simplifies complex tax laws (like Section 44ADA) using Generative AI and provides real-time compliance tracking.

We built this to solve the **"Fear of Compliance"** faced by millions of non-finance professionals who find tax filing intimidating and expensive.

---

## 🚀 Key Features

### 1. 🤖 Multilingual AI Copilot
* **Powered by Google Gemini 2.5 Flash** (via CrewAI).
* Acts as a virtual Chartered Accountant (CA).
* **Language Support:** Answers accurately in **English, Hindi, Hinglish, and Marathi**.
* *Example:* "Meri income 15L hai, tax kaise bachau?" -> Returns a structured, actionable plan.

### 2. 🧮 Smart Regime Estimator
* Automatically compares **Regular Tax Regime** vs. **Presumptive Taxation (Section 44AD/ADA)**.
* Highlights potential savings (e.g., "Save ₹50,000 by choosing 44ADA").
* Visualizes tax breakdown using interactive **Plotly charts**.

### 3. 📅 Proactive Compliance Calendar
* Simulates the financial year timeline.
* Alerts users about upcoming deadlines (Advance Tax, GST Filing, ITR).
* Color-coded urgency status (🔴 Urgent, 🟠 Due Soon, 🟢 On Track).

### 4. 📄 Instant Reporting
* Generates a professional **PDF Estimate Report** with one click using `fpdf`.
* Ready to share with a real CA for final filing.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Frontend/UI** | Streamlit (Custom Dark Mode CSS) |
| **LLM Engine** | Google Gemini-2.5-Flash |
| **Orchestration** | CrewAI + LangChain |
| **Data Viz** | Plotly Graph Objects |
| **PDF Engine** | FPDF |
| **Language Handling** | Native Prompt Engineering (Devanagari Support) |

---

## ⚙️ Installation & Setup

Follow these steps to run TaxPilot locally:

### 1. Clone the Repository
```bash
git clone https://github.com/Atharva_Ramawat/TaxPilot.git
cd TaxPilot
