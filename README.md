AI-Powered Movie Recommendation System
Project Overview

The AI-Powered Movie Recommendation System is a web application that provides personalized movie recommendations using Machine Learning. Users can search for movies, view detailed information, receive AI-based recommendations, and manage their favorite movies through a simple and user-friendly interface.

The recommendation engine is built using the Surprise library with the SVD (Singular Value Decomposition) algorithm and is trained on the MovieLens Latest Small dataset. Movie details such as posters, release year, plot, and IMDb ratings are retrieved using the OMDb API.

Features
User Registration and Login
Secure Session Management
Movie Search by Title
AI-Based Movie Recommendations
IMDb Ratings
Movie Posters
Release Year and Genre Information
Movie Plot Description
Favorites Management
User Profile
Responsive User Interface
Technologies Used
Frontend
HTML5
CSS3
JavaScript
Backend
Python
Flask
Machine Learning
Scikit-Surprise
SVD Recommendation Algorithm
Data Processing
Pandas
Joblib
API
OMDb API
Dataset
MovieLens Latest Small Dataset
Project Structure
Movie-Recommendation-System
│
├── app.py
├── recommedation.py
├── train_model.py
├── dataset/
│   ├── movies.csv
│   └── ratings.csv
├── models/
│   └── svd_model.pkl
├── static/
│   ├── css/
│   └── js/
├── templates/
├── requirements.txt
└── README.md
How It Works
Users register and log in.
Users search for a movie by title.
Movie information is retrieved from the OMDb API.
The recommendation engine predicts personalized movie recommendations using the SVD algorithm.
Users can browse recommendations and save movies to their favorites.
Future Enhancements
MongoDB Database Integration
Personalized Recommendations Based on User History
Similar Movie Recommendations
Trending Movies
Top Rated Movies
Watchlist Feature
Movie Reviews and Ratings
Responsive Mobile Design
License

This project is developed for educational purposes and personal learning.
