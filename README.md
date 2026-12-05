# Turn It Up: How Music Got Louder (and Whether a Model Can Hear the Genre)

**By Jaden Choi**

## Introduction

The dataset that is used within this project has around 114,000 Spotify tracks, meaning 114,000 rows, and multiple columns describing the audio features of each track. These columns consists of the following few: **`track_id`, `popularity`, `release_date`, etc.**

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

<iframe src="HTMLS/energy_hist.html" width="800" height="500" frameborder="0"></iframe>

Energy is skewed to the left, suggesting a large portion of tracks with high energy. Most of the tracks falls between about 0.52 and 0.79, the median being 0.67, and very few are truly calm. This makes sense for genres built around drums or electronic sounds.

### Bivariate Analysis

<iframe src="HTMLS/energy_by_decade.html" width="800" height="500" frameborder="0"></iframe>

Edm stays the most energetic genre in every decade (around 0.75), while funk and rock climb from the 1960s into the 1980s–90s and then stagnate. Indie stays the calmest. So the trend over time is prevalent for some genres but not significant for others.

### Interesting Aggregates

Number of tracks per decade and genre:

|   decade |   indie |   edm |   funk |   pop |   rock |
|---------:|--------:|------:|-------:|------:|-------:|
|     1940 |       0 |     0 |      1 |     0 |      0 |
|     1950 |       0 |     0 |      0 |     0 |      1 |
|     1960 |     126 |    77 |    197 |     9 |    141 |
|     1970 |     123 |    89 |    115 |    36 |    107 |
|     1980 |     107 |    96 |    165 |    72 |    124 |
|     1990 |      98 |    90 |    156 |   113 |    154 |
|     2000 |     124 |    83 |    150 |   163 |    163 |
|     2010 |     330 |   447 |    165 |   441 |    272 |
|     2020 |      92 |   118 |     51 |   166 |     38 |

It is clear that the 2010s exploded in music, especially in edm, pop, and indie, all other genres are more evenly spread out. It is also noticeable that the 2020s era is significantly smaller than 2010s, but that is solely because the 2020s are not over yet.

---

## Assessment of Missingness

**NMAR Analysis.** The `tempo` column is likely **NMAR**. This is because Spotify's beat detector might fail to detect the actual tempo of songs that have extremely low, high, or irregular tempos. In this case, `tempo`'s missingness is dependant on the actual tempo value itself, which we can not observe. If we would to have data, such as the confidence level that Spotify's beat detector produces, only then would `tempo` become **MAR**. More specifically, if Spotify would to provide a confidence score for each track, the missingness of `tempo` could be explained.

**Missingness Dependency.** About 18% of tempo values are missing. I ran two permutation tests, using the absolute difference in means between tracks with and without a tempo as the test statistic, and a significance level of 0.05.

- **Tempo vs. `energy`:** observed difference 0.081, p-value 0.0. No random shuffle produced a gap that large, so tempo's missingness **depends on energy**.
- **Tempo vs. `danceability`:** observed difference 0.0005, p-value 0.912. Gaps this small are common under random shuffling, so tempo's missingness **does not appear to depend on danceability**.

<iframe src="HTMLS/missingness_energy.html" width="800" height="500" frameborder="0"></iframe>

It seems that tracks with tempo suggests higher energy. This dependency tells us that `tempo` is at least not MCAR but MAR with dependency with `energy`. Even though this is true, it is important to keep in mind that some values of `tempo` might still be NMAR without the true tempo values.

---

## Hypothesis Testing

I tested whether tracks released in 2010 or later have higher energy than older tracks.

- **Null Hypothesis:** the energy of tracks from 2010+ come from the same energy distribution.
- **Alternate Hypothesis:** the energy of tracks from 2010+ is higher on average than the energy of tracks from before 2010.
- **Test statistic:** Mean energy of 2010+ tracks minus mean energy of pre-2010 tracks, a difference of means.
- **Significance level:** 0.05

The observed difference was **0.0188** (0.657 vs. 0.638). Out of 10,000 permutations, none produced a difference that large, resulting in a **p-value < 0.0001**.

**Conclusion:** I reject the null hypothesis in favor of the alternative because the data suggests that newer tracks in the selected tracks tend to be more energetic than the old ones. This doesn't prove the reason as to *why* (for example, a reflection of production trends or older songs staying on the platform), but that gap to be reliant on chance is very unlikely.

---

## Framing a Prediction Problem

**Prediction Problem:** Can a person be able to accurately predict a genre of a song based of its audio features?

This is a **multiclass classification** problem. The repsonse variable is `track_genre`, because a streaming service like Spotify would most likely like to automate a fill-in algorithm.

**Metric: accuracy.** Since each genre has exactly 1,000 tracks, the classes are balanced and no single genre can inflate the score. A model that always guessed one genre would get only 20%. With balanced classes, accuracy is easy to understand, and other options like F1-score is mainly used when classes are imbalanced.

**Time of prediction:** I only use features computed from the audio itself (like energy, loudness, and tempo) plus the release date, which is all known at the moment a track is uploaded. I don't use `popularity`, because it builds up from plays *after* release and wouldn't exist for a new song.

---

## Baseline Model

The baseline model that I have implemented is a `DecisionTreeClassifier` with `max_depth=3`, all inside of an `sklearn` `Pipeline`. I used these features:

- `energy` (quantitative)
- `danceability` (quantitative)

Both are quantitative, meaning that there was no encoding needed (0 ordinal, 0 nominal). To train and test, I used a 75/25 split individually on each genre.

**Performance:** The baseline gets **36.96% accuracy** on the test set. That's generally better than the 20% you'd get by guessing, but it's still wrong almost two times out of three, meaning that the model is not the best. Energy and danceability alone can't determine genres that are similarly energetic, like edm, pop, and rock.

---

## Final Model

I used a `RandomForestClassifier` with the same train/test split as the baseline, and added features chosen for how each genre is actually produced:

- `loudness`: edm and pop are created to be loud while older funk and rock tracks are quieter.
- `acousticness`: separates guitar-based indie and rock from electronic edm.
- `instrumentalness`: edm commonly has long stretches without vocals while pop almost never does.
- `valence`: funk tends to sound upbeat, while indie and rock lean more moody.

**Engineered features:**
1. **`release_year`**, parsed from `release_date`. Each genre heavily increases in listens in a different era so a track's release year carries important information about its respected genre.
2. **Tempo imputation plus a "tempo was missing" indicator.** `tempo` is missing for about 18% of tracks. I filled the missing values with the median and added a True/False column, categorizing which tracks were missing a tempo. From the missingness analysis, a missing tempo is tied to lower energy, which is likely tied to how strong a song's beat is, so the indicator itself has information about genre.

**Hyperparameter tuning:** I used `GridSearchCV` with a 5-fold cross-validation over:
- `max_depth` (5, 10, 20, None) and `min_samples_leaf` (1, 5, 10), which controls how closely each tree memorizes the training data
- `n_estimators` (100, 300), how many trees are averaged

The best combination that I found was the following:
- **max_depth = 20, min_samples_leaf = 1, n_estimators = 300**

**Performance:** The final model reaches **60.8% accuracy** on the test set, up from 37.0% for the baseline. This tells us that there is higher confidence that a model can capture non-linear transformations between features.

---

## Fairness Analysis

Does the final model perform worse for older songs than newer ones?

- **Group X:** newer tracks (2010 or later)
- **Group y:** older tracks (before 2010)
- **Evaluation Metric:** precision
- **Null Hypothesis:** The model's precision for new and old tracks are roughly the same. Any differences are due to random chance.
- **Alternative Hypothesis:** The model's precision for new and old tracks are not roughly the same.
- **Test Statistic:** Precision for 2010+ tracks minus precision for pre-2010 tracks
- **Significance Level:** 0.05

The observed difference was **−0.030**, and the permutation test gave a **p-value of 0.269**.

**Conclusion:** I fail to reject the null hypothesis in favor of the alternative hypothesis because there isn't enough evidence that the model's precision is different between the new tracks and old.