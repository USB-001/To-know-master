# 🛠️ Outils de Scan de Vulnérabilités 🛠️

---

Ces outils sont des incontournables pour quiconque souhaite explorer ou se spécialiser dans la détection de failles de sécurité. Ils sont variés et chacun a ses forces pour débusquer les vulnérabilités dans "tout ce qui vous entoure", du simple site web à l'infrastructure réseau complexe.

---

## 🛡️ Nessus

Nessus est un **scanner de vulnérabilités** commercial, reconnu pour sa puissance et sa large couverture. Développé par Tenable, il est un pilier des audits de sécurité professionnels.

### 🕰️ Obsolète ?
Non, absolument pas. Nessus est constamment mis à jour et reste un leader sur le marché des scanners de vulnérabilités. Il bénéficie d'une R&D active et s'adapte aux nouvelles menaces.

### 🌐 Type de Plateforme
* **Systèmes d'exploitation :** Windows, Linux, macOS.
* **Architectures cibles :** Serveurs, postes de travail, équipements réseau (routeurs, switchs, firewalls), bases de données, applications web, cloud environments.

### 💥 Type de Vulnérabilités Supportées
Nessus couvre un spectre très large :
* **Vulnérabilités logicielles :** Logiciels obsolètes, bugs connus, configurations par défaut non sécurisées.
* **Mauvaises configurations :** Droits d'accès incorrects, services non sécurisés exposés.
* **Vulnérabilités web :** XSS, SQL Injection (bien qu'il ne soit pas un WAF), etc.
* **Conformité :** Scans pour les conformités PCI DSS, HIPAA, ISO 27001, etc.
* **Vulnérabilités de bases de données, de réseau.**

### 📈 Niveau d'Efficacité
Très élevé. Sa base de données de plugins (vulnérabilités) est massive et constamment mise à jour, offrant un taux de détection excellent. Il est réputé pour la précision de ses rapports.

---

## 🔓 OpenVAS (Open Vulnerability Assessment System)

OpenVAS, désormais connu sous le nom de Greenbone Vulnerability Management (GVM), est une **solution open-source et gratuite** de scan de vulnérabilités. C'est une excellente alternative pour ceux qui recherchent une solution puissante sans le coût d'une licence.

### 🕰️ Obsolète ?
Non. Greenbone (qui développe et maintient GVM/OpenVAS) est très actif et continue d'améliorer l'outil et sa base de données de vulnérabilités.

### 🌐 Type de Plateforme
* **Systèmes d'exploitation :** Principalement basé sur Linux (peut être installé via des packages ou des distributions spécialisées comme Kali Linux).
* **Architectures cibles :** Serveurs, stations de travail, équipements réseau, applications web, bases de données.

### 💥 Type de Vulnérabilités Supportées
Très similaire à Nessus en termes de couverture :
* **Vulnérabilités logicielles :** Logiciels obsolètes, failles de sécurité connues.
* **Mauvaises configurations.**
* **Vulnérabilités web génériques.**
* **Vulnérabilités réseau.**

### 📈 Niveau d'Efficacité
Élevé. Sa base de données de flux de vulnérabilités (NVTs - Network Vulnerability Tests) est fréquemment mise à jour. Il est très performant pour un outil gratuit.

---

## 🕸️ Nikto

Nikto est un **scanner de vulnérabilités de serveurs web** léger et rapide. Il est spécialisé dans la détection de problèmes spécifiques aux serveurs web et aux applications.

### 🕰️ Obsolète ?
Non. Bien qu'il soit plus ancien que d'autres, Nikto est toujours maintenu et utile pour des scans rapides et ciblés de serveurs web. Sa simplicité est sa force.

### 🌐 Type de Plateforme
* **Systèmes d'exploitation :** Indépendant, fonctionne sur la plupart des OS supportant Perl (Linux, macOS, Windows via Cygwin/WSL).
* **Architectures cibles :** Serveurs web (Apache, Nginx, IIS, etc.), CMS (WordPress, Joomla, etc.), interfaces web d'appareils (routeurs, caméras IP).

### 💥 Type de Vulnérabilités Supportées
Ciblé sur le web :
* **Fichiers et répertoires dangereux :** Fichiers de configuration exposés, backdoors, fichiers d'exemple.
* **Mauvaises configurations de serveurs web.**
* **Versions de logiciels de serveurs web obsolètes.**
* **Problèmes de configuration HTTP/HTTPS.**
* **Quelques injections (non aussi profondes que Burp Suite).**

### 📈 Niveau d'Efficacité
Modéré à élevé pour son domaine de spécialité. Il est excellent pour des checks rapides et trouver des problèmes évidents de configuration ou des fichiers exposés. Moins adapté pour des vulnérabilités logiques complexes.

---

## 🕷️ Burp Suite (Community/Pro)

Burp Suite est une **suite d'outils intégrés pour les tests de sécurité des applications web**. La version Community est gratuite, la version Pro est payante et offre des fonctionnalités avancées, notamment un scanner de vulnérabilités plus complet.

### 🕰️ Obsolète ?
Absolument pas. Burp Suite est l'outil de référence et le plus utilisé par les professionnels du pentest web. Il est constamment mis à jour par PortSwigger.

### 🌐 Type de Plateforme
* **Systèmes d'exploitation :** Windows, Linux, macOS.
* **Architectures cibles :** Applications web (sites web, APIs REST/SOAP, applications SPA), serveurs web interagissant avec ces applications.

### 💥 Type de Vulnérabilités Supportées
Très large pour les applications web :
* **OWASP Top 10 :** SQL Injection, XSS, Broken Authentication, Broken Access Control, Insecure Deserialization, etc.
* **Vulnérabilités logiques spécifiques à l'application.**
* **Problèmes de configuration de session, de cookies.**

### 📈 Niveau d'Efficacité
* **Community :** Modéré (scanner manuel + quelques audits passifs).
* **Pro :** Très élevé. Le scanner actif est très puissant et permet de trouver des vulnérabilités complexes qui échappent aux scanners automatisés simples. L'interception de proxy et les outils manuels sont indispensables.

---

## 😈 Metasploit Framework

Metasploit est un **framework d'exploitation** open-source, principalement utilisé pour le développement, le test et l'exécution d'exploits. Il ne s'agit pas d'un scanner de vulnérabilités à proprement parler, mais il permet de **vérifier l'exploitabilité** des vulnérabilités découvertes.

### 🕰️ Obsolète ?
Non. Metasploit est un outil fondamental en pentesting, maintenu par Rapid7, avec de nouveaux exploits et payloads ajoutés régulièrement.

### 🌐 Type de Plateforme
* **Systèmes d'exploitation :** Linux (Kali Linux intègre Metasploit), Windows, macOS.
* **Architectures cibles :** Pratiquement tous les systèmes et applications pour lesquels un exploit existe : serveurs, postes de travail, équipements réseau, applications tierces.

### 💥 Type de Vulnérabilités Supportées
Metasploit supporte l'exploitation de **vulnérabilités connues** pour lesquelles des modules d'exploit existent :
* **Vulnérabilités de logiciels (CVEs) :** Buffer overflows, exécution de code à distance, escalade de privilèges.
* **Vulnérabilités de services réseau.**
* **Attaques côté client (ingénierie sociale).**

### 📈 Niveau d'Efficacité
Très élevé pour l'exploitation. Il ne "trouve" pas les vulnérabilités par un scan passif, mais si une vulnérabilité est identifiée, Metasploit est l'outil de choix pour prouver son exploitabilité.



