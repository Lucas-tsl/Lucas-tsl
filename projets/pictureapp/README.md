# PictureApp — éditeur photo local avec IA (Windows + Mac)

Éditeur photo professionnel, local et gratuit, pour Windows et Mac. Construit avec Electron,
un moteur de rendu WebGL2 16 bits et des modèles d'IA qui tournent entièrement sur la machine :
aucune photo ne quitte jamais l'ordinateur.

![L'éditeur](./images/editeur.jpg)

## Ce que fait l'application

- **Développement complet** : exposition, contraste, courbes, TSL 8 couleurs, grain, vignettage,
  netteté, réduction du bruit par IA, correction d'objectif et d'horizon. Lecture des RAW
  (Nikon, Sony, Canon, Fujifilm...), HEIC, TIFF 16 bits. Les originaux ne sont jamais modifiés.
- **17 styles professionnels appris par IA** : le modèle a été entraîné sur 24 996 photos de
  photographes professionnels triées en 17 familles (heure dorée, heure bleue, cinéma, argentique,
  moody, noir et blanc, océan, forêt, automne, portrait, rue, nuit, action...). Il analyse chaque
  photo et traduit le style en réglages normaux, donc tout reste modifiable, et un curseur dose
  l'effet de 0 à 150 %.
- **Masques automatiques** : ciel, sujet, peau, cheveux, vêtements, eau, végétation, bâtiments,
  yeux, dents, lèvres... combinables entre eux (ajouter, retirer, intersecter), plus masques de
  luminance, de couleur et au pinceau.
- **Retouche** : tampon, correcteur, suppression automatique des défauts de peau et des poussières,
  remplissage génératif (Stable Diffusion local), fluidité, suppression d'objets par IA.
- **Calques** : texte, formes, images, dégradés, remplacement de ciel, 16 modes de fusion,
  placement devant ou derrière le sujet.
- **Assemblage** : panorama et fusion HDR en 16 bits.
- **Flux de travail** : notes par étoiles, retouche par lot, import de LUT .cube et de
  préréglages Lightroom .xmp, copie d'ambiance d'une photo à une autre.

## Les styles en action

La même photo dans les 17 styles, appliqués automatiquement par le modèle :

![Styles sur une photo de montagne](./images/styles-montagne.jpg)

Sur un portrait, la peau est protégée automatiquement (détection des visages).

## Avant / après (retouche automatique)

![Avant après : slackline en montagne](./images/avant-apres-DSC09701.jpg)

![Avant après : portrait surf](./images/avant-apres-_DSC0382.jpg)

![Avant après : lac de montagne](./images/avant-apres-IMG_2338.jpg)

![Avant après : vallée au couchant](./images/avant-apres-DSC09712.jpg)

## Masques et calques

Le masque « Ciel » détecté par l'IA, affiché en rouge, et les réglages locaux qui ne touchent
que cette zone :

![Masques](./images/masques.jpg)

Un texte placé derrière le sujet en un clic, grâce au détourage automatique :

![Calques](./images/calques.jpg)

## Deux ordinateurs, une seule app

Le Mac garde les photos et l'interface, le PC fixe fait les calculs lourds d'IA.
La liaison est chiffrée de bout en bout (AES-256-GCM, appairage par code) et ne sort jamais
du réseau local. Si le PC est éteint, le Mac fait tout en local.

![Liaison entre deux ordinateurs](./images/liaison.jpg)

## Résultats mesurés

Sur un jeu de test de 3 750 photos professionnelles jamais vues pendant l'entraînement,
le modèle de style rapproche la photo du rendu du photographe mieux que toutes les références :

| Méthode | Erreur (plus bas = mieux) |
|---|---|
| **Modèle PictureApp** | **0,283** |
| Photo dégradée sans retouche | 0,414 |
| Réglages moyens du style | 0,608 |
| Photo pro la plus proche | 0,684 |

Le modèle gagne dans chacune des 17 familles de styles.

## Technique

Electron + moteur WebGL2 en virgule flottante (Display P3, OKLab), le même shader pour l'aperçu
et l'export par tuiles. IA en ONNX Runtime (DirectML sur carte graphique Windows, sinon CPU) :
BiRefNet, SkySeg, Depth Anything V2, YuNet, SAM 2.1, LaMa, SCUNet, Real-ESRGAN, EoMT, MediaPipe,
CLIP, Stable Diffusion 1.5 inpainting. Panorama et HDR avec OpenCV (ORB + RANSAC, fusion
multi-bandes / Mertens). Tout est open source et tourne sans Internet après l'installation.

---

*Projet personnel de Lucas Troteseil, développé en pilotant Claude (IA). Le code source vit dans un
dépôt privé ; cette page en est la présentation publique. Plus de détails sur
[lucas-troteseil.fr](https://lucas-troteseil.fr).*
