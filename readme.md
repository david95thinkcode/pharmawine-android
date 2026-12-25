# PharmaWine

**PharmaWine** est une application Android destinée au suivi de l’activité commerciale pharmaceutique. Elle rassemble au même endroit les visites, les clients, les produits et les outils de pilotage afin d’aider les équipes terrain, les superviseurs et les administrateurs à organiser et suivre leur activité.

## Fonctionnalités

- **Accueil adapté au profil** : l’écran d’accueil varie selon le rôle connecté (délégué, superviseur ou administrateur).
- **Suivi des visites et rapports** : accès aux rapports d’activité et aux parcours de compte rendu de visite, avec la possibilité de renseigner les informations de prospection et les actions menées.
- **Gestion des clients** : consultation des clients et des équipes médicales, accès aux fiches détaillées et aux informations de suivi.
- **Prospection** : création de prospects connus ou inconnus et suivi des contacts rencontrés.
- **Planning** : organisation et consultation des activités planifiées.
- **Catalogue et partenaires** : consultation des produits, catégories, laboratoires et grossistes.
- **Pilotage** : statistiques, objectifs personnels, rapports hebdomadaires et primes, selon les fonctions disponibles pour le compte.
- **Communication** : notifications et messagerie intégrée pour échanger avec les autres utilisateurs.
- **Outils complémentaires** : calendrier, réseaux, dons et informations de l’application.

Les données et certaines fonctions dépendent du compte, de son rôle et de la disponibilité des services connectés.

## Se repérer dans l’application

Après connexion, la barre de navigation en bas de l’écran donne accès aux sections principales :

1. **Accueil** — synthèse adaptée au profil.
2. **Rapports** — espace de rapports d’activité.
3. **Notifications** — alertes et informations reçues.
4. **Corps médical** — accès aux équipes et contacts médicaux.
5. **Autres** — raccourcis vers les outils complémentaires.

Dans **Autres**, les raccourcis proposés incluent notamment **Planning**, **Statistiques**, **Produits**, **Calendrier** et **Informations**. Pour ouvrir la **Messagerie**, les **Paramètres** ou la page **À propos**, utilisez le menu de la barre supérieure. Les fonctions de visite et de prospection sont accessibles depuis les espaces de rapports et de suivi, selon le parcours proposé par votre compte.

## Démarrage

PharmaWine nécessite un compte fourni ou activé par l’organisation qui déploie l’application. Connectez-vous avec vos identifiants, puis choisissez une section depuis la navigation principale. Les informations affichées peuvent nécessiter une connexion réseau et sont soumises aux droits associés à votre profil.

## Stack technique

PharmaWine est une application Android native basée sur **Java** et **Kotlin**. Le projet utilise **Gradle** pour sa configuration et sa compilation.

### Dépendances essentielles

| Domaine | Technologies | Utilisation |
| --- | --- | --- |
| Plateforme Android | Android SDK, Android Support Library 28, AppCompat, ConstraintLayout, Material Design | Écrans, compatibilité et composants d’interface |
| Langages | Java, Kotlin 1.3.11 | Développement de l’application |
| Réseau et API | Retrofit 2.4, Gson, Volley | Appels HTTP et conversion JSON |
| Services Google | Firebase Core, Firebase Realtime Database, Google Services Gradle Plugin | Services Firebase et données de messagerie synchronisées |
| Stockage local | Realm 4.2 | Persistance locale des modèles de l’application |
| Affichage de données | RecyclerView, CardView | Listes et cartes |
| Images | Glide 4.8 | Chargement et affichage d’images |
| Navigation | AHBottomNavigation | Navigation principale en bas de l’écran |
| Tests | JUnit 4, AndroidX Support Test Runner et Espresso | Tests unitaires et tests instrumentés déclarés |

Les versions Android configurées sont `minSdkVersion 23`, `targetSdkVersion 28` et `compileSdkVersion 28`. Les versions et plugins sont définis dans [app/build.gradle](app/build.gradle) et [build.gradle](build.gradle).
