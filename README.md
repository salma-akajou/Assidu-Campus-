# Assidu’Campus

Assidu’Campus est une application web dédiée au suivi des présences, des absences et des retards des stagiaires dans un centre de formation.

Elle permet à l’administrateur d’organiser les formations et leurs groupes, aux formateurs de faire l’appel et aux stagiaires de consulter leur suivi et de déposer des justificatifs d’absence.

Ce projet est réalisé dans le cadre de la formation **Développeur Web et Web Mobile (DWWM)**.

## Objectifs du projet

- Centraliser le suivi des présences des stagiaires.
- Organiser les formations et les groupes.
- Faciliter la saisie des appels par les formateurs.
- Suivre les absences et les retards par demi-journée.
- Permettre aux stagiaires de déposer leurs justificatifs.
- Faciliter le traitement des justificatifs par l’administrateur.
- Présenter des statistiques simples sur l’assiduité.

## Technologies prévues

| Technologie | Utilisation |
|---|---|
| HTML5 | Structure des pages |
| CSS3 | Personnalisation de l’interface |
| Bootstrap | Mise en page responsive et composants |
| JavaScript | Interactions simples et aide à la saisie |
| PHP | Traitements côté serveur |
| MySQL | Stockage des données |
| PDO | Accès à la base de données |

L’application sera organisée selon une architecture **MVC (Modèle - Vue - Contrôleur)**.

## Profils utilisateurs

### Administrateur

L’administrateur peut :

- Se connecter et se déconnecter.
- Consulter un tableau de bord.
- Ajouter et modifier les formations.
- Créer et modifier les groupes d’une formation.
- Ajouter, modifier et désactiver les comptes des formateurs et des stagiaires.
- Affecter chaque stagiaire à un groupe.
- Affecter les formateurs à un ou plusieurs groupes.
- Consulter les appels et le suivi des présences.
- Filtrer le suivi par formation, groupe, date et stagiaire.
- Corriger une saisie de présence en cas d’erreur.
- Consulter les justificatifs d’absence.
- Accepter ou refuser un justificatif avec un motif de refus.

### Formateur

Le formateur peut :

- Se connecter et se déconnecter.
- Consulter les groupes auxquels il est affecté.
- Consulter la liste des stagiaires de ces groupes.
- Faire l’appel pour une date et une demi-journée.
- Indiquer si chaque stagiaire est présent, absent ou en retard.
- Renseigner la durée d’un retard en minutes.
- Ajouter une remarque facultative.
- Enregistrer l’appel et corriger ses propres saisies.
- Consulter l’historique des appels de ses groupes.

Le formateur ne gère pas les comptes et ne valide pas les justificatifs.

### Stagiaire

Le stagiaire peut :

- Se connecter et se déconnecter.
- Consulter ses présences, ses absences et ses retards.
- Filtrer son historique par période.
- Déposer un justificatif pour une absence.
- Ajouter une explication facultative au justificatif.
- Suivre le traitement de ses justificatifs.
- Consulter le motif de refus d’un justificatif.
- Modifier son profil et son mot de passe.

Le stagiaire consulte uniquement ses propres informations et ne modifie pas les présences saisies par les formateurs.

## Fonctionnalités principales

### Organisation des formations et des groupes

Une formation peut comporter plusieurs groupes.

Chaque groupe appartient à une seule formation et contient plusieurs stagiaires.

Pour cette première version, chaque stagiaire appartient à un seul groupe.

Un formateur peut intervenir dans plusieurs groupes et un groupe peut être suivi par plusieurs formateurs.

Exemple :

- Formation : **DWWM**.
- Groupes : **DWWM 2027 A** et **DWWM 2027 B**.
- Chaque groupe possède sa propre liste de stagiaires.
- Un même formateur peut être affecté aux deux groupes.

Il n’existe pas de groupe de formateurs : les formateurs sont affectés aux groupes de stagiaires.

### Gestion des comptes

L’administrateur crée les comptes des formateurs et des stagiaires.

Chaque compte comporte notamment :

- Un nom.
- Un prénom.
- Une adresse e-mail unique.
- Un mot de passe.
- Un rôle.
- Un statut de compte : actif ou désactivé.

Les rôles prévus sont :

- Administrateur.
- Formateur.
- Stagiaire.

L’application ne propose pas d’inscription publique.

### Saisie des présences

Le suivi s’effectue **par demi-journée : matin ou après-midi**.

Pour faire l’appel, le formateur sélectionne :

- Un groupe auquel il est affecté.
- Une date.
- Une demi-journée.

Il retrouve ensuite la liste des stagiaires du groupe et renseigne leur situation.

| Situation | Signification |
|---|---|
| Présent | Le stagiaire est présent pour la demi-journée concernée. |
| Absent | Le stagiaire est absent pour la demi-journée concernée. |
| En retard | Le stagiaire est présent avec un retard, indiqué en minutes. |

Une remarque facultative peut compléter la saisie.

Une demi-journée sans appel enregistré est considérée comme **non renseignée**, et non comme une absence.

### Historique et correction des appels

Le formateur peut consulter les appels de ses groupes et corriger les saisies qu’il a lui-même enregistrées.

L’administrateur peut consulter et corriger l’ensemble des appels.

La correction d’un appel existant met à jour la saisie concernée sans créer de doublon.

### Suivi du stagiaire

Le stagiaire dispose d’un espace personnel présentant :

- Son groupe et sa formation.
- Ses demi-journées de présence.
- Ses absences.
- Ses retards et leur durée.
- L’état des justificatifs associés à ses absences.

L’historique peut être filtré par période.

### Justificatifs d’absence

Depuis une absence enregistrée, le stagiaire peut déposer :

- Un fichier justificatif au format PDF, JPG ou PNG.
- Une explication facultative.

L’administrateur consulte le document, puis l’accepte ou le refuse.

| Statut | Signification |
|---|---|
| En attente | Le justificatif attend une vérification. |
| Accepté | Le justificatif a été accepté et l’absence est justifiée. |
| Refusé | Le justificatif n’a pas été accepté ; un motif est communiqué au stagiaire. |

Une absence reste enregistrée même lorsque son justificatif est accepté.

On distingue donc :

- **La situation de présence** : présent, absent ou en retard.
- **La justification de l’absence** : justifiée uniquement après acceptation du justificatif.

Un justificatif en attente ou refusé ne rend pas l’absence justifiée.

### Administration et statistiques

Le tableau de bord présente des indicateurs simples, notamment :

- Le nombre de formations.
- Le nombre de groupes.
- Le nombre de stagiaires.
- Le nombre de formateurs.
- Le nombre d’absences et de retards sur une période.
- Le nombre de justificatifs en attente.

Les présences et les absences sont comptées en **demi-journées**. Les retards sont comptés en nombre d’occurrences et peuvent être cumulés en minutes.

Les statistiques reposent uniquement sur les appels enregistrés.

## Pages de l’application

### Accès à l’application

| Page | Contenu |
|---|---|
| Connexion | Authentification de l’administrateur, des formateurs et des stagiaires |

Une seule page de connexion est prévue. Après authentification, chaque utilisateur est dirigé vers l’espace correspondant à son rôle.

Il n’est pas prévu de catalogue public ni de page d’inscription.

### Espace formateur

| Page | Contenu |
|---|---|
| Mes groupes | Liste des groupes auxquels le formateur est affecté |
| Détail d’un groupe | Formation concernée et liste des stagiaires |
| Faire l’appel | Sélection de la date et de la demi-journée, puis saisie des présences |
| Historique des appels | Consultation des appels des groupes affectés |
| Détail / correction d’un appel | Consultation et correction des saisies autorisées |

### Espace stagiaire

| Page | Contenu |
|---|---|
| Mon suivi | Résumé des présences, absences et retards, avec historique par période |
| Détail d’une absence | Informations sur l’absence, dépôt du justificatif et suivi de son traitement |
| Mon profil | Modification des informations personnelles et du mot de passe |

### Espace administrateur

| Page | Contenu |
|---|---|
| Tableau de bord | Indicateurs généraux et justificatifs en attente |
| Gestion des formations | Ajout et modification des formations |
| Gestion des groupes | Création et modification des groupes associés aux formations |
| Détail d’un groupe | Liste des stagiaires et affectation des formateurs |
| Gestion des comptes | Création, modification et désactivation des comptes |
| Suivi des présences | Consultation des présences avec filtres |
| Détail / correction d’un appel | Consultation et correction des présences enregistrées |
| Gestion des justificatifs | Liste des documents et filtres par statut |
| Détail d’un justificatif | Consultation du fichier, acceptation ou refus avec motif |

## Règles de fonctionnement

- Toutes les fonctionnalités de gestion nécessitent une authentification.
- L’accès aux pages dépend du rôle de l’utilisateur connecté.
- Un compte désactivé ne peut pas accéder à l’application.
- Une formation peut posséder plusieurs groupes.
- Un groupe appartient à une seule formation.
- Un stagiaire appartient à un seul groupe pour cette version.
- Un formateur peut être affecté à plusieurs groupes.
- Un groupe peut être suivi par plusieurs formateurs.
- Le formateur fait l’appel uniquement pour ses groupes.
- Un seul appel est enregistré pour un même groupe, une même date et une même demi-journée.
- Chaque stagiaire ne possède qu’une seule situation dans un même appel.
- Tous les stagiaires concernés doivent avoir une situation renseignée avant l’enregistrement de l’appel.
- Une durée de retard est obligatoire et strictement positive lorsque la situation est « En retard ».
- Une absence d’appel ne doit pas être interprétée comme une absence de stagiaire.
- Un stagiaire consulte uniquement ses propres informations.
- Un justificatif peut être déposé uniquement pour une absence du stagiaire connecté.
- Seul l’administrateur accepte ou refuse les justificatifs.
- Un motif est obligatoire en cas de refus.
- Une absence devient justifiée uniquement après acceptation du justificatif.
- Les données de suivi doivent être conservées lors de la désactivation d’un compte.

## Interface et sécurité prévues

- Interface responsive adaptée aux ordinateurs, tablettes et téléphones.
- Navigation et formulaires cohérents entre les pages.
- Maquettes initiales réalisées en HTML/CSS/Bootstrap.
- Interactions JavaScript limitées aux besoins de l’application.
- Validation des données côté client et côté serveur.
- Stockage des mots de passe par hachage.
- Requêtes préparées avec PDO.
- Contrôle des rôles et des droits d’accès.
- Vérification des groupes accessibles au formateur connecté.
- Protection des formulaires contre les requêtes non autorisées (CSRF).
- Échappement des contenus affichés pour prévenir les injections de scripts (XSS).
- Vérification du type et de la taille des justificatifs envoyés.
- Accès aux justificatifs réservé au stagiaire concerné et à l’administrateur.

## Exemple de parcours utilisateur

1. L’administrateur crée la formation DWWM.
2. Il crée les groupes DWWM 2027 A et DWWM 2027 B.
3. Il crée les comptes des stagiaires et les affecte à leurs groupes.
4. Il crée le compte d’un formateur et l’affecte aux deux groupes.
5. Le formateur se connecte et sélectionne le groupe DWWM 2027 A.
6. Il choisit une date et la demi-journée du matin.
7. Il renseigne les présences, les absences et les retards, puis enregistre l’appel.
8. Une stagiaire absente se connecte et consulte son absence.
9. Elle dépose un justificatif.
10. L’administrateur consulte le document et l’accepte.
11. L’absence reste visible dans le suivi avec la mention « Justifiée ».

## Méthodologie de travail

Le projet sera développé en suivant les phases ci-dessous, dans l’ordre.

Chaque phase produira un ou plusieurs livrables, rangés dans le dossier correspondant.

| Phase | Livrable | Dossier | Statut |
|---|---|---|---|
| 1. Analyse des besoins | Tableau des besoins priorisés selon la méthode MoSCoW | `Analyse/` | À faire |
| 2. Conception des données | Dictionnaire de données, MCD et MLD en notation Merise | `Conception/` | À faire |
| 3. Maquettage | Maquettes statiques HTML/CSS/Bootstrap des pages principales | `Conception/maquettes/` | À faire |
| 4. Création de la base de données | Scripts SQL de création des tables et d’insertion des données de test | `app/base_de_donnees/` | À faire |
| 5. Développement | Code PHP MVC, accès aux données avec PDO et interfaces de l’application | `app/` | À faire |
| 6. Tests | Scénarios de test manuels et vérification des règles de gestion | `Tests/` | À faire |
| 7. Déploiement | Procédure de mise en ligne et plan de retour arrière | `Deploiement/` | À faire |
| 8. Documentation et soutenance | Support de présentation finale | `Documentation/` | À faire |

Chaque phase s’appuie sur la précédente :

- Le tableau MoSCoW définit les besoins et leurs priorités.
- Le dictionnaire de données précise les informations à enregistrer et leurs contraintes.
- Le MCD décrit les entités et leurs associations.
- Le MLD sert de base aux scripts SQL.
- Les maquettes préparent les interfaces de l’application.
- Les tests vérifient les fonctionnalités et les règles de gestion.

## Structure du projet

```text
Assidu-Campus/
├── Analyse/
│   └── tableau_besoins_moscow.md
│
├── Maquettes/
│   ├── public/
│   ├── formateur/
│   ├── stagiaire/
│   └── admin/
│
├── Conception/
│   ├── dictionnaire_donnees.md
│   ├── MCD.md
│   ├── MLD.md
│   └── maquettes/
│       ├── public/
│       ├── formateur/
│       ├── stagiaire/
│       ├── admin/
│       └── assets/
│
├── app/
│   ├── base_de_donnees/
│   │   ├── script_creation.sql
│   │   └── script_insertion.sql
│   ├── config/
│   │   └── connexion.php
│   ├── controleurs/
│   ├── modeles/
│   ├── layouts/
│   ├── assets/
│   └── vues/
│       ├── public/
│       ├── formateur/
│       ├── stagiaire/
│       └── admin/
│
├── Tests/
│   └── scenarios_de_test.md
│
├── Deploiement/
│   ├── procedure_deploiement.md
│   └── plan_rollback.md
│
├── Documentation/
│   └── presentation_soutenance.pptx
│
└── README.md
```

### Rôle des dossiers

| Dossier | Contenu prévu |
|---|---|
| `Analyse/` | Besoins fonctionnels et priorités MoSCoW |
| `Maquettes/` | Visuels des maquettes classés par espace |
| `Conception/` | Dictionnaire de données, MCD et MLD |
| `Conception/maquettes/` | Code des maquettes statiques HTML/CSS/Bootstrap |
| `app/base_de_donnees/` | Scripts SQL de création et données de test |
| `app/config/` | Configuration et connexion PDO |
| `app/controleurs/` | Traitement des demandes et des actions |
| `app/modeles/` | Accès aux données et traitements associés |
| `app/layouts/` | Éléments communs aux vues |
| `app/assets/` | CSS, JavaScript et images de l’application |
| `app/vues/` | Pages des différents espaces |
| `Tests/` | Scénarios et résultats des tests manuels |
| `Deploiement/` | Mise en ligne et procédure de retour arrière |
| `Documentation/` | Support de présentation du projet |

Les dossiers `public/` contiendront principalement la page de connexion et les éventuelles pages accessibles sans authentification.

La structure générale reprend celle du premier projet et s’adapte aux trois rôles d’Assidu’Campus.

## État du projet

Les fonctionnalités présentées dans ce document constituent le périmètre prévu de l’application.

Le projet est en phase de préparation : l’analyse détaillée, la conception, les maquettes, le développement et les tests restent à réaliser.
