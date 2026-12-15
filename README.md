# ChefTracker

Application de bureau Windows pour **gérer la cuisine d'un restaurant** : suivi des produits et de leurs dates de péremption, tâches à réaliser par l'équipe et gestion du personnel.
Elle est développée en **C# / WPF** avec le patron **MVVM** et une base **SQLite** embarquée.

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET Framework 4.7.2](https://img.shields.io/badge/.NET_Framework-4.7.2-512BD4?logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-MVVM-0C54C2)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual_Studio-5C2D91?logo=visualstudio&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?logo=windows&logoColor=white)

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Technologies](#technologies)
- [Architecture MVVM](#architecture-mvvm)
- [Structure du projet](#structure-du-projet)
- [Prérequis](#prérequis)
- [Installation et lancement](#installation-et-lancement)
- [Comptes de démonstration](#comptes-de-démonstration)
- [Écrans de l'application](#écrans-de-lapplication)
- [Base de données](#base-de-données)
- [Auteur](#auteur)

---

## Fonctionnalités

### Espace employé

- **Produits** : liste des produits en cuisine avec leur date de péremption et leur statut (Disponible, Épuisé, Expiré)
- **Tâches** : liste des tâches assignées qui ne sont pas encore validées
- **Validation** : marquer une tâche comme terminée (statut « Validé »)
- **Notifications** : historique des changements de statut des produits

### Espace manager

- **Connexion** par e-mail et mot de passe, réservée aux rôles `manager` et `admin`
- **Consultation** des tâches, produits et utilisateurs enregistrés
- **Ajout** d'utilisateurs, de produits (avec image) et de tâches
- **Assignation** des tâches aux membres de l'équipe

### Automatisme

- **Détection des produits périmés** : à l'ouverture de l'accueil, tous les produits dont la date de péremption est dépassée passent au statut « Expiré », et une notification est créée pour chacun

---

## Technologies

| Outil | Rôle |
|---|---|
| C# / .NET Framework 4.7.2 | Langage et plateforme |
| WPF (XAML) | Interface graphique |
| MVVM | Séparation vues / logique / données |
| SQLite (`System.Data.SQLite`) | Base de données locale embarquée |
| NuGet (`packages.config`) | Gestion des dépendances |

---

## Architecture MVVM

```
┌─────────────┐  Binding   ┌──────────────────┐  Requêtes SQL  ┌──────────────────┐
│   Views     │ ─────────▶ │   ViewsModels    │ ─────────────▶ │ SQLite           │
│  (.xaml)    │ ◀───────── │  (logique,       │ ◀───────────── │ chefTrackerDb.db │
│             │  Commandes │   commandes)     │                └──────────────────┘
└─────────────┘            └────────┬─────────┘
                                    │
                           ┌────────▼─────────┐
                           │     Models       │
                           │ User, Product,   │
                           │ Taches, ...      │
                           └──────────────────┘
```

- **NavigationVM** porte la vue courante (`CurrentView`) et une commande par écran (`HomeCommand`, `TasksCommand`, `AdminProductsCommand`...).
- **Utilities** contient les briques MVVM réutilisables : `ViewModelBase` (notification des changements), `RelayCommand` (commandes) et `DataTemplate.xaml` (association ViewModel → Vue).
- **Style** regroupe les styles XAML partagés (boutons, textes, images, pages).

---

## Structure du projet

```
Chef-tracker/
├── Chef tracker.sln
├── Chef tracker.csproj
├── packages.config               # Dépendances NuGet
├── App.xaml, MainWindow.xaml     # Application et fenêtre principale (menu)
├── database/
│   └── chefTrackerDb.db          # Base SQLite utilisée par l'application
├── Models/                       # User, Product, Taches, taskByUser, Notifications...
├── ViewsModels/                  # Logique de chaque écran + Database_connection
├── Views/                        # Écrans XAML
├── Utilities/                    # ViewModelBase, RelayCommand, DataTemplate
├── Style/                        # Styles XAML
└── Properties/
```

---

## Prérequis

- Windows 10 ou 11
- [Visual Studio 2022](https://visualstudio.microsoft.com/fr/) avec la charge de travail **Développement .NET Desktop**
- .NET Framework 4.7.2 (inclus dans Windows 10/11 récents)

---

## Installation et lancement

1. Clone le dépôt :

   ```bash
   git clone https://github.com/FLCKE/Chef-tracker.git
   ```

2. Ouvre `Chef tracker.sln` dans Visual Studio.
3. Restaure les paquets NuGet : clic droit sur la solution > **Restaurer les packages NuGet** (Visual Studio le fait en général automatiquement au premier build).
4. Lance l'application avec **F5** (configuration Debug).

> La chaîne de connexion pointe vers `../../database/chefTrackerDb.db`, c'est-à-dire relativement au dossier `bin/Debug` ou `bin/Release`. L'application doit donc être lancée depuis Visual Studio, ou depuis un dossier `bin/<configuration>` du projet.

---

## Comptes de démonstration

La base fournie contient des comptes de test. Pour accéder à l'espace manager :

| E-mail | Mot de passe | Rôle |
|---|---|---|
| `louisfrancisco@gmail.com` | `123456789` | admin |

D'autres comptes de test (`manager`, `user`, `Employé`) sont présents dans la table `User`.

---

## Écrans de l'application

| Écran | Vue | Description |
|---|---|---|
| Accueil | `Home` | Accueil employé et notifications de produits |
| Tâches | `Tasks`, `Validate` | Tâches à faire et validation |
| Produits | `Products` | Liste des produits et de leur statut |
| Connexion manager | `AdminCon` | E-mail + mot de passe |
| Accueil manager | `AdminHome` | Tableau de bord manager |
| Gestion des tâches | `AdminTask`, `AddTask`, `TaskByTask`, `AddTaskByTask` | Création et assignation des tâches |
| Gestion des produits | `AdminProducts`, `AddProduct` | Liste et ajout de produits |
| Gestion des utilisateurs | `AdminUsers`, `AddUsers` | Liste et ajout de membres |

---

## Base de données

Fichier : `database/chefTrackerDb.db`

| Table | Colonnes | Rôle |
|---|---|---|
| `User` | `user_Id`, `user_name`, `email`, `password`, `role` | Membres de l'équipe |
| `Product` | `ProductId`, `ProductName`, `DateExp`, `Image`, `user_id`, `statut` | Produits en cuisine |
| `Notification` | `notification_id`, `product_id`, `old_status`, `new_status`, `change_date`, `description` | Historique des changements de statut |
| `Task` | `task_Id`, `task_name` | Catalogue des tâches |
| `TaskByUser_New` | `Task`, `User`, `Date`, `Description`, `Statut` | Tâches assignées (table utilisée par l'application) |
| `Task_By_User` | `task_Id`, `user_Id`, `Date`, `task_description`, `statut` | Ancienne table d'assignation |


---

## Auteur

**Louis-Carlos Francisco** ([FLCKE](https://github.com/FLCKE))
