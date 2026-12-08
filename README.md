# 🏥 HSP Urgences — Application desktop JavaFX

> Projet d'examen **BTS SIO option SLAM** : application de gestion d'un service d'urgences hospitalier.

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-17-0066CC?logo=java&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-build-C71A36?logo=apachemaven&logoColor=white)

Application de bureau qui centralise la gestion d'un service d'urgences : patients, dossiers médicaux, hospitalisations, ordonnances, chambres, stocks de produits médicaux et fournisseurs. Chaque utilisateur a un tableau de bord adapté à son rôle, et toutes les actions sensibles sont historisées (traçabilité RGPD).

---

## ✨ Fonctionnalités

| Domaine | Fonctionnalités |
|---|---|
| 🔐 **Authentification** | Connexion sécurisée (mots de passe hachés avec BCrypt), création du premier compte administrateur au lancement |
| 👥 **Rôles** | Tableaux de bord dédiés : **Administrateur**, **Secrétaire**, **Médecin**, **Gestionnaire** |
| 🧑‍⚕️ **Patients** | Fiches patients, dossiers de prise en charge, rendez-vous |
| 🛏️ **Hospitalisations** | Gestion des chambres et des hospitalisations |
| 💊 **Ordonnances** | Rédaction et suivi des ordonnances par les médecins |
| 📦 **Stocks** | Produits médicaux, fournisseurs, demandes de produits et réapprovisionnements |
| 📜 **Historique** | Journal des actions des utilisateurs (traçabilité RGPD) |

## 🏗️ Architecture

Le projet suit une architecture **MVC en couches** :

```
src/main/java/com/hsp/
├── config/       # Connexion à la base de données
├── model/        # Entités métier (Patient, Dossier, Produit…)
├── dao/          # Accès aux données (requêtes SQL via JDBC)
├── service/      # Logique métier (Auth, Stock, Hospitalisation…)
├── controller/   # Contrôleurs JavaFX, un dossier par module
└── util/         # Utilitaires (hachage des mots de passe…)

src/main/resources/
├── view/         # Vues FXML
├── css/          # Styles
└── config/       # database.properties
```

**Base de données** : 15 tables (`utilisateur`, `patient`, `dossier`, `hospitalisation`, `chambre`, `ordonnance`, `produit`, `fournisseur`, `reapprovisionnement`, `historique`…). Le script complet est dans [`bdd.txt`](bdd.txt).

## 🚀 Installation

**Prérequis** : JDK 17+, MySQL 8 (ou MariaDB), Maven (ou le wrapper `mvnw` fourni).

```bash
# 1. Cloner le projet
git clone https://github.com/mathis-semery/HSP-JavaFx.git
cd HSP-JavaFx

# 2. Créer la base de données
mysql -u root -p < bdd.txt

# 3. Adapter la connexion si besoin
#    src/main/resources/config/database.properties

# 4. Lancer l'application
./mvnw clean javafx:run
```

Au premier lancement, l'application propose de créer le compte administrateur.

## 🛠️ Stack technique

- **Java 17** et **JavaFX 17** (FXML, ControlsFX, FormsFX)
- **MySQL 8** via JDBC (`mysql-connector-j`)
- **jBCrypt** pour le hachage des mots de passe
- **Maven** et **JUnit 5**

## 🔗 Voir aussi

- [HSP-Symfony](https://github.com/mathis-semery/HSP-Symfony) : la version web du projet HSP
- [Mon portfolio](https://mathis-semery.github.io/portFolio/)

---

👤 **Mathis Semery**, Bachelor Architecture Logicielle à l'ESGI, alternant développeur
