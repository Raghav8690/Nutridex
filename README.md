# Nutridex: Intelligent Food Analysis

Nutridex is a web application that revolutionizes how you understand
your food. By leveraging Optical Character Recognition (OCR), Machine
Learning, and Generative AI, Nutridex analyzes food labels to provide
you with a comprehensive breakdown of ingredients and nutritional
information.

## 🌟 Features

### User Authentication

Secure user registration and login system.

### Dual Input Methods

-   **Scan:** Upload images of ingredient lists and nutrition facts
    panels.
-   **Manual Entry:** Manually input ingredient and nutrition data.

### Advanced OCR

Accurately extracts text from uploaded images using **easyocr** and
**paddleocr**.

### Machine Learning Analysis

-   Scores ingredients based on a trained model.
-   Calculates a nutritional score from the provided data.

### AI-Powered Summaries

Utilizes **Google's Gemini** to generate a concise, expert analysis of
the product's health profile.

### User History

Keeps a record of all your past analyses for easy tracking and
comparison.

## 🛠️ Tech Stack

### Backend

-   **Framework:** Django, Django REST Framework
-   **Authentication:** Simple JWT
-   **Database:** SQLite3 (default)

### ML/AI

-   **OCR:** easyocr, paddleocr
-   **ML:** scikit-learn, pandas, numpy
-   **AI Integration:** google-generativeai (Gemini)

### Frontend

-   **Framework:** React
-   **Styling:** Tailwind CSS
-   **API Client:** Axios
-   **Charting:** Chart.js
# 🚀 Getting Started

## Prerequisites

-   **Python 3.8+**
-   **Node.js and npm**

------------------------------------------------------------------------

## 🖥️ Backend Setup

### 1. Clone the repository:

``` bash
git clone https://github.com/raghav8690/nutridex.git
cd nutridex/backend
```

### 2. Create a virtual environment and activate it:

``` bash
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
```

### 3. Install dependencies:

``` bash
pip install -r requirements.txt
```

### 4. Run migrations:

``` bash
python manage.py migrate
```

### 5. Start the development server:

``` bash
python manage.py runserver
```

The backend will be running at **http://127.0.0.1:8000**.

------------------------------------------------------------------------

## 💻 Frontend Setup

### 1. Navigate to the frontend directory:

``` bash
cd ../frontend
```

### 2. Install dependencies:

``` bash
npm install
```

### 3. Start the development server:

``` bash
npm start
```

The frontend will be running at **http://localhost:3000**.

