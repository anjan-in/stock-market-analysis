# stock-market-analysis
A lightweight, interactive web application to manage and visualize a stock portfolio. It fetches data from a provided API and renders:
- A Chart section for time-series visualization of stock data
- A List section displaying stocks with bookValue and profit
- A Detail section showing a selected stock's summary, profit, and bookValue

## Features

- Chart section
  - Renders a chart based on data fetched from the provided API
  - Time-range controls (e.g., 1D, 1W, 1M, 3M, 1Y, All)
  - Re-renders the chart when a range button is clicked or when a different stock is selected

- List section
  - Displays all stocks in your portfolio with bookValue and profit
  - Each item is clickable to update the chart to that stock

- Detail section
  - Shows name, profit, bookValue, and a short summary from the API for the selected stock

- Responsive design
  - Chart + List panel on the main area, Detail panel below the Chart
  - On narrow viewports, sections stack for readability

- Data flow
  - Fetch stock list from an API
  - Fetch stock time-series data for chart ranges
  - Always display the most current data as user interacts
 
- /portfolio: GET a list of stocks with metrics
- /stock/:symbol/data?range=<range>: GET time-series data for a stock
- /stock/:symbol/summary: GET detailed information for a stock

## Tech Stack

- Frontend: React (hooks), TypeScript optional, or vanilla JS as desired
- Charting: Chart.js, Recharts, D3.js, or any preferred charting library
- Styling: CSS Modules / Styled Components / Tailwind (optional).
- Node.js
- Express

## Setup

1. Install dependencies
   - npm install
2. Run the server
   - node src/server.js
   - or npm start (if a start script is provided).

## Data Model (in-memory)

- portfolio: Array of stocks with static metrics
- price history: Generated or mocked time-series data per symbol

## Extending

- Swap in a real data source or database
- Add authentication, logging, error handling, and input validation
- Introduce caching for performance
