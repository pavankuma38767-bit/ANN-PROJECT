# 🔮 Customer Churn Prediction System - Enhanced Edition

A modern, production-ready ML application that predicts customer churn using deep neural networks with an intuitive Streamlit interface.

## 🎯 Features

### ✨ **Modern UI/UX**
- Clean, professional interface with intuitive navigation
- Custom styling with gradient backgrounds and icons
- Responsive layout that works on all devices
- Multi-page interface (Predict, History, About)

### ✅ **Robust Reliability**
- Comprehensive input validation with detailed error messages
- Graceful error handling for model loading and predictions
- Input range validation (credit score 300-850, age 18-120, etc)
- User-friendly error reporting

### ⚡ **Performance Optimized**
- Smart caching to avoid redundant model loading
- Efficient TensorFlow predictions with GPU support
- Fast preprocessing using scikit-learn
- Optimized memory usage

### 📊 **Advanced Features**
- **Prediction History**: Track all predictions in session
- **Risk Assessment**: Visual risk indicators (Low/Medium/High)
- **CSV Export**: Download predictions for reporting
- **Confidence Visualization**: Progress bars showing probability
- **Personalized Recommendations**: Actionable insights for each prediction

## 🚀 Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run app_improved.py

# Visit: http://localhost:8501
```

## 📋 Project Structure

```
ANN-PROJECT/
├── app_improved.py          # Enhanced Streamlit app (RECOMMENDED)
├── app.py                   # Original version
├── requirements.txt         # Dependencies
├── model.h5                 # Trained neural network
├── label_encoder.pkl        # Gender encoder
├── one_hot_encoder.pkl      # Geography encoder
├── scaler.pkl              # Feature scaler
├── Churn_Modelling.csv     # Training data
├── experiment.ipynb        # Jupyter notebook
├── .streamlit/config.toml  # Theme config
├── README.md               # This file
└── Documentation/
    ├── START_HERE.md
    ├── QUICKSTART.md
    ├── IMPROVEMENTS.md
    └── ... (10+ guides)
```

## 🎮 How to Use

### 1. **Predict Tab** (Main Feature)
- Fill in customer information
- Get instant churn probability
- See risk level (Low/Medium/High)
- Get personalized recommendations

### 2. **History Tab**
- View all predictions
- See statistics
- Download as CSV

### 3. **About Tab**
- Model documentation
- Feature descriptions
- Use cases and privacy info

## 📊 Input Validation

- **Credit Score**: 300-850
- **Age**: 18-120 years
- **Tenure**: 0-10 years
- **Products**: 1-4 items
- **Balance & Salary**: Non-negative

## 🤖 Model Details

- **Type**: Deep Neural Network (DNN)
- **Framework**: TensorFlow/Keras
- **Input Features**: 11 customer attributes
- **Output**: Churn probability (0-1)
- **Training Data**: 10,000+ customer records

## 🎯 Risk Levels

- 🔴 **High Risk** (>70%): Customer very likely to churn
- 🟡 **Medium Risk** (30-70%): Monitor this customer
- 🟢 **Low Risk** (<30%): Customer likely to stay

## ⚡ Performance Features

- ✅ Smart caching for fast predictions
- ✅ Session-based history (no DB needed)
- ✅ GPU acceleration ready
- ✅ Efficient data preprocessing
- ✅ Optimized memory usage

## 🔒 Security & Privacy

- ✅ No data stored permanently
- ✅ Session-based predictions only
- ✅ No external API calls
- ✅ All processing local
- ✅ GDPR compatible approach

## 📚 Documentation

- **START_HERE.md** - Quick orientation
- **QUICKSTART.md** - 3-minute setup
- **IMPROVEMENTS.md** - Before/after comparison
- **MIGRATION.md** - Version migration
- **DEPLOYMENT_GUIDE.md** - Deployment options
- Plus 7+ more guides!

## 🛠️ Troubleshooting

### Port already in use
```bash
streamlit run app_improved.py --server.port 8502
```

### Dependencies missing
```bash
pip install -r requirements.txt --upgrade
```

### Model not loading
- Ensure model.h5 exists
- Check .pkl files in directory
- Verify TensorFlow installation

## 🚀 Deployment Options

### Local
```bash
streamlit run app_improved.py
```

### Streamlit Cloud (FREE)
1. Push to GitHub ✅
2. Go to https://share.streamlit.io
3. Deploy in 2 clicks!

### Docker
```bash
docker build -t churn-predictor .
docker run -p 8501:8501 churn-predictor
```

## 📈 Project Improvements

### vs Original
| Feature | Original | Enhanced |
|---------|----------|----------|
| Pages | 1 | 3 |
| Styling | Basic | Professional |
| Validation | None | Comprehensive |
| History | No | Yes |
| Export | No | Yes (CSV) |
| Error Handling | Limited | Robust |
| Documentation | Minimal | Complete |

## 🤝 Contributing

Feel free to:
- Report issues
- Suggest improvements
- Submit pull requests
- Share feedback

## 📄 License

This project is provided as-is for educational and business use.

## 🎓 Learn More

- **Streamlit**: https://docs.streamlit.io
- **TensorFlow**: https://www.tensorflow.org/
- **Scikit-learn**: https://scikit-learn.org/
- **Python**: https://www.python.org/

## 💬 Questions?

- Check **START_HERE.md** for quick answers
- See **README.md** for complete documentation
- Review **IMPROVEMENTS.md** for feature details

---

**Built with ❤️ using Streamlit, TensorFlow & Scikit-Learn**

*Version 2.0 | Production Ready | Last Updated: June 2024*
