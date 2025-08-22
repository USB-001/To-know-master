# Hashcat 


* **Tous les types de hash supportés**
* **Tous les modes d'attaque**
* **Des exemples pratiques pour chaque scénario**
* **Des conseils avancés pour optimiser les performances**
* **Des ressources pour obtenir des wordlists efficaces**
* **A la fin tu retrouvera un fichier ( rockYou.txt ) il quantien une grande generation de password**

---



## 📌 Introduction

Hashcat est un outil open-source puissant de récupération de mots de passe. Il supporte plusieurs centaines de types de hash, utilise le GPU pour accélérer les calculs et permet différentes méthodes d'attaque :

* Attaque par dictionnaire
* Attaque combinée (2 dictionnaires)
* Attaque par masque (brute-force ciblé)
* Attaque hybride (dictionnaire + masque ou masque + dictionnaire)
* Application de règles et transformations

Hashcat est compatible avec MD5, SHA1, SHA256, SHA512, NTLM, bcrypt, md5crypt, SHA512crypt, LM, SHA256crypt et bien d'autres.

---

## 🛠 Syntaxe de Base

```bash
hashcat [options]... hashfile [wordlist|mask|directory]
```

* `hashfile` : fichier contenant les hash à cracker
* `wordlist` : fichier de mots pour attaque par dictionnaire
* `mask` : modèle de caractères pour brute-force ciblé
* `directory` : dossier contenant plusieurs fichiers de hash

---

## 1️⃣ Types de Hash (`-m`)

| Mode | Hash        |
| ---- | ----------- |
| 0    | MD5         |
| 100  | SHA1        |
| 1400 | SHA256      |
| 1700 | SHA512      |
| 1000 | NTLM        |
| 3200 | bcrypt      |
| 1800 | SHA512crypt |
| 500  | md5crypt    |
| 3000 | LM          |
| 1100 | SHA256crypt |

> Pour la liste complète des modes : `hashcat --help | grep -i "hash mode"`

---

## 2️⃣ Modes d'Attaque (`-a`)

| Mode | Description                |
| ---- | -------------------------- |
| 0    | Dictionnaire               |
| 1    | Combiné (2 dictionnaires)  |
| 3    | Masque / brute-force ciblé |
| 6    | Hybride Dico + Masque      |
| 7    | Hybride Masque + Dico      |

---

## 3️⃣ Options Importantes

| Option                    | Description                                 |
| ------------------------- | ------------------------------------------- |
| `-o cracked.txt`          | Fichier de sortie des mots de passe trouvés |
| `--username`              | Ignore le nom d’utilisateur dans le hash    |
| `-w 3`                    | Profil de performance (0 à 4)               |
| `--status`                | Affiche le statut en temps réel             |
| `--status-timer=10`       | Mise à jour du statut toutes les 10s        |
| `--session=mySession`     | Sauvegarde et reprend une session           |
| `--restore`               | Reprend une session interrompue             |
| `--potfile-path hash.pot` | Spécifie un fichier pot personnalisé        |
| `--outfile-format=3`      | Définit le format de sortie (hash\:plain)   |
| `-r rules/best64.rule`    | Applique une règle de transformation        |
| `-i`                      | Mode incrémental pour masque (`?a?a?a...`)  |
| `--gpu-temp-disable`      | Désactive la limite de température GPU      |

---

## 4️⃣ Masques et Caractères Spéciaux

| Code    | Description                                       |
| ------- | ------------------------------------------------- |
| `?l`    | lettre minuscule (a-z)                            |
| `?u`    | lettre majuscule (A-Z)                            |
| `?d`    | chiffre (0-9)                                     |
| `?s`    | caractère spécial                                 |
| `?a`    | tout (lettres + chiffres + spéciaux)              |
| `?1 ?2` | caractères personnalisés définis par `-1` et `-2` |

**Exemples de masques avancés :**

```bash
# 4 lettres minuscules + 2 chiffres
hashcat -m 0 -a 3 hashes.txt ?l?l?l?l?d?d

# 3 chiffres (PIN)
hashcat -m 0 -a 3 hashes.txt ?d?d?d

# 4 caractères mélange lettres et chiffres
hashcat -m 0 -a 3 hashes.txt ?1?1?1?1 -1 ?l?d
```

---

## 5️⃣ Exemples d’Attaques

1. **Attaque dictionnaire simple**

```bash
hashcat -m 0 -a 0 hashes.txt wordlist.txt
```

2. **Attaque par masque brute-force**

```bash
hashcat -m 100 -a 3 hashes.txt ?l?l?l?l?d?d
```

3. **Attaque hybride Dico + Masque**

```bash
hashcat -m 1000 -a 6 hashes.txt wordlist.txt ?d?d?d
```

4. **Attaque combinée 2 dictionnaires**

```bash
hashcat -m 1400 -a 1 hashes.txt dico1.txt dico2.txt
```

5. **Application de règles**

```bash
hashcat -m 0 -a 0 hashes.txt wordlist.txt -r rules/best64.rule
```

6. **Reprise de session**

```bash
hashcat --session=mySession --restore
```

---

## 6️⃣ Statistiques et Monitoring

| Option         | Description                            |
| -------------- | -------------------------------------- |
| `--show`       | Affiche les mots de passe déjà trouvés |
| `--speed-only` | Affiche uniquement les performances    |
| `--benchmark`  | Teste performances GPU/CPU             |
| `--status`     | Affiche le statut en temps réel        |

---

## 7️⃣ Conseils Avancés

* Commencer par attaque **dictionnaire + règles** avant brute-force pure
* Toujours tester la performance GPU avec `--benchmark`
* Sauvegarder les sessions avec `--session` pour ne jamais perdre le progrès
* Adapter les masques aux formats connus ou supposés des mots de passe
* Utiliser des ensembles personnalisés (`-1`, `-2`) pour optimiser les combinaisons
* Vérifier régulièrement les résultats avec `--show`

---

## 8️⃣ Ressources pour Wordlists

### 📘 Wordlists Populaires

* **Rockyou** : Une des wordlists les plus utilisées, contenant environ 14 millions de mots de passe.
* **SecLists** : Une collection complète de wordlists pour différents types de tests.
* **Passphrase Wordlist** : Contient plus de 20 millions de phrases, idéal pour tester des passphrases. ([Medium][1], [GitHub][2])

### 🔧 Générer des Wordlists Personnalisées

* **Crunch** : Outil pour générer des wordlists personnalisées selon des critères spécifiques.&#x20;
* **Hashcat Rules** : Utiliser les règles de Hashcat pour transformer une liste de mots en une nouvelle liste adaptée. ([Medium][3])

---

## 9️⃣ Ressources Complémentaires

* [Documentation officielle de Hashcat](https://hashcat.net/wiki/)
* [Forum de la communauté Hashcat](https://hashcat.net/forum/)
* [Dépôt GitHub de Hashcat](https://github.com/hashcat/hashcat)

---

## 🔄 Résumé Pratique (Révision Rapide)

```bash
hashcat -m <hash> -a <mode> hashes.txt wordlist.txt
```

* **Modes attaque** : 0=dico, 1=combiné, 3=masque, 6=hybride dico+masque, 7=hybride masque+dico
* **Options clés** : -o, --username, --status, -r rules/, -i, --restore, --session
* **Masques** : ?l, ?u, ?d, ?s, ?a, ?1 custom
* **Monitoring** : --show, --benchmark, --speed-only

---


[1]: https://medium.com/%40ankitsinha81195_47457/creating-custom-wordlists-from-hashcat-27df77ee6d6f?utm_source=chatgpt.com "Creating Custom Wordlists from Hashcat | by Ankitsinha"
[2]: https://github.com/initstring/passphrase-wordlist?utm_source=chatgpt.com "Passphrase wordlist and hashcat rules for offline cracking ..."
[3]: https://medium.com/%40cuncis/building-unique-wordlists-with-crunch-1ca49f1f188b?utm_source=chatgpt.com "Building Unique Wordlists with Crunch | by Cuncis"







---

NB : sur wireshark sais possible de trouver un hash


<img width="630" height="468" alt="image" src="https://github.com/user-attachments/assets/59d62d97-dd1c-4326-bed1-b67772b88561" />
