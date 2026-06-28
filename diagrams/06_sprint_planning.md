# Diagramme de Planification des Sprints — TalentSwipe

## Description
Ce fichier contient un prompt détaillé à copier-coller dans un outil d'IA pour générer le **diagramme de planification des sprints** (Gantt / Timeline) de la plateforme TalentSwipe. Ce diagramme illustre la répartition du travail sur 3 sprints de 4 semaines chacun, avec les phases de conception, développement et tests pour chaque sprint, ainsi que les user stories associées.

---

## Prompt à copier-coller

> **Génère un diagramme de Gantt / diagramme de planification des sprints professionnel et haute résolution pour le projet "TalentSwipe".**
>
> ### Contexte du projet
> TalentSwipe est un projet de fin d'année (PFA) réalisé par une équipe de 4 étudiants à SESAME (année 2024/2025). Le projet utilise la **méthodologie Agile Scrum** avec 3 sprints de 4 semaines chacun. Chaque sprint est divisé en 3 phases : Conception (1 semaine), Développement (2 semaines) et Tests (1 semaine). L'équipe est composée de : Ghaith Ben Tanfous, Jamila Jemma, Amine Mzoughi, Eya Adouani.
>
> ---
>
> ### Format du diagramme
>
> Le diagramme doit être un **diagramme de Gantt horizontal** avec :
> - L'**axe horizontal** (X) représente le **temps** en semaines (Semaine 1 à Semaine 12).
> - L'**axe vertical** (Y) représente les **sprints et leurs phases**.
> - Chaque sprint est un **groupe** contenant ses phases et user stories.
> - Les barres horizontales représentent la **durée** de chaque activité.
> - Utilise des **couleurs distinctes** pour chaque sprint et chaque phase.
>
> ---
>
> ### SPRINT 1 — Authentification, Profils et Onboarding (Semaines 1-4)
>
> **Titre du groupe** : « Sprint 1 — Authentification, Profils et Onboarding »
> **Couleur du sprint** : Bleu (#1976D2 pour les barres, #E3F2FD pour le fond)
> **Durée** : Semaine 1 à Semaine 4 (4 semaines)
>
> **Phases :**
>
> 1. **Conception** (Semaine 1 — couleur bleu foncé #1565C0)
>    - Barre horizontale couvrant la Semaine 1
>    - Label : « Conception : modélisation UML, maquettes UI/UX, architecture technique »
>
> 2. **Développement** (Semaines 2-3 — couleur bleu moyen #1976D2)
>    - Barre horizontale couvrant les Semaines 2 et 3
>    - Label : « Développement des fonctionnalités Sprint 1 »
>
> 3. **Tests** (Semaine 4 — couleur bleu clair #42A5F5)
>    - Barre horizontale couvrant la Semaine 4
>    - Label : « Tests unitaires, tests d'intégration, corrections de bugs »
>
> **User Stories du Sprint 1** (sous-barres détaillées sous les phases) :
>
> | ID | User Story | Description | Priorité |
> |----|-----------|-------------|----------|
> | US-01 | Inscription Candidat | En tant que candidat, je veux créer un compte avec email, mot de passe, nom et compétences | Haute |
> | US-02 | Inscription Recruteur | En tant que recruteur, je veux créer un compte entreprise (soumis à approbation admin) | Haute |
> | US-03 | Connexion (Login) | En tant qu'utilisateur, je veux me connecter avec email/mot de passe et recevoir un JWT | Haute |
> | US-10 | Gestion du profil | En tant qu'utilisateur, je veux modifier mon profil (avatar, compétences, LinkedIn, couleur de carte) | Moyenne |
> | US-12 | Mode anonyme | En tant que candidat, je veux activer/désactiver le mode anonyme pour masquer mon identité | Moyenne |
> | US-13 | Vidéo pitch | En tant que candidat, je veux uploader une vidéo de présentation sur mon profil | Basse |
>
> Dessine chaque user story comme une **petite barre** sous la barre de développement, avec son ID (US-XX) et son titre abrégé. Les user stories haute priorité sont en bleu foncé, moyenne en bleu moyen, basse en bleu clair.
>
> **Livrable Sprint 1** : Marqueur en forme de losange (◆) à la fin de la Semaine 4, label : « ✅ Livrable S1 : Authentification + Profils fonctionnels »
>
> ---
>
> ### SPRINT 2 — Core Matching, Swipe et Score IA (Semaines 5-8)
>
> **Titre du groupe** : « Sprint 2 — Core Matching, Swipe et Score IA »
> **Couleur du sprint** : Orange (#F57C00 pour les barres, #FFF3E0 pour le fond)
> **Durée** : Semaine 5 à Semaine 8 (4 semaines)
>
> **Phases :**
>
> 1. **Conception** (Semaine 5 — couleur orange foncé #E65100)
>    - Barre horizontale couvrant la Semaine 5
>    - Label : « Conception : algorithme de matching, score IA, flux de swipe »
>
> 2. **Développement** (Semaines 6-7 — couleur orange moyen #F57C00)
>    - Barre horizontale couvrant les Semaines 6 et 7
>    - Label : « Développement des fonctionnalités Sprint 2 »
>
> 3. **Tests** (Semaine 8 — couleur orange clair #FFA726)
>    - Barre horizontale couvrant la Semaine 8
>    - Label : « Tests du matching, validation du score IA, tests de performance »
>
> **User Stories du Sprint 2** :
>
> | ID | User Story | Description | Priorité |
> |----|-----------|-------------|----------|
> | US-04 | Parcourir les offres (swipe) | En tant que candidat, je veux parcourir les offres en swipant (droite/gauche/super) | Haute |
> | US-05 | Parcourir les candidats (swipe) | En tant que recruteur, je veux parcourir les profils candidats en swipant | Haute |
> | US-06 | Système de matching | En tant qu'utilisateur, je veux être notifié quand un match réciproque est détecté | Haute |
> | US-07 | Publier une offre d'emploi | En tant que recruteur, je veux créer et publier une offre avec tous les détails | Haute |
> | US-11 | Score IA de compatibilité | En tant que système, je calcule un score IA (0-100) basé sur les compétences vs tags | Moyenne |
> | US-14 | Introduction chaleureuse (Warm Intro) | En tant que candidat, je veux recommander un ami à un recruteur avec une note personnelle | Moyenne |
>
> **Livrable Sprint 2** : Marqueur losange (◆) à la fin de la Semaine 8, label : « ✅ Livrable S2 : Swipe + Matching + Score IA fonctionnels »
>
> ---
>
> ### SPRINT 3 — Messagerie, Dashboard et Notifications (Semaines 9-12)
>
> **Titre du groupe** : « Sprint 3 — Messagerie, Dashboard et Notifications »
> **Couleur du sprint** : Vert (#388E3C pour les barres, #E8F5E9 pour le fond)
> **Durée** : Semaine 9 à Semaine 12 (4 semaines)
>
> **Phases :**
>
> 1. **Conception** (Semaine 9 — couleur vert foncé #2E7D32)
>    - Barre horizontale couvrant la Semaine 9
>    - Label : « Conception : architecture WebSocket, design du dashboard Angular »
>
> 2. **Développement** (Semaines 10-11 — couleur vert moyen #388E3C)
>    - Barre horizontale couvrant les Semaines 10 et 11
>    - Label : « Développement de la messagerie temps réel et du dashboard admin »
>
> 3. **Tests** (Semaine 12 — couleur vert clair #66BB6A)
>    - Barre horizontale couvrant la Semaine 12
>    - Label : « Tests end-to-end, tests de charge WebSocket, recette finale »
>
> **User Stories du Sprint 3** :
>
> | ID | User Story | Description | Priorité |
> |----|-----------|-------------|----------|
> | US-08 | Messagerie temps réel | En tant qu'utilisateur matché, je veux envoyer et recevoir des messages en temps réel via WebSocket | Haute |
> | US-09 | Notifications | En tant qu'utilisateur, je veux recevoir des notifications (match, message, intro, profile_view) | Haute |
> | US-15 | Dashboard administrateur | En tant qu'administrateur, je veux un tableau de bord Angular pour gérer les utilisateurs, approuver les recruteurs et voir les statistiques | Haute |
>
> **Livrable Sprint 3** : Marqueur losange (◆) à la fin de la Semaine 12, label : « ✅ Livrable S3 : Messagerie + Dashboard + Application complète »
>
> ---
>
> ### Éléments transversaux (barres en bas du diagramme)
>
> Ajoute les activités transversales suivantes qui s'étendent sur toute la durée du projet :
>
> 1. **Intégration Continue** (Semaines 1-12) — barre gris clair (#BDBDBD), fine
>    - Label : « CI/CD — Tests automatisés et déploiement continu »
>
> 2. **Rédaction du rapport PFA** (Semaines 1-12) — barre gris moyen (#9E9E9E), fine
>    - Label : « Rédaction du rapport de PFA (LaTeX) »
>
> 3. **Réunions Scrum** — marqueurs petits losanges (◆) tous les vendredis
>    - Label : « Sprint Review + Rétrospective (chaque fin de sprint) »
>
> ---
>
> ### Jalons (Milestones) — Marqueurs en losange
>
> | Jalon | Semaine | Description |
> |-------|---------|-------------|
> | M1 | Fin Semaine 4 | Sprint 1 livré — Auth + Profils ✅ |
> | M2 | Fin Semaine 8 | Sprint 2 livré — Matching + Swipe + IA ✅ |
> | M3 | Fin Semaine 12 | Sprint 3 livré — App complète ✅ |
> | M4 | Semaine 13 | Soutenance PFA 🎓 |
>
> ---
>
> ### Style et mise en forme
> - Le diagramme doit être un **diagramme de Gantt horizontal** professionnel.
> - Les barres doivent être **arrondies** et de **hauteur uniforme**.
> - Chaque sprint a une **couleur dominante distincte** (bleu, orange, vert).
> - Les phases (Conception, Développement, Tests) ont des **nuances** de la couleur du sprint (foncé, moyen, clair).
> - Les **jalons** sont des **losanges noirs** (◆) avec un label à côté.
> - L'axe X montre les **numéros de semaine** (S1 à S13) en haut.
> - L'axe Y est organisé par sprint, chaque sprint étant un groupe visuellement distinct.
> - Ajoute une **légende** en bas :
>   - Bleu = Sprint 1 (Auth & Profils)
>   - Orange = Sprint 2 (Matching & Swipe)
>   - Vert = Sprint 3 (Messagerie & Dashboard)
>   - Gris = Activités transversales
>   - ◆ = Jalon / Livrable
> - L'image doit être **haute résolution (2200×1200 minimum)**, lisible et bien agencée.
> - Tout le texte est en **français**.
> - Titre en haut : **« Diagramme de Planification des Sprints — TalentSwipe »**.
> - Sous-titre : **« Méthodologie Agile Scrum — 3 Sprints × 4 Semaines — 12 Semaines de développement »**.
> - En bas à gauche : **« Équipe : Ghaith Ben Tanfous, Jamila Jemma, Amine Mzoughi, Eya Adouani »**.
> - En bas à droite : **« Projet PFA — SESAME — 2024/2025 »**.

---

## Alternative PlantUML (Gantt)

```plantuml
@startgantt
title Diagramme de Planification des Sprints — TalentSwipe
header Méthodologie Agile Scrum — 3 Sprints × 4 Semaines

printscale weekly
project starts 2025-02-03

-- Sprint 1 : Authentification, Profils et Onboarding --
[Conception S1] as [CS1] lasts 1 weeks
[CS1] is colored in #1565C0
[Développement S1] as [DS1] lasts 2 weeks
[DS1] starts at [CS1]'s end
[DS1] is colored in #1976D2
[US-01 Inscription Candidat] lasts 1 weeks
[US-01 Inscription Candidat] starts at [CS1]'s end
[US-01 Inscription Candidat] is colored in #1976D2
[US-02 Inscription Recruteur] lasts 1 weeks
[US-02 Inscription Recruteur] starts at [CS1]'s end
[US-02 Inscription Recruteur] is colored in #1976D2
[US-03 Login JWT] lasts 1 weeks
[US-03 Login JWT] starts at [CS1]'s end
[US-03 Login JWT] is colored in #1976D2
[US-10 Gestion profil] lasts 2 weeks
[US-10 Gestion profil] starts at [CS1]'s end
[US-10 Gestion profil] is colored in #42A5F5
[US-12 Mode anonyme] lasts 1 weeks
[US-12 Mode anonyme] starts at [DS1]'s end
[US-12 Mode anonyme] is colored in #42A5F5
[US-13 Vidéo pitch] lasts 1 weeks
[US-13 Vidéo pitch] starts at [DS1]'s end
[US-13 Vidéo pitch] is colored in #90CAF9
[Tests S1] as [TS1] lasts 1 weeks
[TS1] starts at [DS1]'s end
[TS1] is colored in #42A5F5
[Livrable S1] happens at [TS1]'s end

-- Sprint 2 : Core Matching, Swipe et Score IA --
[Conception S2] as [CS2] lasts 1 weeks
[CS2] starts at [TS1]'s end
[CS2] is colored in #E65100
[Développement S2] as [DS2] lasts 2 weeks
[DS2] starts at [CS2]'s end
[DS2] is colored in #F57C00
[US-04 Swipe offres] lasts 2 weeks
[US-04 Swipe offres] starts at [CS2]'s end
[US-04 Swipe offres] is colored in #F57C00
[US-05 Swipe candidats] lasts 2 weeks
[US-05 Swipe candidats] starts at [CS2]'s end
[US-05 Swipe candidats] is colored in #F57C00
[US-06 Matching] lasts 2 weeks
[US-06 Matching] starts at [CS2]'s end
[US-06 Matching] is colored in #F57C00
[US-07 Publier offre] lasts 1 weeks
[US-07 Publier offre] starts at [CS2]'s end
[US-07 Publier offre] is colored in #F57C00
[US-11 Score IA] lasts 2 weeks
[US-11 Score IA] starts at [CS2]'s end
[US-11 Score IA] is colored in #FFA726
[US-14 Warm Intro] lasts 1 weeks
[US-14 Warm Intro] starts at [DS2]'s end
[US-14 Warm Intro] is colored in #FFA726
[Tests S2] as [TS2] lasts 1 weeks
[TS2] starts at [DS2]'s end
[TS2] is colored in #FFA726
[Livrable S2] happens at [TS2]'s end

-- Sprint 3 : Messagerie, Dashboard et Notifications --
[Conception S3] as [CS3] lasts 1 weeks
[CS3] starts at [TS2]'s end
[CS3] is colored in #2E7D32
[Développement S3] as [DS3] lasts 2 weeks
[DS3] starts at [CS3]'s end
[DS3] is colored in #388E3C
[US-08 Messagerie temps réel] lasts 2 weeks
[US-08 Messagerie temps réel] starts at [CS3]'s end
[US-08 Messagerie temps réel] is colored in #388E3C
[US-09 Notifications] lasts 2 weeks
[US-09 Notifications] starts at [CS3]'s end
[US-09 Notifications] is colored in #388E3C
[US-15 Dashboard admin] lasts 2 weeks
[US-15 Dashboard admin] starts at [CS3]'s end
[US-15 Dashboard admin] is colored in #388E3C
[Tests S3] as [TS3] lasts 1 weeks
[TS3] starts at [DS3]'s end
[TS3] is colored in #66BB6A
[Livrable S3] happens at [TS3]'s end

-- Activités transversales --
[Rédaction rapport PFA] lasts 12 weeks
[Rédaction rapport PFA] is colored in #9E9E9E

[Soutenance PFA 🎓] happens at [TS3]'s end

@endgantt
```
