# Rue Lucas

> Mon projet de fin de Bachelor : une API, un tableau de bord et une appli iOS pour réserver une maison.

**[Voir la fiche complète sur mon portfolio](https://lucas-troteseil.fr/projects/rue-lucas)**

## Ce que ça fait

- API REST (Node.js/Express/MongoDB) : réservations avec codes uniques (RL-XXXXXX), avis clients, auth JWT, emails automatiques, sécurité renforcée (Helmet, rate limiting, validation, protection NoSQL)
- Dashboard admin (Next.js 15/TypeScript/Tailwind CSS) : CRUD réservations et avis, recherche et filtrage avancés, architecture en couches de services, 26 tests unitaires (94 % de couverture services) + 25 tests E2E Playwright
- Application iOS native (Swift/SwiftUI) : réservation en plusieurs étapes, paiements (Apple Pay, PayPal, Visa), avis et évaluations
- CI/CD GitHub Actions sur l'admin (lint → type-check → test → build), déploiement automatique Vercel pour l'API et le dashboard

## Le problème à résoudre

Concevoir un système de réservation complet pour une location saisonnière — API, back-office et application mobile — en trois dépôts séparés partageant un même contrat de données, dans le cadre d'un projet de fin de Bachelor.

## Comment ça marche

```mermaid
flowchart LR
  I[Appli iOS SwiftUI] --> API[API Node.js / Express]
  W[Tableau de bord Next.js] --> API
  API --> DB[(MongoDB)]
  API --> M[E-mails]
```

**Outils** : Node.js, Express, MongoDB, Next.js, TypeScript, Tailwind CSS, Swift, SwiftUI.

## Où en est le projet

Prototype livré, aujourd'hui archivé. La maison est louée sur Airbnb.

---

Le code de ce projet est dans un dépôt privé. Cette page le présente sans le publier. [Tous les projets](../README.md)
