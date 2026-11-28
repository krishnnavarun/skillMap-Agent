# SkillMap Agent: Skill-to-Career Mapping Assistant

An AI-powered career assistant built with **LangChain**, **Google Gemini**, and **Tavily Search** that bridges the gap between students' skill sets and real-time market demands.

## Project Description

**SkillMap Agent** is an intelligent assistant designed to help students and job seekers align their skills with current industry trends. By utilizing modern LLMs and real-time APIs, the agent researches market demand, wage premiums, and salary structures for specified skills, then queries current live job openings matching those exact requirements.

### Core Features
1. **Real-Time Market Intelligence**: Searches current career trends, salary structures (Entry, Mid, Senior-level), and market growth metrics via **Tavily Search API**.
2. **Active Job Fetching**: Pulls live job openings with key details (Title, Company, Location, and Application Links) dynamically via the **JSearch API (RapidAPI)**.
3. **Agentic Reasoning**: Employs Google's **Gemini 3.5 Flash** model orchestrated through LangChain's Agent runtime to intelligently decide when to look up trends and when to fetch active jobs.

---

## System Architecture

- **Reasoning Engine**: `google_genai:gemini-3.5-flash-lite` via `langchain-google-genai`
- **Tools Available**:
  - `skill_demand_tool` (Tavily Search API) - Finds market insights, salary structures, and regional demands.
  - `search_jobs` (Custom RapidAPI Tool) - Fetches real-world job postings using parameters optimized for entry-level and intermediate roles.

---

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/skillmap-agent.git
cd skillmap-agent
```

### 2. Install Dependencies
```bash
pip install -U langchain-google-genai langchain-tavily requests
```

### 3. Setup Environment Variables
You need keys for Google GenAI, Tavily Search, and RapidAPI (JSearch). Ensure these are configured in your system environment or notebook secrets:
```python
export GEMINI_API_KEY="your_gemini_api_key"
export TAVILY_API_KEY="your_tavily_api_key"
export RAPID_API_KEY="your_rapid_api_key"
```

---

## Usage Example

```python
# Run the agent to see skill demand and active job openings
user_query = "What's the demand for generative ai in the Industry and show me the related job openings in India"

response = agent.invoke({
    "messages": [
        {
            "role": "user",
            "content": user_query
        }
    ]
})

print(response["messages"][-1].content[0]['text'])
```

### Example Output
> **Industry Demand for Generative AI in India**
> - Entry-Level: ₹6 LPA to ₹12 LPA
> - Mid-Level: ₹15 LPA to ₹28 LPA
> - Senior-Level: ₹30 LPA to ₹70+ LPA
> 
> **Related Job Openings in India**
> 1. Junior AI Executive - S7works (Work From Home) [Apply Link]
> 2. Machine Learning Engineer - Jobgether [Apply Link]
