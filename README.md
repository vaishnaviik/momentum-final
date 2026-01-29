# 🚀 Momentum

> **A web-based personal AI health assistant that turns raw fitness data into clear insights and timely alerts.**

Momentum connects with **Google Fit**, visualizes health trends, and sends background notifications when something looks unusual — all **without requiring a mobile app**.

---

## 📌 Table of Contents
- [Problem](#-problem)
- [Solution](#-solution)
- [Features](#-features)
- [How It Works](#-how-it-works)
- [Tech Stack](#-tech-stack)
- [Setup](#️-setup)
- [Why Momentum](#-why-momentum)
- [Future Scope](#-future-scope)

---

## ❗ Problem

Most fitness apps only show numbers.

**Steps, calories, heart rate, sleep** — all shown separately and hard to understand.

As a result:
- Users don’t know what’s *normal* or *abnormal*
- Important health patterns are missed
- Problems are noticed too late
- Data feels useless unless constantly checked

> Raw data alone does not help people stay healthy.

---

## 💡 Solution

**Momentum** provides a **personal AI assistant** for fitness data.

Instead of dumping numbers, Momentum:
- Pulls real data from **Google Fit**
- Understands daily and weekly activity patterns
- Explains trends in **simple language**
- Helps users notice unhealthy changes early

> ⚠️ Momentum does **not** provide medical advice.  
> It focuses on awareness and early signals.

---

## ✨ Features

### 🔐 Google Authentication
- Secure **Google OAuth 2.0**
- No passwords stored
- Session-based authentication

### 📊 Health Dashboard
Displays last **7 days** of:
- Steps  
- Calories burned  
- Average heart rate  
- Sleep data  
- Height and weight  

Data is shown using clean charts and summaries.

### 🧠 AI Fitness Chatbot — **Tom**
Momentum includes an AI-powered fitness chatbot named **Tom**.

Tom can:
- Answer fitness-related questions
- Explain activity summaries
- Help users understand alerts and goal progress

Example questions:
- *How active was I this week?*
- *Am I meeting my goals?*
- *Why did I get this alert?*

> Tom focuses only on fitness insights and does **not replace medical professionals**.

### 🧩 Smart Data Handling
- Handles missing or zero values from Google Fit
- Uses average-based estimation
- Keeps graphs smooth and readable

### 🚨 Risk-Sensitive Alerts & Notifications
- Browser push notifications
- Works even when the site is closed
- Powered by **Service Workers**

Alerts are sent when:
- Unusual or risky activity patterns are detected
- Daily or weekly activity goals are incomplete

### 🎨 Clean UI
- Interactive charts using **Chart.js**
- Simple, distraction-free layout
- Easy-to-read trends

---

## 🔄 How It Works

1. User logs in with Google  
2. Momentum requests permission to access Google Fit data  
3. Backend fetches fitness data from Google APIs  
4. Data is cleaned and processed on the server  
5. Frontend requests processed data  
6. Dashboard displays charts and summaries  
7. **Tom explains insights and alerts**  
8. **Risk-sensitive notifications are triggered**

---

## 🛠 Tech Stack

### Frontend
- HTML
- CSS
- JavaScript
- Chart.js

### Backend
- Node.js
- Express
- Axios
- express-session

### APIs & Tools
- Google OAuth 2.0
- Google Fit API
- Google People API
- Web Push API
- Service Workers

---

## ⚙️ Setup

### 1️⃣ Clone the Repository
```bash
git clone <repo-url>
cd momentum

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Environment Variables

Create a `.env` file in the root directory:

```
CLIENT_ID=your_google_client_id
CLIENT_SECRET=your_google_client_secret
REDIRECT_URI=http://localhost:3000/auth/google/callback

VAPID_PUBLIC_KEY=your_vapid_public_key
VAPID_PRIVATE_KEY=your_vapid_private_key
```

### 4️⃣ Run the Server

```bash
node server.js
```

Open **[http://localhost:3000](http://localhost:3000)** in your browser.

---

## ⭐ Why Momentum

* No mobile app required
* Works like a native app in the browser
* Background notifications
* Focuses on insights, not just numbers

---

## 🔮 Future Scope

* AI-based health insights
* Personalized recommendations
* Emergency alerts
* More wearable integrations

---

## 🏁 Momentum matters.

* Real API integration
* Fully working OAuth flow
* Live dashboard
* Push notifications enabled
* Clean and usable UI

**This is Momentum** — built on movement, designed for health.

