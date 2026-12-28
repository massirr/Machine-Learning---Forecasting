# Notes for Claude

Shared status between Claude in VS Code and Claude in the Claude app. Current state only: replace lines, don't append. Finished detail goes to `docs/archive/`, how I study to `docs/learner-profile.md`.

Last updated: 2026-12-28

## Now (2026-12-15): take-home exam review

Take-home due **2026-12-18**; submit a zip of the whole folder, not a commit link. Part 1: California housing Random Forest; Part 2: Prophet on Auckland daily cycling counts. Part 1 sections 1–2 are complete; Section 3 uses the median DummyRegressor baseline ($174,000) and Pipeline(preprocessor, RandomForestRegressor(random_state=42)). Section 4 test results: RF MAPE 17.689% vs baseline 50.158%, MAE $29,844.82 vs $76,438.11, RMSE $44,500.30 vs $99,091.63. 4f/g use CV on X_train/y_train; 4g results: RF 18.22%, Decision Tree 24.68%, Linear Regression 27.59% mean MAPE. Conclusion notes district-value metrics do not measure actual bank losses. X_test supplies features for predictions; y_test holds actual targets used to score them afterward.

Lesson 7 exercise is complete in `Forecasting (Exc) (my notes).ipynb`; all 20 code cells ran without errors. Part 2 is in the actual `Exam Assignment Part 2.ipynb` at Koze's explicit request, rewritten into smaller first-person sections. It compares sun/wind/rain with sun/wind/rain/temp using four rolling 151-day CV windows on 2014–2017, then tests both on observed Jan–May 2018. Adding temp made a small, consistent improvement: pooled CV MAE/RMSE/MAPE moved 116.74/156.38/18.16% to 115.45/155.65/18.03%; 2018 scores moved 124.55/176.00/25.76% to 121.41/172.98/25.26%. Counts-only ARIMA(1,1,1), selected by training AIC, scored 226.35/294.19/46.59% on the test. June 1 forecasts are unscored because no count is supplied. CV/test use recorded future weather; a live forecast needs weather forecast inputs. Part 2 outputs are cleared; all code cells were executed in memory successfully, so run all in VS Code to repopulate outputs. Review both completed notebooks before submission. AI must not choose models, metrics, features, or data treatment; Koze decides. Keep explanations plain and tied to the assignment.

- Upstream checked 2026-11-30: nothing new since 2026-10-20.
- Exercise 4 `(Exc) (my notes)` copy created, not started. Start at §1 (load `0003.png`, `imshow`, shape).
- Exercise 7: completed in `Forecasting (Exc) (my notes).ipynb`; instructor notebook untouched. Prophet 1.5.0 is installed. Note: `.venv/bin/pip` is broken (venv was made at the old `/Volumes/Koze_disk/...` path); use `.venv/bin/python -m pip`.
- Lesson 5 guide numbers checked 2026-12-28 on a temporary copy: test scores, Boruta 50 and PCA 40 are right, the CV column was wrong and is corrected. Koze still has to run the exercise. The exercise answer "CV stayed steady at 0.9740" doesn't match: all 64 pixels give 0.9777, Boruta 0.9740.

## Where I am

- Lesson 1 (Intro / Recap): done. `1 - Intro - Recap/study-guide.html` also covers the exam recap topics (supervised vs unsupervised, clustering, outliers, new features).
- Lesson 2 (Decision Trees & Random Forests): submitted (commit `609098bb`).
- Lesson 3 (Regularization, CV, GridSearch): done. ElasticNet + GridSearchCV on Ames housing.
- Lesson 4 (ML Model Performance Evaluation): covered in class 2026-11-10. My takeaways: understand the case first, the ROC curve matters for classification, a good model has high AUC, and at the end I decide whether I want more TPs or fewer FPs. Not yet reviewed: GridSearchCV, `predict_proba` thresholds, threshold selection (every point on the ROC curve is one threshold). No `(my notes)` copy yet. The instructor notebook shows as modified (run outputs from class) and should be restored. Open oral question: AUC 0.92, a hospital "can't miss a sick patient": move the threshold up or down, and what gets worse?
- Lesson 5 (Feature Selection & Dimension Reduction):
  - Copies created: `5 - Feature Selection & Dimension Reduction (my notes).ipynb` and `5 - Feature Selection & Dimension Reduction (Exc) (my notes).ipynb`.
  - Skills installed globally: `humanizer` and `structural-humanizer` under `~/.gemini/config/skills/` and `~/.agents/skills/`.
  - Exercise answers refined with both passes (humanizer surface pass + structural-humanizer discourse pass).
  - Exercise notebook: code and answers filled by another AI, never run (0 of 23 cells executed; the 2 Nov zip has no outputs). I still need to run it and explain every cell myself.
  - Class notebook `(my notes)` is identical to the original: no notes of my own yet.
  - Next: the 1-hour session above.
- Lesson 6 (Data Leakage & Pipelines):
  - Class notebooks `6 - Data Leakage (my notes)` and `6 - Pipelines (my notes)` reviewed.
  - Exercise `6 - Data Leakage (Exc) (my notes).ipynb`: all filled, but only cells up to 23 ever ran (§0–§2 start). Q17 is my own answer; Q32 onward were written by an AI. Next session (~1 h): Run All, walk through §2–§6, say the §7 scenarios in my own words.
  - Review in progress for oral exam prep (thresholds, target leakage vs overfitting, supervised vs unsupervised leakage).
  - `6 - Data Leakage/study-guide.html` now follows the lecture slides (slide map, types in detail, detect and avoid, plain-words section, 6 more oral questions). Guides for lessons 2, 3, 5 and 6 now follow the slides; lesson 4 has a new `4 - ML Model Performance Evaluation/study-guide.html` (metrics, threshold explorer, Sonar notebook, flower hints). Lesson 7 has `7 - Forecasting/study-guide.html` (Prophet blocks toy, rolling-CV fold counter, Peyton notebook, hints for the R exercise). Online copies of the lesson 2 and 3 guides are older than the local files. Unreadable slide parts are flagged inside each guide.

## Plans

- Walk through Lesson 5 slides and class notebook step-by-step.
- Prepare oral exam answers (why tree models struggle on PCA, how Boruta uses shadow features).
- Review Data Science Fundamentals basics.
