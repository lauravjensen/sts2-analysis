# Slay the Spire 2: Card Economics & Energy Efficiency Analysis

**Author:** Laura Jensen  
**Date:** December 14, 2026  
**Links:** [Open in Google Colab]((https://colab.research.google.com/drive/1U9eImmSJ-If0Y0TF5M72-ZF6Bv-w2TCI?usp=sharing)) | [Read the Project Webpage](YOUR-WEBSITE-LINK)

---

## Project Overview
This repository contains the data, Python code, and visualizations for an end-to-end data science analysis of ***Slay the Spire 2*** (`v0.111.1`, Main Branch). By merging base card attributes with community run telemetry across over a million submitted runs from [Spire Codex](https://spire-codex.com), this project examines how the game's core resource of Energy translates into numerical output (damage and block) across playable characters, and whether mathematically efficient cards actually lead to higher win rates.

### Research Questions
1. **How does energy cost translate into numerical output across characters?** Comparing Damage per Energy (DPE), Block per Energy (BPE), and 0-cost card distributions across Ironclad, Silent, Defect, Regent, and Necrobinder.
2. **Are there diminishing returns on higher-cost cards, or is the increase proportional?** Modeling raw damage across energy cost tiers and fitting a Multiple Linear Regression model (`scikit-learn`) to isolate the value of `+1 Energy` while controlling for character, rarity, and secondary utility keywords.
3. **Do mathematically efficient cards actually win more runs?** Testing statistical correlations (`scipy.stats.pearsonr`) between upfront card efficiency (`DPE`/`BPE`) and community win rates.

---

## Key Findings
* **Character Identity Shapes Resource Math:** **Regent** (`8.52` mean DPE) and **Necrobinder** (`7.82` mean DPE) lead in raw positive-cost damage efficiency, while **Ironclad** leads in upfront defense (`6.69` mean BPE). **Silent** and **Defect** trade positive-cost base stats for 0-cost tempo, Poison scaling, and Orb/card-scaling engines.
* **No Universal "Energy Tax":** All five characters converge around `~7–8.5` median base damage at 1 Energy. Multiple linear regression (anchored to a 0-cost Common Ironclad baseline of `4.79` damage) shows that `+1 Energy` adds `+3.50` base damage on average, while keywords like `Exhaust` (`-1.91`) and `Debuffs/Powers` (`-0.66`) impose a measurable stat tax (`R² = 0.254`).
* **Synergy Beats Raw Upfront Stats:** Upfront Damage per Energy has a statistically significant **negative correlation** with winning runs (`r = -0.223`, `p = 0.0189`). High-DPE "stat traps" often carry harsh penalties or fall off in late acts, whereas **Powers** (`43.14%` mean win rate) and **Synergy Engines** consistently drive victories.

---

## Repository Structure

```text
├── STS2_analysis.ipynb                # Main Google Colab analysis & narrative notebook
├── data/
│   ├── cards_raw.json                 # Raw static card definitions (/api/cards, pulled Dec 8, 2026)
│   └── card_scores_raw.json           # Raw community win-rate & Elo telemetry (/api/runs/scores/cards)
├── figures/
│   ├── q1_character_efficiency.png    # DPE & BPE boxplots across characters
│   ├── q2_energy_scaling_curve.png    # Median damage scaling across 0, 1, 2, and 3+ cost tiers
│   ├── q2_feature_impacts.png         # Linear regression feature coefficient bar chart
│   └── q3_efficiency_vs_winrate.png   # DPE & BPE vs. community win-rate scatter plots
└── README.md
```

---

## How to Reproduce
1. Clone this repository or open `STS2_analysis.ipynb` directly in [Google Colab](https://google.com).
2. Ensure `cards_raw.json` and `card_scores_raw.json` are in the working directory (the notebook will automatically load from these local JSON snapshots if present, or fetch fresh data from the Spire Codex API).
3. Run all cells from top to bottom (`Runtime > Run all`). Required Python libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `scikit-learn`, `scipy`) come pre-installed in Google Colab.

---

## Data Sources & Credits
* **Data:** [Spire Codex](https://spire-codex.com) & [Spire Codex Developer API](https://spire-codex.com)
* **Tools & Documentation:** [Plotly Express](https://plotly.com), [Scikit-Learn](https://scikit-learn.org), [SciPy](https://scipy.org)
