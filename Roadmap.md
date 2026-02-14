Roadmap générée par IA à partir du pdf du sujet. C'est pas parfait évidemment, mais ça donne une direction et une première proposition. A faire évoluer.

## Phase 1 : Architecture et conception (Semaines 1-2)

## Comprendre l'architecture client-serveur

- **Serveur** : Programme qui écoute sur un port, accepte plusieurs connexions simultanées (multi-threading ou async)​
    
- **Client** : Programme qui se connecte au serveur via IP et port​
    
- **Architecture** : Client ↔ TLS ↔ Serveur (messages chiffrés en transit).

## Choix technologiques recommandés

- **Langage** : Python (avec `socket`, `ssl`, `threading`), Java, ou C++ selon ton expérience.​
    
- **TLS** : Module `ssl` en Python ou équivalents.​​
    
- **Cryptographie** : `PyCryptodome` pour AES, `bcrypt` pour les mots de passe​
    
- **Base de données** : SQLite local ou PostgreSQL pour stocker utilisateurs et mots de passe hachés​
    
- **Interface graphique** : Tkinter, PyQt, JavaFX, ou même une interface web (Flask/Django + JavaScript)​
    

## Diagrammes UML à créer

- Diagramme de classes (Server, Client, User, Message, Encryption)​
    
- Diagramme de séquence (authentification, envoi de message, négociation TLS)​
    

## Phase 2 : Implémentation réseau de base (Semaines 3-4)

## Serveur TCP

python

`# Pseudo-code - Créer un socket TCP - Binder à une adresse IP et port - Écouter les connexions (listen) - Accepter plusieurs clients (threading) - Relayer les messages entre clients`

## Client TCP

python

`# Pseudo-code - Se connecter au serveur (IP + port) - Envoyer et recevoir des messages - Gérer la déconnexion propre`

**Conseil** : Teste d'abord avec des communications en clair pour valider la logique réseau.​

## Phase 3 : Sécurité TLS (Semaines 5-6)

## Génération de certificat auto-signé

bash

`openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes`

## Configuration TLS côté serveur​​

- Charger le certificat et la clé privée
    
- Encapsuler le socket avec `ssl.wrap_socket()` ou `SSLContext`
    
- Forcer TLS 1.2 minimum (idéalement TLS 1.3)
    
- Désactiver protocoles obsolètes (SSLv2, SSLv3, TLS 1.0/1.1)​
    

## Configuration TLS côté client

- Vérifier le certificat du serveur (ou accepter auto-signé pour tests)
    
- Établir la connexion sécurisée​
    

## Capture Wireshark​

- Capturer le trafic pendant la négociation TLS (ClientHello, ServerHello)
    
- Vérifier que les messages sont chiffrés (données illisibles)
    

## Phase 4 : Authentification (Semaines 7-8)

## Système d'inscription/connexion​

- **Inscription** : Stocker `username` + `bcrypt.hash(password)` en base de données
    
- **Connexion** : Vérifier `bcrypt.verify(password_saisie, hash_stocké)`
    
- **Contraintes** : Ne PAS utiliser Auth0, OAuth, Firebase​
    

## Base de données

sql

`CREATE TABLE users (     id INTEGER PRIMARY KEY,    username TEXT UNIQUE NOT NULL,    password_hash TEXT NOT NULL );`

## Gestion des sessions

- Token de session généré après authentification réussie
    
- Envoyé avec chaque message pour valider l'identité​
    

## Phase 5 : Chiffrement des messages (Semaines 9-10)

## Chiffrement côté client (obligatoire)​

- **Algorithme** : AES-256 en mode GCM (authentification + chiffrement)​
    
- **Génération de clé** : Tu DOIS réécrire la fonction de génération (contrainte du projet)​
    
- **Processus** : Client chiffre → Envoie via TLS → Serveur relaie → Client déchiffre
    

## Bonus : End-to-End Encryption (E2E)​​

- **Échange de clés** : Diffie-Hellman ou RSA pour échanger des clés symétriques​
    
- **Architecture** : Chaque utilisateur a une paire de clés (publique/privée)​
    
- **Flux** :
    
    1. Alice récupère la clé publique de Bob
        
    2. Alice chiffre le message avec cette clé
        
    3. Seul Bob peut déchiffrer avec sa clé privée[](https://visionspace.com/how-end-to-end-encryption-keeps-your-messages-truly-private/)​
        

**Note** : Avec E2E, le serveur ne peut pas lire les messages (il relaie seulement).[](https://www.iieta.org/download/file/fid/143006)

## Phase 6 : Interface graphique (Semaines 11-12)

## Fonctionnalités UI​

- Écran de connexion/inscription
    
- Liste des utilisateurs connectés
    
- Zone d'affichage des messages (historique)
    
- Champ de saisie + bouton d'envoi
    
- Indicateurs de connexion/déconnexion
    

## Technologies

- **Desktop** : Tkinter (simple), PyQt5 (avancé), JavaFX​
    
- **Web** : Flask/Django backend + HTML/CSS/JS frontend

## Phase 7 : Gestion des erreurs et tests (Semaine 13)

## Gestion des erreurs​

- Connexion échouée (serveur inaccessible)
    
- Échec d'authentification (mauvais mot de passe)
    
- Message mal formé
    
- Déconnexion brutale d'un client
    

## Tests (bonus)​

- Tests unitaires (fonctions de chiffrement, hachage)
    
- Tests d'intégration (communication client-serveur)
    
- Tests de sécurité (tentative de déchiffrement sans clé)
    

## Phase 8 : Documentation (Semaine 14)

## Code​

- Commentaires en format standard (entrée, sortie, action)
    
- Naming convention cohérent (snake_case ou camelCase)
    

 **Conseils**:

- Commence par une version simple sans TLS ni chiffrement
    
- Ajoute TLS, puis authentification, puis chiffrement progressivement
    
- Documente au fur et à mesure (journal de bord)
    
- Teste chaque composant séparément avant intégration
    

Bon courage pour ton projet ! N'hésite pas si tu as besoin de clarifications sur des aspects spécifiques (implémentation TLS, E2E, etc.).