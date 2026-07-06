# Kisaan Sahyog — Farmer Advisory System

![Kisaan Sahyog Hero Banner](client/src/assets/hero.png)

Kisaan Sahyog is an English-language, multi-agent AI advisory system designed to provide personalized crop and weather guidance to Indian smallholder farmers through an interactive, mobile-optimized chatbot interface. The system orchestrates multiple AI agents to parse questions, query real-time APIs, evaluate weather risk thresholds, and synthesize immediately actionable advisories.

---

## 1. The Problem

Smallholder farmers in India (typically managing lands $\le$ 2 hectares) operate under high climate vulnerability and market uncertainty. They face several critical challenges:
- **Fragmentation of Information:** To plan a crop cycle, a farmer must check multiple sources for weather forecasts, seed variety recommendations, current market rates (Mandi/MSP), and pesticide advisories.
- **Lack of Localized Context:** Standard forecasts or general advisories do not account for a farmer's specific crop stage, local soil moisture profile, or particular irrigation source.
- **Complexity and Jargon:** Official bulletins and agronomical databases (like ICAR or IMD) are often academic, making them difficult to translate into simple daily or weekly tasks.

---

## 2. The Solution

**Kisaan Sahyog** addresses these issues by serving as an integrated, conversational digital partner:
1. **Multi-Agent Orchestration:** Uses Gemini 2.5 Flash Lite (`gemini-2.5-flash-lite`) to classify user intents and delegate tasks to specialized agents (Crop Advisory and Weather Alert) in parallel.
2. **Strict Guardrails:** Restricts conversations to agricultural topics (crops, weather, soil, fertilizers, pests, and market prices) and gracefully rejects off-topic queries.
3. **Live Meteorological Data:** Directly queries the Open-Meteo API to obtain real-time soil moisture (0-1cm depth) and evapotranspiration (ET0) profiles for the farmer's GPS coordinates.
4. **Official Database Integrations:** Combines live/mock feeds for ICAR seed varieties and Government MSP commodity prices from `data.gov.in`, along with disaster warnings from the National Disaster Management Authority (NDMA) Sachet system.
5. **Threshold Rules Engine:** Runs a local rule validator to detect critical weather events (e.g., heatwaves, severe storms, frost, heavy rainfall, and drought risk) and issues proactive alerts.
6. **Sleek Agricultural Aesthetics:** A responsive, modern interface built in React (Vite) styled with glassmorphic cards, warning banners, notification logs, and suggested quick-replies.

---

## 3. System Architecture

Kisaan Sahyog separates concerns across three major layers: the **React Web App**, the **Express API Server**, and the **AI Orchestration / Services Layer**.

### Components Diagram

```mermaid
graph TD
    %% Frontend Layer
    subgraph Frontend [React Web Client]
        UI[Glassmorphic Chat UI]
        ProfilePanel[Farmer Profile Editor]
        AlertBanner[Dismissible Alert Banner]
        NotificationDrawer[Alert History Log]
    end

    %% Backend Layer
    subgraph Backend [Express API Server]
        Auth[Auth Middleware]
        Validate[Validation Middleware]
        ChatRoute[Chat Route /api/chat]
        FarmerRoute[Farmer Route /api/farmer/*]
        DB[(JSON File DB: kisaan_sahyog_db.json)]
    end

    %% Agent & AI Orchestration Layer
    subgraph AgentLayer [AI Agent & Orchestration Layer]
        Orchestrator[Orchestrator Agent]
        CropAgent[Crop Advisory Agent]
        WeatherAgent[Weather Alert Agent]
        RulesEngine[Weather Rules Engine]
    end

    %% External APIs
    subgraph ExternalAPIs [External Services & APIs]
        Gemini[Gemini 2.5 Flash Lite API]
        OpenMeteo[Open-Meteo Forecast & Soil API]
        DataGov[data.gov.in ICAR & MSP API]
        NDMASachet[NDMA Sachet Disaster API]
    end

    %% Connections
    UI <-->|HTTP POST /api/chat| ChatRoute
    UI <-->|HTTP GET/POST /api/farmer| FarmerRoute
    ChatRoute & FarmerRoute --> Auth --> Validate
    ChatRoute <-->|Read/Write Messages| DB
    FarmerRoute <-->|Read/Write Profiles & Alerts| DB

    ChatRoute <-->|1. Classify Intent| Orchestrator
    ChatRoute <-->|2a. Sowing & MSP Advice| CropAgent
    ChatRoute <-->|2b. Forecasts & Risks| WeatherAgent

    Orchestrator <-->|JSON Mode| Gemini
    CropAgent <-->|Synthesize Advisory| Gemini
    WeatherAgent <-->|Synthesize Weekly Forecast| Gemini

    CropAgent -->|Fetch Crop Info| DataGov
    CropAgent -->|Fetch Soil Moisture| OpenMeteo

    WeatherAgent -->|Fetch Forecast| OpenMeteo
    WeatherAgent -->|Fetch Warnings| NDMASachet
    WeatherAgent -->|Evaluate Conditions| RulesEngine
```

### End-to-End Chat Flow Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Farmer as Farmer (React Chat UI)
    participant Server as Express Server
    participant DB as JSON Database
    participant Orchestrator as Orchestrator Agent
    participant CropAgent as Crop Agent
    participant WeatherAgent as Weather Agent
    participant Gemini as Gemini API (Google Gen AI)
    participant ExternalAPIs as External APIs (Open-Meteo / data.gov.in)

    Farmer->>Server: Send Query ("When to sow wheat?")
    Server->>DB: Save farmer message to Chat History
    Server->>Orchestrator: Call classifyIntent(message)
    Orchestrator->>Gemini: Classify query category and inspect guardrails
    Gemini-->>Orchestrator: Return Intent JSON (e.g. intent: 'crop_advice')
    Orchestrator-->>Server: Intent classification returned

    alt Intent is crop_advice
        Server->>CropAgent: Call runCropAdvisoryAgent(message, profile)
        par Fetch variety and prices
            CropAgent->>ExternalAPIs: Get ICAR seed recommendations & current MSP
            ExternalAPIs-->>CropAgent: Return varieties list and MSP price record
        and Fetch soil moisture & rainfall
            CropAgent->>ExternalAPIs: Get 7-day soil moisture & ET0 forecast
            ExternalAPIs-->>CropAgent: Return weather & soil metrics
        end
        CropAgent->>Gemini: Request synthesis with instructions (fertilizers in bags/bigha, yield in qtl/bigha)
        Gemini-->>CropAgent: Return structured advisory response JSON
        CropAgent-->>Server: Return response payload
    else Intent is combined (crop + weather)
        Server->>CropAgent: Run Crop Advisory Agent
        Server->>WeatherAgent: Run Weather Agent (Open-Meteo + NDMA)
        Note over CropAgent,WeatherAgent: Run in parallel
        Server->>Gemini: Synthesize combined outputs into a single cohesive message
        Gemini-->>Server: Return synthesized text response
    end

    Server->>DB: Save assistant response and structured cards
    Server-->>Farmer: Return response JSON (Message + Structured Cards + Quick Replies)
    Farmer->>Farmer: Render Chat Bubble, Structured Cards, and Update Badges
```

---

## 4. Directory Structure

```
kisaan-sahyog/
├── package.json                 # Root script definitions and packages
├── nodemon.json                 # nodemon live-reload ignore paths
├── vercel.json                  # Deployment settings for Vercel
├── .env                         # Environment variables and API keys
├── kisaan_sahyog_db.json        # Local database file storing records
│
├── src/                         # Backend Express Server
│   ├── index.js                 # Entry point (initializes Express, DB, CORS, & middleware)
│   ├── db.js                    # Local JSON database connector, model adapters, and seeds
│   │
│   ├── routes/                  # Express controllers & API routing
│   │   ├── chat.js              # POST /api/chat (intent routing, parallel agent runners, combined synthesis)
│   │   └── farmer.js            # Profile updates, alerts fetching, history and dismiss endpoints
│   │
│   ├── agents/                  # AI agents utilizing Gemini 2.5 Flash Lite
│   │   ├── orchestrator.js      # Intent classification & top-level topic guardrails
│   │   ├── cropAdvisoryAgent.js # Crop variety database lookup and soil moisture advisory synthesis
│   │   └── weatherAlertAgent.js # Weather summary generator and proactive alerts constructor
│   │
│   ├── services/                # API wrappers (handling both live connections and failover mocks)
│   │   ├── gemini.js            # Google Gen AI client wrapper (supports text & structured JSON generation)
│   │   ├── openMeteo.js         # Weather forecast, soil moisture, and evapotranspiration data fetcher
│   │   ├── dataGovIn.js         # government variety database & Commodity MSP fetcher
│   │   └── ndmaSachet.js        # NDMA disaster alert warnings fetcher
│   │
│   ├── thresholds/              # Local rules engine
│   │   └── weatherRules.js      # Threshold boundaries and agricultural recommended actions
│   │
│   ├── middleware/              # Request lifecycle handlers
│   │   ├── auth.js              # Token validator (defaults to Ramesh's profile in dev mode)
│   │   ├── rateLimit.js         # Basic per-client rate limiter (20 requests per hour)
│   │   └── validate.js          # Chat query length checks and profile field verifications
│   │
│   └── utils/                   # Shared utility modules
│       └── gps.js               # District-to-coordinates GPS resolver (Uttar Pradesh, Maharashtra, etc.)
│
└── client/                      # React Frontend Client (Vite SPA)
    ├── package.json             # Frontend packages and scripts
    ├── index.html               # Main entry page
    ├── vite.config.js           # Vite bundler configurations
    └── src/
        ├── main.jsx             # React initialization
        ├── App.jsx              # Main view (chat bubble threads, alert banners, profile drawer)
        ├── App.css              # Desktop/mobile responsiveness styling
        └── index.css            # Base Tailwind-free styling containing custom glassmorphic variables
```

---

## 5. Instructions for Setup & Running Locally

### Prerequisites
- **Node.js**: Version 20.x or higher installed.
- **Gemini API Key**: Obtain a key from Google AI Studio.

### 1. Repository Setup
Clone the repository to your local system and navigate to the project directory:
```bash
cd "d:\3_Knowledge Repository\Repository_Antigravity\7_Kisaan Sahyog - Revised"
```

### 2. Configure Environment Variables
Create a `.env` file in the root directory. Copy the keys below and set your Gemini API key:
```env
# Gemini Configuration
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash-lite

# Optional External API Keys (Mocks will be used if these are left blank)
DATA_GOV_API_KEY=
NDMA_SACHET_TOKEN=

# App Server Configuration
PORT=8080
NODE_ENV=development
DATABASE_FILE=kisaan_sahyog_db.json
JWT_SECRET=super_secret_jwt_kisaan_sahyog_token_12345
```

### 3. Install Dependencies
You can install dependencies for both the Express backend and the React frontend in a single step using the preconfigured root script:
```bash
npm run install-all
```
This triggers `npm install` for the root server and recursively runs `npm install` inside the `client/` subdirectory.

### 4. Run Locally (Development Mode)
To start both the Express API backend server and the Vite React frontend client concurrently, run:
```bash
npm run dev-all
```
This starts:
- **Express Server:** [http://localhost:8080](http://localhost:8080)
- **Vite React UI Client:** [http://localhost:5173](http://localhost:5173)

Open your browser and navigate to `http://localhost:5173` to launch Kisaan Sahyog.

---

## 6. Database Schema & Models

The database resides locally as a serialized JSON file (`kisaan_sahyog_db.json`). This structure makes deployment simple, zero-config, and transition-ready for production environments like PostgreSQL.

```json
{
  "farmers": {
    "farmer_default_123": {
      "farmer_id": "farmer_default_123",
      "name": "Ramesh Yadav",
      "phone": "+919876543210",
      "district": "Varanasi",
      "state": "Uttar Pradesh",
      "gps_lat": 25.3176,
      "gps_lon": 82.9739,
      "primary_crop": "Wheat",
      "land_bigha": 3.5,
      "irrigation": "borewell",
      "language": "en",
      "created_at": "2026-07-06T16:54:47.000Z",
      "last_active": "2026-07-06T16:54:47.000Z"
    }
  },
  "chat_sessions": {
    "session_example": {
      "session_id": "session_example",
      "farmer_id": "farmer_default_123",
      "started_at": "2026-07-06T16:54:47.000Z",
      "ended_at": null
    }
  },
  "messages": [
    {
      "message_id": "msg_example_1",
      "session_id": "session_example",
      "farmer_id": "farmer_default_123",
      "role": "farmer",
      "content": "What variety of wheat should I plant?",
      "content_en": "What variety of wheat should I plant?",
      "created_at": "2026-07-06T16:54:47.000Z"
    }
  ],
  "weather_alerts": [],
  "api_cache": {}
}
```

---

## 7. Weather Threshold Rules Engine

The weather agent uses a dedicated Rules Engine (`src/thresholds/weatherRules.js`) that compares incoming 7-day meteorological forecasts against predefined limits. When a rule is triggered, the system alerts the farmer and appends immediate action advice to the chat screen.

| Rule Name | Checked Field | Trigger Condition | Recommended Farmer Action | Severity |
| :--- | :--- | :--- | :--- | :--- |
| **Heatwave** | Max Temp ($^\circ$C) | $> 40^\circ$C for $\ge 2$ consecutive days | Provide extra irrigation. Keep cattle in shaded, well-ventilated shelters with clean drinking water. | `HIGH` |
| **Heavy Rain**| Precipitation (mm) | $> 50$ mm total within a single day | Ensure proper drainage in fields to prevent waterlogging. Delay planned fertilizer/pesticide spraying. | `HIGH` |
| **Storm** | Max Wind Speed | $> 60$ km/h | Secure crop supports, plastic tunnels, and farm equipment. Delay harvesting. Stay indoors. | `EXTREME` |
| **Frost Risk**| Min Temp ($^\circ$C) | $< 4^\circ$C | Cover sensitive seedlings/young crops. Apply light evening irrigation to raise soil temperature. | `HIGH` |
| **Drought** | Precipitation (mm) | $< 2$ mm total over $\ge 7$ consecutive days | Minimize evapotranspiration loss. Practice weeding to conserve soil moisture. Plan micro-irrigation. | `MEDIUM` |

---

## 8. API Reference

### Chatbot Endpoint
- **URL:** `/api/chat`
- **Method:** `POST`
- **Headers:** `Authorization: Bearer <token>`
- **Request Payload:**
  ```json
  {
    "farmer_id": "farmer_default_123",
    "message": "When should I sow wheat and is rain expected?",
    "session_id": "session_12345abc"
  }
  ```
- **Response Payload:**
  ```json
  {
    "session_id": "session_12345abc",
    "response_language": "en",
    "message": "Sow Wheat (variety HD-3086) between 10-25 November. Since heavy rainfall is expected this Tuesday, clear drainage channels and delay fertilizer application.",
    "structured_data": {
      "type": "combined_advisory",
      "crop_variety": "HD-3086",
      "sowing_window": "10-25 November",
      "fertiliser": "2 bags DAP per bigha",
      "msp_price": "Rs. 2275 per quintal (Season: Rabi)",
      "weather_key_risk": "Heavy rainfall on Tuesday",
      "weather_recommended_action": "Clear drainage channels and delay fertilizer application",
      "data_sources": ["ICAR Varieties", "MSP 2024-25", "Open-Meteo Forecast", "NDMA Sachet"]
    },
    "quick_replies": [
      "Show fertilizer schedule",
      "Check weather warning",
      "Mandi prices"
    ],
    "agents_used": ["crop_advisory", "weather"],
    "response_time_ms": 1250
  }
  ```

### Farmer Profile Endpoint
- **URL:** `/api/farmer/profile`
- **Method:** `GET` (Retrieves current profile) | `POST` (Updates profile details)
- **Request Payload (POST):**
  ```json
  {
    "name": "Ramesh Yadav",
    "phone": "+919876543210",
    "district": "Varanasi",
    "state": "Uttar Pradesh",
    "primary_crop": "Wheat",
    "land_bigha": "3.5",
    "irrigation": "borewell"
  }
  ```
- **Response Payload:**
  Returns the updated farmer profile including automatically resolved GPS coordinates (e.g. `gps_lat: 25.3176`, `gps_lon: 82.9739` for Varanasi).

### Weather Alerts Endpoint
- **URL:** `/api/farmer/alerts`
- **Method:** `GET`
- **Response Payload:**
  Returns an array of active, unseen weather alerts triggered for the farmer's location (compares Open-Meteo forecast and NDMA alerts).
- **URL:** `/api/farmer/alerts/dismiss`
- **Method:** `POST`
- **Response Payload:**
  ```json
  { "success": true, "message": "Alerts marked as seen." }
  ```
