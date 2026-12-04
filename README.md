> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Reserving: Chain-Ladder, Mack and Cape Cod vs. machine learning

**Backtest on 343 real loss triangles.** For each insurer and each line, we estimate the loss reserve at year-end 1997 using classic actuarial methods and an XGBoost model, then compare each estimate with what insurers **actually paid later** (1998-2006).

Data: [CAS Loss Reserving Database](https://www.casact.org/publications-research/research/research-resources/loss-reserving-data-pulled-naic-schedule-p) (Meyers & Shi), a public Casualty Actuarial Society database built from U.S. insurers' regulatory "Schedule P" filings. Six lines: personal auto, workers' compensation, commercial auto, medical malpractice, products liability, general liability.

![Exemple de triangle](outputs/figures/exemple_triangle.png)

## Why this database

Each triangle is a **complete square** of 10 accident years × 10 development years. The upper part (calendar years ≤ 1997) is what an actuary knew at year-end 1997; the lower part was realized afterward. This makes it possible to measure each method's actual error, which is impossible on a standard triangle.

## Methods compared

| Method | Principle |
|---|---|
| **Chain-Ladder** | Volume-weighted development factors applied to the latest known payment |
| **Mack (1993)** | Chain-Ladder prediction error, 95% prediction interval (log-normal) |
| **Cape Cod (Bornhuetter-Ferguson)** | Reserve = a priori loss ratio × premium × undeveloped share; ratio estimated by Cape Cod |
| **XGBoost** | Learns, from **other** companies, the correction to apply to Chain-Ladder development |

Chain-Ladder, Mack and Cape Cod are implemented by hand in [`src/chainladder.py`](src/chainladder.py) and validated on the reference **RAA** triangle (Mack, 1993): total reserve 52 135 and Mack standard error 26 909, identical to the R `ChainLadder` package.

### The machine learning model

Chain-Ladder uses only a single company's past payments. The ML model starts from the company's Chain-Ladder development and learns to correct it using information Chain-Ladder ignores:

- **case reserves / payments**: case-by-case reserves signal future payments;
- **payments / premiums**: the level of claims already reached;
- the **market** average development for the line, insurer size, development lag, remaining horizon.

Target: log(actual development) − log(Chain-Ladder development). When the model has no useful information, it falls back to Chain-Ladder. Since cumulative payments cannot decrease, the predicted ultimate is at least equal to the latest known payment.

**No information leakage:**

- the model is trained only on cells known at year-end 1997;
- **each company is reserved by a model that has never seen it** (5
| Triangles où la méthode bat Chain-Ladder | – | – | 56 % |

Résultats stables : en changeant le découpage aléatoire des compagnies, l'erreur quadratique du modèle ML reste entre 4,5 et 5,0 % des primes.

![Erreurs par branche](outputs/figures/erreurs_par_branche.png)

Détail par branche : [`outputs/resume_par_branche.csv`](outputs/resume_par_branche.csv) ; résultat de chaque triangle : [`outputs/backtest_par_triangle.csv`](outputs/backtest_par_triangle.csv).

**Ce qu'il faut retenir**

- **Le ML réduit surtout les grosses erreurs.** L'erreur médiane bouge peu, mais l'erreur quadratique baisse d'un tiers par rapport à Chain-Ladder : le modèle évite les dérapages, notamment en RC médicale et en RC produits, où Chain-Ladder est très instable.
- **Les provisions dossier sont l'information la plus utile** après le niveau de sinistralité : c'est l'intuition des méthodes de type *Munich Chain-Ladder*, retrouvée ici par le modèle.
- **Attention au sens du biais.** Chain-Ladder surestime les réserves sur la période (+12,8 %), le ML les sous-estime légèrement (−6 %). En pratique, une sous-estimation est plus risquée pour un assureur : un modèle ML devrait servir de second avis, pas remplacer l'actuaire.
- **L'intervalle à 95 % de Mack est trop étroit** : il ne contient la vraie réserve que dans 77 % des cas (57 % en accidents du travail). C'est le constat de Meyers (2015) sur la même base : le modèle de Mack sous-estime l'incertitude.

| Variables utilisées par le modèle | Couverture réelle de l'intervalle de Mack |
|---|---|
| ![Variables](outputs/figures/variables_xgboost.png) | ![Couverture Mack](outputs/figures/couverture_mack.png) |

![Réserves estimées contre réelles](outputs/figures/reserves_estimees_vs_reelles.png)

**Notebook pas à pas :** [`notebooks/analyse_provisionnement.ipynb`](notebooks/analyse_provisionnement.ipynb) reprend la validation sur RAA, un exemple de triangle, le backtest complet et les graphiques, déjà exécutés. Il s'affiche directement sur GitHub, sans rien installer.

## Lancer le projet

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows (source .venv/bin/activate sous Linux / macOS)
pip install -r requirements.txt

python main.py                    # télécharge les données CAS (une fois), backtest complet, écrit outputs/
python -m pytest                  # tests unitaires (dont RAA et absence de fuite)
```

Durée : environ 1 minute.

## Structure

```
├── notebooks/              # notebook pas à pas, déjà exécuté
├── main.py                 # backtest complet
├── src/
│   ├── data.py             # téléchargement CAS, contrôle qualité, triangles 10 × 10
│   ├── chainladder.py      # Chain-Ladder, Mack, Cape Cod (implémentation propre)
│   ├── ml.py               # XGBoost : variables, entraînement, validation croisée par compagnie
│   ├── backtest.py         # réserve réelle, métriques par branche
│   └── plots.py            # figures
├── tests/                  # RAA (Mack 1993), absence de fuite, tailles des tables
├── outputs/                # figures, résultats par triangle et par branche
└── requirements.txt
```

## Limites et pistes

- Les données couvrent 1988-1997 ; les cadences de règlement ont changé depuis.
- Contrôle qualité volontairement simple (primes et paiements positifs) : 343 triangles retenus sur 779.
- Pas de facteur de queue : l'ultime est pris au retard 10, comme dans la base.
- Pistes : bootstrap ODP pour comparer à Mack sur l'incertitude, modèle ML probabiliste (quantiles) pour produire ses propres intervalles, comparaison avec les réserves comptabilisées par les assureurs.

## Références

- Mack, T. (1993). *Distribution-free calculation of the standard error of chain ladder reserve estimates.* ASTIN Bulletin.
- Meyers, G. (2015). *Stochastic Loss Reserving Using Bayesian MCMC Models.* CAS Monograph 1.
- Meyers, G. & Shi, P. *Loss Reserving Data Pulled From NAIC Schedule P.* Casualty Actuarial Society.

## Outils

Python · NumPy · pandas · XGBoost · SciPy · Matplotlib


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
