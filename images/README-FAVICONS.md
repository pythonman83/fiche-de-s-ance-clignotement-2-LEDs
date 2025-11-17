# 🎨 Favicons Arduino LED - Guide d'Utilisation

## 📦 Fichiers Générés

Voici tous les fichiers favicon qui ont été créés pour votre page :

### Fichiers PNG (différentes tailles)
- `favicon-16x16.png` - Pour les onglets de navigateur (petite taille)
- `favicon-32x32.png` - Pour les onglets de navigateur (taille standard)
- `favicon-64x64.png` - Pour les barres de favoris
- `favicon-128x128.png` - Pour les écrans de résolution moyenne
- `favicon-192x192.png` - Pour les appareils mobiles et PWA
- `favicon-256x256.png` - Pour les écrans haute résolution
- `favicon-arduino-leds.png` (512x512) - Version originale haute qualité

### Fichier ICO
- `favicon.ico` - Format classique pour maximum de compatibilité (contient plusieurs tailles)

## 🚀 Utilisation

### Option 1 : Tous les fichiers dans le même dossier
Placez tous les fichiers favicon dans le même dossier que votre fichier HTML `fiche-seance-leds-alternees.html`.

Le code HTML est déjà configuré pour les détecter automatiquement.

### Option 2 : Dans un sous-dossier
Si vous préférez organiser vos images dans un dossier séparé :

1. Créez un dossier `images` ou `assets`
2. Déplacez tous les fichiers favicon dans ce dossier
3. Modifiez les chemins dans le HTML :
   ```html
   <link rel="icon" type="image/x-icon" href="images/favicon.ico">
   <link rel="icon" type="image/png" sizes="16x16" href="images/favicon-16x16.png">
   <!-- etc. -->
   ```

## 🎯 Design du Favicon

Le favicon représente :
- **Fond** : Dégradé cyan/teal aux couleurs officielles Arduino (#00979D → #005F73)
- **LED Rouge** : Symbole de la LED rouge (broche 12)
- **LED Verte** : Symbole de la LED verte (broche 13)
- **Flèches** : Représentent l'alternance entre les deux LED
- **Lettre "A"** : Pour Arduino

## ✅ Compatibilité

Ces favicons sont compatibles avec :
- ✅ Tous les navigateurs modernes (Chrome, Firefox, Safari, Edge)
- ✅ Appareils mobiles (iOS, Android)
- ✅ Applications Web Progressives (PWA)
- ✅ Anciens navigateurs (grâce au .ico)

## 📱 Affichage

Les différentes tailles garantissent un affichage optimal :
- **16x16** : Onglet de navigateur
- **32x32** : Barre de favoris
- **64x64** : Barre de tâches Windows
- **128x128** : Écran d'accueil Chrome
- **192x192** : Écran d'accueil Android
- **256x256+** : Écrans Retina et haute résolution

## 🔄 Mise à Jour

Si vous souhaitez modifier le design du favicon :
1. Éditez l'image `favicon-arduino-leds.png` (512x512) avec un logiciel comme GIMP, Photoshop ou Canva
2. Régénérez les autres tailles avec un outil de conversion d'images
3. Remplacez les fichiers existants

## 📝 Notes Techniques

- Format : PNG avec transparence (sauf .ico)
- Résolution originale : 512x512 pixels
- Optimisation : Images compressées pour un chargement rapide
- Palette de couleurs : Conforme à la charte graphique Arduino

---

**MODE 83 – Médiation Numérique**  
Formation REMN 2025  
Formateur : Jean-Claude Lugo
