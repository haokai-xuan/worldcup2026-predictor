# FIFA26 World Cup Simulator

A machine-learning-enhanced **Monte Carlo simulation** engine for predicting the FIFA26 World Cup outcomes. The model combines historical match data beginning in 2006 with a trained logistic regression unit to estimate win probabilities across an entire tournament bracket.

---

## Simulation Results

> Based on **100,000 simulated tournaments**

| # | Team | Win Probability |
|---|------|----------------|
| 1 | Brazil | 27.95% |
| 2 | Argentina | 24.69% |
| 3 | Belgium | 20.61% |
| 4 | France | 6.55% |
| 5 | Netherlands | 4.86% |
| 6 | Germany | 4.23% |
| 7 | Spain | 3.13% |
| 8 | Portugal | 2.80% |
| 9 | Norway | 1.16% |
| 10 | England | 0.84% |
| 11 | Croatia | 0.77% |
| 12 | Colombia | 0.71% |
| 13 | Switzerland | 0.65% |
| 14 | Czech Republic | 0.37% |
| 15 | Uruguay | 0.22% |
| 16 | Sweden | 0.13% |
| 17 | Mexico | 0.06% |
| 18 | Scotland | 0.05% |
| 19 | Austria | 0.05% |
| 20 | Ecuador | 0.04% |
| 21 | New Zealand | 0.03% |
| 22 | United States | 0.02% |
| 23 | Turkiye | 0.02% |
| 24 | Bosnia-Herzegovina | 0.01% |
| 25 | Australia | 0.01% |
| 26 | Haiti | 0.01% |
| 27 | Iran | 0.01% |
| 28 | Japan | 0.01% |
| 29 | Morocco | 0.00% |
| 30 | Algeria | 0.00% |
| 31 | South Korea | 0.00% |
| 32 | Paraguay | 0.00% |
| 33 | Ivory Coast | 0.00% |
| 34 | Tunisia | 0.00% |
| 35 | Senegal | 0.00% |
| 36 | South Africa | 0.00% |
| 37 | Canada | 0.00% |
| 38 | Qatar | 0.00% |
| 39 | Curcao | 0.00% |
| 40 | Egypt | 0.00% |
| 41 | Cape Verde | 0.00% |
| 42 | Saudi Arabia | 0.00% |
| 43 | Iraq | 0.00% |
| 44 | Jordan | 0.00% |
| 45 | Democratic Republic of the Congo | 0.00% |
| 46 | Uzbekistan | 0.00% |
| 47 | Ghana | 0.00% |
| 48 | Panama | 0.00% |

---

## Model Performance

### Training — Loss Curve

![Loss Curve](./results/loss_curve.png)

### Favourite Win Prediction — Classification Report

| Metric | Value |
|--------|-------|
| Precision | 0.60 |
| Recall | 0.79 |
| F1-Score | 0.68 |

The model correctly identifies favourite wins with **79% recall**, meaning it catches the majority of cases where the stronger team prevails. Precision of **0.60** reflects that some upsets are misclassified as favourite wins which is inherent and expected in sports analytics.

---

## How It Works

```
Historical Match Data
(Confederation, stage)
        |
        v
  Feature Engineering
  (ELO diff, recent form, avg goals per game diff, avg concessions per game diff, etc.)
        |
        v
  Logistic Regression Training
        |
        v
  Win Probability Model
        |
        v
Monte Carlo Simulation
   (100,000 runs)
        |
        v
 Tournament Win %
```

1. **Data ingestion** — historical international match results are loaded and cleaned.
2. **Feature engineering** — some features are custom engineered such as ELO ratings diff, recent form, and average concesssions per game diff.
3. **Model training** — a logistic regression unit is trained to predict the outcome using a softmax layer ( favored win / draw / underdog win) of any given match.
4. **Simulation** — the tournament bracket is simulated 100,000 times. In each run, every match is resolved by sampling from the model's predicted probability distribution.
5. **Aggregation** — each team's championship count is divided by the total runs to produce an informative win percentage.
