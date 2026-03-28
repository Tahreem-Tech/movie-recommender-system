# Movie Recommendation System

A machine learning application that recommends similar movies based on content filtering.

## Overview
This project uses the TMDB 5000 movies dataset to find similarities between movies using Cosine Similarity. The interface is built with Streamlit and fetches real-time posters from the TMDB API.

## Technical Stack
- Python
- Pandas & Scikit-learn
- Streamlit
- Pickle (for model storage)

## Files
- `app.py`: Web application code.
- `movie-recomended-system.ipynb`: Model training and data cleaning.
- `movies_dict.pkl`: Processed data.
- `similarity.pkl`: Similarity matrix.