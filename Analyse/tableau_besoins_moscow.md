# Tableau des besoins — Méthode MoSCoW

Ce tableau recense, pour chaque acteur (Administrateur, Formateur, Stagiaire), les besoins fonctionnels de l'application, priorisés selon la méthode **MoSCoW** :

- **Must have** : indispensable, le projet ne fonctionne pas sans.
- **Should have** : important, mais le projet peut fonctionner sans dans un premier temps.
- **Could have** : confort, amélioration de l'expérience utilisateur.
- **Won't have** : hors périmètre pour cette version du projet.

## Administrateur

| Besoin / Fonctionnalité | Priorité |
|---|---|
| Se connecter | Must have |
| Consulter un tableau de bord (formations, groupes, stagiaires, formateurs, absences/retards, justificatifs en attente) | Should have |
| Ajouter une formation | Must have |
| Modifier une formation | Should have |
| Créer un groupe au sein d'une formation | Must have |
| Modifier un groupe | Should have |
| Ajouter un compte formateur | Must have |
| Ajouter un compte stagiaire | Must have |
| Modifier un compte (formateur ou stagiaire) | Should have |
| Désactiver un compte | Must have |
| Affecter un stagiaire à un groupe | Must have |
| Affecter un formateur à un ou plusieurs groupes | Must have |
| Consulter les appels et le suivi des présences | Must have |
| Filtrer le suivi par formation, groupe, date et stagiaire | Should have |
| Corriger une saisie de présence en cas d'erreur | Must have |
| Consulter la liste des justificatifs | Must have |
| Consulter le fichier d'un justificatif | Must have |
| Accepter un justificatif | Must have |
| Refuser un justificatif avec un motif | Must have |
| Se déconnecter | Must have |

## Formateur

| Besoin / Fonctionnalité | Priorité |
|---|---|
| Se connecter | Must have |
| Consulter la liste de ses groupes affectés | Must have |
| Consulter la liste des stagiaires d'un de ses groupes | Must have |
| Faire l'appel pour une date et une demi-journée (matin/après-midi) | Must have |
| Indiquer la situation de chaque stagiaire (présent, absent, en retard) | Must have |
| Renseigner la durée d'un retard en minutes | Must have |
| Ajouter une remarque facultative à l'appel | Could have |
| Enregistrer l'appel | Must have |
| Consulter l'historique des appels de ses groupes | Must have |
| Corriger une saisie qu'il a lui-même enregistrée | Must have |
| Se déconnecter | Must have |

## Stagiaire

| Besoin / Fonctionnalité | Priorité |
|---|---|
| Se connecter | Must have |
| Consulter son suivi (présences, absences, retards) | Must have |
| Filtrer son historique par période | Should have |
| Déposer un justificatif pour une absence (PDF, JPG ou PNG) | Must have |
| Ajouter une explication facultative au justificatif | Could have |
| Suivre le statut de traitement d'un justificatif | Must have |
| Consulter le motif de refus d'un justificatif | Must have |
| Modifier son profil et son mot de passe | Could have |
| Se déconnecter | Must have |

## Hors périmètre (Won't have)

| Besoin écarté | Raison |
|---|---|
| Inscription publique | L'application ne propose pas de création de compte autonome : seul l'administrateur crée les comptes |
| Un stagiaire affecté à plusieurs groupes à la fois | Non prévu pour cette version du projet |
| Notifications par e-mail en temps réel | Non prévu pour cette version du projet |
| Groupe dédié aux formateurs | Les formateurs sont affectés directement aux groupes de stagiaires |

## Règles de gestion associées

- Toutes les fonctionnalités de gestion nécessitent une authentification.
- L'accès aux pages dépend du rôle de l'utilisateur connecté.
- Un compte désactivé ne peut pas accéder à l'application.
- Une formation peut posséder plusieurs groupes ; un groupe appartient à une seule formation.
- Un stagiaire appartient à un seul groupe pour cette version.
- Un formateur peut être affecté à plusieurs groupes ; un groupe peut être suivi par plusieurs formateurs.
- Le formateur fait l'appel uniquement pour ses groupes.
- Un seul appel est enregistré pour un même groupe, une même date et une même demi-journée.
- Chaque stagiaire ne possède qu'une seule situation dans un même appel.
- Tous les stagiaires concernés doivent avoir une situation renseignée avant l'enregistrement de l'appel.
- Une durée de retard est obligatoire et strictement positive lorsque la situation est « En retard ».
- Une absence d'appel ne doit pas être interprétée comme une absence de stagiaire.
- Un stagiaire consulte uniquement ses propres informations.
- Un justificatif peut être déposé uniquement pour une absence du stagiaire connecté.
- Seul l'administrateur accepte ou refuse les justificatifs ; un motif est obligatoire en cas de refus.
- Une absence devient justifiée uniquement après acceptation du justificatif.
- Les données de suivi doivent être conservées lors de la désactivation d'un compte.
