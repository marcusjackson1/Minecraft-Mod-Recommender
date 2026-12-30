# Minecraft Mod Recommender
Which model best predicts the mods that belong in a Minecraft modpack, and can it help players discover niche mods?

## Results (Look at report for full analysis)
- Logistic regression (L2) got the best Recall@10: 0.366, versus 0.266 for popularity.
- Gradient boosting was the best classifier (F1 0.608, ROC-AUC 0.858).
- Gradient boosting also found the most niche mods (niche Recall@10 of 0.185).
- Which mods appear together was the strongest signal.

## Data
1,390 modpacks and 2,716 mods after cleaning, from the Modrinth API: https://docs.modrinth.com/api/
The notebook downloads the data on its first run.

## How to run
Run `pip install -r requirements.txt`, then run `mod_recommender.ipynb`.
