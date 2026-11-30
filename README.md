# 🏙️ NYC Room Type Predictor

### Machine Learning | FastAPI | Scikit-learn | HTML | CSS | JavaScript

A Machine Learning-powered web application that predicts the type of Airbnb accommodation in New York City based on listing details, location, pricing, availability, and host activity.

The application integrates a trained Scikit-learn model with a FastAPI backend and an interactive frontend built using HTML, CSS, and JavaScript. It also displays prediction probabilities to help users understand the model's output.

---

## 🚀 Features

- **Machine Learning Prediction:** Predicts Airbnb room types using a trained Scikit-learn pipeline.
- **Interactive Web Interface:** Clean, responsive frontend with an NYC-inspired design.
- **FastAPI Backend:** Provides REST API endpoints for model predictions.
- **Input Validation:** Uses Pydantic to validate incoming prediction data.
- **Prediction Probabilities:** Displays probabilities for all three room categories.
- **Example Listings:** Try predefined NYC listing examples without manually entering data.
- **API Health Status:** Checks whether the backend API is accessible.
- **Real-Time Results:** Sends user inputs to the backend and displays prediction results dynamically.

## 🧠 Prediction Categories

The model predicts one of the following room types:

| Room Type | Description |
|---|---|
| Entire home/apt | Entire apartment or home |
| Private room | Private room within a property |
| Shared room | Shared accommodation |

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Backend | FastAPI |
| API Validation | Pydantic |
| Model Serialization | Joblib |
| Frontend | HTML5, CSS3, JavaScript |
| Dataset | NYC Airbnb 2019 |

## 📂 Project Structure

```text
NYC-ROOM-TYPE-PREDICTOR/
│
├── AB_NYC_2019.csv
│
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

## ⚙️ Machine Learning Workflow

The project follows a machine learning classification workflow:

1. **Data Collection:** Load the NYC Airbnb 2019 dataset.
2. **Data Preprocessing:** Prepare numerical and categorical features.
3. **Exploratory Data Analysis:** Explore listing distributions and feature relationships.
4. **Feature Engineering:** Prepare relevant listing attributes for model training.
5. **Model Training:** Train and evaluate classification models.
6. **Pipeline Creation:** Save the trained preprocessing and prediction pipeline.
7. **Model Serialization:** Export the pipeline using Joblib.
8. **Deployment:** Integrate the saved model with FastAPI.

The trained model is stored in `Model_Pipeline.pkl` and loaded by the backend for predictions.

## 🔄 Application Architecture

```mermaid
flowchart TD
    A["User"] --> B["HTML / CSS / JavaScript"]
    B --> C["Listing Details"]
    C --> D["FastAPI Backend"]
    D --> E["Pydantic Validation"]
    E --> F["Scikit-learn Model Pipeline"]
    F --> G["Room Type Prediction"]
    F --> H["Prediction Probabilities"]
    G --> I["JSON Response"]
    H --> I
    I --> B
    B --> J["Display Prediction Results"]
```

## 📊 Input Features

The application accepts the following listing attributes:

| Feature | Description |
|---|---|
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |
| Price | Price per night in USD |
| Minimum Nights | Minimum booking duration |
| Number of Reviews | Total listing reviews |
| Reviews Per Month | Average monthly reviews |
| Host Listings Count | Number of listings managed by the host |
| Availability 365 | Available days throughout the year |
| Neighbourhood Group | NYC borough |
| Neighbourhood | Specific neighbourhood |

## 💻 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/swopnil676/NYC-ROOM-TYPE-PREDICTOR.git
```

### 2. Navigate to the Project Directory

```bash
cd NYC-ROOM-TYPE-PREDICTOR
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install fastapi uvicorn pandas numpy scikit-learn joblib pydantic
```

## 📦 Requirements

The project requires Python 3.10+ and the following Python libraries:

- FastAPI
- Uvicorn
- Scikit-learn
- Pandas
- NumPy
- Joblib
- Pydantic
- Matplotlib
- Seaborn

### Install Dependencies

Clone the repository and install all required dependencies using:

```bash
pip install -r requirements.txt

## ▶️ Running the Application

### Step 1: Start the FastAPI Backend

Run the following command in your terminal:

```bash
uvicorn main:app --reload
```

The backend will run at:

```text
http://127.0.0.1:8000
```

### Step 2: Access FastAPI Documentation

Open your browser and visit:

```text
http://127.0.0.1:8000/docs
```

This opens the interactive Swagger API documentation.

### Step 3: Launch the Frontend

Open another terminal in the project directory:

```bash
python -m http.server 5500
```

Visit:

```text
http://127.0.0.1:5500
```

You can now enter listing details and generate predictions.

## 🔌 API Endpoints

The application provides the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Checks backend availability |
| POST | `/predict` | Predicts the Airbnb room type |

### Prediction Request Example

**POST** `/predict`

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

### Response Example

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

*Note: The probability values above are illustrative, not verified model output.*

## 🎯 Future Improvements

- Improve model performance through hyperparameter tuning.
- Add additional model evaluation visualizations.
- Implement interactive NYC neighbourhood maps.
- Add more advanced feature engineering.
- Improve deployment and API scalability.

## 👨‍💻 Author

**Swopnil Biswas**

Python Developer | AI/ML Engineer

- GitHub: https://github.com/swopnil676
- LinkedIn: https://www.linkedin.com/in/swopnilbiswas/

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built with Python, Machine Learning, and a passion for building intelligent applications.** 🚀
