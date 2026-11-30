# How Special Are Legendary Pokémon? What Makes a Pokemon Legendary, and Can We Predict It?

**Author:** Maxi Hase
**Course:** DCS 211, Fall 2026


# Project Overview

In the Pokémon games, legendary Pokémon are some of the most sought-after Pokémon, with usually only one chance to catch them. Each legendary Pokémon is also often tied to a story that describes them as powerful beings, be it the masters of time and space, or the creator of the Pokémon universe. One might thus assume that legendary Pokémon are stronger than 'normal' Pokémon, or have other distinguishing features. This project analyzes a dataset of 801 Pokémon from Generations 1 to 7 to find out how legendary Pokémon differ from other Pokémon. These differences are then tested statistically, and finally I will build a classification model that predicts whether a Pokémon is legendary.

**Key findings:**
- Legendary Pokémon have about 50% higher total stats than non-legendaries (means of 602 vs 403).
- 90% of legendaries are genderless, compared to only 4.8% of non-legendaries. This makes genderlessness the strongest indicator for legendary status.
- There are different categories of legendary Pokémon: box art legendaries, secondary legendaries, mythicals and Ultra Beasts follow different design patterns.
- A kNN model performed best by using only total stats, genderlessness and capture rate and reached an F1 score of 0.923 on the test set, with no false positives. The few mistakes it did make are all Pokémon that break the usual patterns, such as Ultra Beasts with extremely high capture rates, the weak pre-evolutions Cosmog and Cosmoem, or Pokémon with questionable labels.

# Installation and Setup

## Codes and Resources Used
- **Editor Used:** Visual Studio Code (Jupyter notebook)
- **Python Version:** 3.14

## Python Packages Used
- **General Purpose:** `requests` (PokéAPI requests), `time`
- **Data Manipulation:** `pandas`, `numpy`
- **Data Visualization:** `matplotlib`, `seaborn`
- **Statistical Analysis:** `scipy`
- **Machine Learning:** `scikit-learn`

All packages and their exact versions are listed in `requirements.txt`.

## Setup
1. Clone the repository:
   ```bash
   git clone git@github.com:mhase27/dcs211_final_project.git
   cd dcs211_final_project
   ```
2. Create and activate a virtual environment, then install the packages:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python3 -m pip install -r requirements.txt
   ```
3. Open `pokemon_analysis.ipynb` in VS Code, select the `.venv` kernel, and run all cells.

# Data

## Source Data
- **[The Complete Pokemon Dataset](https://www.kaggle.com/datasets/rounakbanik/pokemon)** by Rounak Banik (Kaggle, CC0 Public Domain): 801 Pokémon from Generations 1 to 7, with 41 attributes such as stats, types, height, weight, capture rate, gender ratio, Generation, and legendary status.
- **[PokéAPI](https://pokeapi.co/)**: a free API with data on all Pokémon (including newer generations), used to obtain the default-form stats, types, height and weight of each Pokémon, that were then used for data cleansing.

## Data Acquisition
The Kaggle dataset was downloaded manually. The PokéAPI data was collected with `fetch_pokeapi.py`, which requests each Pokémon's data and saves it as `data/pokeapi.csv`. Since this file is already included, the script does not need to be run again; this also follows PokéAPI's request to cache data instead of downloading it repeatedly.

## Data Preprocessing
The most important cleaning step was correcting alternate forms: 85 Pokémon in the original dataset used the stats or types of Mega Evolutions, regional forms or other alternate forms, which inflated the stats of many Pokémon. These values were replaced with each Pokémon's default form from PokéAPI, keeping only Cresselia's original stats, which changed in a later Generation. Other steps included fixing an invalid capture rate (Minior), creating an `is_genderless` feature from missing gender ratios, and one-hot encoding the types. Details are in Section B of the notebook.

# Code Structure

```bash
├── data
│   ├── pokemon.csv            # original Kaggle dataset
│   ├── pokeapi.csv            # default-form data from PokéAPI
│   └── pokemon_clean.csv      # cleaned dataset
├── figures                    # all generated visualizations
├── fetch_pokeapi.py           # downloads default-form data from PokéAPI
├── pokemon_analysis.ipynb     # main analysis (Sections A to G)
├── requirements.txt           # Python packages and versions
├── README.md
└── .gitignore
```

The notebook is organized into seven sections: data collection and exploration (A), cleaning and preprocessing (B), exploratory data analysis (C), visualization (D), statistical analysis (E), machine learning (F), and results and discussion (G).

# Results and Evaluation

**Exploratory analysis:** Legendaries are much stronger, harder to catch (median capture rate 3 vs 75), and mostly genderless. Their total stats form distinct tiers: secondary legendaries around 570–580, mythicals at 600, and box art legendaries around 670–720.

![Distribution of total base stats by legendary status](figures/04_base_total_histogram.png)

**Hypothesis tests:** All three null hypotheses were rejected at α = 0.05: legendaries have significantly higher total stats (Welch's t-test), and legendary status is associated with both Generation and genderlessness (chi-square tests).

**Machine learning:** Three feature sets were compared with 5-fold cross-validation using the F1 score. Adding the 18 type columns made the model much worse, so the final model is a kNN classifier (k = 5) using total stats, genderlessness and capture rate:

| Metric | Test set |
|---|---|
| Accuracy | 0.988 (baseline: 0.913) |
| Precision | 1.000 |
| Recall | 0.857 |
| F1 score | 0.923 |

![Confusion matrix of the final model](figures/09_confusion_matrix.png)

# Future Work
- Use the PokéAPI script to test the model on legendaries from newer Generations.
- Use clustering (such as k-means) on the legendaries to see whether stats alone separate subgroups like mythicals and Ultra Beasts.
- Replace the single legendary label with more specific labels (legendary, mythical, Ultra Beast).
- Try other models, such as logistic regression or decision trees, which might handle the type columns better.

# Acknowledgments/References
- Dataset: Rounak Banik, [The Complete Pokemon Dataset](https://www.kaggle.com/datasets/rounakbanik/pokemon), Kaggle (CC0 Public Domain)
- [PokéAPI](https://pokeapi.co/) for default-form Pokémon data
- [Bulbapedia](https://bulbapedia.bulbagarden.net/) and the [Pokémon Wiki](https://pokemon.fandom.com/) for verifying Pokémon forms and details
- [GitHub](https://github.com/pragyy/datascience-readme-template/blob/main/README.md) for a README template.
- AI use: Claude (Anthropic) was used as a tutor for explanations, debugging help, and feedback on code and writing; details are documented in the project's AI-use notes. <!-- check: matches your syllabus documentation -->

# License
The Kaggle dataset is released under CC0 (Public Domain). PokéAPI data is freely available; see [PokéAPI](https://pokeapi.co/) for its terms of use.