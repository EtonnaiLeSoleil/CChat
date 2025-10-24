
### 💬 a) **Chat Server/Client (TCP or UDP)**

* **Concepts:** Sockets (`socket`, `bind`, `listen`, `accept`), multithreading.
* **Description:** Build a terminal-based chat app where multiple clients connect to one server.
* **Level:** ⭐⭐⭐⭐
* **Bonus:** Add user authentication and encryption (OpenSSL).

# 📋 Cahier des Charges - Serveur de Chat en C

## 🎯 Objectif du Projet
Développer un système de messagerie instantanée client-serveur en C utilisant les sockets TCP et le multithreading.

---

## 📐 Spécifications Fonctionnelles

### 1. **Serveur de Chat**
- Accepter plusieurs connexions simultanées (minimum 10 clients)
- Relayer les messages entre tous les clients connectés (broadcast)
- Afficher les logs de connexion/déconnexion dans la console
- Gérer proprement les déconnexions inattendues
- Maintenir une liste active des clients connectés

### 2. **Client de Chat**
- Se connecter au serveur via IP et port
- Envoyer des messages textuels
- Recevoir et afficher les messages des autres utilisateurs
- Permettre la déconnexion propre
- Afficher son propre pseudo avec chaque message

### 3. **Protocole de Communication**
- Utiliser TCP pour garantir la livraison des messages
- Format des messages : `[PSEUDO]: message`
- Taille maximale d'un message : 1024 caractères
- Encodage : UTF-8

---

## 🔧 Spécifications Techniques

### **Architecture**

#### Serveur
1. Socket principale en mode écoute sur un port défini
2. Thread principal pour accepter les nouvelles connexions
3. Un thread par client pour gérer sa communication
4. Structure de données partagée pour stocker les clients actifs
5. Mécanisme de synchronisation (mutex) pour l'accès concurrent

#### Client
1. Socket de connexion au serveur
2. Thread principal pour l'envoi de messages (lecture stdin)
3. Thread secondaire pour la réception de messages
4. Interface en ligne de commande

---

## 📝 Étapes de Développement

### **Phase 1 : Fondations (Serveur Simple)**
**Objectif** : Créer un serveur qui accepte UNE connexion et échange des messages

**Tâches :**
1. Créer la structure de base du fichier `server.c`
2. Implémenter la création de socket (`socket()`)
3. Configurer l'adresse et lier la socket (`bind()`)
4. Mettre la socket en écoute (`listen()`)
5. Accepter une connexion (`accept()`)
6. Recevoir un message du client (`recv()`)
7. Renvoyer une réponse au client (`send()`)
8. Fermer proprement les sockets

**Critères de validation :**
- Le serveur démarre sans erreur
- Un client peut se connecter
- Le serveur reçoit et affiche le message
- Le serveur répond au client

---

### **Phase 2 : Client de Base**
**Objectif** : Créer un client qui se connecte et communique avec le serveur

**Tâches :**
1. Créer la structure de base du fichier `client.c`
2. Créer une socket client
3. Se connecter au serveur (`connect()`)
4. Envoyer un message au serveur
5. Recevoir la réponse du serveur
6. Afficher la réponse
7. Fermer la connexion

**Critères de validation :**
- Le client se connecte au serveur
- Le message est envoyé et reçu
- L'affichage est correct
- Pas de fuite mémoire

---

### **Phase 3 : Multithreading Côté Client**
**Objectif** : Permettre l'envoi et la réception simultanés

**Tâches :**
1. Créer un thread pour la réception de messages
2. Utiliser le thread principal pour l'envoi
3. Gérer la synchronisation entre les threads
4. Implémenter une boucle d'envoi (lecture stdin)
5. Implémenter une boucle de réception
6. Gérer l'arrêt propre des threads

**Critères de validation :**
- Le client peut envoyer sans bloquer la réception
- Les messages reçus s'affichent immédiatement
- La commande `/quit` termine proprement le client

---

### **Phase 4 : Multithreading Côté Serveur**
**Objectif** : Gérer plusieurs clients simultanément

**Tâches :**
1. Créer une structure `client_t` pour stocker les infos client
2. Créer un tableau de pointeurs vers les clients actifs
3. Implémenter un mutex pour protéger ce tableau
4. Créer une fonction `handle_client()` exécutée par thread
5. Dans la boucle accept, créer un nouveau thread par client
6. Détacher les threads (`pthread_detach()`)
7. Implémenter l'ajout/suppression de clients du tableau

**Critères de validation :**
- Plusieurs clients peuvent se connecter simultanément
- Chaque client reçoit ses propres messages
- Les déconnexions n'affectent pas les autres clients
- Pas de race condition

---

### **Phase 5 : Broadcast des Messages**
**Objectif** : Relayer les messages à tous les clients

**Tâches :**
1. Implémenter une fonction `broadcast_message()`
2. Parcourir le tableau des clients actifs
3. Envoyer le message à chaque client (sauf l'émetteur)
4. Protéger l'accès au tableau avec le mutex
5. Gérer les erreurs d'envoi (client déconnecté)
6. Formater les messages avec le pseudo de l'émetteur

**Critères de validation :**
- Un message envoyé par un client est reçu par tous les autres
- L'émetteur ne reçoit pas son propre message
- Le format est : `[pseudo]: message`
- Les déconnexions sont gérées sans crash

---

### **Phase 6 : Gestion des Pseudos**
**Objectif** : Identifier chaque utilisateur par un pseudo

**Tâches :**
1. Demander le pseudo au client lors de la connexion
2. Envoyer le pseudo au serveur en premier message
3. Stocker le pseudo dans la structure `client_t`
4. Vérifier l'unicité des pseudos (optionnel)
5. Annoncer les connexions/déconnexions à tous

**Critères de validation :**
- Chaque message affiche le pseudo correct
- Les connexions sont annoncées : "Alice s'est connecté(e)"
- Les déconnexions sont annoncées

---

### **Phase 7 : Robustesse et Gestion d'Erreurs**
**Objectif** : Rendre le système stable et fiable

**Tâches :**
1. Vérifier tous les retours de fonctions (socket, bind, etc.)
2. Implémenter des messages d'erreur explicites
3. Gérer les déconnexions brutales (client qui crash)
4. Gérer les buffers pleins et les envois partiels
5. Limiter la taille des messages
6. Ajouter des timeouts si nécessaire
7. Libérer toute la mémoire allouée
8. Fermer toutes les sockets proprement

**Critères de validation :**
- Le serveur ne crash jamais
- Les erreurs sont loggées clairement
- Pas de fuite mémoire (tester avec `valgrind`)
- Les ressources sont libérées

---

### **Phase 8 (Bonus) : Fonctionnalités Avancées**

#### Option A : Commandes Spéciales
**Tâches :**
- `/list` : Liste les utilisateurs connectés
- `/whisper <user> <msg>` : Message privé
- `/help` : Aide sur les commandes
- `/quit` : Déconnexion propre

#### Option B : Authentification
**Tâches :**
- Créer un fichier `users.txt` (login:hash_password)
- Implémenter une fonction de vérification
- Refuser la connexion si authentification échoue
- Hasher les mots de passe (bcrypt ou sha256)

#### Option C : Chiffrement OpenSSL
**Tâches :**
- Générer des certificats SSL
- Initialiser un contexte SSL serveur/client
- Remplacer `send/recv` par `SSL_write/SSL_read`
- Gérer le handshake SSL

---

## 📚 Ressources d'Apprentissage Recommandées

### **1. Programmation Système et Réseau en C**

#### Cours Vidéo (Français)
- **"Programmation Système en C" - Université de Lille** (YouTube)
  - Recherche : "Programmation système C processus signaux"
  
- **Pierre Giraud - Cours C**
  - Site : pierre-giraud.com
  - Section sur les fichiers et entrées/sorties

#### Cours Vidéo (Anglais)
- **"Beej's Guide to Network Programming"** (Document + exemples)
  - URL : https://beej.us/guide/bgnet/
  - ⭐ LA référence pour les sockets en C
  
- **Jacob Sorber - YouTube Channel**
  - Recherche : "Jacob Sorber sockets" / "Jacob Sorber threads"
  - Excellentes vidéos courtes et claires

- **CodeVault - YouTube**
  - Série complète sur les threads POSIX
  - Recherche : "CodeVault pthread tutorial"

### **2. Sockets et Programmation Réseau**

#### Tutoriels Écrits
- **Tutorialspoint - Socket Programming**
  - URL : tutorialspoint.com/unix_sockets/
  
- **GeeksforGeeks - Socket Programming in C**
  - Nombreux exemples pratiques

#### Documentation Officielle
- **Pages man Linux** (dans le terminal)
  ```bash
  man socket
  man bind
  man listen
  man accept
  man connect
  man send
  man recv
  ```

### **3. Multithreading (pthreads)**

#### Cours
- **POSIX Threads Programming - LLNL**
  - URL : computing.llnl.gov/tutorials/pthreads/
  - Guide complet et détaillé

- **"Parallel Programming in C with MPI and OpenMP" (Chapitre sur pthreads)**

#### Vidéos
- **Neso Academy - Operating System**
  - Série sur les threads et la synchronisation
  - Recherche : "Neso Academy threads mutex"

### **4. Débogage et Outils**

#### Valgrind (détection de fuites mémoire)
- **Tutoriel Valgrind**
  - Recherche : "Valgrind tutorial memory leaks"

#### GDB (débogueur)
- **"GDB Tutorial" - CS Dojo** (YouTube)

### **5. Cours Complets (Plateformes)**

#### OpenClassrooms
- "Apprenez à programmer en C"
- Section sur la gestion de la mémoire

#### Udemy (Payant mais souvent en promo)
- "Advanced C Programming Course"
- "Linux System Programming"

#### Coursera
- "Introduction to Operating Systems" (Georgia Tech)
  - Module sur les sockets et IPC

---

## 🛠️ Outils Nécessaires

### **Compilation**
- **GCC** : Compilateur C
  ```bash
  sudo apt-get install build-essential
  ```

### **Débogage**
- **GDB** : Débogueur
- **Valgrind** : Détection de fuites mémoire
  ```bash
  sudo apt-get install valgrind gdb
  ```

### **Éditeur**
- Visual Studio Code avec extension C/C++
- Vim/Neovim
- CLion (IDE complet mais payant)

### **Documentation Locale**
```bash
sudo apt-get install manpages-dev manpages-posix-dev
```

---

## 📊 Critères de Réussite du Projet

### **Fonctionnalité (60%)**
- ✅ Serveur accepte multiples clients (20%)
- ✅ Messages broadcastés correctement (20%)
- ✅ Déconnexions gérées proprement (10%)
- ✅ Interface utilisateur fonctionnelle (10%)

### **Technique (30%)**
- ✅ Code compilable sans warnings (5%)
- ✅ Pas de fuites mémoire (Valgrind clean) (10%)
- ✅ Gestion d'erreurs robuste (10%)
- ✅ Utilisation correcte des threads et mutex (5%)

### **Code Quality (10%)**
- ✅ Code commenté et lisible (5%)
- ✅ Organisation en fonctions (3%)
- ✅ Nommage cohérent (2%)

---

## ⏱️ Estimation de Temps

- **Phase 1-2** : 3-5 jours (apprentissage + implémentation)
- **Phase 3-4** : 4-6 jours (multithreading délicat)
- **Phase 5-6** : 2-3 jours (logique métier)
- **Phase 7** : 2-4 jours (tests et débogage)
- **Phase 8** : 3-7 jours (selon bonus choisi)

**Total estimé : 2-4 semaines** (en travaillant régulièrement)

---

## 💡 Conseils de Progression

1. **Ne saute pas d'étapes** - Chaque phase construit sur la précédente
2. **Teste fréquemment** - Après chaque fonctionnalité
3. **Utilise GDB et Valgrind** - Dès qu'un bug apparaît
4. **Commit régulièrement** - Utilise Git pour sauvegarder ta progression
5. **Documente au fur et à mesure** - Commente ton code
6. **Commence simple** - Version minimaliste fonctionnelle d'abord

Bon courage pour ton projet ! 🚀
