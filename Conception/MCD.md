# Modèle Conceptuel de Données (MCD) — Notation Merise

Ce document décrit les entités de l'application, leurs propriétés, ainsi que les associations entre elles et leurs cardinalités, en notation Merise. Il reprend le diagramme de classes préparé pour Assidu'Campus, traduit en notation Merise.

## Entités et identifiants

| Entité | Identifiant | Autres propriétés |
|---|---|---|
| FORMATION | id_formation | nom, description |
| GROUPE | id_groupe | nom, date_debut, date_fin |
| UTILISATEUR | id_utilisateur | nom, prenom, email, mot_de_passe, role, est_actif, date_creation |
| APPEL | id_appel | date_appel, demi_journee, date_creation, date_modification |
| PRESENCE | id_presence | situation, retard_minutes, remarque |
| JUSTIFICATIF | id_justificatif | fichier, explication, statut, motif_refus, date_depot, date_traitement |

## Associations et cardinalités

La cardinalité notée à côté d'une entité indique, pour une occurrence de cette entité, le nombre d'occurrences de l'autre entité auxquelles elle peut être liée par l'association.

| Association | Entité 1 (cardinalité) | Entité 2 (cardinalité) | Propriétés portées | Règle de gestion |
|---|---|---|---|---|
| REGROUPE | FORMATION (0,n) | GROUPE (1,1) | - | Une formation regroupe 0 à n groupes ; un groupe appartient à exactement 1 formation. |
| APPARTIENT | UTILISATEUR (0,1) | GROUPE (0,n) | - | Un utilisateur appartient à 0 ou 1 groupe ; un groupe comporte 0 à n stagiaires. Seuls les utilisateurs de rôle stagiaire participent à cette association. |
| INTERVIENT | GROUPE (0,n) | UTILISATEUR (0,n) | date_affectation | Un groupe est suivi par 0 à n formateurs ; un formateur intervient dans 0 à n groupes. Seuls les utilisateurs de rôle formateur participent à cette association. |
| PORTE | GROUPE (0,n) | APPEL (1,1) | - | Un groupe fait l'objet de 0 à n appels ; un appel concerne exactement 1 groupe. |
| SAISIT | UTILISATEUR (0,n) | APPEL (1,1) | - | Un utilisateur saisit 0 à n appels ; un appel est saisi par exactement 1 utilisateur. Le saisisseur doit avoir le rôle formateur et être affecté au groupe de l'appel. |
| CORRIGE | UTILISATEUR (0,n) | APPEL (0,1) | - | Un utilisateur corrige 0 à n appels ; un appel est corrigé par 0 ou 1 utilisateur (le formateur saisisseur ou un administrateur). |
| CONTIENT | APPEL (1,n) | PRESENCE (1,1) | - | Un appel contient au moins 1 présence ; une présence appartient à exactement 1 appel. |
| CONCERNE | UTILISATEUR (0,n) | PRESENCE (1,1) | - | Un utilisateur est concerné par 0 à n présences ; une présence concerne exactement 1 stagiaire. |
| JUSTIFIE | PRESENCE (0,1) | JUSTIFICATIF (1,1) | - | Une présence possède 0 ou 1 justificatif ; un justificatif concerne exactement 1 présence. |
| TRAITE | UTILISATEUR (0,n) | JUSTIFICATIF (0,1) | - | Un utilisateur traite 0 à n justificatifs ; un justificatif est traité par 0 ou 1 utilisateur. Le traitant doit avoir le rôle administrateur. |

## Contraintes d'intégrité

- date_debut ≤ date_fin pour un groupe ; un compte désactivé conserve ses données de suivi.
- L'association APPARTIENT n'est possible qu'avec un UTILISATEUR de rôle stagiaire ; l'association INTERVIENT, qu'avec un UTILISATEUR de rôle formateur ; l'association TRAITE, qu'avec un UTILISATEUR de rôle administrateur.
- Un utilisateur stagiaire appartient à un seul groupe ; les utilisateurs des autres rôles n'appartiennent à aucun groupe par cette association.
- Une seule affectation par couple (formateur, groupe) — l'association INTERVIENT porte une clé composée des deux entités, ce qui empêche naturellement les doublons.
- Un seul appel par triplet (groupe, date_appel, demi_journee).
- Le saisisseur d'un appel doit avoir le rôle formateur et être affecté au groupe concerné ; le modificateur ne peut être que le saisisseur lui-même ou un administrateur.
- Une seule présence par couple (appel, stagiaire), et le stagiaire doit appartenir au groupe de l'appel.
- Un appel ne peut être considéré comme enregistré que si tous les stagiaires du groupe ont une présence renseignée.
- Si la situation est « en retard », retard_minutes est obligatoire et strictement positif ; sinon il est nul.
- Un justificatif ne peut être déposé que pour une présence de situation « absent » ; le fichier doit être au format PDF, JPG ou PNG. Une présence ne possède qu'un seul justificatif à la fois ; en cas de refus, le fichier peut être remplacé (pas de nouvel enregistrement).
- Le traitant d'un justificatif doit avoir le rôle administrateur ; un motif est obligatoire en cas de refus.
- Statut « en attente » ⇒ traitant, date_traitement et motif_refus nuls. Statut « accepté » ou « refusé » ⇒ traitant et date_traitement obligatoires. Statut « accepté » ⇒ motif_refus nul et la situation de la présence reste « absent ».
- Tant qu'un justificatif est « en attente » ou « accepté », la situation de la présence associée ne peut plus être modifiée.
- Une demi-journée sans appel enregistré est considérée comme non renseignée, et non comme une absence.

## Schéma des associations (représentation textuelle)

```
FORMATION   (0,n) ──REGROUPE──── (1,1) GROUPE
GROUPE      (0,n) ──PORTE─────── (1,1) APPEL
GROUPE      (0,n) ──INTERVIENT [date_affectation]── (0,n) UTILISATEUR   (formateurs uniquement)
UTILISATEUR (0,1) ──APPARTIENT── (0,n) GROUPE                            (stagiaires uniquement)
UTILISATEUR (0,n) ──SAISIT────── (1,1) APPEL
UTILISATEUR (0,n) ──CORRIGE───── (0,1) APPEL
APPEL       (1,n) ──CONTIENT──── (1,1) PRESENCE
UTILISATEUR (0,n) ──CONCERNE──── (1,1) PRESENCE                          (stagiaires uniquement)
PRESENCE    (0,1) ──JUSTIFIE──── (1,1) JUSTIFICATIF
UTILISATEUR (0,n) ──TRAITE────── (0,1) JUSTIFICATIF                      (administrateurs uniquement)
```
