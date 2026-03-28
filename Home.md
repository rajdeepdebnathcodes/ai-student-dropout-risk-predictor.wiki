= AI STUDENT DROPOUT RISK PREDICTOR =

== OVERVIEW ==

The AI Student Dropout Risk Predictor is a machine learning-based web application designed to analyze student academic behavior and predict the likelihood of dropout. The system classifies students into three categories: Low Risk, Moderate Risk, and High Risk.

Student dropout is a major challenge in educational institutions. This system uses Artificial Intelligence to identify at-risk students early, enabling timely intervention.

== OBJECTIVES ==

* Predict student dropout risk using machine learning
* Analyze academic and behavioral patterns
* Provide a simple and interactive user interface
* Deploy the system for real-world access

== DATASET ==

The system uses a synthetic dataset containing 20,000 student records.

Features used:

* Attendance Percentage
* Study Hours per Day
* Assignment Completion Percentage
* GPA
* Class Participation

These features are used to determine the dropout risk level.

== METHODOLOGY ==

The project follows a simple workflow:

* Data preparation and feature selection
* Model training
* Backend integration
* Frontend development
* Deployment

== MACHINE LEARNING MODEL ==

The system uses a Random Forest Classifier.

It analyzes student input data and predicts dropout risk based on learned patterns. The model is trained on the dataset and saved for use in real-time predictions.

== SYSTEM ARCHITECTURE ==

User → Frontend → Backend API → Machine Learning Model → Prediction → Display

The frontend collects input data, the backend processes it, and the model generates predictions which are shown to the user.

== IMPLEMENTATION ==

The system is built using:

* Python
* Flask (Backend)
* Scikit-learn (Machine Learning)
* Pandas and NumPy
* HTML, CSS, JavaScript (Frontend)

The backend handles prediction logic and communicates with the frontend.

== DEPLOYMENT ==

The application is deployed on the Render cloud platform and is accessible through a public web link.

The project is hosted on GitHub and automatically deployed using Render services.

== RESULTS ==

The system successfully predicts student dropout risk.

Outputs are displayed as:

* Low Risk (Green)
* Moderate Risk (Yellow)
* High Risk (Red)

This allows easy interpretation of results.

== CONCLUSION ==

The project demonstrates how machine learning can be used to predict student dropout risk effectively. It integrates AI, web development, and deployment into a complete system.

The system can be further improved by using real-world data and advanced models.