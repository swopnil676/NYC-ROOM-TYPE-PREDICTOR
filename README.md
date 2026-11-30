# 🏙️ NYC Room Type Predictor

### End-to-End Machine Learning Web Application

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange?logo=scikitlearn)](https://scikit-learn.org/)
[![Render](https://img.shields.io/badge/Deployed%20on-Render-46E3B7?logo=render)](https://render.com/)

An end-to-end Machine Learning application that predicts the room type of Airbnb listings in New York City based on property characteristics, geographical location, pricing, reviews, and availability.

Built using **Python, Scikit-learn, FastAPI, HTML, CSS, and JavaScript**, this project combines Machine Learning with backend API development and an interactive frontend to deliver real-time predictions.

---

## 🌐 Live Demo

Try the deployed application:

| Service | Link |
|---|---|
| 🖥️ Live Website | [Open NYC Room Type Predictor](https://nyc-room-type-predictor-1-dp6t.onrender.com) |
| ⚡ Backend API | [Open FastAPI Backend](https://nyc-room-type-predictor-q75i.onrender.com) |
| 📚 API Documentation | [Swagger UI](https://nyc-room-type-predictor-q75i.onrender.com/docs) |
| 💻 GitHub Repository | [View Source Code](https://github.com/swopnil676/NYC-ROOM-TYPE-PREDICTOR) |

---

## ✨ Features

- **Machine Learning Prediction:** Predicts Airbnb room categories using a trained classification pipeline.
- **Three Prediction Categories:** Entire home/apt, Private room, and Shared room.
- **FastAPI Backend:** Provides REST API endpoints for real-time predictions.
- **Input Validation:** Uses Pydantic to validate incoming listing information.
- **Prediction Probabilities:** Returns probability scores for each predicted room category.
- **Interactive Frontend:** Responsive interface built with HTML, CSS, and JavaScript.
- **Example Listings:** Try predefined examples to explore the prediction functionality.
- **Model Pipeline:** Integrates preprocessing and the trained ML model into one serialized pipeline.
- **Cloud Deployment:** Frontend and backend deployed separately using Render.

## 🎯 Project Objective

The objective is to develop a multiclass classification system that identifies the room type of an Airbnb listing using structured property information.

The model predicts one of three categories:

| Room Type | Description |
|---|---|
| Entire home/apt | Entire apartment or house |
| Private room | Private room within a property |
| Shared room | Shared accommodation |

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Serialization | Joblib |
| Backend Framework | FastAPI |
| API Server | Uvicorn |
| Data Validation | Pydantic |
| Frontend | HTML5, CSS3, JavaScript |
| Deployment | Render |
| Version Control | Git, GitHub |

## 📊 Dataset

**Dataset:** NYC Airbnb Open Data (2019)

The dataset contains Airbnb listing information from New York City, including geographical coordinates, pricing, room types, reviews, host information, and availability.

- Total records: 48,895
- Input features: 10
- Target variable: `room_type`
- Classification type: Multiclass Classification

### Target Distribution

| Room Type | Records |
|---|---:|
| Entire home/apt | 25,409 |
| Private room | 22,326 |
| Shared room | 1,160 |
| **Total** | **48,895** |

## 🧠 Machine Learning Workflow

The project follows an end-to-end Machine Learning workflow:

1. **Data Collection:** Load the NYC Airbnb dataset.
2. **Data Cleaning:** Handle missing values and remove unnecessary columns.
3. **Exploratory Data Analysis:** Analyze distributions, relationships, and outliers.
4. **Feature Engineering:** Prepare numerical and categorical features.
5. **Data Preprocessing:** Apply imputation, scaling, and categorical encoding.
6. **Model Training:** Train multiple classification algorithms.
7. **Model Comparison:** Compare models using Accuracy and Macro F1-score.
8. **Hyperparameter Tuning:** Optimize Random Forest using RandomizedSearchCV.
9. **Model Evaluation:** Evaluate the final model on unseen test data.
10. **Model Serialization:** Save the complete pipeline using Joblib.
11. **API Development:** Integrate the model with FastAPI.
12. **Frontend Integration:** Connect the API with the interactive web interface.
13. **Deployment:** Deploy the application using Render.

## ⚙️ Data Preprocessing

The project uses Scikit-learn's `Pipeline` and `ColumnTransformer` to create a consistent preprocessing workflow.

### Numerical Features

- SimpleImputer — Median strategy
- StandardScaler — Feature scaling

### Categorical Features

- SimpleImputer — Most frequent strategy
- OneHotEncoder — Categorical encoding

The numerical and categorical transformations are combined using `ColumnTransformer`.

## 🤖 Machine Learning Algorithms

Four classification algorithms were compared:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier

### Model Comparison

| Algorithm | Accuracy | Macro F1-score |
|---|---:|---:|
| Logistic Regression | 65.9% | 52.2% |
| Decision Tree | 78.2% | 64.8% |
| Random Forest | 84.9% | 73.4% |
| Gradient Boosting | 85.0% | 70.5% |

### Final Model Selection

**Random Forest Classifier**

Random Forest was selected based on its higher Macro F1-score, which is important because the dataset has an imbalanced target distribution.

Hyperparameter tuning was performed using `RandomizedSearchCV` with:

- `n_iter = 10`
- `cv = 3`
- `scoring = 'f1_macro'`
- `random_state = 42`

### Final Model Performance

| Metric | Score |
|---|---:|
| Test Accuracy | 85.51% |
| Test Macro F1-score | 74.27% |

*These are the recorded results from the training notebook.*

## 🔄 Application Architecture

```mermaid
flowchart TD
    A["User"] --> B["HTML / CSS / JavaScript"]
    B --> C["Listing Input Form"]
    C --> D["FastAPI Backend"]
    D --> E["Pydantic Validation"]
    E --> F["Model_Pipeline.pkl"]
    F --> G["Preprocessing"]
    G --> H["Random Forest Classifier"]
    H --> I["Prediction + Probabilities"]
    I --> J["JSON Response"]
    J --> B
    B --> K["Display Results"]
```

## 📁 Project Structure

```text
NYC-ROOM-TYPE-PREDICTOR/
│
├── .vscode/
├── __pycache__/
│
├── AB_NYC_2019.csv
├── Model_Pipeline.pkl
│
├── nyc_airbnb_room_type_classification.ipynb
│
├── main.py
│
├── index.html
├── style.css
├── script.js
│
├── runtime.txt
├── requirements.txt
│
└── README.md
```

## 💻 Installation & Local Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/swopnil676/NYC-ROOM-TYPE-PREDICTOR.git
```

### 2. Navigate to the Project Directory

```bash
cd NYC-ROOM-TYPE-PREDICTOR
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```powershell
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Start the FastAPI Backend

```bash
uvicorn main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

### 7. Access API Documentation

```text
http://127.0.0.1:8000/docs
```

### 8. Run the Frontend

Open another terminal in the project directory:

```bash
python -m http.server 5500
```

Open the following URL:

```text
http://127.0.0.1:5500
```

Make sure the frontend API configuration points to your local backend when running locally.

## 🔌 API Endpoints

The FastAPI backend provides endpoints for API access and predictions.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend availability check |
| POST | `/predict` | Predict Airbnb room type |

### Example Prediction Request

```json
{
    "latitude": 40.7484,
    "longitude": -73.9857,
    "price": 120,
    "minimum_nights": 2,
    "number_of_reviews": 84,
    "reviews_per_month": 2.3,
    "calculated_host_listings_count": 1,
    "availability_365": 210,
    "neighbourhood_group": "Manhattan",
    "neighbourhood": "Midtown"
}
```

### Example Response

```json
{
    "Predicted_room_type": "Entire home/apt",
    "Probability": [
        0.85,
        0.12,
        0.03
    ]
}
```

*The probability values are illustrative examples.*

## ☁️ Deployment

The application is deployed on Render using two separate services.

**Frontend Deployment**

https://nyc-room-type-predictor-1-dp6t.onrender.com

**Backend Deployment**

https://nyc-room-type-predictor-q75i.onrender.com

**API Documentation**

https://nyc-room-type-predictor-q75i.onrender.com/docs

## 🔮 Future Improvements

- Improve minority-class prediction performance.
- Add SHAP-based model explainability.
- Implement interactive NYC geographical visualizations.
- Improve model performance through additional hyperparameter tuning.
- Add more detailed model evaluation dashboards.
- Enhance API security and deployment configuration.

## 👨‍💻 Author

**Swopnil Biswas**

Python Developer | AI/ML Engineer

- GitHub: [@swopnil676](https://github.com/swopnil676)
- LinkedIn: [Swopnil Biswas](https://www.linkedin.com/in/swopnilbiswas/)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built with Python, Machine Learning, and a passion for building intelligent applications.** 🚀

