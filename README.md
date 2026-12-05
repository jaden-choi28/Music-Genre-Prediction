# Turn It Up: How Music Got Louder (and Whether a Model Can Hear the Genre)

**By Jaden Choi**

---

## Introduction

The dataset that is used within this project has around 114,000 Spotify tracks, meaing 114,000 rows, and multiple columns describing the audio features of each track. These columns consists of the following few: **`track_id`, `popularity`, `release_date`, etc.**

Throughout the project, I focused on five genres that sound clearly different from one another: **indie, edm, funk, pop, and rock**. That gives **5,000 tracks** (1,000 per genre). I chose these genres because of my particualr interest in them as well as their noticeable difference in music.

**My question:** How have audio features like energy and valence changed over the decades, and do some genres show stronger trends than others?

This matters because it tells us whether "music is getting louder and more intense" is something you can actually see in the data, or just a feeling. Later, I also ask whether a model can tell these genres apart from their audio alone.

The columns most relevant to my question:

| Column | Description |
|:---|:---|
| `track_genre` | Genre label assigned by Spotify |
| `release_date` | Release date (may be a full date, year-month, or just a year) |
| `energy` | 0–1 measure of intensity; fast, loud, noisy tracks score high |
| `valence` | 0–1 measure of musical positivity; high values sound cheerful |
| `danceability` | 0–1 measure of how suitable a track is for dancing |
| `loudness` | Overall loudness in decibels |
| `acousticness` | 0–1 confidence the track is acoustic |
| `instrumentalness` | 0–1 likelihood that the track has no vocals |
| `tempo` | Estimated beats per minute (some values are missing) |

---

## Data Cleaning and Exploratory Data Analysis

**Cleaning steps:**
1. **Filtering to five genres.** I kept only indie, edm, funk, pop, and rock. These genres differ in the instruments they use as well as in their production style, which makes comparisons between them meaningful.
2. **Parsing release year.** `release_date` is stored at different precisions (`2016-07-29`, `1994-12`, or just `1974`), because Spotify records whatever date the label provided. Every format starts with a four-digit year, so I took the first four characters as `release_year`.
3. **Adding a `decade` column.** I rounded each year down to its decade (e.g. 1994 → 1990) so tracks could be grouped across time.

Here are the first few rows of the cleaned data:

| track_name          | artists                 | track_genre   | release_date   |   decade |   energy |   valence |   danceability |   tempo |
|:--------------------|:------------------------|:--------------|:---------------|---------:|---------:|----------:|---------------:|--------:|
| Closer              | The Chainsmokers;Halsey | edm           | 2016-07-29     |     2010 |    0.524 |     0.661 |          0.748 |  95.01  |
| Let Me Love You     | DJ Snake;Justin Bieber  | edm           | 2016-08-05     |     2010 |    0.716 |     0.163 |          0.649 |  99.988 |
| Love Me Like You Do | Ellie Goulding          | edm           | 2018-02-09     |     2010 |    0.597 |     0.324 |          0.489 |  95.012 |
| I'm Good (Blue)     | David Guetta;Bebe Rexha | edm           | 2016-12-11     |     2010 |    0.965 |     0.304 |          0.561 | 128.04  |
| Liggi               | Ritviz                  | edm           | 2019-12-23     |     2010 |    0.667 |     0.688 |          0.786 | 102.046 |

### Univariate Analysis

<iframe src="assets/energy_hist.html" width="800" height="500" frameborder="0"></iframe>

### Bivariate Analysis

<iframe src="assets/energy_by_decade.html" width="800" height="500" frameborder="0"></iframe>