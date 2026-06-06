# 🏨 Hotel Booking UI — Flutter

Interface mobile de réservation d'hôtel en deux écrans, avec un design sombre (dark theme) et un accent orange. Inspirée d'une maquette Figma haute fidélité.

---

## 📱 Aperçu des écrans

| Écran | Fichier | Description |
|-------|---------|-------------|
| Recherche | `hotel.dart` | Page principale avec barre de recherche, filtres et destinations populaires |
| Détail | `hotel_detail.dart` | Page de détail avec galerie d'images, description et bouton de réservation |

---

##  Design

- **Thème :** Dark (fond `#1C1C1E`)
- **Couleur d'accent :** Orange (`#E8621A`)
- **Style :** Mobile-first, inspiré iOS
- **Navigation :** `Navigator.push` entre les deux pages

---

##  Structure des fichiers

```
lib/
├── main.dart              # Point d'entrée de l'app
├── hotel.dart             # Page de recherche d'hôtels
└── hotel_detail.dart      # Page de détail d'un hôtel
```

---

## 🚀 Installation & lancement

### Prérequis

- Flutter SDK `>=3.0.0`
- Dart `>=3.0.0`
- Un émulateur Android / iOS ou un appareil physique

### Étapes

```bash
# 1. Cloner le projet
git clone https://github.com/pethuelelie-glitch/Flutter
cd app1

# 2. Installer les dépendances
flutter pub get

# 3. Lancer l'application
flutter run
```

---

##  Fonctionnalités

### `hotel.dart` — Page de recherche

-  Barre de recherche avec destination (ex. New York, USA)
-  Sélecteur de dates et nombre de guests
-  Bouton **Search** orange
-  Filtres par catégorie : `All`, `Mountains`, `Sea`, `Nature`
-  Cartes horizontales des destinations populaires avec images
-  Bottom navigation bar (Search, Saved, Messages, Booking, Account)
-  Navigation vers `HotelDetailPage` au tap sur une destination

### `hotel_detail.dart` — Page de détail

-  Galerie d'images swipeable (`PageView`) avec compteur (ex. `1/3`)
-  Bouton retour, partage et favori (toggle ) en overlay
-  Note avec étoiles et nombre d'avis
-  Section description
-  Grille d'amenities (WiFi, A/C, TV, Parking, Piscine, Restaurant)
-  Prix par nuit affiché en orange
- Bouton **Reserve** fixé en bas de l'écran

---

##  Dépendances

Ce projet n'utilise que des packages Flutter natifs — **aucune dépendance externe** requise.

```yaml
dependencies:
  flutter:
    sdk: flutter
```

---

##  Notes

- Les images sont téléchargées en local .
- Pour utiliser des images locales, remplace les URLs par des assets dans `pubspec.yaml`.

---

##  Auteur

Développé par **Elie EHOUSSOU** 