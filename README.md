# Footy-Tipping-Uni

This is a machine learning model that predicts whether a home team wins an NRL match. It was built from nothing with NumPy. 

The hypothesis, the loss, the optimiser and the evaluation are all written by hand.

The project starts from a dummy baseline "the home team always wins" and replaces it with a trained logistic regression, on recent form features. Then the model is used to study loss functions, function families and optimisers.

I plan to further develop this by creating a fresh model to do the same thing, refreshing my mind and also to create a proper model that isn't for uni.

# Results

Trained on 2016-2023, tested on 2024-2026 seasons

Model accuracy, log loss, brier score:
- dummy (always tip home): 0.563, 0.6851, 0.2460
- logistic regression (gradient descent): 0.608, 0.6720, 0.2385
- logistic regression (newton, 0.1): 0.611, 0.6672

I tested tipping week by week on the 2026 season alone, but there isn't enough data and the model does worse than the dummy function.

# Files

- dummy_funciton.py: this is the baseline, always prediction home and prints the accuracy on all completed matches
- revides_dummy_function_py: full model and every experiment
- nrl_2016_2026.xlsx: match data between 2016 to 2026. Only the matches sheet has been used

# The Dataset

The model uses:
- match_id
- year
- date
- status
- home_team, away_team
- home_score, away_score

The other columns aren't used yet, but I plan to use them in a future model.


# How the model works

Matches are sorted by date, so each teams recent form is computed as their last 5 games. Using only games played before the match being predicted.

- winrate_diff = home win rate - away win rate
- margin_diff = home average points margin - away average points margin

A team with no history is treated as average (0.5, 0).

HYPOTHESIS

P(home win) = σ(w₁·winrate_diff + w₂·margin_diff + b)

The sigmoid squashes the score into the probality between 0 and 1. The bias learns the home ground advantage.

LOSS

Binary cross-entropy (log loss), rewards honest probabilities. The final pipeline adds L2 regularisation.

OPTIMISER

Batch gradient descent first; Newton/IRLS in the final pipeline.


# What the script covers

- 1-6: Load data, build features, train, compare with dummy, tip upcoming games
    - The model beats the dummy by ~4.5 accuracy points

- 7.3: Studying the loss
    - Accuracy (0-1 loss) has a slope of zero almost everywhere, so gradient descent on it never moves (0/200 steps). 
    - Log loss is smooth and trains fine

- 7.4: Information-theoretic loss
    - 3-class softmax (home/draw/away), entropy, KL divergence, checks that H(P,Q) = H(P) + KL(P‖Q). 
    - Draws are so rare (7 in 2,214) that the model never gives one more than ~1%

- 7.5: The model as a family of functions
    - 100 random parameter vectors: the angle between parameter vectors predicts different tips better than Euclidean distance (r = 0.83 vs 0.57). 
    - Scaling θ by 3 changes no tips

- 7.6: 100 × 10,000 prediction matrix
    - Expanding/reducing the family. 
    - Constraining weights to be positive or near the trained values cuts disagreement sharply and raises accuracy

- 7.7: Training
    - Naive "best of 100 neighbours" vs gradient descent vs Newton: Newton reaches the minimum in 2 steps, GD takes ~47, naive search stalls short of it

- 7.7D: Full pipeline
    - data → features → split → standardise → hypothesis → regularised loss → optimiser → validation → test

- 2026: Walk-forward season
    - Each week is tipped by a model trained only on games played before that week


# Running it

REQUIREMENTS:

- Python 3.9+
- numpy, pandas, matplotlib, openpyxl

"
pip install numpy pandas matplotlib openpyxl
"

RUN

Put nrl_2016_2026.xlsx in the same folder as the scripts, then:

"
python dummy_function.py
python revised_dummy_function.py
"

Full script prints its results to the terminal and opens three matplotlib windows.
Close each window to let the script continue.

EXAMPLE OUTPUT:
"
2026-09-11  South Sydney vs Newcastle: P(home win) = 0.60 -> tip South Sydney
2026-09-12  Warriors vs Dolphins: P(home win) = 0.56 -> tip Warriors
2026-09-12  Cronulla vs North Qld: P(home win) = 0.54 -> tip Cronulla
2026-09-13  Penrith vs Sydney: P(home win) = 0.61 -> tip Penrith
"

# Limitations and ideas

- Only two features: form over 5 games misses injuries, origin call ups, travel, weather, rest days
- Draws are almost impossible to predict
- Unused columns in the dataset and the player appearances sheet could become new features
- Possible next steps: an elo-style rating, a home-ground indicator for each venue, a longer or weighted form window, or calibration plots for the predicted probabilities.

# Data source

Match data is from Rugby League Project (each row's match url links to its source page).