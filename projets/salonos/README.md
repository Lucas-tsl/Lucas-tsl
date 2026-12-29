# SalonOS

> Un PC branché à la TV devient une box multimédia, pilotée depuis le téléphone.

**[Voir la fiche complète sur mon portfolio](https://lucas-troteseil.fr/projects/salonos)**

![Accueil de SalonOS sur la TV : rangée Reprendre avec un épisode en cours, puis les applis YouTube, Twitch, Crunchyroll, Prime Video, Jeux PC, Netflix et Spotify](images/tv-accueil.webp)

*L'accueil sur la TV*

## Ce que ça fait

- Interface TV dans Chrome plein écran : rangée « Reprendre » (épisode Crunchyroll ou Netflix, vidéo YouTube, chaîne Twitch retenus tout seuls), applis, jeux Steam, écran de veille avec heure et météo
- Télécommande web installable : molette de volume, pavé tactile pour piloter la souris, recherche, raccourcis vers les applis les plus ouvertes, mise en page portrait et paysage
- Appli Android native « Salon » : trouve le PC sur le Wi-Fi, boutons de volume du téléphone, tuile des réglages rapides, mini-lecteur sur l'écran verrouillé, « Envoyer sur la TV » depuis le menu Partager
- Maison connectée : lumières SmartThings, Ambilight sans matériel (les lampes prennent la couleur de l'image), commandes vocales « Ok Google » via des interrupteurs virtuels, routines « J'arrive » et « Tu dors ? »
- Manette Xbox en mode TV, allumage et extinction de la TV par le réseau, mise en veille du PC depuis le téléphone, API locale pour Tasker ou Home Assistant
- Mises à jour automatiques du PC et de l'appli Android depuis GitHub, avec retour à la version précédente, sauvegardes quotidiennes des réglages et diagnostic intégré

## Le problème à résoudre

Remplacer une box TV par un PC déjà présent, sans matériel en plus : une interface utilisable au canapé avec une télécommande ou une manette, des sites de streaming qui ne sont pas faits pour être pilotés à distance, une appli Android construite sans Android Studio ni Gradle, et des mises à jour qui s'installent seules sans casser l'usage du soir.

## Comment ça marche

Un serveur Node.js tourne sur le PC Windows et affiche l'interface TV dans Chrome en plein écran. La télécommande web lui parle en WebSocket sur le Wi-Fi de la maison. L'appli Android « Salon » affiche cette télécommande et ajoute les fonctions du téléphone : boutons de volume, widget, tuile des réglages rapides, écran verrouillé.

Les captures sont refaites automatiquement avec des données simulées.

**Outils** : Node.js, JavaScript, WebSocket, Java, Android, PowerShell, SmartThings, Playwright.

## Captures

![Trois écrans de la télécommande : vidéo en cours avec la molette de volume, accueil avec Reprendre et applis, partie de jeu en cours](images/telecommande-apercu.webp)

*La télécommande : vidéo, applis et jeu*

![Quatre écrans de la télécommande : molette de volume autour du bouton OK, pavé tactile, fenêtre Lumières avec couleurs et Ambilight, réglages rangés par thème](images/telephone.webp)

*Molette, pavé tactile, lumières et réglages*

![Télécommande en mode paysage sur tablette, onglets à gauche et molette au centre](images/paysage.webp)

*En paysage ou sur tablette*

![Six versions de la télécommande côte à côte, de la 1.3.0 à la 1.27.0](images/evolution.webp)

*De la version 1.3 à la 1.27*

## Où en est le projet

Version 1.27 sur le PC, 1.23 sur Android. Utilisé tous les jours à la maison.

---

Le code de ce projet est dans un dépôt privé. Cette page le présente sans le publier. [Tous les projets](../README.md)
