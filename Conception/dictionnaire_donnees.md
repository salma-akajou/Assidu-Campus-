# Dictionnaire des données

Ce dictionnaire décrit, pour chaque entité de l'application (Formation, Groupe, Utilisateur, Appel, Présence, Justificatif), la liste des champs avec leur type, leur taille, leurs contraintes et leur description.

## FORMATION

| Champ | Type | Taille | Contraintes | Description |
|---|---|---|---|---|
| id_formation | Entier | - | Clé primaire, auto-incrément | Identifiant unique de la formation |
| nom | Texte | 100 | Non nul | Nom de la formation |
| description | Texte long | - | Nul | Description facultative de la formation |

## GROUPE

| Champ | Type | Taille | Contraintes | Description |
|---|---|---|---|---|
| id_groupe | Entier | - | Clé primaire, auto-incrément | Identifiant unique du groupe |
| nom | Texte | 50 | Non nul | Nom du groupe (ex. « DWWM 2027 A ») |
| date_debut | Date | - | Non nul | Date de début du groupe |
| date_fin | Date | - | Non nul, ≥ date_debut | Date de fin du groupe |
| id_formation | Entier | - | Clé étrangère → FORMATION, non nul | Formation à laquelle appartient le groupe |

## UTILISATEUR

| Champ | Type | Taille | Contraintes | Description |
|---|---|---|---|---|
| id_utilisateur | Entier | - | Clé primaire, auto-incrément | Identifiant unique de l'utilisateur |
| nom | Texte | 50 | Non nul | Nom de l'utilisateur |
| prenom | Texte | 50 | Non nul | Prénom de l'utilisateur |
| email | Texte | 100 | Non nul, unique | Adresse e-mail, utilisée pour la connexion |
| mot_de_passe | Texte | 255 | Non nul | Mot de passe haché |
| role | Enuméré | - | Non nul (administrateur / formateur / stagiaire) | Rôle de l'utilisateur dans l'application |
| est_actif | Booléen | - | Non nul, vrai par défaut | Indique si le compte est actif ou désactivé |
| date_creation | Date/heure | - | Non nul | Date de création du compte |
| id_groupe | Entier | - | Clé étrangère → GROUPE, nul | Groupe du stagiaire |

Règle de gestion : id_groupe ne doit être renseigné que pour les utilisateurs ayant le rôle stagiaire. Les administrateurs et les formateurs n'ont pas de groupe direct (les formateurs sont liés aux groupes via AFFECTATION_FORMATEUR).

## AFFECTATION_FORMATEUR (table d'association)

| Champ | Type | Taille | Contraintes | Description |
|---|---|---|---|---|
| id_groupe | Entier | - | Clé primaire composée, clé étrangère → GROUPE, non nul | Groupe concerné |
| id_utilisateur | Entier | - | Clé primaire composée, clé étrangère → UTILISATEUR, non nul | Formateur affecté (role = formateur) |
| date_affectation | Date | - | Non nul | Date d'affectation du formateur au groupe |

## APPEL

| Champ | Type | Taille | Contraintes | Description |
|---|---|---|---|---|
| id_appel | Entier | - | Clé primaire, auto-incrément | Identifiant unique de l'appel |
| date_appel | Date | - | Non nul | Date de l'appel |
| demi_journee | Enuméré | - | Non nul (matin / après-midi) | Demi-journée concernée |
| date_creation | Date/heure | - | Non nul | Date d'enregistrement de l'appel |
| date_modification | Date/heure | - | Nul | Date de la dernière correction, le cas échéant |
| id_groupe | Entier | - | Clé étrangère → GROUPE, non nul | Groupe concerné par l'appel |
| id_saisisseur | Entier | - | Clé étrangère → UTILISATEUR, non nul | Formateur ayant saisi l'appel |
| id_modificateur | Entier | - | Clé étrangère → UTILISATEUR, nul | Dernier utilisateur ayant corrigé l'appel |

Contrainte d'unicité : le triplet (id_groupe, date_appel, demi_journee) doit être unique (un seul appel par groupe, date et demi-journée).

Règle de gestion : le saisisseur doit avoir le rôle formateur et être affecté au groupe de l'appel ; le modificateur ne peut être que le saisisseur lui-même ou un administrateur.

## PRESENCE

| Champ | Type | Taille | Contraintes | Description |
|---|---|---|---|---|
| id_presence | Entier | - | Clé primaire, auto-incrément | Identifiant unique de la présence |
| situation | Enuméré | - | Non nul (présent / absent / en retard) | Situation du stagiaire pour la demi-journée |
| retard_minutes | Entier | - | Nul ; > 0 si situation = en retard, sinon nul | Durée du retard, en minutes |
| remarque | Texte long | - | Nul | Remarque facultative du formateur |
| id_appel | Entier | - | Clé étrangère → APPEL, non nul | Appel concerné |
| id_stagiaire | Entier | - | Clé étrangère → UTILISATEUR, non nul | Stagiaire concerné (role = stagiaire) |

Contrainte d'unicité : le couple (id_appel, id_stagiaire) doit être unique (une seule situation par stagiaire et par appel).

## JUSTIFICATIF

| Champ | Type | Taille | Contraintes | Description |
|---|---|---|---|---|
| id_justificatif | Entier | - | Clé primaire, auto-incrément | Identifiant unique du justificatif |
| fichier | Texte | 255 | Non nul | Chemin du fichier déposé (PDF, JPG ou PNG) |
| explication | Texte long | - | Nul | Explication facultative du stagiaire |
| statut | Enuméré | - | Non nul (en attente / accepté / refusé) | Statut de traitement du justificatif |
| motif_refus | Texte long | - | Nul | Motif renseigné par l'administrateur en cas de refus |
| date_depot | Date/heure | - | Non nul | Date de dépôt du justificatif |
| date_traitement | Date/heure | - | Nul | Date d'acceptation ou de refus |
| id_presence | Entier | - | Clé étrangère → PRESENCE, non nul, unique | Présence (absence) justifiée |
| id_traitant | Entier | - | Clé étrangère → UTILISATEUR, nul | Administrateur ayant traité le justificatif |

Règles de gestion :
- Un justificatif ne peut être déposé que pour une présence dont la situation est « absent ».
- Statut « en attente » : id_traitant, date_traitement et motif_refus doivent être nuls.
- Statut « accepté » ou « refusé » : id_traitant et date_traitement sont obligatoires.
- Statut « accepté » : motif_refus doit être nul (la situation de la présence reste « absent »).
- Statut « refusé » : motif_refus est obligatoire ; un nouveau fichier peut alors remplacer le justificatif refusé.
