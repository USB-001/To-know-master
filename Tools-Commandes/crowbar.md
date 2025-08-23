# 💡 Maîtriser Crowbar 
---
Bienvenue dans ce guide exhaustif sur Crowbar, un puissant outil de **force brute** inclus dans la distribution Kali Linux. Ce document est conçu pour les professionnels de la sécurité et les étudiants en pentesting qui souhaitent maîtriser toutes les fonctionnalités de cet outil pour les tests d'intrusion.

## 🛠️ Qu'est-ce que Crowbar ?

Crowbar est un outil de **force brute** qui se spécialise dans l'attaque de services utilisant le protocole RDP (Remote Desktop Protocol). Contrairement à d'autres outils de force brute plus génériques, Crowbar est optimisé pour les connexions RDP, ce qui le rend particulièrement efficace pour deviner les identifiants de connexion (nom d'utilisateur et mot de passe).

-----

## 🚀 Installation et Utilisation de Base

Crowbar est pré-installé dans Kali Linux. Vous n'avez donc pas besoin de l'installer manuellement. Pour lancer l'outil, ouvrez un terminal et tapez simplement `crowbar`.

### Syntaxe de Base

La syntaxe générale pour Crowbar est la suivante :

```bash
crowbar -b <protocole> -s <cible> -U <fichier_utilisateurs> -C <fichier_mots_de_passe>
```

  * **`-b <protocole>`** : Spécifie le protocole à attaquer. Pour RDP, utilisez `rdp`.
  * **`-s <cible>`** : L'adresse IP ou le nom d'hôte de la machine cible.
  * **`-U <fichier_utilisateurs>`** : Le chemin vers un fichier contenant une liste de noms d'utilisateurs.
  * **`-C <fichier_mots_de_passe>`** : Le chemin vers un fichier contenant une liste de mots de passe.

### Exemple Simple

Imaginons que vous ayez un fichier `users.txt` avec des noms d'utilisateurs et un fichier `passwords.txt` avec des mots de passe. Voici comment vous lanceriez une attaque de force brute contre un serveur RDP situé à `192.168.1.100` :

```bash
crowbar -b rdp -s 192.168.1.100 -U users.txt -C passwords.txt
```

-----

## ⚙️ Options et Techniques Avancées

Pour devenir un maître de Crowbar, vous devez connaître ses options plus avancées qui permettent d'affiner vos attaques.

### 🎯 Spécifier le Port

Par défaut, Crowbar utilise le port standard pour RDP (3389). Si la cible utilise un port non standard, vous pouvez le spécifier avec l'option `-P`.

```bash
crowbar -b rdp -s 192.168.1.100 -P 3390 -U users.txt -C passwords.txt
```

### ⚡ Gérer la Concurrence

Pour accélérer l'attaque, Crowbar vous permet d'ajuster le nombre de threads simultanés. Augmenter le nombre de threads peut augmenter la vitesse, mais peut aussi surcharger le réseau ou le serveur cible. Utilisez l'option `-t` pour le nombre de threads.

```bash
crowbar -b rdp -s 192.168.1.100 -t 50 -U users.txt -C passwords.txt
```

### 🔒 Attaques avec un Seul Nom d'Utilisateur

Si vous connaissez le nom d'utilisateur mais pas le mot de passe, vous pouvez lancer une attaque ciblée en utilisant l'option `-u` au lieu d'un fichier.

```bash
crowbar -b rdp -s 192.168.1.100 -u admin -C passwords.txt
```

-----

## 📖 Création de Wordlists Efficaces

L'efficacité d'une attaque par force brute dépend directement de la qualité de vos listes de mots.

### ✍️ Créer des Listes Manuellement

Pour les attaques ciblées, il est souvent préférable de créer des wordlists personnalisées basées sur des informations que vous avez recueillies (nom de l'entreprise, noms de projets, dates importantes, etc.).

**Exemple de `users.txt` :**

```
admin
administrator
guest
service
jean-dupont
```

**Exemple de `passwords.txt` :**

```
password123
azerty
123456
Welcome!
Pa$$w0rd!
```

### 🤖 Utiliser des Générateurs de Wordlists

Des outils comme **Cewl** ou **Crunch** sont excellents pour générer des wordlists spécifiques.

  * **Cewl** : Récupère des mots à partir d'un site web.
    ```bash
    cewl -d 2 -m 5 -w passwords.txt https://exemple.com
    ```
  * **Crunch** : Génère des wordlists basées sur des modèles.
    ```bash
    crunch 8 8 -t @@d@@d@@ -o passwords.txt
    ```

-----

## ⚠️ Considérations et Éthique

L'utilisation de Crowbar, comme tout outil de pentesting, doit être effectuée de manière éthique et légale. N'utilisez Crowbar que sur des systèmes pour lesquels vous avez une autorisation explicite.

  * **Sécurité** : Les attaques par force brute peuvent déclencher des systèmes de verrouillage de compte ou des alertes de sécurité.
  * **Discrétion** : Crowbar, surtout avec un grand nombre de threads, peut générer un volume de trafic suspect. Soyez conscient des systèmes de détection d'intrusion (IDS/IPS).
  * **Cadre légal** : Effectuez toujours vos tests dans le cadre d'un contrat ou d'une autorisation signée.

## 📈 Conseils pour l'Optimisation de Vos Attaques

1.  **Reconnaissance (OSINT)** : Avant de lancer Crowbar, effectuez une reconnaissance approfondie. Plus vous avez d'informations sur la cible, plus vos wordlists seront précises et votre attaque aura de chances de réussir.

2.  **Petites listes, gros succès** : Une petite liste de mots de passe très ciblée est souvent plus efficace qu'une énorme liste générique.

3.  **Triage des services** : Assurez-vous que le service RDP est bien actif et accessible avant de lancer l'attaque. Utilisez des outils comme `nmap` pour le vérifier.

    ```bash
    nmap -p 3389 192.168.1.100
    ```

-----
