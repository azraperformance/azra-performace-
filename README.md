# AZRA Performance

> **La nutrition collective, réinventée.** Plateforme web de gestion de la restauration collective en entreprise : menus diététiques adaptés au poste, analyse nutritionnelle automatique, stocks, coûts, suivi des équipes de cuisine et suivi du bien-être des employés. *Solution made in Algeria.*

---

## Sommaire

1. [Présentation en bref](#1-présentation-en-bref)
2. [Le problème auquel répond l'application](#2-le-problème-auquel-répond-lapplication)
3. [Rôle et objectifs](#3-rôle-et-objectifs)
4. [Qui utilise l'application](#4-qui-utilise-lapplication)
5. [Parcours : comment ça marche](#5-parcours--comment-ça-marche)
6. [Le cœur nutritionnel](#6-le-cœur-nutritionnel)
7. [Analyse, recommandations et corrections](#7-analyse-recommandations-et-corrections)
8. [Les modules de gestion](#8-les-modules-de-gestion)
9. [L'espace employé et le bien-être](#9-lespace-employé-et-le-bien-être)
10. [Rôles et permissions](#10-rôles-et-permissions)
11. [Sécurité et données](#11-sécurité-et-données)
12. [Intégrations et exports](#12-intégrations-et-exports)
13. [Architecture technique](#13-architecture-technique)
14. [Organisation interne de `index.html`](#14-organisation-interne-de-indexhtml)
15. [Mettre en ligne, modifier, gérer les comptes](#15-mettre-en-ligne-modifier-gérer-les-comptes)
16. [Limites connues et pistes d'évolution](#16-limites-connues-et-pistes-dévolution)

---

## 1. Présentation en bref

| | |
|---|---|
| **Nom** | AZRA Performance |
| **Nature** | Application web (un seul fichier `index.html`), 100 % dans le navigateur, sans installation |
| **Domaine** | Restauration collective d'entreprise (cantines, repas du personnel) |
| **Marché visé** | Entreprises algériennes (prix en DA, semaine de travail dimanche → jeudi) |
| **Langue** | Français (page d'accueil bilingue français / anglais) |
| **Base de données** | Supabase (PostgreSQL hébergé) |
| **Hébergement** | Site statique (GitHub Pages) |
| **Idée centrale** | Un repas collectif ne doit pas être le même pour un cariste et pour un cadre de bureau : le menu, les quantités et les alertes s'adaptent au **profil de dépense physique** des postes. |

---

## 2. Le problème auquel répond l'application

En restauration collective, les menus sont souvent pensés pour « tout le monde », sans diététicien intégré. L'application répond à trois constats, repris sur la page d'accueil :

1. **Productivité en baisse** : un repas mal équilibré fatigue l'après-midi et réduit la concentration.
2. **Équipes épuisées** : somnolence, manque d'énergie, absentéisme, souvent liés à une alimentation inadaptée à la dépense physique réelle.
3. **Aucun suivi nutritionnel** : sans diététicien, personne ne vérifie que les calories, protéines, lipides, glucides, fibres et sel sont corrects, ni qu'ils correspondent au poste (sédentaire, modéré, très actif).

À cela s'ajoutent des problèmes d'exploitation propres aux cuisines collectives : grammages non respectés, ruptures de stock, coûts par portion mal connus, absence de suivi de la qualité de travail de l'équipe cuisine.

---

## 3. Rôle et objectifs

**Rôle.** AZRA Performance est à la fois :

- un **outil de décision nutritionnelle** : il évalue chaque plat, chaque journée et chaque menu par rapport à des cibles précises, et propose des corrections chiffrées ;
- un **outil de gestion de cuisine** : recettes, quantités, prix, stocks, commandes, tâches et pointage de l'équipe ;
- un **outil de relation client** : accès sécurisé par entreprise cliente, questions à la diététicienne, suivi du bien-être des employés ;
- un **outil de pilotage** pour AZRA : gestion des entreprises clientes, des durées d'abonnement, des corrections, du journal d'activité.

**Objectifs.**

| Pour qui | Objectif |
|---|---|
| **L'entreprise cliente** | Servir des repas équilibrés adaptés aux postes, améliorer énergie et concentration, réduire la fatigue et l'absentéisme, maîtriser le coût par portion |
| **Les employés** | Mieux manger au travail, pouvoir donner leur avis et poser leurs questions, suivre leur bien-être |
| **La diététicienne / AZRA** | Contrôler et corriger les menus à grande échelle, répondre aux questions, mesurer l'effet des repas, gérer plusieurs entreprises depuis un seul outil |
| **L'équipe cuisine** | Appliquer les bons grammages, gérer stocks et commandes, être évaluée de façon objective |

---

## 4. Qui utilise l'application

L'application distingue quatre types d'utilisateurs.

| Utilisateur | Comment il se connecte | Ce qu'il fait |
|---|---|---|
| **Administrateur AZRA** | E-mail + mot de passe (Supabase Auth). L'e-mail doit figurer dans `ADMIN_EMAILS` | Accès complet : entreprises, recettes, règles, prix, stocks, équipes, corrections, journal d'activité |
| **Équipe AZRA (staff)** | Code personnel (table `staff_accounts`, vérifié côté serveur), avec un rôle : Direction, RH, Stock, Cuisine, Nutrition | Accès limité aux modules de son métier (voir [section 10](#10-rôles-et-permissions)) |
| **Entreprise cliente** | Nom de l'entreprise + code d'accès fourni par AZRA | Consulte les menus de saison selon son profil, voit les analyses, pose des questions à la diététicienne |
| **Employé** | Sans connexion : lien ou QR code (`?espace=employe`) | Répond au quiz bien-être, gagne des points |

---

## 5. Parcours : comment ça marche

Le parcours « entreprise cliente » tient en quatre étapes (celles affichées sur la page d'accueil) :

1. **Connexion** : l'entreprise reçoit ses identifiants d'AZRA et se connecte depuis n'importe quel navigateur (ordinateur, tablette, smartphone).
2. **Choix du profil** : *Actif*, *Modéré* ou *Sédentaire*, selon la nature des postes et la dépense physique.
3. **Consultation du menu** : menu complet par saison avec analyses nutritionnelles et recommandations.
4. **Questions** : l'entreprise pose ses questions à la diététicienne directement dans la plateforme (réponse annoncée sous 48 h).

Côté AZRA, le cycle de vie d'un client est : **création de l'accès** (nom, code unique, durée en mois, 12 par défaut) → **suivi** (statut, date d'expiration) → **renouvellement, blocage ou suppression**.

---

## 6. Le cœur nutritionnel

### 6.1 Trois profils nutritionnels

Chaque profil correspond à un niveau de dépense physique et définit des **cibles par repas** (minimum, idéal, maximum).

| Profil | Postes types | Cible énergétique / repas | Protéines | Glucides | Lipides |
|---|---|---|---|---|---|
| 💪 **Actif** | Manutention, usine debout | 1 280 kcal (de 1 088 à 1 472) | 50 g | 225 g (de 191 à 259) | 20 g |
| 🏭 **Modéré** | Activité d'usine variable | 975 kcal (de 829 à 1 121) | 40 g | 170 g (de 144 à 195) | 15 g |
| 🖥️ **Sédentaire** | Bureau, administratif, cadres | 810 kcal (de 688 à 931) | 30 g | 150 g (de 128 à 172) | 10 g |

Chaque profil définit aussi des bornes pour les **fibres** et le **sel** (par exemple 0,45 g de sel idéal pour le profil sédentaire). Le profil par défaut est *Modéré*. Changer de profil recalcule immédiatement toutes les analyses.

### 6.2 Menus saisonniers

- **4 saisons** : Automne, Printemps, Été, Hiver.
- Chaque saison contient **4 semaines de menus, du dimanche au jeudi** (20 jours), avec pour chaque jour une **entrée, un plat et un dessert**.
- Les menus sont ancrés dans la cuisine algérienne (chorba, couscous, berkoukès, kbab…) et de saison (soupes en automne et en hiver, salades l'été).

### 6.3 Fiches recettes

- Des dizaines de fiches recettes (entrées, plats principaux, desserts) avec les **quantités par ingrédient pour 170 portions** (base de référence « fiches recettes officielles »).
- Le nombre de portions est ajustable : toutes les quantités, valeurs nutritionnelles et coûts sont recalculés.
- Les fiches peuvent être **modifiées ou importées depuis Excel** (un modèle de fichier est téléchargeable).

### 6.4 Grammages cibles

Pour chaque profil, un tableau de référence donne les **grammages d'assiette recommandés** (protéines animales, féculents, légumes, etc.). Il est consultable par les utilisateurs et **modifiable par l'administrateur**.

---

## 7. Analyse, recommandations et corrections

### 7.1 Analyse nutritionnelle automatique

Pour chaque plat et chaque journée, l'application calcule :

- **calories, protéines, lipides, glucides, fibres, sel** ;
- le **pourcentage des apports journaliers de référence (AJR)** : 2 000 kcal, 50 g de protéines, 70 g de lipides, 260 g de glucides, 25 g de fibres, 2 g de sel. Le déjeuner est considéré comme couvrant **40 % des besoins de la journée** ;
- un **Nutri-Score simplifié (A à E)** par repas, qui pénalise calories, lipides et sel et récompense protéines et fibres. Il s'agit d'un indicateur interne simplifié, pas du Nutri-Score officiel ;
- un **équilibre sur la journée** (entrée + plat + dessert) comparé aux cibles du profil choisi.

### 7.2 Alertes et recommandations

Un **moteur de recommandations hors ligne** (sans service externe) compare chaque repas aux cibles et détecte les déséquilibres. 13 règles sont prévues :

| Règle | Détection |
|---|---|
| Énergie insuffisante / excessive | Calories hors de la fourchette du profil |
| Protéines insuffisantes / excessives | Apport sous le minimum ou au-dessus du maximum |
| Lipides excessifs / insuffisants | Trop de graisses (risque de somnolence) ou manque (absorption des vitamines) |
| Glucides insuffisants / excessifs | Énergie lente insuffisante, ou index glycémique défavorable |
| Fibres insuffisantes | Transit et satiété réduits |
| Sel excessif / assaisonnement faible | Risque de tension, ou palatabilité réduite |
| Excès calorique sédentaire | Profil bureau en surcharge calorique |
| Protéines insuffisantes actif | Profil manutention en manque de protéines |

Quand une règle se déclenche, le moteur **propose une correction chiffrée** sur un ingrédient de la recette (par exemple augmenter ou réduire le féculent de X grammes), en tenant compte du rôle de l'ingrédient (féculent, protéine, légume…).

### 7.3 Corrections de grammage

- Une correction proposée peut être **appliquée** : les quantités de la recette sont alors ajustées et la correction est enregistrée dans un **journal** (table `corrections`).
- L'administrateur peut **consulter, annuler (revenir en arrière) et exporter** ce journal.
- Les règles intégrées peuvent être **activées ou désactivées**, et l'administrateur peut **ajouter ses propres règles**.

### 7.4 Rapport nutritionnel

Un **rapport par saison** est généré avec aperçu et **impression** directement depuis le navigateur.

---

## 8. Les modules de gestion

Le **panneau d'administration** (et le tableau de bord) regroupe dix modules.

| Module | Rôle |
|---|---|
| 📊 **Tableau de bord** | Vue d'ensemble : indicateurs clés, accès rapides |
| 🏢 **Entreprises & accès** | Créer une entreprise cliente (nom, code unique, durée), bloquer / débloquer, changer le code, renouveler, supprimer |
| 📝 **Corrections de grammage** | Journal des corrections appliquées, annulation, export |
| 🍽️ **Recettes** | Édition des fiches recettes, import Excel avec aperçu avant validation |
| 📋 **Questions diététicienne** | Réception des questions des clients et saisie des réponses |
| 💡 **Recommandations** | Gestion des règles (activer, désactiver, créer) |
| 💰 **Prix & coûts** | Prix des ingrédients (import / export Excel), **coût par portion en DA**, coût du menu de la semaine, analyse budgétaire |
| 📦 **Stocks & commandes** | Niveaux de stock par ingrédient, mouvements (entrées / sorties), **alertes de rupture**, **bon de commande calculé** à partir du menu de la saison et du nombre de portions, export Excel |
| 👥 **Employés & pointage** | Équipe cuisine (chef, cuisiniers, commis, plongeur), tâches (préparation, cuisson, dressage, grammage, nettoyage, réception), pointage, **score qualité hebdomadaire** |
| 🔄 **Odoo** | Export / import CSV pour échanger avec Odoo (entreprises, stocks, questionnaire) |

### Score qualité de l'équipe cuisine

Chaque semaine, chaque employé reçoit un **score sur 100** :

| Composante | Poids | Calcul |
|---|---|---|
| Tâches | 40 points | Pourcentage de tâches terminées |
| Ponctualité | 30 points | Jours pointés sur 5 |
| Grammages | 30 points | 30 moins 3 points par correction de grammage enregistrée |

### Dossiers employés

Pour chaque employé : taille, poids (historique des 12 dernières mesures) et notes, utilisés pour le suivi nutritionnel individuel.

---

## 9. L'espace employé et le bien-être

Une **page autonome, sans connexion**, accessible par lien ou **QR code** (à diffuser sur la chaîne de restauration). Elle propose un **quiz de bien-être** de format mobile, environ douze questions :

repas, quantité, goût, énergie, somnolence, douleurs, sommeil, symptômes, humeur, poids, améliorations souhaitées, commentaire libre.

- Les réponses sont enregistrées dans la table `questionnaire_reponses` et apparaissent automatiquement dans le tableau de bord RH (onglet Questionnaire QR).
- L'employé **gagne des points** à chaque quiz (cumul stocké dans la table `employee_wellness_points`) avec un retour visuel ludique.
- Ces données permettent de relier **ce qui est servi** à **ce que ressentent les employés** (énergie, somnolence) et d'ajuster les menus.

---

## 10. Rôles et permissions

Les comptes de l'équipe AZRA ont un rôle qui limite les modules accessibles.

| Rôle | Modules accessibles |
|---|---|
| **Direction** | Tous (accès complet, comme l'administrateur) |
| **RH** | Tableau de bord, Employés & pointage, Questionnaire |
| **Stock** | Tableau de bord, Stocks & commandes, Odoo |
| **Cuisine** | Tableau de bord, Recettes, Prix & coûts, Stocks, Corrections, Menu |
| **Nutrition** | Tableau de bord, Recommandations, Recettes, Questionnaire, Prix & coûts, Menu |

Les données de bien-être des employés sont **nominatives et sensibles** : elles ne sont visibles que par les rôles autorisés, et leur export est réservé à la nutritionniste.

---

## 11. Sécurité et données

**Principe.** Le site est public (tout visiteur peut lire son code), donc **la sécurité est appliquée côté serveur, dans Supabase**, jamais dans le navigateur. Toutes les tables ont la sécurité par lignes (RLS) activée, avec des règles strictes par rôle.

| Rôle | Connexion | Ce qu'il peut faire dans la base |
|---|---|---|
| **Administrateur** | Supabase Auth (e-mail + mot de passe), e-mail présent dans la table `admins` | Tout |
| **Direction (ceo)** | Code équipe | Tout sauf comptes équipe ; gère entreprises, stocks, prix, employés, questions |
| **RH** | Code équipe | Employés, tâches, pointage ; lit les corrections |
| **Stock** | Code équipe | Stocks et mouvements |
| **Cuisine** | Code équipe | Stocks, prix, corrections |
| **Nutrition** | Code équipe | Questionnaire et dossiers (données de santé), prix, questions des clients, règles de recommandation |
| **Entreprise cliente** | Code d'accès | Ses propres questions et ses propres corrections uniquement |
| **Employé (quiz)** | Aucune | Envoyer une réponse au quiz ; il ne peut rien relire |

**Comment ça marche**
- Les connexions « entreprise » et « équipe » passent par des **fonctions serveur** (`login_company`, `login_staff`). Le navigateur ne télécharge jamais la liste des codes : il envoie son code et reçoit un **jeton de session** de 12 heures, renvoyé avec chaque requête (en-tête `x-app-token`).
- **Limitation des essais côté serveur** : 8 échecs en 10 minutes depuis la même adresse IP bloquent les connexions de cette adresse.
- Les codes d'une entreprise expirée ou bloquée sont refusés par le serveur.
- Le quiz employé passe par la fonction `submit_quiz` : validation des valeurs, maximum 20 envois par personne et par jour, points de bien-être plafonnés.
- Les vues (`v_acces_expirants`, `v_qresp_semaine`…) respectent les droits de celui qui les interroge.
- Journal d'activité (table `activity_log`) lisible par l'administrateur et la direction seulement.
- Protection contre l'injection de code dans l'affichage des textes saisis (échappement HTML).

**À savoir**
- Le dépôt GitHub Pages est **public** : l'adresse de la base et la clé « publishable » y sont visibles. C'est normal : c'est la sécurité côté serveur (RLS) qui protège les données.
- Ne **jamais** mettre la clé `service_role` / `secret` dans le fichier.
- Les codes d'accès sont stockés en clair (l'administrateur doit pouvoir les communiquer). Utiliser des codes longs et aléatoires.
- Les données de bien-être sont **nominatives et sensibles** : lisibles uniquement par l'administrateur et la nutritionniste.
- Les règles personnalisées de recommandation sont encore conservées dans le navigateur de l'administrateur (la table `reco_config` existe pour les héberger plus tard).

---

## 12. Intégrations et exports

| Besoin | Fonctionnalité |
|---|---|
| **Odoo** | **Export CSV, PDF et Word** et **import CSV** de trois jeux de données : entreprises clientes (identifiant externe, code, statut, dates, durée), mouvements de stock, réponses au questionnaire bien-être. L'export du questionnaire est réservé à la nutritionniste (données de santé nominatives) |
| **Excel** | Import des recettes et des prix, export des stocks, du bon de commande et des scores qualité |
| **Impression** | Rapport nutritionnel par saison, QR code imprimable |
| **QR code** | Génération du QR de l'espace employé (téléchargement, impression) |

---

## 13. Architecture technique

```
Navigateur (HTML + CSS + JavaScript, fichier unique)
   │
   ├── Librairies (CDN) : supabase-js · jsPDF + AutoTable · html-docx · canvas-confetti · SheetJS (Excel, chargé à la demande)
   │
   └── Supabase
         ├── Auth        → comptes administrateur
         └── PostgreSQL  → données métier (tables ci-dessous)
```

**Tables Supabase utilisées**

| Domaine | Tables |
|---|---|
| Accès | `entreprises`, `staff_accounts` |
| Nutrition | `corrections`, `questions` |
| Prix & stocks | `prix_ingredients`, `stocks`, `mouvements_stock` |
| Équipe cuisine | `employes`, `taches`, `pointages` |
| Bien-être | `questionnaire_reponses`, `employee_wellness_points`, `dossiers_employes` |
| Suivi | `activity_log`, `reco_config` |
| Sécurité (internes, inaccessibles depuis le navigateur) | `admins`, `app_sessions`, `login_attempts` |

**Principes de conception**

- **Un seul fichier** : simple à héberger et à sauvegarder.
- **Sans framework** : JavaScript natif, donc aucune étape de compilation.
- **Données de référence dans le code** : recettes, menus, profils et règles sont dans `index.html` (donc versionnées sur GitHub). Les données vivantes (clients, stocks, réponses) sont dans Supabase.
- **Moteur de recommandations local** : il fonctionne sans service externe et sans coût d'utilisation.

---

## 14. Organisation interne de `index.html`

Le fichier est découpé en sections repérables avec **Ctrl+F** (un sommaire complet est au tout début du fichier) :

| Repère | Contenu |
|---|---|
| `[CSS-01]` | **Palette de couleurs** (jetons vert / orange) : pour changer les couleurs, ne modifier que ce bloc |
| `[CSS-02]` à `[CSS-13]` | Styles par zone : base, menus, auth/admin, dashboard, landing, espace employé |
| `[HTML-01]` à `[HTML-07]` | Pages et modales : landing, connexion, panneau admin, application menus |
| `[JS-01]` à `[JS-24]` | Logique par module : Supabase, authentification, recettes, recommandations, stocks, prix, équipes, dashboard… |

Exemple : pour changer le vert principal, chercher `--green-900` ou `--green-600` dans `[CSS-01]`.

```
azra-performance/
├── index.html          ← tout le site
├── images/             ← photos de la page d'accueil (facultatif)
├── tests/              ← tests automatiques
├── .github/workflows/  ← lancement automatique des tests sur GitHub
├── package.json        ← liste des outils de test
└── README.md           ← ce fichier
```

**Photos attendues dans `images/`** (si une photo manque, son emplacement se masque) : `probleme-productivite.jpg`, `probleme-fatigue.jpg`, `probleme-suivi.jpg`, `menus-saisonniers.jpg`, `profils-nutritifs.jpg`, `analyse-gemrcn.jpg`, `qa-dieteticienne.jpg`, `stocks.jpg`, `prix-couts.jpg`, `scores-qualite.jpg`, `navigateur.jpg`.

---

## Tests automatiques

Le dossier `tests/` contient **13 tests** qui vérifient, sans rien installer chez toi :

- le chargement de la page sans erreur ;
- les 4 saisons de 20 jours et le fait que **chaque plat de chaque menu a sa fiche recette** ;
- la validité des **78 fiches recettes** (quantités, unités, calories cohérentes avec les macros) ;
- les cibles nutritionnelles par profil, les besoins journaliers et le Nutri-Score simplifié ;
- le moteur de recommandations sur tous les plats et les 3 profils ;
- l'absence de clé secrète dans le fichier, d'`alert()` bloquants et de fonctions en double ;
- les chiffres annoncés sur la page d'accueil.

**Sur GitHub** : chaque fois que tu envoies une modification, le fichier `.github/workflows/tests.yml` lance les tests tout seul. Le résultat apparaît dans l'onglet **Actions** du dépôt (✅ vert ou ❌ rouge). Pour créer ce fichier sur GitHub : *Add file → Create new file*, taper `.github/workflows/tests.yml` comme nom, coller le contenu.
**Sur un ordinateur** (facultatif) : installer Node.js, puis `npm install` et `npm test` dans le dossier du projet.

Les librairies PDF, Word et confettis ne sont téléchargées qu'au moment de leur utilisation (fonction `azraLoadScript`), ce qui accélère l'ouverture du site.

## 15. Mettre en ligne, modifier, gérer les comptes

### Publier sur GitHub Pages
1. Créer un dépôt GitHub public, y déposer `index.html` (le fichier **doit** s'appeler ainsi), éventuellement `images/` et ce `README.md`.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.
3. Le site apparaît à `https://VOTRE-PSEUDO.github.io/NOM-DU-DEPOT/` après quelques minutes (jusqu'à environ 10).

### Modifier le site
- **Petite correction** : ouvrir `index.html` sur GitHub, cliquer sur le crayon, modifier, **Commit changes**.
- **Grosse modification** : remplacer le fichier via **Add file → Upload files** (même nom).
- GitHub garde l'historique : on peut toujours revenir à une version précédente.

### Configuration Supabase (début de `index.html`)
- `SUPABASE_URL` : adresse du projet (Supabase → Project Settings → API)
- `SUPABASE_KEY` : clé **publishable** uniquement
- `ADMIN_EMAILS` : e-mails autorisés à se connecter en administrateur

### Comptes
- **Administrateur** (3 étapes) :
  1. Supabase → Authentication → Users → **Add user** (cocher *Auto Confirm User*), avec l'e-mail et un mot de passe solide.
  2. Ajouter l'e-mail dans la table `admins` : Supabase → SQL Editor → `insert into public.admins (email) values ('email@exemple.com');`
  3. Ajouter aussi l'e-mail dans la liste `ADMIN_EMAILS` au début de `index.html`.
  (L'e-mail `admin@azra-performance.dz` est déjà dans `admins`, mais son compte de connexion reste à créer à l'étape 1.)
- **Entreprise cliente** : se connecter en admin → *Ajouter une entreprise* → nom, code, durée. Le client se connecte avec ce nom et ce code.
- **Équipe (cuisine, stock, RH…)** : lignes de la table `staff_accounts` (Supabase → Table Editor).

### Base de données
Supabase → **Table Editor** : lecture, modification et export CSV de toutes les tables listées en [section 13](#13-architecture-technique).

---

## 16. Limites connues et pistes d'évolution

**Limites actuelles**
- Les comptes entreprise fonctionnent avec un **code partagé**, pas des comptes individuels par employé.
- La création des comptes équipe se fait **directement dans la base** (pas encore d'écran dédié).
- Les règles de recommandation personnalisées sont stockées **dans le navigateur**.
- Le Nutri-Score est une **version simplifiée** interne.
- Le fichier unique devient volumineux (plusieurs milliers de lignes) : il est structuré par sections mais pourrait être séparé en plusieurs fichiers (CSS, JS) plus tard.

**Pistes d'évolution**
- Écran de gestion des comptes équipe dans l'application.
- Stockage des règles personnalisées dans Supabase (partagées entre appareils).
- Comptes individuels par employé et tableaux de bord de tendance (énergie, somnolence) dans le temps.
- Passage à un hébergement privé (ou domaine personnalisé) avec règles de sécurité renforcées.
- Séparation du code en modules (CSS / JS) pour faciliter la maintenance.

---

© AZRA Performance · Tous droits réservés
