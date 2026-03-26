# 🐟 AI-Driven Fish Catch Prediction System with Juvenile Risk Assessment

## 📌 Overview
This project is an AI-powered decision support system designed to support sustainable fisheries. It predicts:

- Fish availability (YES / NO)
- Catch quantity (kg)
- Juvenile fish risk (Low / Medium / High)

---

## 🚀 Live Demo
https://fish-ai-project.onrender.com

---

## 🧠 Features
- Environmental-based prediction
- ML models (Random Forest, Boosting, Hybrid)
- Juvenile risk classification
- Safe fishing suggestions
- Manual input testing

---

## 🤖 How AI Works

The system uses machine learning models trained on environmental and catch data.

1. Environmental inputs are processed:
   - Temperature
   - Salinity
   - Dissolved Oxygen
   - Historical Catch

2. Models used:
   - Random Forest → main prediction
   - Boosting → improved accuracy
   - Hybrid → combined decision
   - Juvenile Model → risk classification

3. Output:
   - Predicts fish availability
   - Estimates catch quantity
   - Classifies juvenile risk

4. Decision Layer:
   - Combines all outputs
   - Suggests safe fishing zones if risk is high

---

## ⚙️ Inputs
- Latitude
- Longitude
- Temperature (°C)
- Salinity (PSU)
- Dissolved Oxygen (mg/L)
- Previous Catch (kg)

---

## 🤖 Models
- Random Forest
- Gradient Boosting
- Hybrid Model
- Juvenile Risk Model

---

## 🧪 Example Inputs

### LOW
Latitude: 17.6  
Longitude: 83.2  
Temperature: 24  
Salinity: 32  
Dissolved Oxygen: 7.5  
Previous Catch: 80  

---

### MEDIUM
Latitude: 17.6  
Longitude: 83.2  
Temperature: 29  
Salinity: 36  
Dissolved Oxygen: 5.5  
Previous Catch: 180  

---

### HIGH
Latitude: 17.6  
Longitude: 83.2  
Temperature: 33  
Salinity: 40  
Dissolved Oxygen: 3.0  
Previous Catch: 300  

---

## 📊 Outputs

The system provides:

- Fish Availability → YES / NO
- Catch Quantity → Estimated in kg
- Juvenile Risk → Low / Medium / High
- Advisory → Fishing allowed / restricted
- Safe Zone Suggestion → If risk is high

---

## ▶️ Run Locally
pip install -r requirements.txt  
streamlit run src/app.py  

---

## ☁️ Deploy (Render)

Build Command:
pip install -r requirements.txt  

Start Command:
streamlit run src/app.py --server.port \$PORT --server.address 0.0.0.0  

---

## 🎯 Use Cases
- Sustainable fishing
- Marine protection
- Decision support

---

## 👨‍💻 Author
Nithin  
https://github.com/Ni7H1N  

---

## ⭐ Final Note
This project helps balance fish catch and ecosystem safety using AI.
