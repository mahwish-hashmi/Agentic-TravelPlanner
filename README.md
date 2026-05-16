# ✈️ Agentic AI Travel Planner

An intelligent multi-agent travel planning system built using **Python**, **Google Gemini**, and the **Google Agent Development Kit (ADK)**. This project uses an **Agent-to-Agent (A2A)** architecture where specialized AI agents collaborate to provide users with complete travel assistance including flights, hotels, attractions, and weather forecasting.

---

# 🚀 Features

✅ Multi-Agent AI Architecture
✅ Flight Search using Mock Flight Dataset
✅ Hotel Recommendation System
✅ Tourist Attractions Recommendation
✅ Weather Forecast Integration using OpenWeatherMap API
✅ Modular Agent-to-Agent Communication
✅ CLI-Based Conversational Interface
✅ Built with Google ADK + Gemini Models
✅ Extensible & Scalable Architecture

---

# 🧠 System Architecture

```text
                    ┌──────────────────────┐
                    │      User CLI        │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      Root Agent      │
                    │  (Travel Orchestrator)
                    └──────────┬───────────┘
             ┌─────────────────┼─────────────────┐
             │                 │                 │
             ▼                 ▼                 ▼
    ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
    │  Flight Agent  │ │   Hotel Agent  │ │ Attractions AI │
    └────────────────┘ └────────────────┘ └────────────────┘
                              │
                              ▼
                    ┌──────────────────────┐
                    │    Weather Agent     │
                    │  (OpenWeather API)   │
                    └──────────────────────┘
```

---

# 🛠️ Tech Stack

| Technology         | Purpose                |
| ------------------ | ---------------------- |
| Python             | Core Development       |
| Google Gemini      | LLM Processing         |
| Google ADK         | Multi-Agent Framework  |
| AsyncIO            | Asynchronous Execution |
| OpenWeatherMap API | Weather Forecasting    |
| JSON Datasets      | Mock Flights & Hotels  |
| CLI Interface      | User Interaction       |

---

# 📂 Project Structure

```bash
Agentic-TravelPlanner/
│
├── agent.py                     # Main orchestration & agent definitions
├── cli.py                       # CLI interface for user interaction
├── test.py                      # Individual agent testing
├── flights_dataset.json         # Mock flight dataset
├── mock_hotels.json             # Mock hotel dataset
│
├── agents/
│   └── weather_agent/
│       ├── agent.py             # Weather forecasting agent
│       ├── agent.json           # Weather agent configuration
│       └── mock_weather.json    # Mock weather data
│
└── .gitignore
```

---

# 🤖 Agents Overview

## 1️⃣ Root Agent

The central orchestrator responsible for handling user requests and coordinating communication between specialized agents.

### Responsibilities

* Understands user travel queries
* Delegates tasks to relevant agents
* Aggregates final responses
* Manages workflow execution

---

## 2️⃣ Flight Agent

Provides flight information using a mock dataset.

### Features

* Search flights by:

  * Departure city
  * Arrival city
  * Date
  * Date range
  * Month
* Returns:

  * Airline
  * Flight number
  * Departure/Arrival timing
  * Flight status

### Dataset Used

`flights_dataset.json`

---

## 3️⃣ Hotel Agent

Handles hotel recommendations and accommodation suggestions.

### Features

* Hotel recommendations by city
* Budget-friendly stay suggestions
* Mock dataset integration
* Structured hotel information

### Dataset Used

`mock_hotels.json`

---

## 4️⃣ Attractions Agent

Suggests tourist attractions and activities.

### Features

* Famous landmarks
* Photography spots
* Local sightseeing
* Travel activities
* Personalized recommendations

---

## 5️⃣ Weather Agent

Provides real-time weather forecasts using the OpenWeatherMap API.

### Features

* 5-Day Forecast
* Daily High/Low Temperatures
* Weather Summaries
* API-based live data

### API Used

OpenWeatherMap Forecast API

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Agentic-TravelPlanner.git
cd Agentic-TravelPlanner
```

---

## 2️⃣ Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

If `requirements.txt` is not available:

```bash
pip install google-generativeai google-adk python-dotenv httpx
```

---

# ▶️ Running the Project

## Run Main CLI

```bash
python cli.py
```

---

## Run Individual Agent Tests

```bash
python test.py
```

---

# 💬 Example Queries

```text
Show flights from New York to London on 01-01
```

```text
Suggest top attractions in Paris for photography
```

```text
Find hotels in Dubai under budget
```

```text
What is the weather forecast for Tokyo?
```

---

# 🔄 Workflow Example

```text
User Query
   ↓
Root Agent
   ↓
Task Delegation
   ↓
Flight / Hotel / Weather / Attraction Agents
   ↓
Response Aggregation
   ↓
Final Travel Plan
```

---

# 🌟 Key Highlights

* Modular Multi-Agent Architecture
* Agent-to-Agent Communication
* Async Execution Support
* Scalable Design Pattern
* Real API Integration
* Beginner-Friendly Structure
* Easy to Extend with New Agents

---

# 🔮 Future Improvements

* Web-Based Frontend
* Real-Time Flight APIs
* Booking System Integration
* Personalized Travel Itineraries
* Budget Optimization Agent
* Currency Conversion Agent
* Voice Assistant Support
* Memory-Based Travel Recommendations
* Vector Database + RAG Integration

---
