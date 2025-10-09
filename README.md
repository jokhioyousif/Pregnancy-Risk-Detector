# 🤰 Pregnancy Risk Detector

An **AI-powered maternal health screening tool** built with **Streamlit** and **Machine Learning**, designed to predict potential pregnancy risks based on key medical indicators.  
The app provides early awareness to help users make informed health decisions — **not as a medical diagnosis tool**, but as an intelligent support system for preventive care.

---

## 🌟 Features

- 🧠 **AI-Driven Predictions** — Uses a trained ML model (`pregnancy_risk_detector.pkl`) to classify high or low risk.  
- 🩺 **Multi-Tab Health Input** — Capture vitals, lab metrics, and medical history through an interactive interface.  
- 🎨 **Beautiful Modern UI** — Black background with medical-blue theme and glowing highlights for better readability.  
- 📊 **Custom Styling with CSS** — Medical cross pattern, gradient sliders, animated buttons, and sidebar statistics.  
- 🧾 **Educative Sidebar** — Displays maternal health facts, risk factors, and prevention tips for awareness.  
- 🛡️ **Local Model Prediction** — Fully offline inference using `joblib`-loaded model.  

---

🧩 Tech Stack
Component	Technology
Frontend UI	Streamlit
Machine Learning	scikit-learn, joblib
Styling	Custom CSS (Google Fonts, gradient UI)
Data Handling	NumPy, Pandas

⚙️ Installation
1️⃣ Clone the Repository
bash
Copy code
git clone https://github.com/jokhioyousif/pregnancy-risk-detector.git
cd pregnancy-risk-detector
2️⃣ Install Dependencies
bash
Copy code
pip install -r requirements.txt
3️⃣ Add the Trained Model
Make sure your model file pregnancy_risk_detector.pkl is placed in the project root directory.

(You can train or load your own model using scikit-learn.)

4️⃣ Run the Streamlit App
bash
Copy code
streamlit run app.py
Then open the app in your browser at:

http://localhost:8501

📁 Project Structure
bash
Copy code
📦 pregnancy-risk-detector
 ┣ 📜 app.py                     # Main Streamlit app
 ┣ 📜 pregnancy_risk_detector.pkl # Trained ML model
 ┣ 📜 requirements.txt           # Dependencies
 ┣ 📜 README.md                  # Documentation
 
🧮 Input Parameters
Category	Variables
Vitals	Age, Systolic BP, Diastolic BP, Body Temp, Heart Rate
Health Metrics	Blood Sugar, BMI, Mental Health
Medical History	Previous Complications, Preexisting Diabetes, Gestational Diabetes

🔍 Prediction Output
Risk Level	Description
🟢 Low Risk	No immediate concern detected. Continue regular prenatal care.
🔴 High Risk	Potential complications detected. Seek professional medical advice.

⚠️ Disclaimer
⚕️ This application is for educational and awareness purposes only.
It does not replace professional medical consultation, diagnosis, or treatment.
Always consult a qualified healthcare provider regarding your health.

💡 Future Improvements
✅ Integrate live health sensor data (IoT)

✅ Add multilingual support

✅ Deploy on Streamlit Cloud or Hugging Face Spaces

✅ Model retraining with real anonymized datasets

❤️ Credits
Developed by Muhammad Yousif
Empowering maternal health through AI.

🪪 License
This project is licensed under the MIT License — you are free to use, modify, and distribute it.
