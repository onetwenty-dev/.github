<div align="center">
  <h1>OneTwenty 🩸</h1>
  <p><strong>India's Unified, AI-Powered Diabetes Management Platform</strong></p>
  <p><em>One platform. Every CGM. Every insight. Every patient.</em></p>
</div>

---

## 🎯 Our Goal
India has over **101 million diabetics** and a rapidly growing Continuous Glucose Monitor (CGM) market. But there's a problem: every CGM brand forces you into its enclosed app ecosystem. These walled gardens mean fragmented data, missing features, and zero interoperability.

**OneTwenty** breaks these walls. Our goal is to provide a multi-tenant, cloud-native, fully scalable platform that **unifies data from any CGM** brand, completely replacing the need for self-hosted servers or manual setups. Enhanced with **Agentic AI**, OneTwenty provides the unified connection patients, parents, and doctors have been asking for.

---

## ⚡ Powered by AWS & AI
Humans cannot manually spot patterns across 1,440 daily glucose readings, and manual data-entry friction leads to a 60%+ logging dropout rate. Likewise, doctors managing 100+ patients need AI-flagged anomalies instead of walls of raw data. We solve this by deeply integrating the **AWS Stack** (ECS, Lambda, RDS, DynamoDB, IoT Core, CloudFront) and state-of-the-art AI:

*   **Amazon Bedrock (Agentic AI):** Removes friction with one-prompt natural language (chat + voice) treatment logging, dropping the barrier to entry for patients. It also provides verbose weekly pattern insights and reports.
*   **Amazon SageMaker:** Powers our advanced Machine Learning models for glucose trend prediction and anomaly detection to continuously protect patient health.

---

## 🌟 Our Ecosystem Repositories

<details open>
<summary><strong>⚙️ OneTwentyBackend</strong></summary>

The core multi-tenant, AI-powered engine built from scratch. It handles data ingestion from any CGM brand (via built-in uploaders or standard Nightscout protocols), real-time streaming to devices, and integrates with AWS Bedrock for Agentic AI treatment logging and pattern analysis.
🔗 **<a href="https://github.com/onetwenty-dev/OneTwentyBackend">View Backend Repo</a>**
</details>

<details open>
<summary><strong>🏥 Doctor Portal (dashboard.onetwenty.dev)</strong></summary>

The live clinical dashboard for healthcare professionals. Provides endocrinologists with a unified, cross-brand view of all their patients' glucose data, enabling better clinical decisions without flipping through mismatched PDFs.
🔗 **<a href="https://github.com/onetwenty-dev/dashboard.onetwenty.dev">View Doctor Portal Repo</a>**
</details>

<details open>
<summary><strong>📱 Patient App (onetwenty-app)</strong></summary>

The multi-platform PWA that replaces brand-specific apps. It features always-on notifications, home screen widgets, continuous long-term unified reports, and an AI chat interface to easily log meals and insulin in natural language.
🔗 **<a href="https://github.com/onetwenty-dev/onetwenty-app">View App Repo</a>**
</details>

<details open>
<summary><strong>🕰️ Glucose Clock (ESP32)</strong></summary>

The embedded code powering our physical, ambient real-time glucose clock. This desk or bedside clock allows patients and their families to check their real-time blood glucose safely at a glance, instantly relieving anxiety without picking up a phone.
🔗 **<a href="https://github.com/onetwenty-dev/glucose-clock">View Clock Repo</a>**
</details>

<details open>
<summary><strong>🌐 Landing Page (onetwenty)</strong></summary>

The main marketing and onboarding portal to sign up users, seamlessly connect their sensors with zero server setup, and introduce them to the OneTwenty platform.
🔗 **<a href="https://github.com/onetwenty-dev/onetwenty">View Landing Page Repo</a>**
</details>

---

## 🧠 Why OneTwenty?

*   **Zero Setup:** No need to self-host complex servers (unlike legacy tools). Sign up, connect, and you're good to go.
*   **Protocol Compatible:** Uses standard Nightscout API protocols, maintaining full capability with existing uploaders (xDrip+, Spike, etc.).
*   **Made for Bharat:** Designed with native multi-language support, ABDM/ABHA readiness, and an affordable tier structuring for India's 101M+ diabetic community.

<div align="center">
  <br/>
  <p><i>Built with purpose. Built from scratch. Built for Bharat. 🇮🇳</i></p>
</div>
