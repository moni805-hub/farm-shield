
# 🐄 FarmShield

### Protecting Livestock. Empowering Farmers. Building Resilience.

FarmShield is a planned AI-assisted livestock resilience platform for dairy farmers. It is designed to help farmers identify heat-stress conditions early, understand potential disease-exposure context, and organize preventive actions before productivity or animal-welfare losses occur.

**Project status: Early-stage prototype / In development.**  
FarmShield is an individual project under active development. The application has not yet been fully implemented, validated, or deployed. Features described below represent the planned MVP roadmap.

---

## 🚨 The Problem

Dairy farmers face growing pressure from extreme heat, humidity, changing weather patterns, and animal-health risks.

Heat stress can affect livestock welfare and dairy productivity. However, weather forecasts, animal observations, and disease-outbreak information are often available through separate sources.

Farmers need a simple way to connect these signals and make timely preventive decisions.

FarmShield aims to bridge this gap through one integrated livestock-resilience dashboard.

---

## 💡 Our Solution

FarmShield is designed to bring environmental data, animal-level indicators, and preventive recommendations into a single farmer-friendly dashboard.

The platform is organized around three goals:

| Goal | What it means |
|---|---|
| **Predict** | Identify potential heat-stress and environmental-risk conditions early |
| **Prevent** | Provide clear cooling, hydration, and biosecurity recommendations |
| **Protect** | Support informed decisions that protect animal welfare and farm productivity |

FarmShield is intended as a **decision-support and early-warning tool**, not a veterinary diagnostic or treatment system.

---

## ✨ Planned MVP Features

| Feature | Purpose | Status |
|---|---|---|
| 🐄 Farm Command Center | Centralized livestock dashboard | Planned |
| 🌡️ THI Calculator | Calculate Temperature-Humidity Index from weather data | Planned |
| 📊 Animal Risk Monitoring | Show individual animal heat-risk indicators | Planned |
| ☀️ Heatwave Simulator | Demonstrate changing heat conditions for evaluation | Planned |
| 💧 Cooling Recommendations | Prioritize cooling, shade, water, and ventilation actions | Planned |
| 🥛 Productivity Calculator | Provide illustrative milk-impact estimates | Planned |
| 🌍 Disease Information Radar | Display public animal-health event context | Planned |
| 🛡️ Biosecurity Checklist | Guide preventive farm-management actions | Planned |
| 📱 Responsive Dashboard | Support desktop and mobile use | Planned |

All features are planned and must be implemented and tested before being presented as operational.

---

## 🧠 How FarmShield Will Work

1. **Farm registration:** The farmer enters farm location, herd size, and livestock details.
2. **Environmental monitoring:** The app retrieves temperature, humidity, precipitation, and wind data.
3. **Risk assessment:** FarmShield calculates THI and applies transparent prototype risk rules.
4. **Early warning:** The dashboard highlights conditions that may require attention.
5. **Preventive action:** It displays cooling recommendations and biosecurity checklists.
6. **Monitoring:** The farmer records interventions and reviews changes over time.

---

## 🌡️ Heat-Stress Approach

FarmShield will initially use the Temperature-Humidity Index (THI), a widely used indicator for assessing heat-stress conditions in dairy cattle.

The prototype will calculate THI using:

\[
THI = (1.8 \times T + 32) - (0.55 - 0.0055 \times RH) \times (1.8 \times T - 26)
\]

Where:

- \(T\) = air temperature in °C
- \(RH\) = relative humidity in %

Planned risk bands:

| THI range | Prototype risk level |
|---:|---|
| Below 68 | Low |
| 68–71 | Mild |
| 72–79 | Moderate |
| 80–89 | High |
| 90+ | Extreme |

These thresholds are prototype heuristics and must be reviewed with veterinary and dairy-production experts before real-world use.

---## 🥛 Milk Production Impact

FarmShield is designed to help farmers understand the possible productivity impact of heat stress and preventive cooling actions.

The platform will provide **illustrative milk-impact estimates**, not guaranteed production predictions.

### Inputs

The milk-impact estimate may consider:

- Current and forecast Temperature-Humidity Index (THI)
- Duration of heat exposure
- Animal breed, age, and lactation stage
- Baseline daily milk yield
- Heat-stress risk score
- Cooling actions taken
- Water access and shade availability
- Feeding schedule

### Calculation Approach

For the MVP, FarmShield will use a transparent, rule-based estimate:

1. Calculate the animal’s heat-stress risk score.
2. Estimate the potential productivity impact based on the risk level and exposure duration.
3. Estimate the portion of potential loss that may be avoided through timely cooling, shade, water access, and ventilation.
4. Display the result as an illustrative range, not a precise prediction.

### Example Output

> **Cow #7 — Heat-stress risk: High**  
> Estimated potential milk impact without intervention: 1.8–2.4 L today  
> Estimated milk protected with cooling intervention: 1.2–1.6 L today  
> Estimated value protected: ₹54–₹72  
> Confidence: Medium  
>   
> *This is an illustrative prototype estimate and does not guarantee actual milk production.*

### Why It Matters

Heat stress can reduce feed intake and milk yield in dairy cattle. Research cited in FAO-related literature found that each additional hour of exposure above 26°C was associated with an approximately 0.5% reduction in daily milk yield. [FAO/AGRIS](https://agris.fao.org/search/en/providers/122436/records/675abfbc0ce2cede71d00e22)

FarmShield uses this relationship only as context for illustrative estimates. Actual milk production depends on breed, health, nutrition, management, lactation stage, and many other farm-specific factors.

### Important Limitation

FarmShield does **not** predict exact milk yield. The productivity calculator is a decision-support feature intended to help farmers compare the potential value of preventive action against its cost.

## 🌍 Disease-Exposure Context

FarmShield plans to display public animal-disease event information alongside local weather and farm context.

Potential inputs include:

- Nearby reported disease events
- Disease type and affected species
- Distance from the farm
- Local temperature and humidity
- Rainfall and standing-water potential
- Vector-suitability indicators
- Species match
- Vaccination and biosecurity context

The platform will present an **exposure-risk estimate**, not a diagnosis.

Example output:

> **Disease exposure risk: Elevated**  
> A relevant disease event was reported within the surrounding region. Warm and humid conditions may increase vector activity. Review biosecurity practices, monitor animals closely, and consult a veterinarian if symptoms appear.

---

## 🛠️ Proposed Technology Stack

| Technology | Purpose |
|---|---|
| Next.js | Web application framework |
| TypeScript | Type-safe development |
| Tailwind CSS | Responsive interface design |
| Supabase | Planned authentication and PostgreSQL database |
| Open-Meteo | Planned weather-data integration |
| Recharts | Data visualization |
| React Leaflet | Planned geographical visualization |
| Vercel Analytics / PostHog | Planned product analytics |

The final technology stack will be updated based on the technologies actually implemented.

---

## 🏗️ Proposed Architecture

```text
                FARMER
                  |
                  v
        FARMSHIELD DASHBOARD
                  |
                  v
             DATA COLLECTION
                  |
        +---------+---------+
        |                   |
        v                   v
   WEATHER DATA        FARM DATA
        |                   |
        +---------+---------+
                  |
                  v
            RISK ASSESSMENT
                  |
        +---------+---------+
        |                   |
        v                   v
     HEAT RISK       DISEASE CONTEXT
        |                   |
        +---------+---------+
                  |
                  v
      PREVENTIVE RECOMMENDATIONS
                  |
                  v
       FARMER ACTION & REVIEW
```

This diagram represents the proposed architecture, not an implemented system.

---

## 🚀 Getting Started

FarmShield is currently under development. The runnable source code, setup instructions, and environment-variable template will be added as implementation progresses.

Planned setup:

```bash
git clone [https://github.com/your-username/farmshield-livestock-resilience.git](https://github.com/your-username/farmshield-livestock-resilience.git)
cd farmshield-livestock-resilience
npm install
cp .env.example .env.local
npm run dev
```

---

## 🔐 Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
OPEN_METEO_API_BASE=[https://api.open-meteo.com/v1](https://api.open-meteo.com/v1)
NEXT_PUBLIC_POSTHOG_KEY=your_posthog_key
```

Do not commit real API keys, database credentials, or service-role keys.

---

## 📊 Demo Data

The planned demo will use a simulated 20-cow dairy farm, synthetic animal readings, and a curated disease-event dataset.

Live weather data is planned through Open-Meteo. Disease-event context is planned using public animal-health information or a clearly labeled demo dataset.

---

## ⚠️ Limitations and Disclaimer

FarmShield is an early-stage prototype.

- It does **not** diagnose animal diseases.
- It does **not** replace veterinary advice.
- Heat-risk and disease-risk outputs are prototype estimates.
- Disease-event data may be delayed, incomplete, or unavailable.
- Users should consult a qualified veterinarian for suspected illness or urgent animal-health concerns.
- The platform must not be used as the sole basis for medical, financial, or animal-welfare decisions.

---

## 📚 Data Attribution

- Weather data: [Open-Meteo](https://open-meteo.com/)  
  Open-Meteo API data is provided under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. Attribution is required. [184][186][192]

- Animal-disease context: [WOAH WAHIS](https://wahis.woah.org/)  
  WAHIS is WOAH’s global reference platform for official information on WOAH-listed and emerging animal diseases. [189][191]

---

## 🗺️ Roadmap

### Phase 1: MVP
- Authentication and onboarding
- Farm dashboard
- THI calculation
- Animal heat-risk cards
- Open-Meteo weather integration
- Cooling recommendations
- Basic disease-event display

### Phase 2: Intelligence
- Heatwave forecasting
- Disease exposure-risk model
- Milk-impact calculator
- Intervention tracking
- Biosecurity scoring

### Phase 3: Field Readiness
- Offline-first mode
- Multilingual voice assistant
- Wearable-sensor integration
- Veterinary network
- Dairy-cooperative and government dashboards

---

## 👥 Project

FarmShield is currently an individual early-stage project.
## Project owner [Individual Project]
## Project Status [Early stage development]
