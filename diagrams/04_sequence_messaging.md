# Diagramme de Séquence — Messagerie Temps Réel — TalentSwipe

## Description
Ce fichier contient un prompt détaillé à copier-coller dans un outil d'IA pour générer le **diagramme de séquence UML** illustrant le processus complet de messagerie en temps réel dans TalentSwipe. Ce diagramme montre l'établissement de la connexion WebSocket, l'envoi d'un message, la réception en temps réel, et le marquage comme lu.

---

## Prompt à copier-coller

> **Génère un diagramme de séquence UML 2.0 complet, professionnel et haute résolution pour le processus de messagerie en temps réel de l'application "TalentSwipe".**
>
> ### Contexte
> TalentSwipe utilise un système de messagerie en temps réel basé sur WebSocket (Socket.io). Après un match entre un candidat et un recruteur, un fil de discussion (MessageThread) est automatiquement créé. Les deux utilisateurs peuvent alors s'échanger des messages qui sont transmis instantanément via WebSocket et persistés dans MongoDB.
>
> ---
>
> ### Participants (lignes de vie — lifelines)
> Place les participants de gauche à droite dans cet ordre exact :
>
> 1. **:Utilisateur A** — Acteur humain (stick figure) avec le label « Utilisateur A\n(Candidat) ». Couleur : vert (#4CAF50).
> 2. **:App Mobile A** — Objet avec le label « App Mobile A\n(Flutter) ». Couleur : bleu clair (#42A5F5).
> 3. **:API Backend** — Objet avec le label « API Backend\n(Express.js) ». Couleur : orange (#FF9800).
> 4. **:MongoDB** — Base de données avec le label « Base de données\n(MongoDB) ». Couleur : vert foncé (#388E3C).
> 5. **:WebSocket Server** — Objet avec le label « Serveur WebSocket\n(Socket.io) ». Couleur : violet (#7B1FA2).
> 6. **:App Mobile B** — Objet avec le label « App Mobile B\n(Flutter) ». Couleur : bleu clair (#42A5F5).
> 7. **:Utilisateur B** — Acteur humain (stick figure) avec le label « Utilisateur B\n(Recruteur) ». Couleur : rouge (#E53935).
>
> ---
>
> ### Flux de messages (de haut en bas, dans l'ordre chronologique)
>
> **Phase 0 — Établissement de la connexion WebSocket (préalable)**
>
> Dessine un **cadre "ref"** (fragment de référence) intitulé « Établissement connexion WebSocket » :
>
> 1. **App Mobile A → WebSocket Server** : `ws://connect { token: JWT_A, user_id: A }` (flèche pleine)
>    - L'application A établit une connexion WebSocket persistante avec le serveur en envoyant le token JWT pour authentification.
>
> 2. **WebSocket Server → WebSocket Server** : `valider JWT_A et rejoindre room(user_id_A)` (flèche réflexive)
>    - Le serveur vérifie le token et place l'utilisateur A dans sa room personnelle.
>
> 3. **WebSocket Server → App Mobile A** : `ws://connected { status: "ok" }` (flèche pointillée retour)
>    - Confirmation de connexion.
>
> 4. **App Mobile B → WebSocket Server** : `ws://connect { token: JWT_B, user_id: B }` (flèche pleine)
>    - L'application B établit sa connexion WebSocket.
>
> 5. **WebSocket Server → WebSocket Server** : `valider JWT_B et rejoindre room(user_id_B)` (flèche réflexive)
>
> 6. **WebSocket Server → App Mobile B** : `ws://connected { status: "ok" }` (flèche pointillée retour)
>
> ---
>
> **Phase 1 — Envoi d'un message par l'Utilisateur A**
>
> 7. **Utilisateur A → App Mobile A** : `rédiger et envoyer un message : "Bonjour, votre offre m'intéresse beaucoup !"` (flèche pleine)
>    - L'utilisateur tape son message dans le champ de saisie et appuie sur envoyer.
>
> 8. **App Mobile A → API Backend** : `POST /v1/messages/:threadId { sender_id: A, content: "Bonjour, votre offre m'intéresse beaucoup !" }` (flèche pleine synchrone)
>    - L'application envoie le message au backend via HTTP POST. Le threadId est dans l'URL.
>
> **Phase 2 — Traitement côté serveur**
>
> 9. **API Backend → API Backend** : `valider l'authentification JWT et vérifier que sender_id est participant du thread` (flèche réflexive)
>    - Le backend vérifie que l'utilisateur A est bien un participant autorisé de ce fil de discussion.
>
> 10. **API Backend → MongoDB** : `db.messages.insertOne({ thread_id, sender_id: A, content: "...", is_read: false, created_at: now() })` (flèche pleine)
>     - Persistance du message dans la collection "messages".
>
> 11. **MongoDB → API Backend** : `message enregistré avec _id` (flèche pointillée retour)
>
> 12. **API Backend → MongoDB** : `db.messageThreads.updateOne({ _id: threadId }, { $set: { last_message: "Bonjour, votre offre...", last_message_at: now() }, $inc: { unread_count: 1 } })` (flèche pleine)
>     - Mise à jour du fil de discussion : dernier message, horodatage, et incrémentation du compteur de messages non lus.
>
> 13. **MongoDB → API Backend** : `thread mis à jour ✓` (flèche pointillée retour)
>
> 14. **API Backend → MongoDB** : `db.notifications.insertOne({ user_id: B, type: "message", title: "Nouveau message", body: "Utilisateur A : Bonjour, votre offre...", is_read: false })` (flèche pleine)
>     - Création d'une notification de type "message" pour l'utilisateur B.
>
> 15. **MongoDB → API Backend** : `notification créée ✓` (flèche pointillée retour)
>
> **Phase 3 — Diffusion en temps réel via WebSocket**
>
> 16. **API Backend → WebSocket Server** : `émettre événement "new_message" vers room(user_id_B) : { message_id, thread_id, sender_id: A, sender_name: "Ghaith", content: "Bonjour, votre offre...", created_at }` (flèche pleine)
>     - Le backend transmet le message au serveur WebSocket pour diffusion en temps réel.
>
> 17. **WebSocket Server → App Mobile B** : `ws://event "new_message" { message_id, thread_id, sender_name: "Ghaith", content: "Bonjour, votre offre m'intéresse beaucoup !", created_at }` (flèche pleine, couleur violet)
>     - Le serveur WebSocket pousse instantanément le message vers l'application B via la connexion WebSocket ouverte.
>
> 18. **App Mobile B → Utilisateur B** : `Afficher notification push + mettre à jour la liste des conversations + afficher le message dans le fil de discussion` (flèche pleine)
>     - L'application affiche le message reçu en temps réel (sans refresh), met à jour le badge de notification et la liste des conversations.
>
> 19. **API Backend → App Mobile A** : `HTTP 200 { message_id, status: "sent", created_at }` (flèche pointillée retour)
>     - Confirmation de l'envoi au client A.
>
> 20. **App Mobile A → Utilisateur A** : `Afficher ✓ (message envoyé) sous le message` (flèche pleine)
>     - L'application affiche un indicateur de confirmation d'envoi.
>
> **Phase 4 — Marquage comme lu (accusé de lecture)**
>
> Dessine un **cadre "opt"** (fragment optionnel) intitulé « L'utilisateur B ouvre la conversation » :
>
> 21. **Utilisateur B → App Mobile B** : `ouvrir la conversation avec Utilisateur A` (flèche pleine)
>
> 22. **App Mobile B → API Backend** : `PATCH /v1/messages/:threadId/read { user_id: B }` (flèche pleine)
>     - L'application B envoie une requête pour marquer tous les messages du fil comme lus.
>
> 23. **API Backend → MongoDB** : `db.messages.updateMany({ thread_id, sender_id: A, is_read: false }, { $set: { is_read: true } })` (flèche pleine)
>     - Mise à jour de tous les messages non lus de l'utilisateur A dans ce fil.
>
> 24. **MongoDB → API Backend** : `messages marqués comme lus ✓` (flèche pointillée retour)
>
> 25. **API Backend → MongoDB** : `db.messageThreads.updateOne({ _id: threadId }, { $set: { unread_count: 0 } })` (flèche pleine)
>     - Remise à zéro du compteur de messages non lus.
>
> 26. **API Backend → WebSocket Server** : `émettre événement "messages_read" vers room(user_id_A) : { thread_id, read_by: B }` (flèche pleine)
>
> 27. **WebSocket Server → App Mobile A** : `ws://event "messages_read" { thread_id, read_by: B }` (flèche pleine, couleur violet)
>     - Notification en temps réel à l'utilisateur A que ses messages ont été lus.
>
> 28. **App Mobile A → Utilisateur A** : `Afficher ✓✓ (message lu) sous les messages` (flèche pleine)
>     - L'application met à jour l'indicateur de double-coche (lu) sous les messages.
>
> 29. **API Backend → App Mobile B** : `HTTP 200 { status: "read" }` (flèche pointillée retour)
>
> ---
>
> ### Notes et annotations UML
>
> - Ajoute une **note** au-dessus du cadre "ref" : « Les connexions WebSocket sont établies au lancement de l'application et maintenues en arrière-plan. Reconnexion automatique en cas de déconnexion. »
> - Ajoute une **note** attachée au message 8 : « L'API utilise le middleware d'authentification JWT. Le token est envoyé dans le header Authorization: Bearer <token>. »
> - Ajoute une **note** attachée au message 17 : « Latence typique WebSocket : < 50ms. Les messages apparaissent quasi instantanément sur l'appareil du destinataire. »
> - Ajoute une **note** attachée aux messages 27-28 : « Les accusés de lecture (double coche) fonctionnent comme dans WhatsApp : ✓ = envoyé, ✓✓ = lu. »
>
> ### Style et mise en forme
> - Utilise la **notation UML 2.0** standard pour les diagrammes de séquence.
> - Les **messages synchrones** : flèches pleines avec pointe pleine (→).
> - Les **messages de retour** : flèches pointillées avec pointe ouverte (⇢).
> - Les **messages WebSocket** : utiliser une couleur violet (#7B1FA2) pour distinguer des HTTP.
> - Les **fragments combinés** : cadres rectangulaires avec étiquettes (ref, alt, opt) en haut à gauche.
> - **Barres d'activation** sur chaque ligne de vie pour montrer les périodes d'activité.
> - L'image doit être **haute résolution (2200×1800 minimum)**, lisible et sans chevauchement.
> - Tout le texte est en **français**.
> - Ajoute un titre en haut : **« Diagramme de Séquence — Messagerie Temps Réel — TalentSwipe »**.

---

## Alternative PlantUML

```plantuml
@startuml
title Diagramme de Séquence — Messagerie Temps Réel — TalentSwipe

skinparam sequenceArrowThickness 2
skinparam sequenceParticipantBorderColor #424242

actor "Utilisateur A\n(Candidat)" as UA #4CAF50
participant "App Mobile A\n(Flutter)" as APPA #42A5F5
participant "API Backend\n(Express.js)" as API #FF9800
database "MongoDB" as DB #388E3C
participant "Serveur WebSocket\n(Socket.io)" as WS #7B1FA2
participant "App Mobile B\n(Flutter)" as APPB #42A5F5
actor "Utilisateur B\n(Recruteur)" as UB #E53935

== Phase 0 — Établissement connexion WebSocket ==

note over WS
  Les connexions WebSocket sont 
  établies au lancement de l'app 
  et maintenues en arrière-plan.
end note

APPA -> WS : ws://connect\n{ token: JWT_A, user_id: A }
activate WS
WS -> WS : valider JWT_A\nrejoindre room(user_id_A)
WS --> APPA : ws://connected { status: "ok" }

APPB -> WS : ws://connect\n{ token: JWT_B, user_id: B }
WS -> WS : valider JWT_B\nrejoindre room(user_id_B)
WS --> APPB : ws://connected { status: "ok" }
deactivate WS

== Phase 1 — Envoi d'un message ==

UA -> APPA : rédiger et envoyer :\n"Bonjour, votre offre\nm'intéresse beaucoup !"
activate APPA

APPA -> API : POST /v1/messages/:threadId\n{ sender_id: A, content: "..." }
activate API

note right of API
  Middleware JWT vérifie le token 
  dans Authorization: Bearer <token>
end note

API -> API : valider JWT +\nvérifier participant du thread

== Phase 2 — Persistance ==

API -> DB : db.messages.insertOne(\n{ thread_id, sender_id: A,\ncontent: "...", is_read: false })
activate DB
DB --> API : message enregistré avec _id
deactivate DB

API -> DB : db.messageThreads.updateOne(\n{ last_message: "...",\nlast_message_at: now(),\nunread_count: +1 })
activate DB
DB --> API : thread mis à jour ✓
deactivate DB

API -> DB : db.notifications.insertOne(\n{ user_id: B, type: "message",\ntitle: "Nouveau message" })
activate DB
DB --> API : notification créée ✓
deactivate DB

== Phase 3 — Diffusion temps réel ==

API -> WS : émettre "new_message"\nvers room(user_id_B)
activate WS

note right of WS
  Latence WebSocket : < 50ms
  Messages quasi instantanés
end note

WS -> APPB : ws:// "new_message"\n{ sender: "Ghaith",\ncontent: "Bonjour..." }
deactivate WS

APPB -> UB : Afficher notification +\nmessage dans le fil

API --> APPA : HTTP 200\n{ message_id, status: "sent" }
APPA -> UA : Afficher ✓ (envoyé)
deactivate API
deactivate APPA

== Phase 4 — Accusé de lecture ==

opt L'utilisateur B ouvre la conversation

  UB -> APPB : ouvrir la conversation
  activate APPB

  APPB -> API : PATCH /v1/messages/:threadId/read
  activate API

  API -> DB : db.messages.updateMany(\n{ is_read: false } → { is_read: true })
  activate DB
  DB --> API : messages marqués lus ✓
  deactivate DB

  API -> DB : db.messageThreads.updateOne(\n{ unread_count: 0 })
  activate DB
  DB --> API : compteur réinitialisé ✓
  deactivate DB

  API -> WS : émettre "messages_read"\nvers room(user_id_A)
  activate WS
  WS -> APPA : ws:// "messages_read"\n{ thread_id, read_by: B }
  deactivate WS

  note right of APPA
    Double coche style WhatsApp :
    ✓ = envoyé, ✓✓ = lu
  end note

  APPA -> UA : Afficher ✓✓ (lu)

  API --> APPB : HTTP 200 { status: "read" }
  deactivate API
  deactivate APPB

end

@enduml
```
