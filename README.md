# Titanic Survival Classification — RapidMiner

## Overview
This project builds a **Decision Tree** classifier in **Altair AI Studio / RapidMiner** to predict Titanic passenger survival.

## Workflow (RapidMiner Process)
1. Read CSV
2. Select relevant attributes
3. Set Role (`Survived` as label)
4. Handle missing values
5. Feature engineering (Generate Attributes)
6. Convert label to nominal/binominal
7. Split data (stratified sampling)
8. Train Decision Tree on training set
9. Apply model on training and test sets
10. Evaluate performance (train vs test)

## Files
- `pipeline.rmp` — RapidMiner process
- `titanic.csv` — Dataset

## How to Run
1. Open Altair AI Studio / RapidMiner.
2. Open `pipeline.rmp`.
3. Update the dataset path in **Read CSV** (if needed).
4. Run the process and review:
   - Decision Tree model
   - Train Performance
   - Test Performance

## Notes
- Split Data uses **stratified sampling** for a balanced class distribution.
- The model is evaluated on both train and test sets to check generalization.
