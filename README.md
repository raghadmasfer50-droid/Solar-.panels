# Solar-.panels
Smart system that adjusts solar panel angles based on sun position - Al Kharj, Saudi Arabia
# 🌞 Solar Panels Tracker | نظام تتبع الألواح الشمسية

A smart system that automatically adjusts solar panel angles based on real-time sun position and weather data.

نظام ذكي يضبط زاوية الألواح الشمسية تلقائياً بناءً على موقع الشمس والطقس في الوقت الفعلي.

-----

## 📍 Location | الموقع

**Al Kharj, Saudi Arabia** (Lat: 24.1556, Lon: 47.3346)

-----

## ⚙️ How It Works | كيف يعمل

1. Fetches real-time weather data from [Open-Meteo API](https://open-meteo.com/)
1. Reads current **solar radiation** and **wind speed**
1. Calculates the optimal **panel elevation angle** based on radiation
1. Stops panel movement automatically if wind speed exceeds **50 km/h** (safety)

-----

## 📡 Data Used | البيانات المستخدمة

|Parameter             |Source        |
|----------------------|--------------|
|Solar Radiation (W/m²)|Open-Meteo API|
|Wind Speed (10m)      |Open-Meteo API|
|Panel Angle (°)       |Calculated    |

-----

## 🧮 Angle Calculation | حساب الزاوية

```
elevation = radiation > 0 ? Math.min(90, radiation / 10) : 0
```

- If radiation = 0 → panel angle = 0° (flat)
- If radiation = 500 W/m² → panel angle = 50°
- Maximum angle = 90°

-----

## 🛑 Safety Feature | ميزة الأمان

If wind speed > 50 km/h → panels stop moving to prevent damage.

-----

## 🚀 Usage | الاستخدام

```bash
node index.js
```

-----

## 📦 Dependencies | المكتبات

- Node.js
- Open-Meteo API (free, no key required)
