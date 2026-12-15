<div align="center">

  <h1>🌦️ WeatherScope-API</h1>
  
  <p>
    <strong>Real-Time Global Weather & Geocoding Lookup using Python and Open-Meteo REST APIs</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Requests-2.31+-2CA5E0?style=for-the-badge&logo=python&logoColor=white" alt="Requests" />
    <img src="https://img.shields.io/badge/Open--Meteo-REST_API-orange?style=for-the-badge" alt="Open-Meteo API" />
    <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" />
  </p>

</div>

---

## 📌 Project Overview

**WeatherScope-API** is a lightweight Python tool that fetches live meteorological conditions for any city worldwide using RESTful JSON APIs—requiring **no API keys**.

It demonstrates two-step REST API chaining:
1. **Geocoding Lookup:** Resolves a human-readable city name (e.g., *Mumbai*) into geographic coordinates (`latitude` and `longitude`) via the **Open-Meteo Geocoding API**.
2. **Weather Telemetry:** Queries the **Open-Meteo Forecast API** using those coordinates to retrieve real-time temperature, relative humidity, and wind speed metrics.

---

## ✨ Key Features

* **🌍 Dynamic City Geocoding:** Converts any city input into precise latitude and longitude coordinates via `https://geocoding-api.open-meteo.com/v1/search`.
* **🌡️ Live Weather Telemetry:** Fetches current temperature (`°C`), relative humidity (`%`), and wind speed at 10m (`km/h`) via `https://api.open-meteo.com/v1/forecast`.
* **🔑 Zero API Key Required:** Uses Open-Meteo's open-access endpoints for instant setup and testing.
* **🛡️ Safe Input Validation:** Handles unrecognized or missing city names gracefully before attempting coordinate extraction.

---

## 🛠️ Tech Stack

* **Core Language:** Python 3.10+
* **HTTP Client:** `requests`
* **Data Format:** JSON
* **Environment:** Jupyter Notebook (`API.ipynb`) & VS Code

---

## 📂 Repository Structure

```text
WeatherScope-API/
├── WeatherScope-API.ipynb           # Jupyter Notebook with geocoding and live weather lookup functions
├── requirements.txt    # Python environment dependencies
├── LICENSE             # MIT License
└── README.md           # Project documentation
```

---

## 🚀 Quick Start Guide

1. **Clone the repository:**
   ```bash
   git clone https://github.com/RjRitesh07/WeatherScope-API.git
   cd WeatherScope-API
   ```

2. **Set up a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install required packages:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the notebook:**
   ```bash
   jupyter notebook API.ipynb
   ```
   Enter any city name when prompted to view live weather conditions:
   ```text
   Enter city name.. Mumbai
   26.7 °C
   62 %
   8.3 km/h
   ```

---

## 🔮 Future Enhancements

* **Error Handling:** Add `try/except` blocks and `response.raise_for_status()` for network timeouts and invalid city inputs.
* **CLI / Streamlit App:** Package the lookup functions into an interactive command-line tool or Streamlit dashboard with 7-day forecast charts.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.
