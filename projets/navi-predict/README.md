# Navi Predict

> Ma thèse de Mastère 2 : prédire l'abandon de panier et déclencher des relances utiles.

**[Voir la fiche complète sur mon portfolio](https://lucas-troteseil.fr/projects/navi-predict)**

## Ce que ça fait

- Classification supervisée (abandon oui/non) : régression logistique, forêt aléatoire et gradient boosting comparés
- Données réelles : export GA4 vers BigQuery et paniers WooCommerce et PrestaShop, unifiés dans PostgreSQL
- API FastAPI appelée par le module panier de Navi, back-office accessible pour suivre scores et relances
- Cadre RGPD, Consent Mode V2, accessibilité RGAA/WCAG et AI Act intégrés dès la conception

## Le problème à résoudre

Passer d'un prototype sur données simulées (M1) à un modèle entraîné sur de vraies sessions, intégré au parcours d'achat sans dégrader l'expérience ni contourner le consentement des visiteurs.

## Comment ça marche

```mermaid
flowchart LR
  GA4[GA4] --> BQ[BigQuery] --> PG[(PostgreSQL)]
  WC[WooCommerce] --> PG
  PS[PrestaShop] --> PG
  PG --> M[Entraînement du modèle]
  M --> API[API FastAPI]
  NAVI[Module panier de Navi] <--> API
  API --> BO[Back-office]
```

Ce schéma est l'architecture visée. La prédiction ne se fait que si le visiteur a donné son accord, et il est informé de l'usage de l'IA.

**Outils** : Python, scikit-learn, BigQuery, PostgreSQL, FastAPI, WooCommerce, PrestaShop.

## Où en est le projet

En cours. Rendu de la thèse le 22 août 2027, soutenance le 3 septembre 2027.

---

Le code de ce projet est dans un dépôt privé. Cette page le présente sans le publier. [Tous les projets](../README.md)
