# Prem-Elo-and-Match-Predictor
Explainable Elo rating system and match outcome predictor for Premier League soccer, built in Python.

The Premier League can be difficult to interpret in terms of how much better a team is than another based on previous games. Sometimes, there is a need for more than points and goal difference over all games.

## What it does
- Cleans matches of Premier League data
- Builds an Elo-style rating model that updates after each match
- Compares performance-weight settings (w = 0, 0.2, 0.4, -0.2)
- Trains a Logistic Regression model to predict match outcomes

## Results
- Draws were not able to be predicted. And once they were, the accuracy went down
- Adding in shots, shots on target, and corners does not improve the Elo model.

## Data
Dataset link: https://football-data.co.uk/englandm.php

## Authors
Evan Berlinski and Logan Gisondi, CS 250 Final Project
