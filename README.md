# Flight-Autonomous-Disruption-Recovery

**Digital Disruption & Rebooking Chaos:** When flights are cancelled (due to weather or IT outages), manual rebooking systems fail.^^ **Passengers are left stranded because digital "self-service" flows often break under high load, requiring thousands of manual interventions.**

## I. System Architecture

### 1. The Predictor Agent

- Uses historical data, real-time weather APIs, and air traffic feeds
  - Dataset: `flight_data_2024`
  - 
- Use Machine Learning Model to predict the *probability* and *duration* of a delay.

### 2. The Crew-Coordinator Agent

- An agent tasked with checking crew legal working hours (FAA/CASA regulations) and "negotiating" shifts to ensure a backup crew is available.
