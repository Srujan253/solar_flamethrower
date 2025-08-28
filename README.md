🌱 AI-Powered Crop Disease Early Warning System
📌 Problem Statement

20–30% crop yield loss in India is due to late disease detection.

Farmers in rural areas often lack access to agri-scientists or extension officers.

Even when diseases are identified, farmers receive generic, non-localized advice.

👉 There is a need for a simple, low-cost, farmer-friendly tool that detects crop diseases early and provides actionable, localized solutions.

💡 Solution Overview

Farmers can upload a photo of their crop (leaf, fruit, or stem) via:

Mobile/Web App (smartphone users)

WhatsApp Chatbot (low-tech farmers)

The system:

Detects disease type (e.g., leaf blight, rust, pest attack).

Assesses severity (early / moderate / severe).

Provides localized remedies in text/voice (vernacular language).

Sends preventive alerts using weather + soil data (e.g., fungal risk after rains).

✨ Key Features

AI/ML Crop Image Recognition → CNN-based deep learning model.

Chatbot Integration → Farmers get instant responses in vernacular languages (Hindi, Kannada, Telugu, Bengali).

Offline Mode → Stores image & syncs later.

Farmer Knowledge Hub → Browse remedies by symptoms (offline support).

Preventive Alerts → Combines weather + soil data to warn before diseases spread.

🛠️ Tech Stack
Frontend

Flutter / React Native → Mobile/Web App (Android support).

Backend

Node.js + Express → REST APIs.

AI/ML Model

TensorFlow / PyTorch → CNN model trained on:

PlantVillage Dataset

Indian Govt. Agriculture Datasets

Integrations

WhatsApp Bot → Twilio / Meta WhatsApp Business API.

Language Support → Google Translate API + TTS for voice messages.

Weather Data → IMD (India Meteorological Department) API.

Database → MongoDB / Firebase (farmer profiles, remedies, images).

🌍 Impact

20–30% yield saved with timely detection.

Works for low-tech farmers (WhatsApp + vernacular support).

Promotes organic & affordable farming practices.

Builds a national database of crop disease trends → useful for researchers & govt.

🚀 Hackathon Edge

✅ AI + Agriculture = High Social Impact.

✅ Vernacular + WhatsApp bot → Farmer-friendly.

✅ Uses real-world datasets → Demo-ready prototype.

✅ Scalable to pan-India.

📂 Project Structure
AI-Crop-Disease-EWS/
│── frontend/         # React Native / Flutter app
│── backend/          # Node.js + Express APIs
│── model/            # TensorFlow / PyTorch CNN model
│── dataset/          # PlantVillage + Indian datasets
│── chatbot/          # WhatsApp integration (Twilio / Meta API)
│── docs/             # Research papers, reports, PPTs
│── README.md

⚙️ How It Works

📷 Farmer uploads crop image (via app or WhatsApp).

🤖 AI Model detects disease & severity.

🧾 Farmer receives remedy + preventive steps (vernacular text/voice).

☁️ Weather & soil data integration → alerts sent proactively.

📊 Future Scope

Integrate Soil Health Cards for personalized solutions.

Crowdsourced dataset expansion (farmers contribute crop images).

Marketplace integration → Farmers can directly purchase suggested remedies.

🧑‍🤝‍🧑 Team & Contributions

AI/ML Engineers → Model training & optimization.

Web/App Developers → Farmer-friendly frontend.

Backend Developers → APIs, databases, integrations.

Domain Experts → Agriculture knowledge + remedies.
