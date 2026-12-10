# Learner profile (Koze)

Read before teaching me or reviewing my work. Add new mistakes and insights here; the hint ladder and teaching rules live in `CLAUDE.md`.

## How I learn

- I write the code myself. Give hints and explanations, don't fill in the assignment cells.
- Explanations work best simple and concrete: a named example with real numbers, no jargon pile-up.
- I don't remember a lot of the basics (MSE, MAE, RMSE and similar). Re-explain them when they come up.

## Things I find hard

- Reading a confusion matrix: rows are the truth, columns are the guess. Precision reads a column, recall reads a row.
- Metrics like MSE/MAE/RMSE: forgotten, need a refresher.
- Why a validation split affects model quality (less training data vs. honest score). Explained 2026-10-06; check it stuck.

## From the lesson 3 exercise (2026-10-13)

What I got right without help:
- Splitting X/y and train/test, and why the test set has to be split off first (data leakage).
- Scaler: fit on train only, transform both. I also noticed X_test's mean is slightly off 0 (e.g. 0.09, 0.14 per column), and that's the honest result.

What went wrong or confused me (check these again):
- **Mixing up train and test in the same call.** I made this mistake twice: `fit(scaled_X_train, y_test)` and `predict(scaled_X_train)` compared with `y_test`. The error `inconsistent numbers of samples: [2632, 293]` means the X and y are from different sets. Ask me why predicting on training data is a bad test.
- **Notebook state.** Twice the kernel held something different from the code I saw: re-running the scaler cell overwrote `X_train` (my "before" plot was already scaled), and editing `max_iter` without re-running the cell kept the old model (ConvergenceWarning). Fix: don't overwrite variables (use `scaled_X_train`), re-run cells below an edit, and use Restart & Run All before submitting.
- **What GridSearch does.** I thought it picks features or train/test splits. It only picks hyperparameters (`alpha`, `l1_ratio`) by trying every combination with 5-fold CV inside the training set. The model learns the coefficients, and Lasso's zeros are what drop features.
- **What `SalePrice` is.** I didn't see it in `df.head()` (hidden in the `...`) and didn't know what the `_AdjLand` / `_Normal` suffixes were. They're dummy variables from `get_dummies`, one 0/1 column per category.
- **The scaling boxplot.** I didn't understand it. 273 boxes, mostly dummies, can't be read. Keep visuals small (3–4 columns) or skip them.
- **Small wording errors to fix for the exam:** `l1_ratio=.1` is *mostly* Ridge, pure Ridge is `0`. `n_jobs=-1` uses CPU cores, not GPU. ElasticNet = Lasso + Ridge (I wrote "Lasso and Reg").
- **MSE vs MAE/RMSE.** I first used MSE. The task asks for MAE and RMSE because they're in dollars.
- **"The model improved".** I said this after the full grid. MAE only improved by ~$88; the real gain is the same accuracy with 66 fewer features.

Still to work on:
- Explaining what alpha and l1_ratio do with my own numbers (compare the dropped-features count, small grid vs full grid).
- What it means when the best value is at the edge of the grid (alpha=0.1 was the smallest value in my small grid).
- MAE vs RMSE in plain words: RMSE punishes big misses more.

## From the take-home, Part 1 exploration (2026-12-10)

- Didn't see any "surprises" in `describe()` until shown histograms. A visual works much better for me than the stats table.
- Called a long right tail "skewed to the left". Skew is named after the **tail**: pile on the left + tail on the right = right-skewed (mean > median).
- Mistook the two humps in latitude/longitude (LA and SF Bay Area) for capping walls. Missed the biggest wall: `median_house_value` at 500,001.
- Capping clicked with the bathroom-scale example (a scale that stops at 150 kg). Then explained the age-52 wall correctly myself.
- Called the target (`median_house_value`) a "feature". Keep target and features apart in the oral.
- Thought a model with two rows at age 52 "always predicts the same value"; it still uses the other features (income, location).
- Thought negative longitudes were bad for plotting; they're just "west of Greenwich".
- Didn't know `isna().sum()`; understood chaining once shown on a 3-row toy table.

## From lesson 6 (2026-10-20)

- Understood: why 3.1 gives 100% (memorizing), TP/FN from probabilities at a threshold, the Pipeline/ColumnTransformer recipe (5 columns → 36), scaling before the split changes mean/std (LotArea mean 10,719 train vs 10,517 all).
- Reading scores (in my Pipelines notes, after Key Takeaways): train 0.874 / CV 0.860 / test 0.866 agree, so no overfitting or leakage. Train >> CV/test means overfitting; CV/test suspiciously high (0.956 AUC in the exercise) means suspect leakage.
- Misconception fixed: I first thought CV uses "data not used in training"; it actually splits X_train into 5 folds.
- Scaling (2026-10-21): scaled = (value − mean) / std, i.e. "steps from average". I first said the mean becomes 1 after scaling; it becomes 0 (std becomes 1). One mean/std per column, shared by all rows.
- fit learns the numbers (train only), transform uses them on anything. A 4-bath test house gets (4 − 1.56) / 0.55 ≈ +4.4: fine, just information (the model extrapolates).
- `handle_unknown="ignore"`: an unseen category (e.g. HouseStyle "3Story") becomes all-zero columns instead of a ValueError.
- Check again: in a CV round, the imputer/scaler are fit on that round's 4 training folds (~934 houses), not on the held-out fold and never on X_test. My answer ("the splits out of the test split") was vague.
- Target leakage vs. model fitting (2026-10-25): confused the `groupby('churn').mean()` table with overfitting/underfitting. Clarified: that table is raw EDA on raw data, not model training. It reveals target leakage (features created *after* the customer decided to churn, like `retention_offer_sent`), which breaks causality in production.
- ROC trade-off wording (2026-11-10): I said "more true positive rate or false negative rate", but TPR = 1 − FNR, so they move together. The real choice is TPR vs FPR (catch more positives vs. raise more false alarms), and the threshold sets it.
- FP vs FN business cost: initially thought FNs are "never a big deal"; reinforced that in churn (and medical/fraud), FNs (missed churners) are often far more costly than FPs (unnecessary discount email).
