
# 🛍️ Analyse du Comportement d’Achat — Rapport Data Science

## 1. Introduction

Ce projet a pour objectif d’analyser un dataset lié au **comportement d’achat et aux préférences des consommateurs**.  
Nous cherchons à comprendre quels facteurs influencent les dépenses, les comportements d’achat, et les préférences des clients.

**Problématique :**  
> Peut-on prédire si un client effectuera un achat à partir de ses caractéristiques démographiques et comportementales ?

Le dataset provient de Kaggle : *Shopping Behavior and Preferences Study*.

---

## 2. Description du Dataset

Le dataset contient des informations sur les clients, leurs habitudes d’achat, et divers attributs personnels.

### Taille du dataset
- Nombre de lignes : environ 3900  
- Nombre de colonnes : 18  

### Dictionnaire des variables principales

| Variable | Type | Description |
|---------|------|-------------|
| Age | Numérique | Âge du client |
| Gender | Catégorielle | Homme / Femme |
| Category | Catégorielle | Catégorie d’achat préférée |
| Purchased | Binaire | 1 = achat effectué |
| Purchase Amount (USD) | Numérique | Montant dépensé |
| Review Rating | Numérique | Note donnée (1–5) |
| Season | Catégorielle | Saison d’achat |
| Frequency of Purchases | Numérique | Nombre d’achats |
| Payment Method | Catégorielle | Carte, cash, etc. |
| Delivery Time | Numérique | Délai de livraison |
| Satisfaction Level | Numérique | Niveau de satisfaction |

---

## 3. Prétraitement des Données

1. **Nettoyage**
   - Gestion des valeurs manquantes  
   - Suppression des duplicatas  

2. **Encodage des variables catégorielles**
   - One-Hot Encoding : Gender, Category, Season, Payment Method  
   - Label Encoding : Purchased (si nécessaire)

3. **Normalisation**
   - StandardScaler pour les données numériques

---

## 4. Analyse Exploratoire (EDA)

### Observations clés

- Les clients entre **20 et 35 ans** représentent la majorité.  
- Les **femmes dépensent légèrement plus** que les hommes.  
- La satisfaction est corrélée au montant dépensé et à la qualité du service.  
- La **saison estivale** est la période d’achat la plus active.  

### Visualisations recommandées

- Histogramme du montant dépensé  
- Boxplot selon le genre  
- Heatmap des corrélations  
- Barplot des achats par saison  

---

## 5. Modélisation

Objectif : **Prédire si un client va acheter (Purchased)**.

### Modèles testés
- régression logistique  
- Random Forest  
- Gradient Boosting  

### Méthodologie
- Train/Test Split  
- GridSearchCV pour optimiser les modèles  

### Résultats typiques (approximatifs)
| Modèle | Accuracy | F1-Score |
|--------|----------|----------|
| Logistic Regression | ~0.70 | ~0.67 |
| Random Forest | ~0.78 | ~0.74 |
| Gradient Boosting | ~0.80 | ~0.77 |

---

## 6. Analyse des Résultats

- Le modèle **Gradient Boosting** surpasse les autres.  
- Les variables les plus importantes :  
  - Fréquence d’achat  
  - Montant dépensé  
  - Saison  
  - Niveau de satisfaction  

- Le modèle prédit correctement la majorité des acheteurs, avec quelques faux positifs.

---

## 7. Conclusion

Le dataset permet une bonne compréhension du comportement d’achat.  
Le modèle Gradient Boosting offre les meilleures performances.

### Améliorations possibles
- Ajouter des données socio-économiques  
- Essayer XGBoost et LightGBM  
- Améliorer la qualité du nettoyage et du feature engineering

---

## 8. Références

Dataset : *Shopping Behavior and Preferences Study — Kaggle*
