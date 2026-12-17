# Movie Recommendation System

A content-based movie recommender that suggests films based on a movie you like or the genres you enjoy, built with Python, scikit-learn and Streamlit. It uses 10,000 top-rated movies from TMDB and shows the recommendations with their posters.

Built by Team **DataNauts** for the *Information Retrieval and Web Analytics (IT3041)* module at the Sri Lanka Institute of Information Technology (SLIIT), 2023.

---

## What it does

The app offers two ways to get recommendations:

**1. "More like this" (by movie title)**
Pick a movie you like, and the app returns the 5 most similar movies, with posters.

**2. "Best of a genre" (by genre)**
Pick a genre, such as Crime or Comedy, and the app returns the 5 highest-rated movies in that genre.

A poster carousel at the top shows popular titles, using a custom Streamlit component.

## How it works

**Dataset:** [Top Rated TMDB Movies (10K)](https://www.kaggle.com/datasets/ahsanaseer/top-rated-tmdb-movies10k) from Kaggle. It has 10,000 movies (up to July 2022), with title, genre, language, overview, popularity, release date, average vote and vote count.

**Title-based recommendations** (`Content-based.ipynb`)
1. Combine each movie's **overview and genres** into one text description.
2. Turn the descriptions into vectors with a **CountVectorizer** (10,000 features, English stop words removed).
3. Compute the **cosine similarity** between every pair of movies.
4. For a selected movie, return the 5 movies with the highest similarity.

**Genre-based recommendations** (`Genre-Content.ipynb`)
1. Clean the genre column (fill missing values).
2. Build **TF-IDF** vectors of genres and compute the genre similarity matrix.
3. For the selected genres, keep the movies that match all of them and rank them by **average rating** (TMDB vote average).

**App** (`Movie Recommendation System.py`)
- Loads the saved models (`.pkl` files) produced by the notebooks.
- Fetches each movie's poster from the **TMDB API**.
- Shows results in a 5-column layout with **Streamlit**.

## Tech stack

| Area | Tools |
| --- | --- |
| Data and ML | Python, pandas, NumPy, scikit-learn (CountVectorizer, TF-IDF, cosine similarity) |
| App | Streamlit, TMDB API (posters) |
| Poster carousel | Custom Streamlit component (Svelte, TypeScript) |

## Project structure

```
Movie-Recommendation-System/
├── moviesData.csv                    Dataset (10,000 TMDB movies)
├── Content-based.ipynb               Title-based model → movies_list.pkl, similarity.pkl
├── Genre-Content.ipynb               Genre-based model → genre_movie_list.pkl, genre_cosine_sim.pkl
├── Movie Recommendation System.py    Streamlit app
├── frontend/                         Poster carousel component (Svelte)
└── DataNauts.pdf                     Full project report
```

## Run it locally

**1. Install the requirements**

```bash
git clone https://github.com/AzmarahRizvi/Movie-Recommendation-System.git
cd Movie-Recommendation-System
pip install pandas numpy scikit-learn streamlit requests
```

**2. Build the models**

Run both notebooks (`Content-based.ipynb` and `Genre-Content.ipynb`). They create four `.pkl` files, which aren't stored in the repo because of their size.

**3. Add a TMDB API key**

Get a free key from [themoviedb.org](https://www.themoviedb.org/settings/api) and set it as an environment variable:

```bash
export TMDB_API_KEY=your_key_here
```

**4. Start the app**

```bash
streamlit run "Movie Recommendation System.py"
```

## Report

The full project report, covering the background, methodology, preprocessing steps and screenshots, is in [`DataNauts.pdf`](DataNauts.pdf).

## Team DataNauts

| Member | Student ID |
| --- | --- |
| **Azmarah Rizvi** (F.A. Rizvi) | IT21468360 |
| W.P.U. Senevirathna | IT21924750 |
| N.W.B.S. Nanayakkara | IT21329760 |
| S.M.R.S.B. Samarakoon | IT21276200 |

Thanks to our lecturers, Dr. Lakmini Abeywardhana and Mr. Samadhi, and our lab instructor, Mr. Derick, for their guidance.

## Possible improvements

- Use TF-IDF or sentence embeddings for the title-based model, to better capture similar plots.
- Combine content similarity with popularity and ratings in a hybrid score.
- Add collaborative filtering, using user ratings, for personalised recommendations.
- Deploy the app on Streamlit Community Cloud.
