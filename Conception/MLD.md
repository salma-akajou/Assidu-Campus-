# Modèle Logique de Données (MLD)

Convention : clé primaire en **gras**, clé étrangère précédée de `#` (une clé étrangère qui fait aussi partie de la clé primaire composée est à la fois en `#` et en **gras**).

**FORMATION** (**id_formation**, nom, description)

**GROUPE** (**id_groupe**, nom, date_debut, date_fin, #id_formation)
- `#id_formation` : non nul

**UTILISATEUR** (**id_utilisateur**, nom, prenom, email, mot_de_passe, role, est_actif, date_creation, #id_groupe)
- `#id_groupe` : nul ; renseigné uniquement si role = stagiaire (référence facultative vers GROUPE)

**AFFECTATION_FORMATEUR** (**#id_groupe**, **#id_utilisateur**, date_affectation)
- Clé primaire composée : (id_groupe, id_utilisateur)
- `#id_utilisateur` doit référencer un utilisateur de rôle formateur

**APPEL** (**id_appel**, date_appel, demi_journee, date_creation, date_modification, #id_groupe, #id_saisisseur, #id_modificateur)
- Contrainte unique : (id_groupe, date_appel, demi_journee)
- `#id_groupe` : non nul
- `#id_saisisseur` : non nul, référence vers UTILISATEUR (rôle formateur)
- `#id_modificateur` : nul, référence vers UTILISATEUR (saisisseur lui-même ou administrateur)

**PRESENCE** (**id_presence**, situation, retard_minutes, remarque, #id_appel, #id_stagiaire)
- Contrainte unique : (id_appel, id_stagiaire)
- `#id_appel` : non nul
- `#id_stagiaire` : non nul, référence vers UTILISATEUR (rôle stagiaire)

**JUSTIFICATIF** (**id_justificatif**, fichier, explication, statut, motif_refus, date_depot, date_traitement, #id_presence, #id_traitant)
- `#id_presence` : non nul, unique (une présence possède au plus un justificatif)
- `#id_traitant` : nul, référence vers UTILISATEUR (rôle administrateur)

## Règles de passage appliquées

- Les associations **REGROUPE** et **SAISIT** sont de type (0,n)–(1,1) : la clé primaire de l'entité côté (0,n) migre en clé étrangère, non nulle, dans l'entité côté (1,1). → `id_formation` migre dans `GROUPE`, `id_saisisseur` (UTILISATEUR) migre dans `APPEL`.
- L'association **PORTE** suit le même principe : `id_groupe` migre dans `APPEL`, non nul.
- L'association **CONTIENT** est de type (1,n)–(1,1) : `APPEL` est côté (1,n) et `PRESENCE` côté (1,1) ; `id_appel` migre donc en clé étrangère non nulle dans `PRESENCE`.
- L'association **CONCERNE** est de type (0,n)–(1,1) : `id_stagiaire` (UTILISATEUR) migre en clé étrangère non nulle dans `PRESENCE`.
- L'association **APPARTIENT** est de type (0,1)–(0,n) : le côté UTILISATEUR a une cardinalité maximale de 1, c'est donc sa clé qui reçoit la clé étrangère : `id_groupe` migre dans `UTILISATEUR`, sous forme de clé étrangère **nullable**, puisque la cardinalité minimale côté UTILISATEUR est 0 (seuls les stagiaires ont un groupe).
- L'association **CORRIGE** est de type (0,n)–(0,1) : même principe, `id_modificateur` (UTILISATEUR) migre dans `APPEL` sous forme de clé étrangère nullable.
- L'association **JUSTIFIE** est de type (0,1)–(1,1) : côté `PRESENCE` la cardinalité maximale est 1, côté `JUSTIFICATIF` elle est aussi 1 ; c'est le sens de la dépendance (un justificatif ne peut exister sans présence) qui détermine la migration : `id_presence` migre dans `JUSTIFICATIF`, non nul et **unique** (puisqu'une présence ne peut avoir qu'un seul justificatif).
- L'association **TRAITE** est de type (0,n)–(0,1) : `id_traitant` (UTILISATEUR) migre dans `JUSTIFICATIF`, sous forme de clé étrangère nullable.
- L'association **INTERVIENT** est de type (0,n)–(0,n) : aucun des deux côtés n'ayant de cardinalité maximale à 1, elle devient une table à part entière (`AFFECTATION_FORMATEUR`), avec une clé primaire composée des deux clés étrangères, ce qui empêche naturellement une double affectation du même formateur au même groupe.

Règles de gestion associées :
- `UTILISATEUR.id_groupe` n'est renseigné que si `role` = stagiaire ; `AFFECTATION_FORMATEUR.id_utilisateur` et `APPEL.id_saisisseur` doivent référencer un utilisateur de rôle formateur ; `JUSTIFICATIF.id_traitant` doit référencer un utilisateur de rôle administrateur. Ces contrôles de cohérence sur le rôle ne peuvent pas être exprimés par une simple clé étrangère : ils devront être vérifiés au niveau de l'application.
- Lorsqu'un justificatif passe au statut « accepté » ou « refusé », `id_traitant` et `date_traitement` deviennent obligatoires ; `motif_refus` est obligatoire uniquement en cas de refus et doit rester nul en cas d'acceptation.

## Correspondance avec les tables MySQL

Chaque entité/association ci-dessus correspondra à une table MySQL créée via un script SQL (phase suivante), avec les mêmes noms de champs et des contraintes `FOREIGN KEY`. L'`AUTO_INCREMENT` s'applique aux tables à identifiant simple (`FORMATION`, `GROUPE`, `UTILISATEUR`, `APPEL`, `PRESENCE`, `JUSTIFICATIF`) ; la table `AFFECTATION_FORMATEUR`, dont la clé primaire est composée des clés étrangères, n'utilise pas l'`AUTO_INCREMENT`.
