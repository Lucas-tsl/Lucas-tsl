# Pilotage

> Une app Mac pour piloter mon PC fixe par SSH, publier mes extensions et surveiller mes sites.

**[Voir la fiche complète sur mon portfolio](https://lucas-troteseil.fr/projects/pilotage-mac)**

![Vue d'ensemble de Pilotage : huit tuiles, une extension à envoyer, l'état de la sauvegarde et la santé du PC](images/vue-ensemble.webp)

*La vue d'ensemble (données de démonstration)*

## Ce que ça fait

- **Conteneurs** : lancer, arrêter ou ouvrir les sites de test Docker du PC, et lire leur journal
- **Fichiers** : copier dans les deux sens par glisser-déposer, ou ouvrir un dossier du PC dans VS Code
- **Publication** : l'envoi d'une extension vers WordPress.org est préparé dans l'app, puis confirmé au clavier
- **Surveillance** : pannes (même Mac éteint), fin de certificat et fin de nom de domaine
- **Vitesse et SEO** : mesures Lighthouse et contrôles SEO de chaque site
- **Mots de passe** : un coffre chiffré ouvert par Touch ID, avec une copie de secours chiffrée
- **Recherche** : ⌘K ouvre un onglet, un site, un dépôt ou une action

## Le problème à résoudre

Donner des boutons à des commandes qui agissent sur un autre ordinateur, sans ouvrir de faille ni permettre une erreur irréversible : noms de fichiers jamais lus comme du code, clé SSH pour seul accès, et une publication sur WordPress.org qui demande toujours un accord tapé au clavier.

## Comment ça marche

L'app est écrite avec Electron et Node.js. Elle se connecte au PC avec la clé SSH du Mac : rien à installer sur le PC, aucun port à ouvrir sur la box. Un site de test s'ouvre dans un tunnel, visible sur ce Mac seulement. Le coffre utilise un module Swift, et sa clé reste dans la puce de sécurité du Mac.

Les tests se connectent à un faux PC (vrai serveur SSH, PowerShell et fausse commande Docker) et passent avant chaque version.

**Outils** : Electron, JavaScript, Node.js, SSH, PowerShell, Docker, Swift, Lighthouse, GitHub Actions.

## Captures

![Onglet Conteneurs : boutiques WordPress et PrestaShop de test avec les boutons Ouvrir, Arrêter et Lancer](images/conteneurs.webp)

*Les sites de test du PC (données de démonstration)*

![Écran d'envoi vers WordPress.org : six étapes et un terminal qui attend que l'on tape OUI](images/envoi.webp)

*Un envoi, confirmé au clavier (données de démonstration)*

![Onglet Surveillance en mode clair : deux sites en ligne, une panne passée et les réglages](images/surveillance.webp)

*La surveillance, en mode clair (données de démonstration)*

![Coffre de mots de passe ouvert, en mode clair : trois entrées fictives avec les boutons Copier, Modifier et Supprimer](images/coffre.webp)

*Le coffre ouvert par Touch ID (données de démonstration)*

## Où en est le projet

Version 0.12.0 (décembre 2026).

## Pour aller plus loin

- [Piloter mon PC fixe depuis mon Mac : l'app que j'ai construite autour de SSH](https://lucas-troteseil.fr/blog/app-mac-piloter-pc-fixe-ssh-electron)

---

Le code de ce projet est dans un dépôt privé. Cette page le présente sans le publier. [Tous les projets](../README.md)
