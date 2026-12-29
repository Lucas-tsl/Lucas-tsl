# Convertisseur d'images

> Une application web pour convertir et alléger des images avant de les mettre en ligne.

**[Voir la fiche complète sur mon portfolio](https://lucas-troteseil.fr/projects/image-processing-app)**

## Ce que ça fait

- Conversion en WebP, AVIF, JPEG ou PNG, avec une qualité de 1 à 100
- Jusqu'à 10 images à la fois, par glisser-déposer
- Suppression d'un fond uni
- Nom de fichier modifiable et téléchargement groupé en ZIP

## Comment ça marche

Un serveur Node.js et Express reçoit les images, Sharp les convertit et Archiver prépare le ZIP. Chaque fichier est limité à 10 Mo et le nombre de requêtes est plafonné.

**Outils** : Node.js, Express, Sharp, JavaScript.

## Où en est le projet

Utilisable, déployé sur Vercel.

---

Le code de ce projet est dans un dépôt privé. Cette page le présente sans le publier. [Tous les projets](../README.md)
