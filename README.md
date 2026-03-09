# Multi-Agent "Market Intelligence" Bot

## 📖 Overview

The **Multi-Agent "Market Intelligence" Bot** is an autonomous multi-agent system designed to act as a digital "War Room" for small business owners in tier-2 cities, specifically targeting niches like E-commerce or Local Services. 

The primary goal of this system is to save business owners time by continuously gathering competitor intelligence, analyzing it against their current business model, and automatically generating actionable marketing strategies or pricing adjustments—all entirely without human intervention until the final strategy report is ready for action.

---

## 🎯 The Scenario

Small business owners in bustling cities like **Coimbatore** face immense local competition but typically don’t have the time to manually browse through 20+ competitor websites or social media pages daily. Keeping track of competitors' price changes, new product launches, or special offers manually is tedious and resource-intensive. 

This multi-agent bot solves precisely this problem by employing a specialized team of AI agents that monitor, analyze, and strategize automatically.

---

## 🤖 The "War Room" Agents

The intelligence system features three specialized AI agents designed to seamlessly pass messages and information among themselves:

### 🕵️ Agent A: The Scout
- **Role:** Web scraping, data gathering, and reconnaissance.
- **Function:** Actively scrapes specified competitor websites, e-commerce listings, and social media feeds. It looks for triggers such as price changes, new product/service launches, or discount campaigns.
- **Output:** A structured raw-data report detailing identified changes across monitored competitors.

### 🧠 Agent B: The Analyst
- **Role:** Data comparison and business impact analysis.
- **Function:** Takes the data gathered by The Scout and compares it against the user's current business model and inventory pricing. It identifies where the user’s business is being undercut or where market gaps have newly opened.
- **Output:** An analytical brief highlighting threats, opportunities, and comparative business health.

### 📈 Agent C: The Strategist
- **Role:** Actionable content generation and strategic planning.
- **Function:** Receives the brief from The Analyst and formulates an actionable response. It drafts recommended marketing posts (e.g., social media announcements, promotional emails) or calculates recommended price adjustments to stay competitive.
- **Output:** The final, human-readable strategy ready for the business owner's approval and execution.

---

## ⚙️ Agentic Requirement

**Full Autonomy:** The core requirement of this infrastructure is that agents operate autonomously in a loop. 
1. The **Scout** finds the data and automatically alerts the **Analyst**.
2. The **Analyst** contextualizes the data and automatically messages the **Strategist**.
3. The **Strategist** compiles the actionable insight.
*No user intervention is required during the data gathering, analysis, or drafting phases.* The user is only presented with the final strategic output.

---

## 🚀 Getting Started

*(Note: These are standard setup instructions. Adjust based on the actual framework used, e.g., LangGraph, AutoGen, or CrewAI).*

### Prerequisites
- Python 3.10+
- OpenAI API Key (or alternative LLM provider key)
- Relevant API access for web scraping (if required)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/market-intelligence-bot.git
   cd market-intelligence-bot
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Configure your `.env` file:
   ```env
   OPENAI_API_KEY=your_api_key_here
   COMPETITOR_URLS=https://competitor1.com,https://competitor2.com
   ```
5. Run the War Room:
   ```bash
   python main.py
   ```

---

## 🛠️ Built With

* **Multi-Agent Framework:** [CrewAI / LangGraph / AutoGen]
* **LLM:** [e.g., GPT-4o / Claude 3.5 Sonnet]
* **Web Scraping:** [BeautifulSoup / Selenium / Playwright]

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
