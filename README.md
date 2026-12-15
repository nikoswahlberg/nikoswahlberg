# Hi, I'm Nikos Wahlberg 👋

I'm a Master's student at **Aalto University**, working where **energy markets meet computational finance**.

🎯 **Open to:** Master's thesis positions and trainee or analyst roles for 2027 in energy trading, market analysis and quantitative finance.

### 🚀 Background

- 🔭 **MSc in Advanced Energy Solutions** at Aalto University, majoring in Energy Systems and Markets with a minor in Computational Finance and Risk Management.
- 📊 **Research:** As a Research Assistant at Aalto, quantified the short-run price response of electricity demand across six Finnish customer sectors, building a Python pipeline on Fingrid, ENTSO-E and FMI data and applying OLS regression across temperature regimes. Key finding: the price response of electrically heated apartments is statistically significant and strengthens below 0 °C, while EV charging is structurally price-inelastic.
- 🛠️ **Data Engineering:** Completed an intensive training program at Skillio in ETL pipelines, Azure, Databricks and GenAI. Built an Azure Databricks medallion pipeline (bronze → silver → gold) feeding Power BI, and LLM chatbots on Azure AI Foundry.
- 💡 **Energy Optimization:** Previously managed energy efficiency and IoT-based heating optimization projects across the Nordics at **Danfoss Climate Solutions (Leanheat)**, and built Airtable tools for daily operations management, with reporting views for customers, leadership and sales.
- 🏭 **Operations:** Earlier, Foreman at **Neste's Kilpilahti oil refinery**.

### 💻 Featured Projects

- ⚡ **[Nordic Power Brief](https://github.com/nikoswahlberg/Nordic-Power-Brief)** — automated morning brief for the Finnish day-ahead market. A GitHub Actions job pulls ENTSO-E prices, validates them, solves the optimal schedule for a 1 MW / 2 MWh battery exactly with dynamic programming, and publishes the P&L report to GitHub Pages. No server, no database.
- 📈 **[Limit Order Book Simulator (C++20)](https://github.com/nikoswahlberg/Order-book)** — matching engine modeled on a power-exchange order book, with price-time priority, limit and market orders, and O(1) average cancellation. Sustains 10,4 million events/s with 83 ns median matching latency on a single Apple M3 Pro core; the same engine is compiled to WebAssembly for an in-browser demo.
- 🔋 **[30 MW BESS Revenue & Investment Analysis](https://github.com/nikoswahlberg/30-MW-BESS-Analytics)** — state-of-charge simulation of a 30 MW / 36 MWh battery across Finnish reserve markets (FCR-N, FCR-D, mFRR) on Fingrid data, valued with a 20-year DCF. A 2026 stress test re-runs the case on H1-2026 prices: capacity prices fell 59–78 % and project IRR drops from 32,5 % to about 4 %.
- 🌬️ **[Finnish Wind Capture Price Analysis](https://github.com/nikoswahlberg/Capture-Price-Analysis)** — ENTSO-E pipeline measuring the cannibalization effect: wind capture price against the baseload price, plus an hourly heatmap of battery charge and discharge windows.
- 🏦 **[Loan Default Risk Model](https://github.com/nikoswahlberg/loan-risk-analysis)** — logistic regression vs. gradient boosting on loan-level data, with stratified cross-validation for an imbalanced target, leaky columns identified and excluded, and tests run in CI.

🔒 Also in progress, not public yet: a BRP trading simulation (wind, residential load and BESS under the three-position framework), a Nordic electricity price dashboard with ARIMA forecasting, and FastAPI agentic services.

### 📚 Relevant Coursework

- **Energy:** Energy Markets, Power Systems, Electricity Distribution and Markets, Smart Grid, Energy System Modelling and Optimization, Renewable Energy Engineering.
- **Finance:** Financial Risk Management with Derivatives (1 & 2), Machine Learning in Financial Risk Management, Investment Science.
- **Statistics:** Prediction and Time Series Analysis, probability and statistics with **R**.

### 🛠 Tech Stack

- **Languages:** Python, SQL (PostgreSQL), C/C++, R, Swift, MATLAB.
- **Data & ML:** pandas, NumPy, scikit-learn, Plotly, matplotlib, entsoe-py.
- **Engineering:** ETL pipelines, REST APIs, FastAPI, Docker, Git, GitHub Actions, pytest, CMake, WebAssembly (Emscripten).
- **Cloud & BI:** Microsoft Azure, Azure AI Foundry, Databricks, Power BI, BigQuery.
- **Market data:** ENTSO-E Transparency Platform, Fingrid Open Data, FMI.
- **Business tools:** Airtable (custom ERP), Salesforce.

### 📫 Connect with me

- 📍 Based in **Helsinki, Finland**
- 🔗 [LinkedIn](https://linkedin.com/in/nikos-wahlberg)
- 🎾 **Off-duty:** on the tennis court, and building [String Tracker](https://github.com/nikoswahlberg/string-tracker), an iPhone app that tells me when to restring.
