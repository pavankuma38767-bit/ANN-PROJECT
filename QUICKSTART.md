# 🚀 Quick Start Guide

## Installation & Setup (3 minutes)

### 1️⃣ Open Command Prompt / PowerShell
```bash
cd "Your\Project\Path"
```

### 2️⃣ Install Dependencies (First Time Only)
```bash
pip install -r requirements.txt
```

### 3️⃣ Run the App
```bash
streamlit run app_improved.py
```

### 4️⃣ Access in Browser
```
http://localhost:8501
```

---

## 🎮 First Use

1. **Enter customer details** in the organized form
2. **Click "🔮 Predict Churn"** to get predictions
3. **View results** with risk assessment
4. **Check History tab** to track all predictions
5. **Export to CSV** for reporting

---

## ⚠️ Troubleshooting

### Port 8501 already in use?
```bash
streamlit run app_improved.py --server.port 8502
```

### Module not found?
```bash
pip install -r requirements.txt --upgrade
```

### Model files not found?
- Ensure these exist in project folder:
  - model.h5
  - label_encoder.pkl
  - one_hot_encoder.pkl
  - scaler.pkl

---

## 📚 Documentation
- START_HERE.md - Overview
- README.md - Complete guide
- IMPROVEMENTS.md - What's new

---

**Ready to predict churn?** Run the app and get started! 🚀
