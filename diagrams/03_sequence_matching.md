# Diagramme de Séquence — Processus de Matching — TalentSwipe

## Description
Ce fichier contient un prompt détaillé à copier-coller dans un outil d'IA pour générer le **diagramme de séquence UML** illustrant le processus complet de matching dans TalentSwipe. Ce diagramme montre le flux depuis le swipe d'un utilisateur jusqu'à la création d'un match et la notification en temps réel via WebSocket.

---

## Prompt à copier-coller

> **Génère un diagramme de séquence UML 2.0 complet, professionnel et haute résolution pour le processus de matching de l'application "TalentSwipe".**
>
> ### Contexte
> TalentSwipe est une application de matching professionnel. Lorsqu'un candidat swipe à droite sur une offre d'emploi (ou un recruteur swipe à droite sur un candidat), le système vérifie s'il existe un swipe réciproque. Si oui, un "match" est créé et les deux utilisateurs sont notifiés en temps réel via WebSocket.
>
> ---
>
> ### Participants (lignes de vie — lifelines)
> Place les participants de gauche à droite dans cet ordre exact, chacun avec une **ligne de vie verticale** en pointillés :
>
> 1. **:Candidat** — Acteur humain (stick figure) avec le label « Candidat (Utilisateur A) ». Couleur : vert (#4CAF50).
> 2. **:App Mobile Flutter** — Objet/composant avec le label « App Mobile\n(Flutter) ». Couleur : bleu clair (#42A5F5).
> 3. **:API Backend** — Objet/composant avec le label « API Backend\n(Express.js) ». Couleur : orange (#FF9800).
> 4. **:MongoDB** — Objet/composant avec le label « Base de données\n(MongoDB) ». Couleur : vert foncé (#388E3C).
> 5. **:WebSocket Server** — Objet/composant avec le label « Serveur WebSocket\n(Socket.io) ». Couleur : violet (#7B1FA2).
> 6. **:Recruteur** — Acteur humain (stick figure) avec le label « Recruteur (Utilisateur B) ». Couleur : rouge (#E53935).
>
> ---
>
> ### Flux de messages (de haut en bas, dans l'ordre chronologique)
>
> **Phase 1 — Initiation du swipe**
>
> 1. **Candidat → App Mobile Flutter** : `swipe droite sur une offre` (flèche pleine avec label)
>    - Le candidat fait glisser la carte de l'offre vers la droite, indiquant son intérêt.
>
> 2. **App Mobile Flutter → API Backend** : `POST /v1/swipe { swiper_id, target_id, target_type: "job", direction: "right" }` (flèche pleine synchrone)
>    - L'application envoie une requête HTTP POST au backend avec les données du swipe.
>
> **Phase 2 — Traitement côté serveur**
>
> 3. **API Backend → API Backend** : `vérifier le rate limit (max 100 swipes/jour)` (flèche réflexive / auto-message)
>    - Le serveur vérifie que l'utilisateur n'a pas dépassé la limite quotidienne de swipes.
>
> 4. **API Backend → MongoDB** : `db.swipes.insertOne({ swiper_id, target_id, target_type, direction })` (flèche pleine)
>    - Enregistrement du swipe dans la collection "swipes" de MongoDB.
>
> 5. **MongoDB → API Backend** : `swipe enregistré (acknowledgment)` (flèche pointillée retour)
>
> 6. **API Backend → MongoDB** : `db.swipes.findOne({ swiper_id: target_recruiter_id, target_id: candidate_id, direction: "right" })` (flèche pleine)
>    - Recherche d'un swipe réciproque : est-ce que le recruteur propriétaire de l'offre a déjà swipé à droite sur ce candidat ?
>
> 7. **MongoDB → API Backend** : `résultat de la recherche réciproque` (flèche pointillée retour)
>
> **Phase 3 — Fragment ALT (alternative) : Match trouvé ou pas**
>
> Dessine un **cadre alt** (fragment combiné de type "alt") avec deux compartiments :
>
> ---
>
> **Compartiment [match trouvé — swipe réciproque existe]** (étiquette verte)
>
> 8. **API Backend → MongoDB** : `db.matches.insertOne({ candidate_id, recruiter_id, job_id, ai_score })` (flèche pleine)
>    - Création du match dans la collection "matches".
>
> 9. **MongoDB → API Backend** : `match créé avec _id` (flèche pointillée retour)
>
> 10. **API Backend → MongoDB** : `db.messageThreads.insertOne({ match_id, participants: [candidate_id, recruiter_id] })` (flèche pleine)
>     - Création automatique d'un fil de discussion pour permettre la conversation.
>
> 11. **MongoDB → API Backend** : `thread créé` (flèche pointillée retour)
>
> 12. **API Backend → MongoDB** : `db.notifications.insertMany([notif_candidat, notif_recruteur])` (flèche pleine)
>     - Création de deux notifications (type: "match") pour les deux utilisateurs.
>
> 13. **MongoDB → API Backend** : `notifications créées` (flèche pointillée retour)
>
> 14. **API Backend → WebSocket Server** : `émettre événement "new_match" { match_id, candidate_id, recruiter_id, job }` (flèche pleine)
>     - Le backend demande au serveur WebSocket de diffuser l'événement de match.
>
> 15. **WebSocket Server → App Mobile Flutter** : `ws://event "new_match" → Candidat` (flèche pleine, couleur violet)
>     - Le serveur WebSocket envoie l'événement en temps réel à l'app du candidat.
>
> 16. **WebSocket Server → Recruteur** : `ws://event "new_match" → Recruteur` (flèche pleine, couleur violet)
>     - Le serveur WebSocket envoie l'événement en temps réel au recruteur (via son app ou dashboard Angular).
>
> 17. **API Backend → App Mobile Flutter** : `HTTP 200 { matched: true, match_id, thread_id }` (flèche pointillée retour)
>     - Réponse HTTP positive indiquant qu'un match a été trouvé.
>
> 18. **App Mobile Flutter → Candidat** : `Afficher écran de célébration 🎉 "It's a Match!"` (flèche pleine)
>     - L'application affiche une animation de célébration au candidat.
>
> ---
>
> **Compartiment [pas de match — aucun swipe réciproque]** (étiquette grise)
>
> 19. **API Backend → App Mobile Flutter** : `HTTP 200 { matched: false }` (flèche pointillée retour)
>     - Réponse HTTP indiquant qu'il n'y a pas encore de match.
>
> 20. **App Mobile Flutter → Candidat** : `Afficher l'offre suivante (carte suivante)` (flèche pleine)
>     - L'application passe à la carte suivante sans interruption.
>
> ---
>
> ### Notes et annotations UML
>
> - Ajoute une **note** attachée au message 3 (rate limit) : « Limite : 100 swipes gratuits par jour. Les utilisateurs premium avec talentswipe_credits peuvent dépasser cette limite. »
> - Ajoute une **note** attachée au message 8 (création du match) : « Le ai_score est calculé automatiquement en comparant les skills du candidat avec les tags de l'offre. Score de 0 à 100. »
> - Ajoute une **note** attachée aux messages 15-16 (WebSocket) : « La connexion WebSocket est maintenue via Socket.io. Les événements sont émis sur le canal spécifique de chaque utilisateur (room = user_id). »
>
> ### Barres d'activation
> - Dessine des **barres d'activation** (rectangles étroits sur les lignes de vie) pour montrer quand chaque participant est actif :
>   - L'API Backend a une barre d'activation longue couvrant les étapes 2 à 18.
>   - MongoDB a des barres d'activation courtes pour chaque opération de lecture/écriture.
>   - Le WebSocket Server a une barre d'activation pour les étapes 14 à 16.
>
> ### Style et mise en forme
> - Utilise la **notation UML 2.0** standard pour les diagrammes de séquence.
> - Les **messages synchrones** sont des flèches pleines avec pointe pleine (→).
> - Les **messages de retour** sont des flèches pointillées avec pointe ouverte (⇢).
> - Le **fragment alt** est un rectangle avec l'étiquette « alt » en haut à gauche, et une ligne horizontale pointillée séparant les deux compartiments.
> - L'image doit être **haute résolution (2000×1600 minimum)**, lisible et bien agencée.
> - Tout le texte est en **français**.
> - Ajoute un titre en haut : **« Diagramme de Séquence — Processus de Matching — TalentSwipe »**.

---

## Alternative PlantUML

```plantuml
@startuml
title Diagramme de Séquence — Processus de Matching — TalentSwipe

skinparam sequenceArrowThickness 2
skinparam sequenceParticipantBorderColor #424242
skinparam sequenceLifeLineBorderColor #9E9E9E

actor "Candidat\n(Utilisateur A)" as C #4CAF50
participant "App Mobile\n(Flutter)" as APP #42A5F5
participant "API Backend\n(Express.js)" as API #FF9800
database "Base de données\n(MongoDB)" as DB #388E3C
participant "Serveur WebSocket\n(Socket.io)" as WS #7B1FA2
actor "Recruteur\n(Utilisateur B)" as R #E53935

== Phase 1 — Initiation du swipe ==

C -> APP : swipe droite sur une offre
activate APP
APP -> API : POST /v1/swipe\n{ swiper_id, target_id,\ntarget_type: "job",\ndirection: "right" }
activate API

== Phase 2 — Traitement côté serveur ==

API -> API : vérifier le rate limit\n(max 100 swipes/jour)
note right of API
  Limite : 100 swipes gratuits/jour.
  Les utilisateurs premium avec 
  talentswipe_credits peuvent 
  dépasser cette limite.
end note

API -> DB : db.swipes.insertOne(\n{ swiper_id, target_id,\ntarget_type, direction })
activate DB
DB --> API : swipe enregistré ✓
deactivate DB

API -> DB : db.swipes.findOne(\n{ swiper_id: recruiter_id,\ntarget_id: candidate_id,\ndirection: "right" })
activate DB
DB --> API : résultat recherche réciproque
deactivate DB

== Phase 3 — Vérification du match ==

alt Match trouvé (swipe réciproque existe)

  API -> DB : db.matches.insertOne(\n{ candidate_id, recruiter_id,\njob_id, ai_score })
  activate DB
  note right of DB
    Le ai_score est calculé 
    automatiquement en comparant 
    les skills du candidat avec 
    les tags de l'offre (0-100).
  end note
  DB --> API : match créé avec _id
  deactivate DB

  API -> DB : db.messageThreads.insertOne(\n{ match_id, participants:\n[candidate_id, recruiter_id] })
  activate DB
  DB --> API : thread créé ✓
  deactivate DB

  API -> DB : db.notifications.insertMany(\n[notif_candidat, notif_recruteur])
  activate DB
  DB --> API : notifications créées ✓
  deactivate DB

  API -> WS : émettre "new_match"\n{ match_id, candidate_id,\nrecruiter_id, job }
  activate WS
  note right of WS
    Connexion WebSocket maintenue 
    via Socket.io. Événements émis 
    sur le canal de chaque 
    utilisateur (room = user_id).
  end note
  WS -> APP : ws:// event "new_match"\n→ Candidat
  WS -> R : ws:// event "new_match"\n→ Recruteur
  deactivate WS

  API --> APP : HTTP 200\n{ matched: true,\nmatch_id, thread_id }
  APP -> C : Afficher écran de\ncélébration 🎉\n"It's a Match!"

else Pas de match (aucun swipe réciproque)

  API --> APP : HTTP 200\n{ matched: false }
  APP -> C : Afficher l'offre suivante\n(carte suivante)

end

deactivate API
deactivate APP

@enduml
```
