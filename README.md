# 🌦 Weather App

A lightweight **Weather Application** built using **vanilla JavaScript**, focused on learning asynchronous programming and working with external APIs.  
The app fetches real-time weather data using the **Open-Meteo API** and presents it in a clean, mobile-friendly interface.

---

## 🚀 Live Demo
👉 https://mayank332k.github.io/wether-appv1/

---

## ✨ Features
- Uses browser **geolocation** to detect the user’s location
- Fetches live **temperature**, **wind speed**, and **timezone**
- Clean and minimal UI
- Fully **responsive** (works well on mobile devices)
- Manual refresh button
- Fallback to a default city (**Mumbai**) if location access is denied

---

## 🛠 Tech Stack
- **HTML**
- **CSS**
- **JavaScript (ES6+)**
- **Open-Meteo Weather API**

---

## ⚙️ How It Works
1. When the app loads, it requests the user’s location using `navigator.geolocation`.
2. If permission is granted, latitude and longitude are extracted.
3. These coordinates are sent to the **Open-Meteo API**.
4. The API responds with current weather data.
5. The UI updates with temperature, wind speed, and timezone.
6. If location access is denied, the app automatically switches to a default location (Mumbai).

---

## 📌 Learning Outcomes
- Understanding asynchronous JavaScript
- Working with browser APIs (Geolocation)
- Fetching and handling data from external APIs
- Updating UI dynamically using JavaScript
- Building responsive layouts

---

## 📷 Screenshot
_Add a screenshot of the app here for better presentation._

---

## 👤 Author
**Mayank Singh**  
CS Student | Web Developer  
Learning by building real-world projects 🚀

---

## ⭐ Feedback
If you found this project useful, feel free to ⭐ the repository.
