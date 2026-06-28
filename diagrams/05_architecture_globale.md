# Architecture Globale du Système — TalentSwipe

## Description
Ce fichier contient un prompt détaillé à copier-coller dans un outil d'IA pour générer le **diagramme d'architecture globale** de la plateforme TalentSwipe. Ce diagramme illustre l'architecture 3-tiers du système avec les différentes couches, composants et protocoles de communication.

---

## Prompt à copier-coller

> **Génère un diagramme d'architecture système complet, professionnel et haute résolution pour l'application "TalentSwipe".**
>
> ### Contexte
> TalentSwipe est une plateforme de matching professionnel construite sur une architecture 3-tiers (présentation, logique métier, données). L'application comprend un client mobile Flutter, un tableau de bord web Angular, un serveur API Node.js/Express, un serveur WebSocket pour le temps réel, et une base de données MongoDB. Le système prépare également l'intégration de Firebase Cloud Messaging (FCM) pour les notifications push.
>
> ---
>
> ### Structure du diagramme (3 couches horizontales)
>
> Le diagramme doit être organisé en **3 grandes bandes horizontales** superposées, représentant les 3 couches de l'architecture. Chaque couche est un rectangle avec un fond de couleur distincte et un titre.
>
> ---
>
> ### COUCHE 1 — Couche de Présentation (en haut)
> **Titre** : « Couche de Présentation (Presentation Layer) »
> **Couleur de fond** : bleu très clair (#E3F2FD)
> **Bordure** : bleu (#1565C0)
>
> Cette couche contient **2 composants** côte à côte :
>
> **Composant 1.1 — Application Mobile Flutter**
> - Icône : smartphone (📱) ou icône d'application mobile
> - Label principal : **« Application Mobile TalentSwipe »**
> - Sous-label : « Flutter / Dart »
> - Technologies listées à l'intérieur :
>   - `Flutter 3.x`
>   - `Dart`
>   - `Provider (State Management)`
>   - `Dio (HTTP Client)`
>   - `Socket.io Client`
>   - `SharedPreferences (Local Storage)`
> - Plateformes cibles : **iOS** (icône Apple) et **Android** (icône Android)
> - Fonctionnalités principales listées :
>   - Swipe des offres/candidats (TinderCards)
>   - Profil utilisateur avec vidéo pitch
>   - Messagerie temps réel
>   - Notifications push
>   - Mode anonyme
>
> **Composant 1.2 — Tableau de Bord Web Angular**
> - Icône : écran d'ordinateur (🖥️) ou navigateur web
> - Label principal : **« Dashboard Administrateur »**
> - Sous-label : « Angular 17 / TypeScript »
> - Technologies listées à l'intérieur :
>   - `Angular 17`
>   - `TypeScript`
>   - `Angular Material (UI Components)`
>   - `HttpClient (API calls)`
>   - `RxJS (Reactive Programming)`
>   - `Chart.js (Graphiques)`
> - Fonctionnalités principales listées :
>   - Gestion des utilisateurs
>   - Approbation des comptes recruteurs
>   - Statistiques et KPIs
>   - Monitoring du système
>
> ---
>
> ### COUCHE 2 — Couche Logique Métier (au milieu)
> **Titre** : « Couche Logique Métier (Business Logic Layer) »
> **Couleur de fond** : orange très clair (#FFF3E0)
> **Bordure** : orange (#E65100)
>
> Cette couche contient **2 composants** côte à côte + un composant externe :
>
> **Composant 2.1 — Serveur API REST**
> - Icône : serveur (🖥️) ou engrenage (⚙️)
> - Label principal : **« API REST Server »**
> - Sous-label : « Node.js / Express.js »
> - Technologies listées à l'intérieur :
>   - `Node.js 18+`
>   - `Express.js 4.x`
>   - `Mongoose ODM`
>   - `JWT (jsonwebtoken)`
>   - `bcrypt (hashing)`
>   - `express-rate-limit`
>   - `cors`
>   - `dotenv`
> - Routes API principales listées (groupées) :
>   - `POST /v1/auth/register` — Inscription
>   - `POST /v1/auth/login` — Connexion
>   - `GET /v1/profile/:id` — Profil
>   - `GET /v1/jobs` — Offres d'emploi
>   - `GET /v1/candidates` — Candidats
>   - `POST /v1/swipe` — Action de swipe
>   - `GET /v1/messages/:threadId` — Messages
>   - `POST /v1/intro` — Introduction chaleureuse
>   - `GET /v1/notifications` — Notifications
>   - `POST /v1/devices` — Appareils FCM
>   - `GET /v1/rh/metrics` — Métriques RH
>   - `GET /v1/admin/users` — Admin: utilisateurs
>
> **Composant 2.2 — Serveur WebSocket**
> - Icône : éclair (⚡) ou ondes (📡)
> - Label principal : **« Serveur WebSocket »**
> - Sous-label : « Socket.io »
> - Technologies listées :
>   - `Socket.io 4.x`
>   - `JWT Authentication (handshake)`
>   - `Rooms (par user_id)`
> - Événements WebSocket listés :
>   - `new_match` — Notification de nouveau match
>   - `new_message` — Nouveau message reçu
>   - `messages_read` — Accusé de lecture
>   - `typing` — Indicateur de frappe
>   - `notification` — Notification générale
>
> **Composant 2.3 — Firebase Cloud Messaging (externe, en pointillés)**
> - Icône : cloche (🔔) ou logo Firebase
> - Label principal : **« FCM (Firebase Cloud Messaging) »**
> - Sous-label : « Notifications Push (préparé) »
> - Note : « Intégration préparée — envoi de notifications push vers les appareils mobiles via fcm_token »
> - Dessiner ce composant avec une **bordure en pointillés** pour indiquer qu'il est externe/préparé.
>
> ---
>
> ### COUCHE 3 — Couche de Données (en bas)
> **Titre** : « Couche de Données (Data Layer) »
> **Couleur de fond** : vert très clair (#E8F5E9)
> **Bordure** : vert foncé (#2E7D32)
>
> **Composant 3.1 — Base de données MongoDB**
> - Icône : cylindre de base de données (standard UML) 🗄️
> - Label principal : **« MongoDB Atlas »**
> - Sous-label : « Base de données NoSQL »
> - Collections listées à l'intérieur (en 2 colonnes) :
>   - Colonne 1 : `users`, `job_offers`, `swipes`, `matches`, `message_threads`
>   - Colonne 2 : `messages`, `warm_intros`, `notifications`, `devices`
> - Note : « Connexion via Mongoose ODM — schémas validés côté application »
>
> ---
>
> ### Flèches de communication (protocoles)
>
> Dessine les flèches suivantes entre les composants, avec les annotations de protocole :
>
> 1. **App Mobile Flutter ↔ API REST Server** : flèche bidirectionnelle, label **« HTTP/REST (JSON) »**, couleur bleue.
>    - Annotation : « Port 3000 — Requêtes RESTful avec JWT Bearer Token »
>
> 2. **App Mobile Flutter ↔ Serveur WebSocket** : flèche bidirectionnelle, label **« WebSocket (ws://) »**, couleur violette.
>    - Annotation : « Connexion persistante — Socket.io — Temps réel »
>
> 3. **Dashboard Angular ↔ API REST Server** : flèche bidirectionnelle, label **« HTTP/REST (JSON) »**, couleur bleue.
>    - Annotation : « Port 3000 — Même API, routes /v1/admin/* »
>
> 4. **API REST Server ↔ MongoDB** : flèche bidirectionnelle, label **« Mongoose ODM »**, couleur verte.
>    - Annotation : « Connection string MongoDB Atlas — Schémas Mongoose »
>
> 5. **API REST Server → Serveur WebSocket** : flèche unidirectionnelle, label **« Événements internes »**, couleur orange.
>    - Annotation : « Le serveur API émet les événements vers Socket.io (même processus Node.js) »
>
> 6. **API REST Server → FCM** : flèche unidirectionnelle en pointillés, label **« HTTP/REST (FCM API) »**, couleur grise.
>    - Annotation : « Préparé — Envoi de push notifications via Firebase Admin SDK »
>
> 7. **FCM → App Mobile Flutter** : flèche unidirectionnelle en pointillés, label **« Push Notification »**, couleur grise.
>    - Annotation : « Notifications push iOS/Android via fcm_token »
>
> ---
>
> ### Éléments supplémentaires à inclure
>
> - **Légende** en bas à droite avec :
>   - Ligne bleue pleine = HTTP/REST
>   - Ligne violette pleine = WebSocket
>   - Ligne verte pleine = Mongoose ODM
>   - Ligne grise pointillée = Préparé/Externe
>
> - **Annotations de sécurité** :
>   - Icône cadenas 🔒 entre App Mobile et API : « HTTPS + JWT Authentication »
>   - Icône cadenas 🔒 entre Dashboard et API : « HTTPS + JWT Authentication »
>   - Icône cadenas 🔒 sur WebSocket : « WSS + JWT Handshake »
>
> - **Badge de version** sur chaque composant principal :
>   - Flutter 3.x, Angular 17, Node.js 18+, Express 4.x, MongoDB 7.x
>
> ### Style et mise en forme
> - Le diagramme doit ressembler à un **diagramme d'architecture professionnel** (style C4 Model ou architecture diagram classique).
> - Utilise des **rectangles arrondis** pour les composants.
> - Utilise un **cylindre** pour la base de données.
> - Les couleurs doivent être **cohérentes et professionnelles** (palette Material Design).
> - L'image doit être **haute résolution (2200×1400 minimum)**, lisible et bien agencée.
> - Tout le texte est en **français**.
> - Ajoute un titre en haut : **« Architecture Globale du Système — TalentSwipe »**.
> - Ajoute un sous-titre : **« Architecture 3-tiers — Couches Présentation, Logique Métier et Données »**.
> - En bas à gauche, ajoute : **« Projet PFA — SESAME — 2024/2025 »**.

---

## Alternative Mermaid

```mermaid
graph TB
    subgraph "Couche de Présentation"
        direction LR
        FLUTTER["📱 Application Mobile<br/>Flutter / Dart<br/>iOS & Android"]
        ANGULAR["🖥️ Dashboard Admin<br/>Angular 17<br/>TypeScript"]
    end

    subgraph "Couche Logique Métier"
        direction LR
        API["⚙️ API REST Server<br/>Node.js / Express.js<br/>Port 3000"]
        WS["⚡ Serveur WebSocket<br/>Socket.io<br/>Temps réel"]
        FCM["🔔 FCM<br/>Firebase Cloud Messaging<br/>(préparé)"]
    end

    subgraph "Couche de Données"
        DB[("🗄️ MongoDB Atlas<br/>Base de données NoSQL<br/>9 collections")]
    end

    FLUTTER <-->|"HTTP/REST (JSON)"| API
    FLUTTER <-->|"WebSocket (ws://)"| WS
    ANGULAR <-->|"HTTP/REST (JSON)"| API
    API <-->|"Mongoose ODM"| DB
    API -->|"Événements internes"| WS
    API -.->|"HTTP/REST FCM API"| FCM
    FCM -.->|"Push Notification"| FLUTTER

    style FLUTTER fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style ANGULAR fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style API fill:#FFF3E0,stroke:#E65100,stroke-width:2px
    style WS fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style FCM fill:#F5F5F5,stroke:#9E9E9E,stroke-width:2px,stroke-dasharray: 5
    style DB fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
```
