# Spotify Music Database — Relational to NoSQL Migration

A full end-to-end database migration project built for the NoSQL Database course.  
We take a real-world Spotify music dataset, load it into a relational PostgreSQL database, migrate it to MongoDB with meaningful data transformations, validate the result, and build visualizations on top of the NoSQL data.

**Group members:** Tijana Avramoska & Nikolina Ilievska

---

## What This Project Does

1. Loads the Spotify 600k tracks dataset into a normalized 5-table PostgreSQL schema
2. Migrates the top 50,000 most popular tracks (and their artists/genres) to MongoDB
3. Computes derived fields during migration: `mood_label`, `decade`, `duration_min`, `track_count`
4. Validates the migration by comparing record counts, checksums, and field-level spot checks
5. Builds 6 visualizations from MongoDB data only

---

## Dataset

**Spotify Dataset 1921–2020, 600k+ Tracks**  
Source: https://www.kaggle.com/datasets/yamaerenay/spotify-dataset-19212020-600k-tracks

Download and save both files to your Google Drive:
- `tracks.csv` — 586,672 rows, 20 columns
- `artists.csv` — 1,162,095 rows, 5 columns

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| PostgreSQL (Supabase) | Relational database, free cloud hosted |
| MongoDB (Atlas) | NoSQL document database, free M0 tier |
| Python 3.12 | All scripting |
| pandas | Data loading and cleaning |
| SQLAlchemy + psycopg2 | PostgreSQL connection |
| pymongo | MongoDB connection and upserts |
| matplotlib + seaborn | Visualizations |
| Google Colab | Development environment |

---

## Project Structure

```
├── spotify.ipynb               # Tijana — relational DB setup and data loading
├── spotify_migration.ipynb     # Nikolina — MongoDB migration and validation
├── spotify_visualizations.ipynb # Tijana — visualizations from MongoDB
└── README.md
```

---

## Setup

### 1. PostgreSQL (Supabase)

1. Go to https://supabase.com and create a free account
2. Create a new project and note your database password
3. Go to **Settings → Database → Connection string** and copy the pooler URI (port 6543)
4. Your connection string will look like:
```
postgresql://postgres.YOURPROJECTREF:YOURPASSWORD@aws-0-eu-west-1.pooler.supabase.com:6543/postgres
```

### 2. MongoDB (Atlas)

1. Go to https://www.mongodb.com/atlas and create a free account
2. Create a free M0 cluster
3. Under **Security → Network Access**, add `0.0.0.0/0` to allow connections from anywhere
4. Under **Security → Database Access**, create a user with read/write permissions
5. Click **Connect → Drivers → Python** and copy the connection string:
```
mongodb+srv://USERNAME:PASSWORD@CLUSTERNAME.mongodb.net/spotify
```

### 3. Google Drive

Upload both CSV files (`tracks.csv` and `artists.csv`) to your Google Drive under a folder called `archive`.

---

## Running the Pipeline

All notebooks run in Google Colab. Open each one at https://colab.research.google.com and run cells top to bottom.

### Step 1 — Load relational data (`spotify.ipynb`)

Open `spotify.ipynb` and update the connection string in the DB_URL cell:
```python
DB_URL = "postgresql://your_connection_string_here"
```

Run all cells in order:
- Cell 1: Mount Google Drive and load CSVs
- Cell 2: Explore the data
- Cell 3: Explore genres
- Cell 4: Build all 5 clean tables
- Cell 5: Connect to Supabase and create schema
- Cell 6: Insert all data (takes ~20 minutes)
- Cell 7: Verify row counts

Expected output:
```
tracks              :    586,672 rows
artists             :  1,162,095 rows
genres              :      5,366 rows
track_artists       :    730,946 rows
artist_genres       :    468,680 rows
```

### Step 2 — Run migration (`spotify_migration.ipynb`)

Open `spotify_migration.ipynb` and update the connection strings in Cell 1:
```python
PG_URL    = "postgresql://your_postgres_connection_string"
MONGO_URL = "mongodb+srv://your_mongo_connection_string"
```

Run all cells in order:
- Cell 1: Set connection strings and configure logging
- Cell 2: Test both connections
- Cell 3: Load data subset from PostgreSQL (top 50,000 tracks)
- Cell 4: Build transformation helper functions
- Cell 5: Migrate tracks to MongoDB
- Cell 6: Migrate artists to MongoDB

The migration is **idempotent** — running it twice produces the same result with no duplicates. You can safely re-run the entire notebook at any time.

Expected output (last two cells):
```
[INFO] tracks: upserted=50000, modified=0, skipped=0
[INFO] artists: upserted=~17000, modified=0, skipped=0
```

### Step 3 — Run validation (`spotify_migration.ipynb`)

The validation cell is the last cell in `spotify_migration.ipynb`. Run it after the migration.

Expected output:
```
=======================================================
VALIDATION REPORT
=======================================================
[PASS] Track count  PG=50000  Mongo=50000
[PASS] Artist count PG=17000  Mongo=17000
[PASS] Checksum (1000 tracks)  PG=abc123...  Mongo=abc123...
[PASS] Track xxxx... 'Song Name'
[PASS] Track xxxx... 'Song Name'
[PASS] Track xxxx... 'Song Name'
[PASS] Track xxxx... 'Song Name'
[PASS] Track xxxx... 'Song Name'
=======================================================
OVERALL: ALL PASS  (8/8 checks)
=======================================================
```

### Step 4 — Run visualizations (`spotify_visualizations.ipynb`)

Open `spotify_visualizations.ipynb` and update the MongoDB connection string in Cell 1:
```python
MONGO_URI = "mongodb+srv://your_mongo_connection_string"
```

Run all cells to generate 6 charts. Charts are saved as PNG files:
- `chart1_mood_distribution.png`
- `chart2_popularity_by_decade.png`
- `chart3_top_genres_followers.png`
- `chart4_mood_by_decade.png`
- `chart5_most_popular_track_per_decade.png`
- `chart6_most_followed_artist_per_decade.png`

---

## Derived Fields (Computed During Migration)

| Field | Source Fields | Description |
|-------|--------------|-------------|
| `mood_label` | `valence`, `energy` | happy / angry / peaceful / melancholic |
| `decade` | `release_year` | e.g. 1994 → "1990s" |
| `duration_min` | `duration_ms` | song length in minutes, rounded to 2 decimals |
| `track_count` | `track_artists` join table | number of tracks per artist in the subset |

---

## Relational Schema (PostgreSQL)

```
tracks (id PK, name, popularity, duration_ms, explicit, release_date,
        release_year, danceability, energy, key, loudness, mode,
        speechiness, acousticness, instrumentalness, liveness,
        valence, tempo, time_signature)

artists (id PK, name, followers, popularity)

genres (id PK SERIAL, name UNIQUE)

track_artists (track_id FK → tracks.id, artist_id FK → artists.id)

artist_genres (artist_id FK → artists.id, genre_id FK → genres.id)
```

---

## MongoDB Schema

**tracks collection:**
```json
{
  "_id": "35iwgR4jXetI318WEWsa1Q",
  "name": "Carve",
  "popularity": 6,
  "duration_ms": 126903,
  "duration_min": 2.12,
  "release_year": 1922,
  "decade": "1920s",
  "mood_label": "melancholic",
  "valence": 0.127,
  "energy": 0.445,
  "artists": [{ "name": "Uli" }]
}
```

**artists collection:**
```json
{
  "_id": "45tIt06XoI0Iio4LBEVpls",
  "name": "Uli",
  "followers": 1200,
  "popularity": 32,
  "track_count": 14,
  "genres": ["rock", "german rock"]
}
```

---

## Dependencies

All dependencies are installed at the top of each notebook with:
```python
!pip install pymongo psycopg2-binary sqlalchemy pandas matplotlib seaborn -q
```

| Library | Version | Purpose |
|---------|---------|---------|
| pymongo | latest | MongoDB driver |
| psycopg2-binary | latest | PostgreSQL driver |
| sqlalchemy | latest | Database ORM and connection management |
| pandas | latest | Data manipulation |
| matplotlib | latest | Charts and visualizations |
| seaborn | latest | Chart styling |

---

## Notes

- The full Spotify dataset has 586,672 tracks. We migrated the top 50,000 by popularity due to the MongoDB free tier storage limit of 512 MB. This is enough to produce meaningful visualizations and fully demonstrate the migration pipeline.
- The migration script is idempotent — it uses `UpdateOne` with `upsert=True` everywhere. Running it multiple times produces the same result.
- All code uses the pooler connection (port 6543) for Supabase to avoid Colab's outbound port restrictions.
