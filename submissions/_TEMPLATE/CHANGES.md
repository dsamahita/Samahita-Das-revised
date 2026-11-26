
problem_number: P15
university_roll_no: "24020570038"
name: "Samahita Das"
paper_title: "Fair Early Prediction of Higher-Education Dropout and Academic Success: A Fairness Audit Across Scholarship and Gender Groups"
article_type: "Original Research Article"
code_repository: "https://github.com/dsamahita/ml-proj"
dataset_source: "UCI Predict Students' Dropout and Academic Success - https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success"
dataset_licence: "CC BY 4.0"
target_venue: ""
revision: 1
# Response to feedback

For **each** point in your feedback (required revisions, minor revisions and the checklist), write what you changed and where. If you did not make a change, explain why.

| # | Feedback point (short) | What I changed | Where (section / table / figure / file) |
|---|---|---|---|
| 1 | Add baseline models|Added Majority Class and Stratified Dummy baselines for comparison with the trained models.|Experimental Results; test evaluation script |
| 2 |  improve model evaluation|Added an independent stratified 80:20 train-test split and evaluated the selected model using accuracy, precision, recall and F1-score.  |  Methodology; Results|
| 3 |Include confusion matrix  | Added the test-set confusion matrix to show class-wise prediction performance. |  Results; Confusion Matrix table |
|4|Include fairness evaluation|Added Equal Opportunity Difference (EOD) and Demographic Parity Difference (DPD) calculations for scholarship and gender groups.|Fairness Analysis; Fairness Results table|
|5|Explain model selection|Used stratified five-fold cross-validation on the training data for hyperparameter tuning and model selection.|Methodology; Model Selection|
|6|Clarify early prediction|Excluded second-semester academic features to maintain the early-prediction setting.|Methodology; Dataset and Preprocessing|
|7|Update experimental results|Updated model performance, confusion matrix and fairness values using the latest test-set results.|Results; Tables 7–10|

## Other changes
Updated the abstract and results discussion to reflect the revised evaluation.

Updated the data access date.

Improved the explanation of fairness results and limitations.

## Reproducibility
Repository commit used for this version: <ADD ACTUAL COMMIT HASH>

Command that regenerates all results: python -u test.py
