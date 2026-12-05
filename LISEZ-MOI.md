# EXTRA — site internet + application Field OS

Conçu et développé par Saïd OUFQIR.

## Fichiers (tous à mettre à la racine du dépôt GitHub)

- `index.html` : le site vitrine (accueil, 3 pôles, méthode, offre découverte 180 €, zone d'intervention, FAQ, contact, mentions légales).
- `manifest.webmanifest`, `sw.js`, icônes `*.png` : rendent l'appli **installable** sur PC et téléphone, et utilisable hors connexion.
- `app.html` : l'application terrain **Field OS** (clients, dossiers, visite avec photos, devis A/B/C avec PDF, artisans, PLU, portail client par QR code, pipeline des affaires, réglages et sauvegarde).

## À personnaliser avant la mise en ligne

1. **Site** : en bas de `index.html`, compléter la ligne `const CONFIG={tel:'',mail:'',legal:'…'}` avec le téléphone, l'e-mail et les mentions légales (raison sociale, SIRET, adresse).
2. **Appli** : Réglages → renseigner l'e-mail EXTRA (pour recevoir les choix des clients venant du portail QR) et le téléphone.
3. **Appli** : Vider l'exemple, puis créer les vrais dossiers.

## Bon à savoir

- Les données de l'appli restent dans l'appareil qui l'utilise (rien sur un serveur). Faites des sauvegardes (Réglages → Sauvegarder).
- Le portail client affiche le contenu du devis contenu dans le lien du QR code : le client ne peut rien modifier. Si le devis change, réimprimez le QR.
- Le QR code a besoin d'internet la première fois (bibliothèque chargée depuis cdnjs).
- Hébergement conseillé : GitHub Pages (un nouveau dépôt, par exemple `EXTRA`), avec les deux fichiers à la racine.

## Installer l'appli (une fois le site en ligne en https)

- **PC (Chrome ou Edge)** : ouvrir `…/app.html` → icône « Installer » dans la barre d'adresse (ou menu ⋯ → Applications → Installer EXTRA).
- **iPhone (Safari)** : ouvrir `…/app.html` → bouton Partager → « Sur l'écran d'accueil ».
- **Android (Chrome)** : ouvrir `…/app.html` → menu ⋮ → « Installer l'application ».

⚠️ Chaque appareil garde ses propres données (pas encore de synchronisation entre PC, téléphone et collègue). Pour transférer : Réglages → Sauvegarder sur un appareil, puis Restaurer sur l'autre.
