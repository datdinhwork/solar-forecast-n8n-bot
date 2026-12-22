# ☀️ Solar Daily Forecast Bot (n8n)

An n8n workflow that sends a **daily solar PV yield forecast** to Telegram every morning at 6:00 AM, with an AI-written summary and operation tips for O&M teams.

![Workflow](workflow.png)

## How it works

```mermaid
flowchart LR
    A[⏰ Schedule<br>6:00 AM daily] --> B[🌤 Open-Meteo API<br>irradiation, sunshine, rain]
    B --> C[🧮 Code node<br>yield calc + O&M rules]
    C --> D[🤖 OpenAI<br>writes the message]
    D --> E[📱 Telegram]
```

1. **Schedule Trigger**: runs every day at 6:00 AM (Asia/Ho_Chi_Minh).
2. **HTTP Request**: gets today's forecast from [Open-Meteo](https://open-meteo.com/) (free, no API key): shortwave radiation, sunshine duration, rain probability.
3. **Code (JavaScript)**:
   - Converts irradiation from MJ/m² to kWh/m².
   - Expected yield = `kWp × irradiation × PR` (sample plant: 1 MWp, PR 0.80).
   - Compares with the average day (4.8 kWh/m²).
   - Picks an O&M tip with **rule-based logic** (high rain chance → postpone panel cleaning; yield more than 20% below average → notify the client; otherwise monitor PR and inverter alarms).
4. **OpenAI (gpt-4o-mini)**: turns the numbers into a short, friendly Vietnamese message.
5. **Telegram**: sends it to the O&M chat.

## Design note: keep the logic out of the LLM

In early tests the LLM sometimes got the sign wrong ("15% lower" when it was +15%) or gave tips that didn't match the weather.
**Fix:** all calculations and decisions now happen in the Code node, and the LLM only rewrites the given facts into natural language. This makes the output reliable and easy to test.

## Example output

<img src="telegram.jpg" width="350">

## Setup

1. Install n8n: `npx n8n` → open http://localhost:5678
2. **Import from file** → `solar-daily-forecast.json`
3. Add credentials:
   - **OpenAI** API key
   - **Telegram** bot token (create a bot with [@BotFather](https://t.me/BotFather))
4. In the Telegram node, replace `YOUR_TELEGRAM_CHAT_ID` with your chat ID.
5. Optional: edit `kWp`, `PR`, `avgIrr` and the latitude/longitude in the HTTP Request URL for your own plant.
6. Turn the workflow **Active**.

## Tech stack
n8n · REST API (Open-Meteo) · JavaScript · OpenAI API · Telegram Bot API

## Author
**Đinh Đăng Tiến Đạt**,
[LinkedIn](https://www.linkedin.com/in/tiendatwork) · [GitHub](https://github.com/datdinhwork)
