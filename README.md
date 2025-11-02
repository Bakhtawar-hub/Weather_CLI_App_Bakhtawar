# Weather_CLI_App_Bakhtawar
Python CLI app to fetch and visualize real-time weather data
# 🌍 Advanced Weather CLI Application — by **Bakhtawar Bhatti**

### 🎯 Project Overview
This project is my **Week 5 Mega Challenge** for the **Python Development Course (PITP)** at  
**The University of Modern Sciences, Tando Muhammad Khan, Sindh, Pakistan**,  
under the guidance of **Sir. Uzaif Talpur**.

The **Weather CLI App** fetches and displays real-time weather data for any city using the  
**OpenWeatherMap API**, showing temperature, humidity, local time, and smart outfit suggestions.  
It also includes colorful CLI output and a weather visualization graph.

---

### ⚙️ Features
- 🌦️ Real-time temperature, humidity & weather condition  
- 🕒 Local time of the city (using datetime + timezone)  
- 🧠 Smart outfit and weather tips  
- 💾 Automatic JSON + CSV file saving  
- 🎨 Colorful terminal output using the `rich` library  
- 📊 Weather data visualization using `matplotlib`  
- 🌆 Supports multiple cities input  

---

### 🧩 Technologies Used
| Library | Purpose |
|----------|----------|
| `requests` | Fetching data from the API |
| `json` | Parsing and saving API response |
| `datetime` | Managing UTC and local time |
| `matplotlib` | Creating temperature & humidity charts |
| `pandas` | Saving summary data in CSV |
| `rich` | Adding colors and tables in CLI output |


---

### 🧠 Methodology / Working Principle

The working of this Weather CLI Application follows a simple and structured process:

1. **User Input**  
   The program starts by asking the user to enter one or more city names.  
   If no city is entered, the default city “Karachi” is used automatically.

2. **API Request**  
   The app connects to the **OpenWeatherMap API** using the `requests` library.  
   It sends the city name and API key to fetch **real-time weather data** in JSON format.

3. **Data Extraction**  
   From the API response, the following key parameters are extracted:  
   - Temperature (°C)  
   - Humidity (%)  
   - Weather condition (e.g., Clear, Rain, Cloudy)  
   - Local time (calculated using timezone offset)

4. **Data Display**  
   The extracted information is displayed in a **colorful CLI table** using the `rich` library.  
   The app also gives **smart outfit or weather tips** based on temperature and humidity.

5. **File Handling**  
   The full API response is saved in a **JSON file** and summarized data in a **CSV file**,  
   following the format:  

