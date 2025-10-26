🎬 Movie Recommender System
📘 Overview

This project is a content-based movie recommender system built using Python, Pandas, Scikit-learn, and Streamlit.
It suggests similar movies based on textual metadata and visualizes recommendations with movie posters fetched via the TMDB API.

📂 Dataset

The dataset is taken from Kaggle:
👉 TMDB 5000 Movie Dataset

It consists of two files:

tmdb_5000_movies.csv

tmdb_5000_credits.csv

Both datasets were merged and cleaned for this project.

⚙️ Data Preprocessing

Merged movies and credits datasets using movie_id.

Removed unnecessary columns not required for analysis.

Handled missing/null values.

Extracted useful features like:

genres

keywords

cast

crew

overview

Combined these features into a single “tags” column.

Converted text data into vectors using CountVectorizer.

Calculated cosine similarity between movie vectors to identify related movies.

🧠 Recommendation Logic

When a user selects a movie:

The system finds the most similar movies using cosine similarity.

Retrieves their movie IDs.

Uses the TMDB API to fetch movie posters dynamically.

💻 Frontend (Streamlit)

The app interface is built using Streamlit:

Allows users to select any movie title.

Displays top recommended movies.

Shows poster images of recommended titles fetched via TMDB API.

🧩 Tech Stack

Python 🐍

Pandas, NumPy

Scikit-learn (for vectorization & similarity)

Streamlit (for web interface)

TMDB API (for movie poster retrieval)
