# 📌 Tableau complet `wget`

## 🔹 Paramètres

| Type       | Commande / Paramètre        | Description                                      |
|------------|-----------------------------|--------------------------------------------------|
| Paramètre  | `-V, --version`             | Affiche la version de wget et quitte             |
| Paramètre  | `-h, --help`                | Affiche l’aide et quitte                         |
| Paramètre  | `-b, --background`          | Exécute wget en arrière-plan                     |
| Paramètre  | `-q, --quiet`               | Mode silencieux (pas de sortie)                  |
| Paramètre  | `-v, --verbose`             | Mode verbeux (par défaut)                        |
| Paramètre  | `-nv, --no-verbose`         | Moins de détails que verbose                     |
| Paramètre  | `-o fichier`                | Écrit les logs dans un fichier                   |
| Paramètre  | `-a fichier`                | Ajoute les logs dans un fichier                  |
| Paramètre  | `-i fichier`                | Lit les URL à télécharger depuis un fichier      |
| Paramètre  | `--limit-rate=quantité`     | Limite le débit de téléchargement                |
| Paramètre  | `-t nombre`                 | Nombre de tentatives en cas d’échec              |
| Paramètre  | `--timeout=secondes`        | Durée maximale avant expiration                  |
| Paramètre  | `-O fichier`                | Enregistre sous le nom indiqué                   |
| Paramètre  | `-P répertoire`             | Enregistre dans un répertoire spécifique         |
| Paramètre  | `-c, --continue`            | Reprend un téléchargement interrompu             |
| Paramètre  | `--no-check-certificate`    | Ignore la vérification SSL                       |
| Paramètre  | `--user=nom`                | Nom d’utilisateur pour l’authentification        |
| Paramètre  | `--password=motdepasse`     | Mot de passe pour l’authentification             |
| Paramètre  | `-r, --recursive`           | Téléchargement récursif                          |
| Paramètre  | `-l niveau`                 | Profondeur de récursivité                        |
| Paramètre  | `-np, --no-parent`          | Ne pas remonter au répertoire parent             |
| Paramètre  | `-m, --mirror`              | Mode miroir (`-r -N -l inf -nr`)                 |
| Paramètre  | `-N, --timestamping`        | Télécharge uniquement si plus récent             |
| Paramètre  | `--random-wait`             | Attente aléatoire entre téléchargements          |
| Paramètre  | `--proxy=on/off`            | Active ou désactive le proxy                     |
| Paramètre  | `--user-agent=UA`           | Spécifie un user-agent personnalisé              |
| Paramètre  | `--header="clé: valeur"`    | Ajoute un en-tête HTTP                           |
| Paramètre  | `--referer=URL`             | Spécifie l’URL référente                         |
| Paramètre  | `--no-clobber`              | N’écrase pas les fichiers existants              |

## 🔹 Exemples

| Type    | Commande / Exemple                                                                 | Description                                      |
|---------|------------------------------------------------------------------------------------|--------------------------------------------------|
| Exemple | `wget http://exemple.com/fichier.zip`                                              | Télécharge un fichier simple                     |
| Exemple | `wget -O fichier_local.zip http://exemple.com/fichier.zip`                         | Télécharge et enregistre sous un nom personnalisé|
| Exemple | `wget -P /chemin/dossier http://exemple.com/fichier.zip`                           | Télécharge dans un répertoire spécifique         |
| Exemple | `wget -c http://exemple.com/fichier.zip`                                           | Reprend un téléchargement interrompu             |
| Exemple | `wget -i urls.txt`                                                                 | Télécharge tous les fichiers listés dans urls.txt|
| Exemple | `wget -r -np http://exemple.com/repertoire/`                                       | Récursif sans remonter au parent                 |
| Exemple | `wget -m http://exemple.com/`                                                      | Crée un miroir complet du site                   |
| Exemple | `wget --limit-rate=200k http://exemple.com/fichier.zip`                            | Limite la vitesse à 200 KB/s                     |
| Exemple | `wget --user=utilisateur --password=secret http://exemple.com/secure.zip`          | Télécharge avec authentification                 |
| Exemple | `wget --no-check-certificate https://exemple.com/fichier.zip`                      | Ignore les erreurs SSL                           |
| Exemple | `wget --user-agent="Mozilla/5.0" http://exemple.com/fichier.zip`                   | Change l'user-agent utilisé                      |
| Exemple | `wget --header="Authorization: Bearer TOKEN" http://exemple.com/data`              | Ajoute un en-tête HTTP personnalisé              |
| Exemple | `wget -r -l 3 --random-wait http://exemple.com/`                                   | Récursif (profondeur 3) avec délais aléatoires   |
