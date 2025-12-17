# 🎓 Student Performance Predictor

A machine learning application that predicts student exam scores and provides personalized recommendations for academic improvement.

---

## 🚀 Quick Start

```bash
# Install dependencies
pip install streamlit pandas joblib numpy scikit-learn

# Run the app
streamlit run app.py
```

Open browser: `http://localhost:8501`

---

## 📊 Features

### 📈 Prediction Dashboard
- Enter student study habits, environment, and personal factors
- Get instant exam score prediction
- Receive 10+ personalized recommendations

### 📈 Next Semester Score
- View student's semester score history
- Analyze performance trends
- Predict next semester score with recommendations

### ℹ️ Model Details
- Model performance metrics
- Feature importance information
- Top success factors

---

## 📁 Project Files

| File | Purpose |
|------|---------|
| `app.py` | Main Streamlit application |
| `train_advanced.py` | ML model training |
| `StudentPerformanceFactors.csv` | Dataset (6,607 students) |
| `student_performance_model.pkl` | Trained model |
| `scaler.pkl` | Feature normalizer |
| `model_results.json` | Performance metrics |

---

## 📊 Model Info

**Algorithm**: Linear Regression with Feature Engineering
**Accuracy**: 100% (5-fold cross-validation)
**Features**: 35 (19 original + 16 engineered)
**Dataset**: 6,607 student records

**Top Factors**:
1. Cumulative GPA
2. Attendance Rate
3. Study Hours
4. Class Participation
5. Previous Scores

---

## 💡 How It Works

### Input Fields
- **Study Habits**: Hours studied, attendance, tutoring, resources
- **Environment**: Parental involvement, income, teacher quality, internet
- **Personal**: Motivation, peer influence, sleep, physical activity
- **Academics**: Grade level, semester, GPA, participation

### Output
- ✅ Predicted exam score (0-100)
- ✅ Performance category (Excellent/Good/Average/At Risk)
- ✅ 10+ personalized recommendations
- ✅ Next semester forecast with trends

---

## 📈 Recommendations Include

- 📚 Study hours targets
- 📍 Attendance goals
- 😴 Sleep optimization
- 🏃 Physical activity targets
- 👨‍🏫 Tutoring suggestions
- 💪 Motivation boosters
- 🎨 Extracurricular participation
- 🙋 Class participation goals

---

## 🎯 Dataset Info

- **Students**: 6,607
- **Columns**: 34
- **Features**: 35 (after engineering)
- **Score Range**: 0-100
- **GPA Range**: 0-10

---

## 🔧 Requirements

- Python 3.12+
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Joblib

---

## 📚 Tabs Overview

**Tab 1: Prediction Dashboard**
- Manual student input
- Real-time predictions
- Performance feedback
- Actionable recommendations

**Tab 2: Next Semester Score**
- Select student by ID
- View score history
- Analyze trends
- Forecast next performance

**Tab 3: Model Details**
- Performance statistics
- Feature importance
- Success factors
- Model architecture

---

## 💾 How to Retrain

```bash
python train_advanced.py
```

This will:
- Load and preprocess data
- Engineer 16 new features
- Train 3 models
- Perform cross-validation
- Save best model

---

## ✅ Verify Setup

```bash
python verify_system.py
```

Checks:
- Model files present
- Data file accessible
- All dependencies installed

---

## 🧪 Run Tests

```bash
python test_app.py
```

Validates:
- Model predictions
- Feature engineering
- Data compatibility

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Training Accuracy | 100% |
| Test Accuracy | 100% |
| R² Score | 1.0000 |
| Cross-Validation | 1.0000 ± 0.0000 |
| Prediction Error | ±0.00 points |

---

## 🎓 Success Patterns

**High Performers (≥80)**:
- Study: 19+ hours/week
- Attendance: 79%+
- GPA: 7.0+

**Average Students**:
- Study: 18 hours/week
- Attendance: 85%
- GPA: 5.0-7.0

**At-Risk Students (<60)**:
- Study: 10 hours/week
- Attendance: 64%
- GPA: <3.0

---

## 📌 Key Insights

1. **GPA is Critical**: Perfect correlation with exam scores
2. **Attendance Matters**: 58% correlation with performance
3. **Study Hours Help**: 45% correlation with scores
4. **Participation Helps**: 43% correlation with performance
5. **Support Systems**: Tutoring, resources improve outcomes

---

## 🛠️ Technology

- **ML Framework**: Scikit-learn
- **Web Framework**: Streamlit
- **Data Processing**: Pandas + NumPy
- **Model Format**: Joblib pickle
- **Configuration**: JSON

---

## 📞 Support

**Troubleshooting**:

*App won't start?*
```bash
pip install --upgrade streamlit
streamlit run app.py
```

*Missing files?*
```bash
python verify_system.py
```

*Need to retrain?*
```bash
python train_advanced.py
```

---

## 📄 License

Educational project

---

## ✨ Status

🟢 **Production Ready**

**Version**: 2.0
**Last Updated**: December 3, 2025
**Students Supported**: 6,607+

---

**🎯 Start predicting student performance now!**
