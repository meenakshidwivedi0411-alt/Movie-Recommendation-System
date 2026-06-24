# 🎬 CineMatch — Movie Recommendation Web App

A content-based movie recommendation web app built with Flask, TF-IDF, and Cosine Similarity.  
Drop your `Movies.csv` in the project folder and you're ready to go.

---

## Project Structure

```
movie-recommender/
├── app.py              # Flask backend (recommendation logic + API routes)
├── requirements.txt    # Python dependencies
├── Movies.csv          # ← Place your dataset here
└── templates/
    └── index.html      # Frontend (single-page UI)
```

---

## Setup & Run

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Add your dataset

Copy your `Movies.csv` file into the `movie-recommender/` folder.  
The CSV must contain these columns: `title`, `overview`, `release_date`, `vote_average`, `vote_count`, `popularity`.

### 3. Run the app

```bash
python app.py
```

Then open **http://localhost:5000** in your browser.

---

## API Endpoints

| Method | Endpoint       | Description                                 |
|--------|---------------|---------------------------------------------|
| GET    | `/`           | Serves the web UI                           |
| POST   | `/recommend`  | Returns recommended movies as JSON          |
| GET    | `/suggest?q=` | Returns autocomplete suggestions as JSON    |

### POST `/recommend`

**Request body:**
```json
{ "movie": "The Godfather", "n": 10 }
```

**Response:**
```json
{
  "matched_title": "The Godfather",
  "recommendations": [
    {
      "title": "The Godfather Part II",
      "similarity_score": 0.8342,
      "year": "1974",
      "vote_average": 8.6,
      "overview": "In the continuing saga of..."
    }
  ]
}
```

---

## How It Works

1. Movie overviews are vectorized using **TF-IDF** (top 5000 features, English stop words removed).
2. A **Cosine Similarity** matrix is computed across all movies at startup.
3. When a user searches, the app finds the closest matching title and returns the top-N most similar movies ranked by score.
4. Partial and case-insensitive matching is supported for the search box.
