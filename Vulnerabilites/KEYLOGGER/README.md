# 🕵️ Keyloggers : Comprendre les Menaces de la Surveillance Clavier ⌨️

---

Les **keyloggers**, ou enregistreurs de frappes, sont des outils ou des logiciels malveillants conçus pour enregistrer chaque frappe effectuée sur un clavier. Leur objectif principal est de collecter des informations sensibles telles que des identifiants de connexion, des mots de passe, des numéros de carte de crédit, des conversations privées et d'autres données confidentielles, souvent à l'insu de l'utilisateur.

---

## 🎯 Vulnérabilités Ciblées par les Keyloggers

Les keyloggers exploitent diverses vulnérabilités au niveau des systèmes d'exploitation, des applications et même des utilisateurs eux-mêmes. Leur succès repose souvent sur une combinaison de faiblesses techniques et de l'ingénierie sociale.

1.  **Faiblesses du Système d'Exploitation (OS) :**
    * **Hooks d'Événements Clavier :** Les OS modernes fournissent des APIs (Application Programming Interfaces) pour surveiller les événements du système, y compris les frappes clavier. Les keyloggers exploitent ces "hooks" légitimes pour intercepter les données avant qu'elles n'atteignent l'application cible.
    * **Permissions Insuffisantes :** Une mauvaise configuration des permissions peut permettre à un keylogger de s'installer et de s'exécuter avec des privilèges élevés, lui donnant un accès non restreint aux frappes.
    * **Failles de Sécurité Non Patchées :** Les vulnérabilités logicielles connues (CVEs) dans l'OS peuvent être utilisées pour installer discrètement le keylogger ou pour qu'il échappe aux mécanismes de détection.

2.  **Faiblesses Applicatives :**
    * **Injection de Code :** Certaines applications peuvent être vulnérables à l'injection de code malveillant qui permet l'intégration d'un keylogger directement dans le processus de l'application.
    * **Absence de Chiffrement :** Si les communications ou le stockage des frappes par une application ne sont pas chiffrés, un keylogger peut intercepter ces données en clair.

3.  **Ingénierie Sociale et Vulnérabilités Humaines :**
    * **Phishing :** Des e-mails ou messages frauduleux incitent l'utilisateur à télécharger et exécuter un fichier infecté contenant le keylogger.
    * **Drive-by Downloads :** La visite de sites web malveillants peut entraîner le téléchargement et l'installation automatique d'un keylogger via des vulnérabilités de navigateur.
    * **Médias Amovibles Infectés :** L'utilisation de clés USB ou de disques externes compromis.

---

## 🌐 Types de Keyloggers et Mécanismes d'Opération

Les keyloggers peuvent être classifiés en plusieurs catégories basées sur leur méthode d'implémentation et leur fonctionnement.

### 1. Keyloggers Matériels (Hardware Keyloggers)
* **Fonctionnement :** Ces dispositifs physiques s'intercalent généralement entre le clavier et le port de l'ordinateur (USB ou PS/2). Ils enregistrent les frappes directement dans leur mémoire interne sans interagir avec le système d'exploitation.
* **Avantages pour l'attaquant :** Indétectables par les logiciels antivirus ou antimalware car ils opèrent en dehors de l'OS. Installation rapide et discrète.
* **Inconvénients :** Nécessitent un accès physique à la machine cible pour l'installation et la récupération des données.
* **Détection :** Inspection visuelle du câblage du clavier, vérification des connexions USB/PS/2.

### 2. Keyloggers Logiciels (Software Keyloggers)
C'est la catégorie la plus courante, avec plusieurs sous-types :

#### a. Keyloggers Basés sur le Noyau (Kernel-level Keyloggers)
* **Fonctionnement :** Ils s'installent au niveau le plus bas du système d'exploitation (le noyau), agissant comme des pilotes de périphériques ou des rootkits. Ils interceptent les frappes avant même qu'elles n'atteignent le gestionnaire d'événements du système.
* **Avantages pour l'attaquant :** Très furtifs, difficiles à détecter et à supprimer car ils ont un contrôle total sur l'OS.
* **Vulnérabilités exploitées :** Vulnérabilités de l'OS permettant l'élévation de privilèges ou l'injection de code dans le noyau.
* **Détection :** Nécessite des outils d'analyse de rootkit avancés et une connaissance approfondie de l'architecture du noyau.

#### b. Keyloggers Basés sur les APIs (API-level Keyloggers)
* **Fonctionnement :** Ils utilisent les fonctions légitimes des APIs de l'OS (comme `GetKeyState`, `GetAsyncKeyState` sous Windows) pour intercepter les frappes. Ils s'injectent souvent dans d'autres processus ou s'enregistrent comme des "hooks" d'événements système.
* **Avantages pour l'attaquant :** Relativement simples à coder, peuvent être dissimulés dans des applications légitimes.
* **Vulnérabilités exploitées :** Dépendent de l'exécution de processus avec les permissions nécessaires pour appeler les APIs.
* **Détection :** Détectables par les antivirus et les outils EDR (Endpoint Detection and Response) qui surveillent les appels d'APIs suspects.

#### c. Keyloggers Basés sur les Formulaires Web (Web-form Keyloggers)
* **Fonctionnement :** Ces keyloggers sont intégrés directement dans des pages web malveillantes. Ils capturent les données saisies dans les formulaires avant qu'elles ne soient soumises ou chiffrées par le navigateur.
* **Avantages pour l'attaquant :** N'infectent pas directement la machine de l'utilisateur, seulement le navigateur.
* **Vulnérabilités exploitées :** Vulnérabilités XSS (Cross-Site Scripting) ou l'ingénierie sociale pour diriger l'utilisateur vers une page web contrôlée par l'attaquant.
* **Détection :** Bloqués par les filtres de navigateur, les extensions de sécurité web ou les solutions WAF (Web Application Firewall).

#### d. Keyloggers Basés sur le Détecteur de Mouvement / Son (Acoustic/Motion Keyloggers)
* **Fonctionnement :** Une méthode plus sophistiquée et moins courante. Ils analysent les sons (via microphone) ou les vibrations (via accéléromètre de smartphone/laptop) produits par les frappes de clavier, puis utilisent des algorithmes d'apprentissage automatique pour reconstituer les mots.
* **Avantages pour l'attaquant :** Ne nécessitent aucune installation logicielle ou matérielle directe sur la cible.
* **Inconvénients :** Nécessitent une proximité physique et une puissance de calcul significative pour l'analyse.
* **Détection :** Très difficiles à détecter, car ils ne laissent pas de trace numérique directe. La prévention repose sur la conscience de l'environnement physique.

### 3. Keyloggers en Cloud / Réseau
* **Fonctionnement :** Le keylogger, une fois installé sur la machine cible, transmet les données collectées à un serveur distant contrôlé par l'attaquant via le réseau, souvent chiffrées pour éviter la détection.
* **Avantages pour l'attaquant :** Accès aux données en temps réel, même si la machine n'est plus accessible physiquement.
* **Détection :** Surveillance du trafic réseau (flux de données anormaux, communications avec des C2 connus), analyse des logs de pare-feu.

---

## 💻 Impact du Système d'Exploitation sur l'Implémentation des Keyloggers

Chaque système d'exploitation présente des particularités architecturales qui influencent la manière dont les keyloggers sont développés et fonctionnent.

### Windows
* **Mécanismes de Hooking :** Windows offre des fonctions API robustes pour les hooks de clavier (`SetWindowsHookEx`) qui sont largement exploitées.
* **DLL Injection :** L'injection de DLL (Dynamic Link Library) dans des processus légitimes est une technique courante pour masquer le keylogger.
* **UAC Bypass :** Pour les keyloggers nécessitant des privilèges élevés, des techniques de contournement de l'UAC (User Account Control) sont souvent utilisées.
* **Persistance :** Les keyloggers tentent d'obtenir une persistance en modifiant le registre, les tâches planifiées ou en se plaçant dans les dossiers de démarrage.

### Linux
* **`/dev/input/` :** Les keyloggers peuvent lire directement les événements clavier depuis les fichiers de périphériques comme `/dev/input/eventX` (nécessite des privilèges root ou des permissions spécifiques).
* **Xorg (X Window System) :** Les keyloggers peuvent intercepter les événements au niveau du serveur X (par exemple, en utilisant la bibliothèque `Xlib` ou `XInput`).
* **Dépendances :** Moins d'APIs globales comme sur Windows, souvent plus dépendants du serveur graphique ou des privilèges d'accès aux périphériques.
* **Persistance :** Souvent via des scripts de démarrage (`systemd`, `cron`, etc.) ou en modifiant des fichiers système.

### macOS
* **`IOHIDFamily` :** Les keyloggers bas-niveau interagissent avec le framework `IOHIDFamily` pour accéder aux événements matériels.
* **Accessibilité (Accessibility) :** Des keyloggers peuvent abuser des fonctionnalités d'accessibilité (comme VoiceOver) qui permettent l'enregistrement des frappes. Ces permissions sont généralement demandées à l'utilisateur, mais peuvent être obtenues via des exploits.
* **Sandbox et Gatekeeper :** Les mécanismes de sécurité de macOS (sandbox applicatif, Gatekeeper) rendent l'installation de keyloggers plus difficile, mais ne sont pas infaillibles.
* **Persistance :** Généralement via les `LaunchAgents` ou `LaunchDaemons`.

---

## 📈 Cycle de Vie d'un Keylogger (Simplifié)

1.  **Infection :** Le keylogger est déployé sur le système cible (phishing, exploit, installation physique).
2.  **Installation et Persistance :** Le keylogger s'installe discrètement, souvent en utilisant des techniques pour démarrer avec le système et éviter la détection.
3.  **Collecte des Données :** Chaque frappe clavier est enregistrée dans un fichier local chiffré, dans la mémoire, ou transmise directement à l'attaquant.
4.  **Exfiltration des Données :** Les données collectées sont envoyées à l'attaquant via le réseau (email, FTP, HTTP/S, C2).
5.  **Nettoyage (Optionnel) :** Dans certains cas, le keylogger peut tenter de supprimer ses traces pour éviter la détection.

---

## 🛡️ Mesures Préventives et de Détection

* **Logiciels Antivirus/EDR :** Essentiels pour détecter et bloquer les keyloggers logiciels connus.
* **Pare-feu :** Surveiller et bloquer les connexions réseau sortantes non autorisées.
* **Mises à Jour Régulières :** Appliquer les patchs de sécurité de l'OS et des applications pour corriger les vulnérabilités.
* **Authentification Forte :** Utiliser l'authentification multi-facteurs (MFA) réduit l'impact si les identifiants sont compromis.
* **Claviers Virtuels :** Utiliser le clavier virtuel pour la saisie de données sensibles peut contourner certains keyloggers matériels et logiciels.
* **Sensibilisation à l'Ingénierie Sociale :** Éduquer les utilisateurs sur les risques de phishing et de téléchargements non sollicités.
* **Analyse Comportementale :** Les solutions de sécurité qui surveillent les comportements anormaux du système peuvent identifier l'activité d'un keylogger, même inconnu.

---

Comprendre les keyloggers, c'est comprendre une facette cruciale de la menace persistante et de la surveillance. C'est en maîtrisant ces mécanismes que l'on peut développer des défenses robustes.
