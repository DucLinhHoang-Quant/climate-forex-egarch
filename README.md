# Climat et Marché des Changes

### Analyse économétrique de l'impact des facteurs météorologiques sur le volume de trading EUR/USD via modèle EGARCH(1,1)

### *Weather effects on the FX market: An EGARCH analysis of the EUR/USD trading volume*

---

**Auteur / Author:** Hoang Duc Linh
**Année / Year:** 2021
**Domaine / Field:** Finance comportementale · Économétrie financière · Climate Finance

---

## 🇫🇷 Résumé

Des recherches récentes ont démontré que les facteurs météorologiques influencent l'humeur des investisseurs et leurs décisions financières. Cependant, la littérature existante se concentre presque exclusivement sur le marché boursier. **Cette étude comble une lacune en examinant l'impact des facteurs météorologiques sur le marché des changes**, plus précisément sur le volume d'échanges du couple EUR/USD.

### Question de recherche

> Comment la température maximale, la pression atmosphérique et les précipitations à Londres influencent-elles le volume de trading quotidien du couple EUR/USD ?

### Résultats principaux

| Facteur météorologique | Effet sur le volume de trading | Significativité |
|---|---|---|
| Température maximale | **Positif** | p < 0.01 |
| Précipitations | **Négatif** | p < 0.01 |
| Pression atmosphérique (si T > 22°C) | **Négatif** | p < 0.01 |

**Lecture clé:** À Londres, ville au climat froid, une hausse de température reste majoritairement dans la zone de confort psychologique — elle améliore l'humeur des traders plutôt que de la dégrader. Ce résultat nuance les conclusions de Jonathan et al. (2021) sur le marché boursier parisien, où les températures extrêmes (>30°C) affectent négativement l'activité.

---

## 🇬🇧 Abstract

Recent research has shown that weather factors influence investor mood and financial decision-making. However, the existing literature focuses almost exclusively on equity markets. **This study addresses a gap by examining the impact of weather factors on the foreign exchange market**, specifically on the trading volume of the EUR/USD pair.

### Research question

> How do maximum temperature, atmospheric pressure and precipitation in London affect the daily trading volume of the EUR/USD pair?

### Key findings

| Weather factor | Effect on trading volume | Significance |
|---|---|---|
| Maximum temperature | **Positive** | p < 0.01 |
| Precipitation | **Negative** | p < 0.01 |
| Atmospheric pressure (if T > 22°C) | **Negative** | p < 0.01 |

**Key interpretation:** In London, a cold-climate city, temperature increases remain mostly within the psychological comfort zone — they improve trader mood rather than worsen it. This result nuances the conclusions of Jonathan et al. (2021) on the Paris stock market, where extreme temperatures (>30°C) negatively affect trading activity.

---

## 📊 Données / Data

| Élément | Détail |
|---|---|
| **Période** | 01/01/2001 — 31/10/2008 |
| **Observations** | 2.861 observations quotidiennes |
| **Variable dépendante** | Volume de trading EUR/USD |
| **Variables indépendantes** | Température max, pression atmosphérique, précipitations, spread bid-ask |
| **Source financière** | Données de marché EUR/USD |
| **Source météorologique** | [NASA POWER Data Access Viewer](https://power.larc.nasa.gov/data-access-viewer/) |
| **Localisation météo** | Londres (centre financier dominant du marché des changes) |

### Pourquoi Londres ? / Why London?

- **Centre financier dominant:** Londres représente plus d'un tiers des opérations de change mondiales
- **Sensibilité thermique élevée:** selon Mintel (2008), seulement 0,5% des logements britanniques sont équipés de climatisation — les traders sont donc particulièrement exposés aux variations thermiques

---

## 🔬 Méthodologie / Methodology

### Équation économétrique

```
ΔLnVolume_t = β₁ + β₂·ΔLnTemperature_t + β₃·ΔLnPression_t
            + β₄·Precipitation_t + β₅·ΔLnBidAskSpread_t + ε_t
```

### Démarche / Approach

1. **Estimation OLS initiale** — résultats non significatifs pour température et pression
2. **Test d'hétéroscédasticité ARCH** — détection d'effets ARCH d'ordre 1 (p < 0.01)
3. **Estimation EGARCH(1,1)** — modèle retenu pour capturer l'asymétrie des chocs
4. **Comparaison AIC / Schwarz Criterion** — validation du choix EGARCH vs OLS
5. **Analyse segmentée** — jours où T_max > 22°C (seuil de confort thermique NF X35-203/ISO 7730)

### Pourquoi EGARCH ? / Why EGARCH?

Le modèle EGARCH(1,1) a été retenu pour trois raisons :
- Il permet de simuler **l'effet de levier** via une courbe d'influence asymétrique
- Il lève les contraintes de non-négativité des paramètres du GARCH standard
- Il garantit des estimations de variance conditionnelle strictement positives (log-spécification)

---

## 📈 Résultats détaillés / Detailed results

### Comparaison des modèles

| Critère | OLS | EGARCH(1,1) |
|---|---|---|
| R² | 0.161 | 0.043 |
| AIC | 5.083 | **4.433** |
| Schwarz Criterion | 5.093 | **4.452** |
| Test ARCH résiduel | Présent (rejet H₀) | **Absent (non-rejet H₀)** |

→ **EGARCH est statistiquement supérieur** pour ce jeu de données.

### Coefficients EGARCH(1,1) — modèle principal

| Variable | Coefficient | p-value |
|---|---|---|
| Constante | -0.0574 | 0.0000 *** |
| ΔLnTemperature | +0.1113 | 0.0000 *** |
| ΔLnPression | +0.1615 | 0.8868 |
| Precipitation | -0.0082 | 0.0000 *** |
| ΔLnBidAskSpread | -0.4371 | 0.0000 *** |

*\*\*\* significatif au seuil de 1%*

---

## 📚 Revue de littérature / Literature review

L'étude s'appuie sur plus de **20 références académiques** couvrant :

- **Finance comportementale:** Cunningham (1979), Saunders (1993), Hirshleifer & Shumway (2003), Kamstra et al. (2003), Goetzmann et al. (2014)
- **Météo et marchés:** Bassi et al. (2013), Heyes et al. (2016), Makridis (2018), Jonathan et al. (2021), Waldemar et al. (2021)
- **Économétrie GARCH:** Engle (1982), Bollerslev (1986), Nelson (1990)
- **Climat et économie:** Colacito et al. (2018), Moore et al. (2015), Hsiang et al. (2013)

---

## 🧭 Limitations et pistes futures / Limitations and future work

### Limites reconnues

1. **Dépendance au spread bid-ask** — la suppression de cette variable rend le R² négatif, indiquant que le volume de trading est influencé par de nombreux autres facteurs non modélisés
2. **Échantillonnage géographique** — données météo limitées à Londres, alors que le volume mesuré est mondial
3. **Fenêtre temporelle** — période 2001-2008, antérieure à la crise financière mondiale

### Prolongements suggérés

- Étendre la période jusqu'à 2020-2024 pour capturer l'impact post-crise
- Intégrer d'autres centres financiers (New York, Tokyo, Singapour) en pondération géographique
- Ajouter des variables climatiques supplémentaires : humidité, qualité de l'air, durée d'ensoleillement
- Tester d'autres couples de devises (GBP/USD, USD/JPY) pour vérifier la robustesse

---

## 📂 Contenu du dépôt / Repository contents

```
.
├── README.md                          # Ce fichier / This file
├── paper/
│   └── Climat_Marche_Changes.pdf      # Article complet / Full paper
├── data/
│   └── README.md                      # Description des données
├── code/
│   └── egarch_estimation.prg          # Script EViews (si disponible)
└── figures/
    └── *.png                          # Graphiques extraits du papier
```

---

## 📖 Citation

Si vous souhaitez référencer ce travail :

```bibtex
@misc{hoang2021climat,
  author = {Hoang, Duc Linh},
  title  = {Climat et Marché des Changes : Analyse économétrique de l'impact
            des facteurs météorologiques sur le volume de trading EUR/USD},
  year   = {2021},
  note   = {Recherche indépendante}
}
```

---

## 👤 Contact

**Hoang Duc Linh**
📧 duclinh.hoang@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/duc-linh-hoang)
📍 Nancy, France

---

## 📄 Licence / License

Ce travail est partagé à des fins de recherche et d'enseignement. Toute utilisation ou citation doit mentionner l'auteur original.

*This work is shared for research and educational purposes. Any use or citation must credit the original author.*
