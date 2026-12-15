📌 Project Overview

WeatherScope-API is a lightweight Python tool that fetches live meteorological conditions for any city worldwide using RESTful JSON APIs—requiring no API keys.

It demonstrates two-step REST API chaining:

Geocoding Lookup: Resolves a human-readable city name (e.g., Mumbai) into geographic coordinates (latitude and longitude) via the Open-Meteo Geocoding API.

Weather Telemetry: Queries the Open-Meteo Forecast API using those coordinates to retrieve real-time temperature, relative humidity, and wind speed metrics.

✨ Key Features

🌍 Dynamic City Geocoding: Converts any city input into precise latitude and longitude coordinates via https://geocoding-api.open-meteo.com/v1/search.

🌡️ Live Weather Telemetry: Fetches current temperature (°C), relative humidity (%), and wind speed at 10m (km/h) via https://api.open-meteo.com/v1/forecast.

🔑 Zero API Key Required: Uses Open-Meteo's open-access endpoints for instant setup and testing.

🛡️ Safe Input Validation: Handles unrecognized or missing city names gracefully before attempting coordinate extraction.

🛠️ Tech Stack

Core Language: Python 3.10+

HTTP Client: requests

Data Format: JSON

Environment: Jupyter Notebook (API.ipynb) & VS Code

📂 Repository Structure

WeatherScope-API/
├── API.ipynb           # Jupyter Notebook with geocoding and live weather lookup functions
├── requirements.txt    # Python environment dependencies
├── LICENSE             # MIT License
└── README.md           # Project documentation


🚀 Quick Start Guide

Clone the repository:

git clone https://github.com/RjRitesh07/WeatherScope-API.git
cd WeatherScope-API


Set up a virtual environment:

python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate


Install required packages:

pip install -r requirements.txt


Run the notebook:

jupyter notebook API.ipynb


Enter any city name when prompted to view live weather conditions:

Enter city name.. Mumbai
26.7 °C
62 %
8.3 km/h


🔮 Future Enhancements

Error Handling: Add try/except blocks and response.raise_for_status() for network timeouts and invalid city inputs.

CLI / Streamlit App: Package the lookup functions into an interactive command-line tool or Streamlit dashboard with 7-day forecast charts.

📄 License

Distributed under the MIT License. See LICENSE for more information.
