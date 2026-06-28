# Diagramme de Classes — TalentSwipe

## Description
Ce fichier contient un prompt détaillé à copier-coller dans un outil d'IA (ChatGPT avec génération d'image, DALL-E, ou PlantUML) pour générer le **diagramme de classes UML** complet de la plateforme TalentSwipe. Ce diagramme modélise les 9 entités principales du modèle de données MongoDB avec tous leurs attributs, types et relations.

---

## Prompt à copier-coller

> **Génère un diagramme de classes UML 2.0 complet, professionnel et haute résolution pour l'application "TalentSwipe".**
>
> ### Contexte
> TalentSwipe est une plateforme de matching professionnel (type "Tinder for Jobs"). Le diagramme doit représenter les 9 classes/entités du modèle de données avec tous leurs attributs typés, leurs méthodes principales et les relations entre elles avec les cardinalités exactes. La base de données est MongoDB (NoSQL), mais le diagramme doit utiliser la notation UML standard pour les classes.
>
> ---
>
> ### Classe 1 : User (Utilisateur)
> **Nom de la classe** : `User`
> **Attributs** (section du haut de la boîte de classe) :
> - `_id : ObjectId` — Identifiant unique MongoDB
> - `email : String` — Adresse email unique de l'utilisateur
> - `password : String` — Mot de passe hashé (bcrypt)
> - `name : String` — Nom complet de l'utilisateur
> - `mode : Enum("candidat", "rh")` — Rôle de l'utilisateur : candidat ou recruteur
> - `skills : String[]` — Tableau de compétences (ex: "Flutter", "Node.js", "MongoDB")
> - `is_approved : Boolean` — Indique si le compte recruteur est approuvé par l'admin (défaut: false)
> - `is_anonymous : Boolean` — Mode anonyme activé ou non (défaut: false)
> - `ai_score : Number` — Score d'intelligence artificielle calculé pour le matching (0-100)
> - `talentswipe_credits : Number` — Crédits disponibles pour les super likes et fonctions premium
> - `card_bg_hex : String` — Couleur de fond de la carte profil en hexadécimal (ex: "#3B82F6")
> - `avatar_url : String` — URL de la photo de profil
> - `video_pitch_url : String` — URL de la vidéo de présentation du candidat
> - `linkedin_url : String` — URL du profil LinkedIn
> - `company : String` — Nom de l'entreprise (pour les recruteurs)
> - `created_at : Date` — Date de création du compte
> - `updated_at : Date` — Date de dernière modification
>
> **Méthodes** (section du bas de la boîte de classe) :
> - `+ register() : User`
> - `+ login() : JWT Token`
> - `+ updateProfile() : User`
> - `+ toggleAnonymous() : Boolean`
> - `+ calculateAiScore() : Number`
>
> ---
>
> ### Classe 2 : JobOffer (Offre d'emploi)
> **Nom de la classe** : `JobOffer`
> **Attributs** :
> - `_id : ObjectId`
> - `recruiter_id : ObjectId` — Référence vers User (recruteur qui a créé l'offre)
> - `company : String` — Nom de l'entreprise
> - `role : String` — Intitulé du poste (ex: "Développeur Flutter Senior")
> - `description : String` — Description détaillée du poste
> - `salary : String` — Fourchette salariale (ex: "45K-60K €")
> - `location : String` — Localisation du poste (ex: "Tunis, Tunisie")
> - `is_remote : Boolean` — Indique si le poste est en télétravail
> - `tags : String[]` — Tableau de tags/technologies requises
> - `views_count : Number` — Nombre de vues de l'offre (défaut: 0)
> - `created_at : Date`
> - `updated_at : Date`
>
> **Méthodes** :
> - `+ create() : JobOffer`
> - `+ update() : JobOffer`
> - `+ delete() : void`
> - `+ incrementViews() : void`
> - `+ getMetrics() : Object`
>
> ---
>
> ### Classe 3 : Swipe (Action de swipe)
> **Nom de la classe** : `Swipe`
> **Attributs** :
> - `_id : ObjectId`
> - `swiper_id : ObjectId` — Référence vers User (celui qui swipe)
> - `target_id : ObjectId` — Référence vers User ou JobOffer (la cible du swipe)
> - `target_type : Enum("job", "candidate")` — Type de la cible : offre d'emploi ou candidat
> - `direction : Enum("left", "right", "super")` — Direction du swipe : gauche (rejet), droite (intérêt), super (super like)
> - `created_at : Date`
>
> **Méthodes** :
> - `+ create() : Swipe`
> - `+ checkReciprocalSwipe() : Boolean`
> - `+ checkRateLimit() : Boolean`
>
> ---
>
> ### Classe 4 : Match (Correspondance)
> **Nom de la classe** : `Match`
> **Attributs** :
> - `_id : ObjectId`
> - `candidate_id : ObjectId` — Référence vers User (le candidat)
> - `recruiter_id : ObjectId` — Référence vers User (le recruteur)
> - `job_id : ObjectId` — Référence vers JobOffer (l'offre concernée)
> - `ai_score : Number` — Score IA de compatibilité entre le candidat et l'offre (0-100)
> - `created_at : Date`
>
> **Méthodes** :
> - `+ create() : Match`
> - `+ getMatchDetails() : Object`
> - `+ calculateCompatibility() : Number`
>
> ---
>
> ### Classe 5 : MessageThread (Fil de discussion)
> **Nom de la classe** : `MessageThread`
> **Attributs** :
> - `_id : ObjectId`
> - `match_id : ObjectId` — Référence vers Match (le match associé)
> - `participants : ObjectId[]` — Tableau de 2 ObjectId référençant les Users participants
> - `last_message : String` — Contenu du dernier message envoyé
> - `last_message_at : Date` — Date du dernier message
> - `unread_count : Number` — Nombre de messages non lus (défaut: 0)
> - `created_at : Date`
>
> **Méthodes** :
> - `+ create() : MessageThread`
> - `+ getMessages() : Message[]`
> - `+ updateLastMessage() : void`
> - `+ resetUnreadCount() : void`
>
> ---
>
> ### Classe 6 : Message (Message individuel)
> **Nom de la classe** : `Message`
> **Attributs** :
> - `_id : ObjectId`
> - `thread_id : ObjectId` — Référence vers MessageThread
> - `sender_id : ObjectId` — Référence vers User (l'expéditeur)
> - `content : String` — Contenu textuel du message
> - `is_read : Boolean` — Indique si le message a été lu (défaut: false)
> - `created_at : Date`
>
> **Méthodes** :
> - `+ send() : Message`
> - `+ markAsRead() : void`
>
> ---
>
> ### Classe 7 : WarmIntro (Introduction chaleureuse)
> **Nom de la classe** : `WarmIntro`
> **Attributs** :
> - `_id : ObjectId`
> - `introducer_id : ObjectId` — Référence vers User (celui qui fait l'introduction)
> - `friend_id : ObjectId` — Référence vers User (l'ami recommandé)
> - `recruiter_id : ObjectId` — Référence vers User (le recruteur ciblé)
> - `personal_note : String` — Note personnelle de recommandation
> - `status : Enum("pending", "accepted", "rejected")` — Statut de l'introduction
> - `mutual_connections : Number` — Nombre de connexions mutuelles
> - `created_at : Date`
>
> **Méthodes** :
> - `+ create() : WarmIntro`
> - `+ accept() : void`
> - `+ reject() : void`
>
> ---
>
> ### Classe 8 : Notification
> **Nom de la classe** : `Notification`
> **Attributs** :
> - `_id : ObjectId`
> - `user_id : ObjectId` — Référence vers User (le destinataire)
> - `type : Enum("match", "message", "intro", "profile_view")` — Type de notification
> - `title : String` — Titre de la notification
> - `body : String` — Corps/contenu de la notification
> - `is_read : Boolean` — Indique si la notification a été lue (défaut: false)
> - `created_at : Date`
>
> **Méthodes** :
> - `+ create() : Notification`
> - `+ markAsRead() : void`
> - `+ markAllAsRead() : void`
>
> ---
>
> ### Classe 9 : Device (Appareil)
> **Nom de la classe** : `Device`
> **Attributs** :
> - `_id : ObjectId`
> - `user_id : ObjectId` — Référence vers User (propriétaire de l'appareil)
> - `fcm_token : String` — Token Firebase Cloud Messaging pour les notifications push
> - `platform : String` — Plateforme de l'appareil (ex: "ios", "android")
> - `created_at : Date`
>
> **Méthodes** :
> - `+ register() : Device`
> - `+ update() : Device`
> - `+ delete() : void`
>
> ---
>
> ### Relations entre les classes (avec cardinalités exactes)
>
> 1. **User** `1` ——————— `0..*` **JobOffer** : « publie » (un utilisateur recruteur publie 0 à plusieurs offres d'emploi)
> 2. **User** `1` ——————— `0..*` **Swipe** : « effectue » (un utilisateur effectue 0 à plusieurs swipes)
> 3. **User** `1` ——————— `0..*` **Match** (via candidate_id) : « est matché en tant que candidat » 
> 4. **User** `1` ——————— `0..*` **Match** (via recruiter_id) : « est matché en tant que recruteur »
> 5. **JobOffer** `1` ——————— `0..*` **Match** : « génère » (une offre peut générer plusieurs matchs)
> 6. **Match** `1` ——————— `0..1` **MessageThread** : « ouvre » (un match ouvre au plus un fil de discussion)
> 7. **MessageThread** `1` ——————— `0..*` **Message** : « contient » (un fil contient 0 à plusieurs messages)
> 8. **User** `1` ——————— `0..*` **Message** (via sender_id) : « envoie »
> 9. **User** `1` ——————— `0..*` **WarmIntro** (via introducer_id) : « initie » (un utilisateur initie des introductions)
> 10. **User** `1` ——————— `0..*` **WarmIntro** (via friend_id) : « est recommandé dans »
> 11. **User** `1` ——————— `0..*` **WarmIntro** (via recruiter_id) : « reçoit » 
> 12. **User** `1` ——————— `0..*` **Notification** : « reçoit » (un utilisateur reçoit plusieurs notifications)
> 13. **User** `1` ——————— `0..*` **Device** : « possède » (un utilisateur possède plusieurs appareils)
> 14. **Swipe** `0..*` ——————— `1` **JobOffer** : « cible » (un swipe peut cibler une offre — quand target_type = "job")
>
> ### Style et mise en forme
> - Utilise la **notation UML 2.0 standard** pour les diagrammes de classes.
> - Chaque classe est une **boîte à 3 compartiments** : nom (en gras, centré), attributs (alignés à gauche avec types), méthodes (alignés à gauche avec signatures).
> - Les **attributs privés** sont préfixés par `-`, les **attributs publics** par `+`.
> - Les **relations** sont des lignes entre les boîtes avec des **losanges** (composition/agrégation) et des **cardinalités** annotées aux extrémités.
> - Utilise une **composition** (losange noir ◆) pour : MessageThread → Message, Match → MessageThread.
> - Utilise une **agrégation** (losange blanc ◇) pour : User → JobOffer, User → Swipe, User → Notification, User → Device.
> - Utilise des **associations simples** (lignes) pour : User → Match, User → WarmIntro.
> - Couleurs : fond des classes en **blanc** (#FFFFFF), en-tête des classes en **bleu foncé** (#1565C0) avec texte blanc, bordures en **gris foncé** (#424242).
> - L'image doit être **haute résolution (2000×1400 minimum)**, lisible, sans chevauchement.
> - **Organise les classes de manière logique** : User au centre, JobOffer et Swipe en haut, Match au milieu, MessageThread et Message à droite, WarmIntro en bas à gauche, Notification et Device en bas à droite.
> - Tout le texte est en **français** pour les labels des relations (« publie », « effectue », etc.), mais les noms de classes et attributs restent en anglais (convention technique).
> - Ajoute un titre en haut : **« Diagramme de Classes — TalentSwipe »**.

---

## Alternative PlantUML

```plantuml
@startuml
skinparam classAttributeIconSize 0
skinparam class {
  BackgroundColor #FFFFFF
  HeaderBackgroundColor #1565C0
  HeaderFontColor #FFFFFF
  BorderColor #424242
  FontSize 12
}

title Diagramme de Classes — TalentSwipe

class User {
  - _id : ObjectId
  - email : String
  - password : String
  - name : String
  - mode : Enum("candidat","rh")
  - skills : String[]
  - is_approved : Boolean
  - is_anonymous : Boolean
  - ai_score : Number
  - talentswipe_credits : Number
  - card_bg_hex : String
  - avatar_url : String
  - video_pitch_url : String
  - linkedin_url : String
  - company : String
  - created_at : Date
  - updated_at : Date
  + register() : User
  + login() : JWT
  + updateProfile() : User
  + toggleAnonymous() : Boolean
  + calculateAiScore() : Number
}

class JobOffer {
  - _id : ObjectId
  - recruiter_id : ObjectId
  - company : String
  - role : String
  - description : String
  - salary : String
  - location : String
  - is_remote : Boolean
  - tags : String[]
  - views_count : Number
  - created_at : Date
  - updated_at : Date
  + create() : JobOffer
  + update() : JobOffer
  + delete() : void
  + incrementViews() : void
  + getMetrics() : Object
}

class Swipe {
  - _id : ObjectId
  - swiper_id : ObjectId
  - target_id : ObjectId
  - target_type : Enum("job","candidate")
  - direction : Enum("left","right","super")
  - created_at : Date
  + create() : Swipe
  + checkReciprocalSwipe() : Boolean
  + checkRateLimit() : Boolean
}

class Match {
  - _id : ObjectId
  - candidate_id : ObjectId
  - recruiter_id : ObjectId
  - job_id : ObjectId
  - ai_score : Number
  - created_at : Date
  + create() : Match
  + getMatchDetails() : Object
  + calculateCompatibility() : Number
}

class MessageThread {
  - _id : ObjectId
  - match_id : ObjectId
  - participants : ObjectId[]
  - last_message : String
  - last_message_at : Date
  - unread_count : Number
  - created_at : Date
  + create() : MessageThread
  + getMessages() : Message[]
  + updateLastMessage() : void
  + resetUnreadCount() : void
}

class Message {
  - _id : ObjectId
  - thread_id : ObjectId
  - sender_id : ObjectId
  - content : String
  - is_read : Boolean
  - created_at : Date
  + send() : Message
  + markAsRead() : void
}

class WarmIntro {
  - _id : ObjectId
  - introducer_id : ObjectId
  - friend_id : ObjectId
  - recruiter_id : ObjectId
  - personal_note : String
  - status : Enum("pending","accepted","rejected")
  - mutual_connections : Number
  - created_at : Date
  + create() : WarmIntro
  + accept() : void
  + reject() : void
}

class Notification {
  - _id : ObjectId
  - user_id : ObjectId
  - type : Enum("match","message","intro","profile_view")
  - title : String
  - body : String
  - is_read : Boolean
  - created_at : Date
  + create() : Notification
  + markAsRead() : void
  + markAllAsRead() : void
}

class Device {
  - _id : ObjectId
  - user_id : ObjectId
  - fcm_token : String
  - platform : String
  - created_at : Date
  + register() : Device
  + update() : Device
  + delete() : void
}

User "1" o-- "0..*" JobOffer : publie >
User "1" o-- "0..*" Swipe : effectue >
User "1" -- "0..*" Match : candidat >
User "1" -- "0..*" Match : recruteur >
JobOffer "1" -- "0..*" Match : génère >
Match "1" *-- "0..1" MessageThread : ouvre >
MessageThread "1" *-- "0..*" Message : contient >
User "1" -- "0..*" Message : envoie >
User "1" -- "0..*" WarmIntro : initie >
User "1" -- "0..*" WarmIntro : recommandé >
User "1" -- "0..*" WarmIntro : reçoit >
User "1" o-- "0..*" Notification : reçoit >
User "1" o-- "0..*" Device : possède >

@enduml
```
