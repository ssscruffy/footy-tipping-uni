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

- 7.4: 

- 7.5: 

- 7.6: 

- 7.7: 

- 7.7D: 

- 2026: 
