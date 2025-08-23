
---

### **🔗 Sommaire : Votre Outil de Navigation**

| Outil | Description | Efficacité |
| :--- | :--- | :--- |
| **RKHunter** | Scanner de rootkits et backdoors. | ⭐️⭐️⭐️⭐️ (Très efficace) |
| **Chkrootkit** | Scanner de rootkits simple et rapide. | ⭐️⭐️⭐️ (Efficace) |
| **ClamAV** | Antivirus open-source pour malwares. | ⭐️⭐️⭐️ (Spécialisé) |
| **Malware Detect** | Détection de malwares en temps réel. | ⭐️⭐️⭐️⭐️ (Haut niveau) |
| **Lynis** | Outil d'audit et de renforcement du système. | ⭐️⭐️⭐️⭐️⭐️ (Essentiel) |
| **Tiger (TIGER)** | Analyse statique de configuration. | ⭐️⭐️⭐️⭐️ (Puissant) |
| **AIDE** | Vérificateur d'intégrité de fichiers. | ⭐️⭐️⭐️⭐️⭐️ (Excellente) |
| **Tripwire** | Système de détection d'intrusions (IDS). | ⭐️⭐️⭐️⭐️ (Avancé) |
| **Snort** | Système de détection d'intrusions réseau (NIDS). | ⭐️⭐️⭐️⭐️⭐️ (Expert) |
| **Fail2ban** | Protection contre les attaques par force brute. | ⭐️⭐️⭐️⭐️ (Préventif) |



-----


### **1. 🛡️ Détection des Rootkits et des Malwares**

Ces outils sont votre première ligne de défense contre les logiciels malveillants dissimulés sur votre système.

#### **RKHunter (Rootkit Hunter)**

  * **Définition :** Un scanner de rootkits et de backdoors qui vérifie l'intégrité de vos fichiers système et recherche des signatures de menaces.
  * **Quand l'utiliser :** Lors d'un audit de sécurité régulier ou après une suspicion d'intrusion.
  * **Commandes Complètes :**
    ```bash
    # Installation sur les systèmes Debian/Ubuntu
    sudo apt update
    sudo apt install rkhunter

    # Mise à jour de la base de données de signatures (indispensable)
    # Effectuez-le avant chaque scan pour une détection optimale
    sudo rkhunter --update

    # Mise à jour des propriétés des fichiers pour éviter les fausses alertes (après une mise à jour système par exemple)
    sudo rkhunter --propupd

    # Lancer un scan complet du système
    sudo rkhunter --check

    # Lancer un scan avec des options spécifiques
    sudo rkhunter --check --rwo           # N'affiche que les avertissements
    sudo rkhunter --check --nolog         # Ne crée pas de journal
    sudo rkhunter --check --bindir /usr/bin # Scanne un répertoire binaire spécifique
    sudo rkhunter --check --skip-checks=suspscan,port # Saute des vérifications spécifiques (ex: ports)
    ```

#### **ClamAV (Clam AntiVirus)**

  * **Définition :** Un antivirus open source qui détecte une grande variété de virus, chevaux de Troie et malwares.
  * **Quand l'utiliser :** Pour scanner des répertoires de serveurs web, des dossiers de courriels ou n'importe quel fichier suspect.
  * **Commandes Complètes :**
    ```bash
    # Installation du scanner et du service de mise à jour
    sudo apt install clamav clamav-daemon

    # Mettre à jour la base de données des signatures de virus
    sudo freshclam

    # Scanne de manière récursive le dossier personnel
    clamscan -r --infected --recursive /home/utilisateur
    # Options :
    # -r, --recursive : scannera les sous-répertoires
    # --infected : n'affiche que les fichiers infectés
    ```

#### **Chkrootkit**

  * **Définition :** Un scanner de rootkits simple et rapide, idéal pour une vérification de routine.
  * **Quand l'utiliser :** Comme un deuxième avis ou pour un contrôle rapide de l'état de votre système.
  * **Commandes Complètes :**
    ```bash
    # Installation
    sudo apt install chkrootkit

    # Lancer un scan rapide
    sudo chkrootkit

    # Scan en mode verbeux (plus de détails sur le processus)
    sudo chkrootkit -v
    ```

-----

### **2. 🔍 Audit et Renforcement du Système**

Ces outils ne cherchent pas d'intrusions, mais auditent votre configuration pour identifier les failles de sécurité avant qu'elles ne soient exploitées.

#### **Lynis**

  * **Définition :** Un auditeur de sécurité et un outil de durcissement (hardening) du système qui effectue des centaines de tests.
  * **Quand l'utiliser :** Régulièrement, pour obtenir un rapport détaillé des faiblesses de votre configuration et suivre les recommandations de durcissement.
  * **Commandes Complètes :**
    ```bash
    # Installation
    sudo apt install lynis

    # Lancer un audit complet et générer un rapport
    sudo lynis audit system

    # Auditer avec des options de personnalisation
    sudo lynis --check-all         # Exécute tous les tests de sécurité disponibles
    sudo lynis audit system --cronjob --warnings-only # Idéal pour les tâches planifiées
    ```

-----

### **3. 📂 Surveillance en Temps Réel et Intégrité**

Ces outils surveillent activement votre système pour détecter des activités suspectes, des modifications de fichiers ou des tentatives de connexion.

#### **AIDE (Advanced Intrusion Detection Environment)**

  * **Définition :** Un vérificateur d'intégrité de fichiers qui crée une "photo" de votre système et vous alerte en cas de modifications inattendues.
  * **Quand l'utiliser :** Pour surveiller l'intégrité des fichiers système critiques (binaires, configurations).
  * **Commandes Complètes :**
    ```bash
    # Installation
    sudo apt install aide

    # Créer la base de données de référence (à faire sur un système sain !)
    sudo aideinit
    sudo mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db

    # Lancer une vérification pour détecter les modifications par rapport à la base de données
    sudo aide --check

    # Mettre à jour la base de données après des modifications légitimes
    sudo aide --update
    ```

#### **Fail2ban**

  * **Définition :** Un outil de prévention qui surveille les logs et bloque les adresses IP effectuant des tentatives de connexion répétées et infructueuses (attaques par force brute).
  * **Quand l'utiliser :** Toujours actif sur un serveur public pour protéger les services comme SSH, Apache ou Nginx.
  * **Commandes Complètes :**
    ```bash
    # Installation
    sudo apt install fail2ban

    # Démarrer et activer le service au démarrage du système
    sudo systemctl start fail2ban
    sudo systemctl enable fail2ban

    # Afficher le statut de l'outil et de ses "jails"
    sudo fail2ban-client status
    sudo fail2ban-client status sshd # Statut pour un service spécifique (ex: SSH)
    ```

-----

### **4. 🚧 Mesures de Prévention Essentielles**

Ces actions sont aussi importantes que l'utilisation des outils de détection.

  * **Mises à Jour Régulières** : Maintenez votre système et toutes les applications à jour (`sudo apt update && sudo apt upgrade`).
  * **Principe du Moindre Privilège** : N'utilisez jamais le compte `root` pour les tâches quotidiennes. Utilisez `sudo` uniquement lorsque c'est nécessaire.
  * **Sauvegardes Régulières** : Sauvegardez vos données importantes sur un support externe pour pouvoir restaurer votre système en cas de compromission.
