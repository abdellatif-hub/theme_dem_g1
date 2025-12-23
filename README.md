# 🎨 Flutter TP — Styling et Thèmes

> Application Flutter démontrant l’utilisation des **styles**, **thèmes globaux**,  
> la **navigation multi-pages**, et un **menu latéral (Drawer)** avec avatar.

---

## 📌 Objectifs du TP

À la fin de ce TP, l’application permet de :

- Comprendre la différence entre **style local** et **thème global** en Flutter
- Centraliser les **couleurs** et **styles**
- Appliquer un **thème global**
- Créer une application Flutter **structurée et professionnelle**
- Utiliser :
  - Menu latéral (Drawer)
  - Avatar de profil (image locale)
  - Navigation multi-pages

---

## 🧱 Architecture du projet
```
lib/
├── main.dart
├── theme/
│ ├── app_colors.dart
│ └── app_theme.dart
├── pages/
│ ├── home_page.dart
│ ├── profile_page.dart
│ ├── settings_page.dart
│ ├── about_page.dart
│
└── widgets/
└── app_drawer.dart
assets/
└── profile.jpg
```
---

---

## 🎨 Gestion du thème

- Les **couleurs** sont centralisées dans `app_colors.dart`
- Le **thème global** est défini dans `app_theme.dart`
- Le thème contrôle :
  - AppBar
  - Textes
  - Boutons
  - Drawer
- Aucun style n’est dupliqué dans les pages

---

## 🧭 Navigation & Menu latéral

- Un **Drawer** est présent sur la page d’accueil
- Il contient :
  - Avatar (image locale)
  - Nom et email
  - Liens vers :
    - Profil
    - Paramètres
    - À propos
- La navigation utilise `Navigator.push`

---

### 📄 pubspec.yaml 
```
name: theme_dem_g1
description: "Flutter TP - Styling et Thèmes"
publish_to: 'none'

version: 1.0.0+1

environment:
  sdk: ^3.9.2

dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^5.0.0

flutter:
  uses-material-design: true

  assets:
    - assets/profile.jpg
```

---

## ▶️ Lancer le projet

```bash
flutter clean
flutter pub get
flutter run
```
---

## 📄 Pages de l’application

<img width="2386" height="1195" alt="image" src="https://github.com/user-attachments/assets/d39508fd-fc84-44a7-a45c-c0fb73698e63" />


---

### 🏠 Page Accueil
<img width="2555" height="1167" alt="image" src="https://github.com/user-attachments/assets/96ad1b4d-b4be-4b57-bc67-aade0bc93498" />

### drawer 
<img width="2559" height="1175" alt="image" src="https://github.com/user-attachments/assets/57038999-8348-4c3a-b873-df9530b1994d" />


### 👤 Page Profil
<img width="2559" height="1170" alt="image" src="https://github.com/user-attachments/assets/1e33e1b3-573e-46e9-9686-7bf25613eb65" />



### ⚙️ Page Paramètres
<img width="2559" height="1161" alt="image" src="https://github.com/user-attachments/assets/a751ae19-1905-499a-bd1a-dd621ab22a45" />


### ℹ️ Page À propos
<img width="2559" height="1152" alt="image" src="https://github.com/user-attachments/assets/738e61d4-99b3-4f11-876e-440f21890c5c" />

---
# 🏁 Conclusion

Ce TP a permis de comprendre l’importance de la gestion des styles et des thèmes en Flutter afin de créer une application cohérente, maintenable et professionnelle.
La centralisation des couleurs et des styles à travers un thème global a facilité la maintenance et l’évolution de l’application.

La mise en place d’un menu latéral (Drawer), d’une navigation multi-pages, ainsi que l’utilisation d’un avatar local ont renforcé la structure et l’ergonomie de l’application.
Enfin, ce travail a permis d’appliquer les bonnes pratiques de développement Flutter, notamment l’organisation du projet et la réutilisation des composants.






