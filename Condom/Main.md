# 💡  Détection de Virus et Sécurité sur Linux Level 1


-----

## 🔗 Sommaire Interactif : Votre Guide d'Apprentissage

| Outil | Description | Efficacité |
| :--- | :--- | :--- |
| **RKHunter** | Un scanner de rootkits et backdoors. Compare les signatures des fichiers. | ⭐️⭐️⭐️⭐️ (Très efficace) |
| **Chkrootkit** | Un second scanner de rootkits. Plus simple et plus rapide. | ⭐️⭐️⭐️ (Efficace) |
| **Lynis** | Un outil d'audit de sécurité et de hardening du système. | ⭐️⭐️⭐️⭐️⭐️ (Essentiel) |
| **AIDE** | Un vérificateur d'intégrité des fichiers pour détecter les altérations. | ⭐️⭐️⭐️⭐️⭐️ (Excellente) |

-----

➡️ [**Voir les commandes complètes de RKHunter**](https://www.google.com/search?q=%23rkhunter-section)

➡️ [**Voir les commandes complètes de Chkrootkit**](https://www.google.com/search?q=%23chkrootkit-section)

➡️ [**Voir les commandes complètes de Lynis**](https://www.google.com/search?q=%23lynis-section)

➡️ [**Voir les commandes complètes d'AIDE**](https://www.google.com/search?q=%23aide-section)

➡️ [**Liste et description des types de menaces**](https://www.google.com/search?q=%23types-de-menaces)

-----

## 🛡️ Scanners de Rootkits et Malwares

Ces outils sont spécialisés dans la recherche de rootkits et de programmes malveillants sophistiqués qui tentent de se cacher sur le système.

### \<a name="rkhunter-section"\>\</a\>1. RKHunter (Rootkit Hunter)

**Description** : RKHunter est un scanner de rootkits et de portes dérobées très populaire. Il fonctionne en comparant les signatures des fichiers système clés avec une base de données connue et en recherchant des incohérences.

#### **Mise en pratique : Commandes et options avancées**

  * **Installation et mise à jour des signatures :** Avant chaque scan, il est crucial de mettre à jour RKHunter pour qu'il reconnaisse les menaces les plus récentes.

    ```bash
    # Mise à jour de RKHunter
    sudo rkhunter --update

    # Mise à jour des propriétés des fichiers système (checksum, etc.)
    # C'est une étape cruciale pour éviter les fausses alertes
    sudo rkhunter --propupd
    ```

  * **Lancer un scan complet et analyser les résultats :**

    ```bash
    # Lancer l'analyse complète
    sudo rkhunter --check

    # Analyser le rapport complet stocké dans le fichier de log
    cat /var/log/rkhunter.log | less
    ```

  * **Options utiles pour la personnalisation du scan :**

    ```bash
    # Analyser uniquement les avertissements pour un rapport plus concis
    sudo rkhunter --check --rwo

    # Vérifier si les rootkits sont cachés en analysant les fichiers du système
    sudo rkhunter --check --check-files=rootkit

    # Lancer un scan en mode 'cronjob' (sans interaction) pour les tâches planifiées
    sudo rkhunter --check --cronjob
    ```

### \<a name="chkrootkit-section"\>\</a\>2. Chkrootkit

**Description** : Un autre scanner de rootkits. Il est plus simple et plus rapide que RKHunter, mais il détecte un nombre plus limité de rootkits. Il est souvent utilisé comme un second avis rapide.

#### **Mise en pratique : Commandes et options**

  * **Installation :**

    ```bash
    sudo apt install chkrootkit
    ```

  * **Analyse simple et rapide :**

    ```bash
    # Lancer le scan par défaut
    sudo chkrootkit
    ```

  * **Analyse en mode verbeux (plus de détails) :**

    ```bash
    sudo chkrootkit -v
    ```

-----

## 🔍 Scanners d'Audit de Sécurité

Ces outils ne recherchent pas seulement les logiciels malveillants, mais aussi les faiblesses de configuration qui pourraient être exploitées par des attaquants.

### \<a name="lynis-section"\>\</a\>1. Lynis

**Description** : Lynis est un puissant outil d'audit de sécurité. Il effectue des centaines de tests pour identifier les faiblesses du système, les erreurs de configuration et les menaces potentielles, et fournit des suggestions claires pour renforcer la sécurité.

#### **Mise en pratique : Commandes et options avancées**

  * **Installation et audit complet :**

    ```bash
    # Installation
    sudo apt install lynis

    # Lancer l'audit complet du système et générer un rapport
    sudo lynis audit system
    ```

    Le rapport de Lynis est extrêmement détaillé et inclut des suggestions de remédiation, ce qui en fait un outil parfait pour le durcissement du système.

  * **Options de personnalisation pour l'audit :**

    ```bash
    # Lancer un scan en mode rapide
    sudo lynis --quick

    # Spécifier un profil pour des tests plus spécifiques
    sudo lynis audit system --profile /etc/lynis/default.prf

    # Lancer un scan pour une utilisation en cron, en envoyant les rapports par email
    sudo lynis --cronjob --warnings-only
    ```

-----

## 📂 Vérificateurs d'Intégrité des Fichiers

Ces outils créent une "empreinte" de votre système et vous alertent de toute modification ultérieure.

### \<a name="aide-section"\>\</a\>1. AIDE (Advanced Intrusion Detection Environment)

**Description** : AIDE est un vérificateur d'intégrité de fichiers. Il crée une base de données cryptographique de l'état "sain" de votre système. Toute modification (ajout, suppression, altération) sera détectée lors d'un scan ultérieur.

#### **Mise en pratique : Commandes et options avancées**

  * **Installation et création de la base de données de référence :** C'est une étape cruciale qui doit être effectuée sur un système sain.

    ```bash
    # Installation
    sudo apt install aide

    # Création de la base de données initiale
    sudo aideinit

    # Renommer la base de données pour une utilisation future
    sudo mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db
    ```

  * **Lancer la vérification et mettre à jour la base de données :**

    ```bash
    # Lancer une vérification pour détecter les modifications
    sudo aide --check

    # Mettre à jour la base de données après avoir vérifié les modifications légitimes
    sudo aide --update
    ```

-----

## \<a name="types-de-menaces"\>\</a\>📋 Catégories de Menaces et Stratégies de Protection

Il est crucial de comprendre ce que vous cherchez à détecter pour mieux vous protéger.

  * **Les Rootkits**

      * **Description** : Un ensemble de logiciels qui permettent à un attaquant de maintenir un accès privilégié à un ordinateur tout en se cachant. Un rootkit peut masquer des fichiers, des processus ou des connexions réseau.
      * **Protection** : Utilisation de **RKHunter** et **Chkrootkit**. Mises à jour régulières du noyau et du système.

  * **Les Backdoors (Portes dérobées)**

      * **Description** : Un accès secret et non documenté qui contourne les mécanismes d'authentification normaux. Une backdoor peut être installée après une première intrusion ou exister dans un logiciel légitime.
      * **Protection** : Scanners de sécurité comme **Lynis** et **RKHunter**. Surveillance des logs de connexion.

  * **Les Malwares (Logiciels malveillants)**

      * **Description** : Terme générique pour tout logiciel nuisible. Il inclut les vers, les chevaux de Troie, les spywares, etc.
      * **Protection** : Utilisation d'antimalwares spécifiques pour Linux (comme **ClamAV**) et, surtout, l'application des bonnes pratiques : ne pas exécuter de fichiers suspects, ne pas télécharger depuis des sources non fiables.

  * **Attaques par Injection**

      * **Description** : Un attaquant injecte des données malveillantes (comme des commandes SQL ou shell) dans un programme vulnérable.
      * **Protection** : Ces attaques ne sont pas détectées par les scanners de malwares. La protection se fait par la **sécurisation du code** (validation des entrées utilisateur) et le **durcissement du système** (Lynis).

  * **Attaques par Infection de Fichiers**

      * **Description** : L'attaquant modifie des fichiers existants sur le système (souvent des binaires) pour y insérer du code malveillant.
      * **Protection** : Utilisation de **AIDE** pour vérifier l'intégrité des fichiers système. Vérification des checksums (MD5, SHA256) des fichiers téléchargés.

-----

## ✅ Mesures de Protection Essentielles (Prévention)

La détection est une chose, mais la prévention est la meilleure des défenses. Voici des mesures à prendre pour sécuriser votre système.

1.  **Mises à Jour Régulières** : Maintenez votre système et toutes les applications à jour (`apt update && apt upgrade`).
2.  **Principe du Moindre Privilège** : N'utilisez jamais le compte `root` pour les tâches quotidiennes. Utilisez `sudo` uniquement lorsque c'est nécessaire.
3.  **Audits de Système** : Exécutez régulièrement des scans avec **Lynis** pour identifier et corriger les mauvaises configurations.
4.  **Surveillance des Logs** : Vérifiez les logs du système (`/var/log`) pour détecter toute activité suspecte.
5.  **Sauvegardes Régulières** : Sauvegardez vos données importantes en cas de compromission.

En combinant ces outils et ces bonnes pratiques, vous créez une stratégie de sécurité robuste et multicouche pour protéger votre système Linux contre un large éventail de menaces.
