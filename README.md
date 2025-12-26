# AI-Powered Professional Profile Analyst

## Next-Generation Data Verification & Organizational Intelligence using Multimodal AI

This repository contains a robust, enterprise-grade automation framework designed to streamline the extraction and verification of professional designations and organizational alignment. By leveraging the power of Playwright for browser orchestration and Google Gemini’s Vision-Language Models (VLM), this tool overcomes the limitations of traditional HTML-based scrapers to provide high-accuracy data insights directly into Excel.

## 🚀 Key Features and Detailed Capabilities

* **Advanced Session Management & MFA Handling:**
Includes a dedicated `ld_login.py` helper designed to handle complex authentication flows, including Multi-Factor Authentication (MFA/2FA). By saving the authenticated browser state to a local session file, the tool maintains persistence across multiple runs without requiring repetitive manual logins, significantly reducing account friction.
* **Multimodal AI-Driven Data Extraction:**
Unlike traditional scrapers that rely on fragile DOM selectors which break whenever a website updates its UI, this tool utilizes the Gemini 2.5 Flash Vision API. It captures high-fidelity screenshots of professional profiles and "sees" the data just as a human would. This allows for intelligent parsing of complex names, prefixes, suffixes, and translated job titles with a level of accuracy that raw text extraction cannot match.
* **Real-Time Data Persistence & Fault Tolerance:**
The core engine (`process_profiles.py`) is built with a "Safety-First" architecture. It performs a live save to the `output.xlsx` file after every single profile processed. This ensures that in the event of a network timeout, power outage, or manual interruption, all previously gathered data is secured and ready for use.
* **Intelligent "Resume-Friendly" Workflow:**
To optimize API costs and execution time, the script features built-in idempotency logic. Upon startup, it scans the existing output file to identify profiles that have already been successfully processed and automatically skips them, allowing for seamless continuation of large batches.
* **Human-Centric Automation Design:**
To prioritize account safety and longevity, the tool mimics organic user behavior. It utilizes randomized delays (5-7 seconds) between profile visits and runs in a visible browser mode, ensuring the automation remains within the bounds of standard platform interactions.

## 🛠️ Technical Stack & Architecture

* **Core Language:** Python 3.9+ for high-performance data processing.
* **Browser Orchestration:** [Playwright](https://playwright.dev/python/) (Chromium) for reliable web interaction.
* **Artificial Intelligence:** [Google Gemini API](https://ai.google.dev/) (Vision-Flash) for multimodal content analysis.
* **Data Science Suite:** Pandas and OpenPyXL for complex Excel manipulation and real-time state management.
* **Logging & UI:** Real-time terminal ticker for granular progress tracking.

## 📋 Prerequisites

* Python 3.9 or higher installed on your local environment.
* A valid Google AI Studio API Key for Gemini Vision access.
* An `input.xlsx` file prepared with the following mandatory columns:
* `LinkedIn Profile Link`
* `Company Name`



## ⚙️ Installation and Environment Setup

1. **Clone the Repository:**
```bash
git clone https://github.com/your-org/profile-analyst.git
cd profile-analyst

```


2. **Install Required Dependencies:**
```bash
pip install -r requirements.txt
playwright install chromium

```



## 📖 Operational Workflow

### Step 1: Secure Session Initialization

Execute the login helper to establish an authenticated session. This step is performed manually to ensure all security checks (2FA) are passed correctly.

```bash
python ld_login.py

```

*Action: Log in via the browser window, navigate to your main feed, and press ENTER in your terminal to secure the session.*

### Step 2: Automated Analysis Execution

Run the primary analysis engine to begin processing your data queue.

```bash
python process_profiles.py

```

*Action: The script will visit each profile, capture visual data, consult the AI for extraction, and save results in real-time.*

## 🔒 Security, Privacy, and Compliance

* **Local Session Storage:** All authentication tokens are stored locally on your machine in `linkedin_session.json`. These files should never be committed to a public repository.
* **Credential Masking:** The framework is designed to utilize environment variables for API keys to prevent accidental exposure of sensitive credentials.
* **Data Ethical Usage:** This tool is designed for legitimate professional verification and internal organizational mapping. Users are responsible for ensuring their usage complies with platform Terms of Service and local data privacy regulations (e.g., GDPR).

---

### #TrendingTags

#PythonAutomation #GenerativeAI #GeminiAI #Playwright #DataExtraction #RPA #MachineLearning #VLM #ProfessionalData #WorkplaceAutomation #TechStack2025 #AI #FutureOfWork #Efficiency #GrowthHacking #DataScience #Coding #OpenSource #SoftwareEngineering #BusinessIntelligence #Analytics #Innovation #AgenticWorkflows #LLMOps #MultiModalAI #EnterpriseAutomation #VisionLanguageModels #Automation2026 #AIForBusiness #IntelligentAutomation #Hyperautomation #Gemini2 #AIAgents #SelfHealingCode #AutonomousAgents #DataPrivacy #PythonProgramming #GitHub #DeveloperExperience #CloudAutomation #DigitalTransformation #WebScraping #ArtificialIntelligence #EngineeringExcellence #AITools #WorkflowOptimization #SmartAutomation #PythonScripts
