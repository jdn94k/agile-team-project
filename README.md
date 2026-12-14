# CampusConnect — agile-team-project

Projet fil rouge du module **Conduire et documenter un projet en mode Agile** (EFREI, 2026-2027).

## Présentation et objectifs

CampusConnect est une application web qui permet aux étudiants de **découvrir les événements de leur campus et de s'y inscrire**, et aux organisateurs (associations, BDE, administration) de **publier et gérer leurs événements**.

**Product Goal :** permettre aux étudiants de découvrir facilement les événements de leur campus et de s'y inscrire en quelques clics, et aux organisateurs de publier et gérer leurs événements.

**Sprint Goal (CC Sprint 2) :** un étudiant connecté peut découvrir un événement publié par un organisateur, consulter son détail et s'y inscrire.

## État réel du projet

> **Phase de conception et de prototypage.** Le dépôt contient de la documentation (notes de sprint, diagrammes UML) et des **prototypes HTML statiques** (formulaires sans back-end). Aucune fonctionnalité n'est développée de bout en bout, aucune base de données ni API n'existe, et rien n'est déployé.

## Fonctionnalités envisagées

| Fonctionnalité | User Story | Jira | État |
|---|---|---|---|
| Consulter les événements à venir | US04 | CC-5 | Conception (prototype `events.html` prévu) |
| Rechercher un événement | US06 | CC-11 | Product Backlog |
| S'inscrire à un événement | US08a / US08b | CC-6 / CC-21 | Conception (spécification + diagramme de séquence) |
| Se connecter / créer un compte | US02 / US01 | CC-4 / CC-3 | Prototype `login.html` |
| Créer et gérer un événement (organisateur) | US12a / US13 / US14 | CC-16 / CC-17 / CC-18 | Conception (prototype `create-event.html` prévu) |

## Équipe

| Membre | Rôle Scrum |
|---|---|
| Selma | Product Owner |
| Ilhem | Scrum Master |
| Ewen | Développeur |
| Jaden | Développeur |

## Outils

- **Jira** (Product Backlog, sprints, tableau) : https://efrei-team-mh6xyhmf.atlassian.net/jira/software/projects/CC/boards/34
- **Confluence** (documentation fonctionnelle, technique, gestion Agile, guide utilisateur) : https://efrei-team-mh6xyhmf.atlassian.net/wiki/spaces/CC
- **GitHub** (ce dépôt : documentation, prototypes, branches et Pull Requests) et **GitHub Projects** (suivi Kanban du travail technique)

## Documentation et diagrammes UML

Les sources PlantUML sont dans [`docs/uml`](docs/uml). Elles sont modifiables et se rendent sur https://www.plantuml.com :

- [`cas-utilisation.puml`](docs/uml/cas-utilisation.puml) : diagramme de cas d'utilisation
- [`classes.puml`](docs/uml/classes.puml) : diagramme de classes (Etudiant, Organisateur, Evenement, Inscription)
- [`sequence-inscription.puml`](docs/uml/sequence-inscription.puml) : diagramme de séquence de l'inscription, avec un fragment `alt`

Documentation détaillée dans Confluence, page **03 — Documentation technique**. Les notes de sprint sont dans [`SPRINT_NOTES.md`](SPRINT_NOTES.md).

## Consignes de contribution

1. **Ne jamais pousser directement sur `main`.** Chaque modification passe par une branche et une Pull Request.
2. Nom de branche avec la clé Jira : `feature/CC-4-login`, `docs/CC-6-sprint-notes`…
3. Message de commit qui commence par la clé Jira : `CC-4: ajoute le formulaire de connexion`.
4. Titre de PR avec la clé Jira. La description suit le modèle : ticket Jira, objectif, changements, tests effectués, critères vérifiés.
5. Au moins **une revue par un autre membre** avant la fusion.
6. Une PR fusionnée ne signifie pas que la story est terminée : il faut vérifier les critères d'acceptation et la Definition of Done dans Jira.
7. Ne jamais publier de mot de passe, de jeton ou de secret.
