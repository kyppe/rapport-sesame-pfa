# Diagramme de Cas d'Utilisation Général — TalentSwipe

## Description
Ce fichier contient un prompt détaillé à copier-coller dans un outil d'IA (ChatGPT avec génération d'image, DALL-E, ou PlantUML) pour générer le **diagramme de cas d'utilisation général** de la plateforme TalentSwipe — une application de matching professionnel de type "Tinder for Jobs".

---

## Prompt à copier-coller

> **Génère un diagramme de cas d'utilisation UML complet, professionnel et lisible pour une application appelée "TalentSwipe".**
>
> ### Contexte du système
> Le système s'appelle **TalentSwipe**. C'est une plateforme de matching professionnel (type "Tinder for Jobs") qui met en relation des candidats et des recruteurs via un mécanisme de swipe. Le rectangle du système doit être intitulé **« Système TalentSwipe »** et englober tous les cas d'utilisation.
>
> ### Les 3 acteurs (stick figures)
> Place les acteurs à l'extérieur du rectangle du système :
>
> 1. **Candidat** — à gauche du système. Représenté par un stick figure avec le label « Candidat » en dessous.
> 2. **Recruteur (RH)** — à droite du système. Représenté par un stick figure avec le label « Recruteur (RH) » en dessous.
> 3. **Administrateur** — en bas du système, centré. Représenté par un stick figure avec le label « Administrateur » en dessous.
>
> ### Cas d'utilisation du Candidat (ellipses à gauche dans le système)
> Le Candidat est relié par des lignes pleines (associations) aux cas d'utilisation suivants :
>
> - **S'inscrire** — Création d'un compte candidat avec email, mot de passe, nom et compétences.
> - **Se connecter** — Connexion au système via email et mot de passe (JWT).
> - **Parcourir les offres (swipe)** — Le candidat fait défiler les offres d'emploi en swipant à droite (intéressé), à gauche (pas intéressé) ou vers le haut (super like).
> - **Consulter les détails d'une offre** — Affichage complet d'une offre : entreprise, rôle, salaire, localisation, remote, tags.
> - **Filtrer les offres** — Filtrage par localisation, salaire, télétravail, compétences/tags.
> - **Recevoir un match** — Notification lorsqu'un recruteur a aussi swipé à droite sur le profil du candidat.
> - **Envoyer un message** — Envoi de messages texte en temps réel dans un fil de discussion (MessageThread) après un match.
> - **Gérer son profil** — Modification des informations personnelles : compétences, avatar, vidéo pitch, URL LinkedIn, couleur de carte (card_bg_hex).
> - **Activer le mode anonyme** — Le candidat peut masquer son identité (is_anonymous = true) tout en restant visible des recruteurs.
> - **Envoyer une introduction chaleureuse (Warm Intro)** — Le candidat peut recommander un ami à un recruteur avec une note personnelle et des connexions mutuelles.
> - **Uploader une vidéo pitch** — Le candidat peut enregistrer ou téléverser une courte vidéo de présentation (video_pitch_url).
>
> ### Cas d'utilisation du Recruteur / RH (ellipses à droite dans le système)
> Le Recruteur est relié par des lignes pleines aux cas d'utilisation suivants :
>
> - **S'inscrire** — Création d'un compte recruteur (nécessite approbation par l'admin, champ is_approved).
> - **Se connecter** — Connexion via email/mot de passe.
> - **Parcourir les candidats (swipe)** — Le recruteur parcourt les profils candidats en swipant (droite/gauche/super).
> - **Publier une offre d'emploi** — Création d'une offre avec : entreprise (company), rôle (role), description, salaire (salary), localisation (location), télétravail (is_remote), tags.
> - **Consulter les métriques d'une offre** — Affichage du nombre de vues (views_count) et du taux de matching.
> - **Recevoir un match** — Notification lorsqu'un candidat a aussi swipé à droite.
> - **Envoyer un message** — Communication en temps réel avec un candidat matché.
> - **Accepter/Refuser une introduction chaleureuse** — Le recruteur peut accepter ou refuser une Warm Intro (status: accepted/rejected).
>
> ### Cas d'utilisation de l'Administrateur (ellipses en bas dans le système)
> L'Administrateur est relié par des lignes pleines aux cas d'utilisation suivants :
>
> - **Se connecter** — Connexion au tableau de bord Angular via email/mot de passe.
> - **Consulter la liste des utilisateurs** — Affichage de tous les utilisateurs (candidats et recruteurs) avec filtrage.
> - **Approuver un compte recruteur** — Validation manuelle d'un compte recruteur en attente (is_approved = true).
> - **Consulter les statistiques globales** — Visualisation des KPIs : nombre d'utilisateurs, nombre de matchs, nombre de messages, taux de conversion.
>
> ### Cas d'utilisation partagés (au centre du système)
> - **S'authentifier** — Ce cas d'utilisation est partagé par les 3 acteurs. Il est au centre du système.
>   - **S'inscrire** est relié à « S'authentifier » par une flèche pointillée annotée **«extend»** (l'inscription est une extension de l'authentification).
>   - **Se connecter** est relié à « S'authentifier » par une flèche pointillée annotée **«extend»** (la connexion est une extension de l'authentification).
> - **Recevoir des notifications** — Cas d'utilisation partagé entre Candidat et Recruteur. Types de notifications : match, message, intro, profile_view.
>
> ### Relations <<include>> et <<extend>>
> - « Parcourir les offres (swipe) » **<<include>>** « S'authentifier » — il faut être authentifié pour swiper.
> - « Parcourir les candidats (swipe) » **<<include>>** « S'authentifier » — il faut être authentifié pour swiper.
> - « Envoyer un message » **<<include>>** « Recevoir un match » — il faut avoir un match pour envoyer un message.
> - « Consulter les détails d'une offre » **<<extend>>** « Parcourir les offres (swipe) » — on peut optionnellement voir les détails pendant le swipe.
> - « Filtrer les offres » **<<extend>>** « Parcourir les offres (swipe) » — le filtrage est optionnel pendant le swipe.
> - « Uploader une vidéo pitch » **<<extend>>** « Gérer son profil » — l'upload de vidéo est une extension optionnelle de la gestion du profil.
> - « Activer le mode anonyme » **<<extend>>** « Gérer son profil » — l'activation du mode anonyme est optionnelle.
> - « Consulter les métriques d'une offre » **<<extend>>** « Publier une offre d'emploi » — la consultation des métriques est possible après publication.
>
> ### Style et mise en forme
> - Utilise la **notation UML 2.0 standard** pour les cas d'utilisation.
> - Les cas d'utilisation sont des **ellipses** avec le nom du cas au centre.
> - Les acteurs sont des **stick figures** avec leur nom en dessous.
> - Les associations sont des **lignes pleines**.
> - Les relations <<include>> sont des **flèches pointillées** allant du cas source vers le cas inclus, annotées «include».
> - Les relations <<extend>> sont des **flèches pointillées** allant du cas d'extension vers le cas de base, annotées «extend».
> - Le rectangle du système a un titre en haut : **« Système TalentSwipe »**.
> - Utilise des couleurs professionnelles : fond blanc, lignes noires, ellipses avec fond bleu clair (#E3F2FD), acteurs en noir.
> - L'image doit être **haute résolution (1920×1200 minimum)**, lisible et bien agencée sans chevauchement.
> - Tout le texte est en **français**.
> - Ajoute un titre en haut de l'image : **« Diagramme de Cas d'Utilisation Général — TalentSwipe »**.
>
> ### Résumé des comptes
> - **Candidat** : 11 cas d'utilisation directs
> - **Recruteur (RH)** : 8 cas d'utilisation directs
> - **Administrateur** : 4 cas d'utilisation directs
> - **Partagés** : 2 cas d'utilisation (S'authentifier, Recevoir des notifications)
> - **Relations <<include>>** : 3
> - **Relations <<extend>>** : 5

---

## Alternative PlantUML

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam usecase {
  BackgroundColor #E3F2FD
  BorderColor #1565C0
  FontColor #212121
}

title Diagramme de Cas d'Utilisation Général — TalentSwipe

actor "Candidat" as C
actor "Recruteur (RH)" as R
actor "Administrateur" as A

rectangle "Système TalentSwipe" {
  usecase "S'authentifier" as AUTH
  usecase "S'inscrire" as REG
  usecase "Se connecter" as LOGIN
  usecase "Parcourir les offres (swipe)" as SWIPE_OFFERS
  usecase "Consulter les détails\nd'une offre" as OFFER_DETAILS
  usecase "Filtrer les offres" as FILTER
  usecase "Recevoir un match" as MATCH_C
  usecase "Envoyer un message" as MSG_C
  usecase "Gérer son profil" as PROFILE
  usecase "Activer le mode anonyme" as ANON
  usecase "Envoyer une introduction\nchaleureuse" as WARM
  usecase "Uploader vidéo pitch" as VIDEO
  usecase "Parcourir les candidats\n(swipe)" as SWIPE_CAND
  usecase "Publier une offre\nd'emploi" as PUB_OFFER
  usecase "Consulter les métriques\nd'une offre" as METRICS
  usecase "Recevoir un match" as MATCH_R
  usecase "Envoyer un message" as MSG_R
  usecase "Accepter/Refuser\nune introduction" as ACCEPT_INTRO
  usecase "Consulter la liste\ndes utilisateurs" as LIST_USERS
  usecase "Approuver un compte\nrecruteur" as APPROVE
  usecase "Consulter les\nstatistiques globales" as STATS
  usecase "Recevoir des\nnotifications" as NOTIF
}

C --> REG
C --> LOGIN
C --> SWIPE_OFFERS
C --> OFFER_DETAILS
C --> FILTER
C --> MATCH_C
C --> MSG_C
C --> PROFILE
C --> ANON
C --> WARM
C --> VIDEO
C --> NOTIF

R --> REG
R --> LOGIN
R --> SWIPE_CAND
R --> PUB_OFFER
R --> METRICS
R --> MATCH_R
R --> MSG_R
R --> ACCEPT_INTRO
R --> NOTIF

A --> LOGIN
A --> LIST_USERS
A --> APPROVE
A --> STATS

REG .> AUTH : <<extend>>
LOGIN .> AUTH : <<extend>>
SWIPE_OFFERS ..> AUTH : <<include>>
SWIPE_CAND ..> AUTH : <<include>>
MSG_C ..> MATCH_C : <<include>>
OFFER_DETAILS .> SWIPE_OFFERS : <<extend>>
FILTER .> SWIPE_OFFERS : <<extend>>
VIDEO .> PROFILE : <<extend>>
ANON .> PROFILE : <<extend>>
METRICS .> PUB_OFFER : <<extend>>

@enduml
```
