# REST Client Android - TP10

Application Android pour gérer des comptes bancaires via une API REST avec Retrofit.

## Description

Cette application Android permet de consommer un service REST pour gérer des comptes bancaires avec des fonctionnalités CRUD complètes (Create, Read, Update, Delete). L'application utilise Retrofit pour les appels API et supporte les formats JSON et XML.

## Fonctionnalités

- ✅ Affichage de la liste des comptes bancaires
- ✅ Ajout de nouveaux comptes
- ✅ Modification des comptes existants
- ✅ Suppression de comptes
- ✅ Support des formats JSON et XML
- ✅ Interface utilisateur moderne avec Material Design

## Structure du Projet

```
restclient/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/ma/projet/restclient/
│   │       │   ├── entities/
│   │       │   │   ├── Compte.java
│   │       │   │   └── CompteList.java
│   │       │   ├── api/
│   │       │   │   └── CompteService.java
│   │       │   ├── config/
│   │       │   │   └── RetrofitClient.java
│   │       │   ├── repository/
│   │       │   │   └── CompteRepository.java
│   │       │   ├── adapter/
│   │       │   │   └── CompteAdapter.java
│   │       │   └── MainActivity.java
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   ├── activity_main.xml
│   │       │   │   ├── item_compte.xml
│   │       │   │   └── dialog_add_compte.xml
│   │       │   ├── xml/
│   │       │   │   └── network_security_config.xml
│   │       │   └── values/
│   │       │       ├── strings.xml
│   │       │       └── themes.xml
│   │       └── AndroidManifest.xml
│   ├── build.gradle
│   └── proguard-rules.pro
├── build.gradle
├── settings.gradle
└── gradle.properties
```

## Technologies Utilisées

- **Retrofit 2.9.0** - Client HTTP pour Android
- **Gson Converter** - Conversion JSON
- **SimpleXML** - Conversion XML
- **RecyclerView** - Affichage de listes
- **Material Design Components** - Interface utilisateur moderne
- **AndroidX** - Bibliothèques Android modernes

## Configuration

### Prérequis

- Android Studio Arctic Fox ou supérieur
- JDK 8 ou supérieur
- Android SDK (API 21 minimum, API 33 cible)
- Serveur REST backend fonctionnant sur `http://10.0.2.2:8082/`

### URL du Serveur

L'application est configurée pour se connecter au serveur REST via :
```
http://10.0.2.2:8082/banque/comptes
```

**Note:** `10.0.2.2` est l'adresse IP spéciale pour accéder à `localhost` depuis un émulateur Android.

## Installation

1. Cloner ou télécharger le projet dans Android Studio
2. Synchroniser les dépendances Gradle
3. Assurez-vous que le serveur REST backend est démarré
4. Lancer l'application sur un émulateur ou un appareil physique

## Utilisation

### Afficher les comptes
- Les comptes s'affichent automatiquement au démarrage
- Utilisez les boutons radio en haut pour basculer entre JSON et XML

### Ajouter un compte
1. Appuyez sur le bouton flottant (+) en bas à droite
2. Entrez le solde
3. Sélectionnez le type (COURANT ou EPARGNE)
4. Appuyez sur "Ajouter"

### Modifier un compte
1. Appuyez sur le bouton "Modifier" sur un compte
2. Modifiez les informations
3. Appuyez sur "Modifier" pour valider

### Supprimer un compte
1. Appuyez sur le bouton "Supprimer" sur un compte
2. Confirmez la suppression

## Structure des Données

### Entité Compte
```java
{
    "id": Long,
    "solde": double,
    "type": String ("COURANT" ou "EPARGNE"),
    "dateCreation": String (format: "yyyy-MM-dd")
}
```

## Sécurité Réseau

L'application autorise les connexions HTTP non sécurisées vers `10.0.2.2` via la configuration de sécurité réseau dans `network_security_config.xml`.

**⚠️ Important:** Cette configuration est destinée uniquement au développement. En production, utilisez HTTPS.

## Dépendances Principales

```gradle
// Retrofit
implementation 'com.squareup.retrofit2:retrofit:2.9.0'
implementation 'com.squareup.retrofit2:converter-gson:2.9.0'

// SimpleXML
implementation 'org.simpleframework:simple-xml:2.7.1'
implementation 'com.squareup.retrofit2:converter-simplexml:2.9.0'

// Material Design
implementation 'com.google.android.material:material:1.9.0'

// RecyclerView
implementation 'androidx.recyclerview:recyclerview:1.3.1'
```

## Tests

Pour tester l'application :

1. Démarrez le serveur REST backend
2. Lancez l'application sur un émulateur Android
3. Testez les opérations CRUD :
   - Affichage des comptes
   - Ajout d'un compte
   - Modification d'un compte
   - Suppression d'un compte
4. Basculez entre JSON et XML pour vérifier la compatibilité

## Problèmes Connus

- Les erreurs de compilation concernant les imports Android disparaîtront après la synchronisation Gradle dans Android Studio
- Assurez-vous que le serveur backend est accessible avant de lancer l'application

## Auteur

Projet TP10 - REST Client Android avec Retrofit

## Licence

Ce projet est destiné à des fins éducatives.
