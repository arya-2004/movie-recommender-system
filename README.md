🎬 Movie Recommender System

A content-based movie recommendation engine that uses Natural Language Processing (NLP) to suggest movies based on user preference.

🚀 Live DemoCheck out the app here: https://movie-recommender5.streamlit.app/

🧠 How it Works:
This project uses a Content-Based Filtering approach.Data Preprocessing: Cleaned the TMDB 5000 movies dataset, merging credits and movies.Text Vectorization: Converted tags (genres, keywords, cast, crew) into vectors using CountVectorizer.Similarity Calculation: Used Cosine Similarity to calculate the mathematical distance between every movie.Recommendation: When a user selects a movie, the system finds the 5 closest vectors in a 5,000-dimensional space.


🛠️ Tech 
StackLanguage: Python 3.12
Frontend: StreamlitLibraries: Pandas, NumPy, Scikit-LearnAPI: TMDB API (for real-time poster fetching)


📁 Project Structureapp.py: The main Streamlit application script.movie_recommender.ipynb: The Jupyter notebook containing EDA and model building.similarity.pkl: Compressed similarity matrix (using float32 for optimization).movie_dict.pkl: Processed movie data for the frontend
