# Tucnox Weather Dashboard

Tucnox Weather Dashboard is a responsive weather web app with city search, geolocation, forecast tables, Chart.js visualizations, a global weather map, and a Gemini-powered chatbot.

## Features

- Current weather search by city
- Geolocation-based default weather lookup
- Celsius/Fahrenheit unit toggle
- Five-day forecast charts and detailed three-hour forecast table
- Chart.js bar, doughnut, polar, radar, line, and scatter visualizations
- World view map page
- Weather-aware chatbot with Gemini fallback responses
- Static frontend with no build step

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML5, CSS3, JavaScript |
| UI | Bootstrap, jQuery |
| Charts | Chart.js |
| Weather Data | OpenWeather API |
| Chatbot | Gemini API |
| Deployment | Static hosting |

## Project Structure

```text
.
|-- assets/         Images and icons
|-- css/            Page and component styles
|-- js/             Weather, chatbot, and runtime env scripts
|-- api/env.js      Runtime environment endpoint for supported hosts
|-- index.html      Landing page
|-- dashboard.html  Main weather dashboard
|-- table.html      Forecast table and chatbot page
|-- worldview.html  Global weather map page
`-- README.md
```

## Environment Variables

Use `.env.example` as the reference:

```env
OPENWEATHER_API_KEY=
GEMINI_API_KEY=
```

For local static usage, place `.env` in the project root. For hosted usage, configure the same keys in the hosting provider and expose them through the included runtime environment endpoint.

## Run Locally

Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
npx serve .
```

Then open:

```text
http://localhost:3000
```

## Pages

| Page | Purpose |
| --- | --- |
| `index.html` | Entry page |
| `dashboard.html` | Current weather, charts, search, and geolocation |
| `table.html` | Detailed forecast table and chatbot |
| `worldview.html` | World weather map |
