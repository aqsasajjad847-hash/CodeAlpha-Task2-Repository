# 🏢 Nexus Cloud Technologies - AI Support Terminal

An enterprise-grade, interactive FAQ Chatbot assistant built with **Python**, **Gradio**, and **Scikit-Learn**. This application utilizes Natural Language Processing (NLP) text vectorization and matrix similarity scoring to automatically match incoming corporate client queries against an enterprise knowledge base repository.

Developed as a core technical deliverable for an internship competency task to demonstrate advanced UI architecture design, text preprocessing, and intent mapping.

---

## 🚀 Deployment & Cloud Access
This application is fully optimized to run natively within a **Google Colab Cloud Notebook**. Leveraging Gradio's server architecture, it dynamically generates a secure public link (`xxxx.gradio.live`) to allow external stakeholder review and execution without local runtime configurations.

---

## ✨ System Architecture & Core Requirements

Our implementation satisfies all structural internship specifications through an enterprise framework:

* **📊 Professional Layout:** Re-architects the default UI canvas using an asymmetric grid layout (`scale=1` information sidebar and `scale=2` interactive message workspace).
* **🎨 Custom Enterprise Theme:** Custom-configured typography using the `Plus Jakarta Sans` font family paired with sapphire blue and slate gray design hues to match corporate software products.
* **🧠 NLP Processing Engine:** Implements advanced feature extraction through Scikit-Learn's `TfidfVectorizer` to handle automated word tokenization, sublinear term-frequency scaling, and English stop-word filtration.
* **🎯 Intent Matching Matrix:** Uses mathematical `cosine_similarity` computation mapping to measure text similarity matrices between input vectors and baseline enterprise FAQ coordinates.
* **🛡️ Security Fallback Gate:** Integrates a confidence scoring gate (thresholded at 18%) to gracefully handle unrecognized text inputs and route them to simulated human support desk endpoints.

---

## 🗂️ Enterprise Knowledge Base Coverage

The internal matrix indexes automated responses for the following corporate domains:
1. **Capabilities Portfolio:** Overview of core cloud migration and DevOps services.
2. **Support Protocol Escalation:** Guidelines for opening priority engineering tickets.
3. **Service Level Agreement (SLA):** Structural guarantees regarding system infrastructure runtime availability.
4. **Data Center Topology:** Regional deployment geography details.
5. **Regulatory Compliance:** Annual security framework audits (SOC 2 Type II, GDPR, ISO 27001).

---

## 📦 Local Installation & Setup

To replicate or evaluate this production architecture inside your own environment, follow the structured setup instructions detailed below.

### 1. Dependencies Installation
Install the clean package tree to avoid environment cross-contamination:

```bash
pip install gradio scikit-learn --quiet
