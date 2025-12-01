#  TP – Navigation Drawer & Fragments (Android Java)


## Description Générale du TP

Dans ce TP, tu vas créer une **application Android contenant plusieurs écrans**, chacun représenté par un *Fragment*, et accessibles via un **menu latéral (Navigation Drawer)**.

L’objectif est de reproduire le comportement standard des applications modernes :
un menu coulissant permettant de naviguer d’un écran à l’autre sans recréer toute l’activité, simplement en remplaçant les fragments.

---

##  Contenu attendu

### 1. **Structure du TP**

```
app/
 ├── java/
 │    ├── MainActivity.java
 │    ├── fragments/
 │    │     ├── HomeFragment.java
 │    │     ├── GalleryFragment.java
 │    │     └── SettingsFragment.java
 │  
 ├── res/
 │    ├── layout/
 │    │     ├── activity_main.xml
 │    │     ├── app_bar_main.xml
 │    │     ├── content_main.xml
 │    │     ├── nav_header_main.xml
 │    │     └── fragments XML…
 │    ├── menu/
 │    │     └── activity_main_drawer.xml
 │    ├── drawable/
 │    │     └── icônes du menu
 │  
 └── AndroidManifest.xml
```

---

##   Étapes du TP

###  Étape 1 : Création du projet avec Navigation Drawer Template

Android Studio propose un template prêt-à-l’emploi. Tu vas l’utiliser comme base.

###  Étape 2 : Création de nouveaux Fragments

Chaque fragment représente un écran différent.

###  Étape 3 : Gestion du menu latéral

Tu modifieras :

* le XML du menu
* les icônes
* les titres

###  Étape 4 : Manipulation du FragmentManager

Au clic sur un item du menu, tu devras :

```java
getSupportFragmentManager()
    .beginTransaction()
    .replace(R.id.fragment_container, new HomeFragment())
    .commit();
```




https://github.com/user-attachments/assets/6e59fafa-d9ef-4747-9b03-e4db46e4686e






