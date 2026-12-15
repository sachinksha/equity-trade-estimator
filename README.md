
# Equity Trade Estimator & Simulator 📈

A sleek, purely client-side web application built to simulate equity trades and estimate expenses, net profit, and stop-loss margins for the Indian stock market. 

**Live App Here:** [https://equity-trade-estimator.sachinkiranshah.com/](https://equity-trade-estimator.sachinkiranshah.com/)

**Developer Documentation:** [https://sachinksha.github.io/equity-trade-estimator/](https://sachinksha.github.io/equity-trade-estimator/)

This tool is designed for precise risk management and profit planning. It perfectly mimics complex brokerage tax structures (Brokerage, STT, Exchange Txn Fees, GST, SEBI charges, Stamp Duty, and DP charges) to give you the exact Net P/L you can expect from a trade.

---

## Key Features

* **Dynamic Two-Way Binding:** Adjust your desired Net Profit %, Absolute Profit (₹), or Target Price, and watch the other variables reverse-calculate instantly.
* **Risk Management (Stop Loss):** Define your maximum acceptable absolute loss and the program will calculate the exact Stop Loss price required.
* **Independent Leg Calculation:** Expense simulation is modeled strictly after standard ledger logic (referencing `CN Exp Wrkg.xlsx`), splitting the Buy and Sell transactions into separate entries to ensure penny-perfect rounding for Stamp Duty, STT, and GST. 
* **History Queue:** Temporarily stores your last 10 simulation runs for easy comparison.
* **Privacy First:** 100% client-side computation; your trades are never sent anywhere. The site counts anonymous page views with Cloudflare Web Analytics (no cookies, no personal data).
---

## Tech Stack

* **Framework:** Vue 3 (Composition API)
* **Language:** TypeScript
* **Build Tool:** Vite
* **Testing:** Vitest (Built strictly using Test-Driven Development)
* **Styling:** Pure CSS (Variables, Flexbox, Grid) — zero inline styles.
* **Deployment:** Cloudflare Pages (builds on every push to `main`)

---

## Getting Started

To run this project locally, you will need [Node.js](https://nodejs.org/) installed on your machine.

### 1. Installation
Clone the repository and install the dependencies:
```bash
npm install

```

### 2. Development Server

Start the Vite development server:

```bash
npm run dev

```

The application will be available at `http://localhost:5173`.

### 3. Running Tests (TDD)

This project was built using Test-Driven Development. To run the math, logic, and state management test suites:

```bash
npm run test

```

---

## Configuration: Updating Taxes & Brokerage

Financial rules, government taxes, and broker fees change over time. The application is designed to be easily configurable without digging into the core component logic.

To update any tax percentages, flat fees, or DP charges, simply edit the configuration file located at `src/constants/fees.config.ts`.

```typescript
// Example snippet from src/constants/fees.config.ts
export const BROKERAGE_CONFIG = {
  delivery: {
    brokerageFlat: 0.01,          
    sttPercentage: 0.001,         
    txnChargePercentage: 0.0000307, 
    // ... update variables here as rules change
    dpCharge: 15.34,              
  }
};

```

Because the reverse-calculators utilize the forward-math functions dynamically, updating this single file will automatically update all forward and reverse estimations across the entire app.

---

## How to Use the App

1. **Trade Setup:** Enter the Script Symbol, Trade Type (Delivery or Intraday), Average Buy Price, and Quantity.
2. **Estimator Board:**
* Move the Target slider, type a Target Price, or enter an exact "Desired Net Profit (₹)".
* Use the Stop Loss section to determine your exit point by adjusting the Max Loss % or "Max Acceptable Loss (₹)".


3. **Save & Compare:** Click "Save to History Queue" to lock the estimation into the right-hand sidebar. The form will clear for your next entry.
4. **Reload:** Click on any previously saved card in the sidebar to load its exact configuration back into the main estimator board.

---

## Versions

Each release has a version number (`version` in package.json) and a git tag like `v1.2.0`. The estimator shows it at the foot of the page, with the exact commit in its tooltip. Every push to `main` still deploys; the commit tells those deploys apart, and the version names the releases worth naming.

- **Patch** (1.0.**1**): fixes only.
- **Minor** (1.**1**.0): something new or changed that users would notice.
- **Major** (**2**.0.0): breaks something users had: saved estimates or shared links.

To release, with everything committed: `npm version patch` (or `minor`, `major`) updates package.json, commits and tags it; then `git push --follow-tags`. Pushing a tag on its own never deploys.

## License

Copyright (C) 2026 Sachin Kiran Shah.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Third-party libraries keep their own licences.
