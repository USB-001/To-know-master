# 👽 PenTestKit !

Bienvenue dans le PenTestKit ! Ce répertoire est une collection de scripts et d'outils que j'ai rassemblés et organisés pour diverses phases d'un test d'intrusion. Que vous soyez en phase de reconnaissance, de balayage de ports, de bruteforce ou autre, vous trouverez ici de quoi vous aider.
* ⚠️RAPPEL⚠️ : Sessi na pas été partagé pour faire du mal , j ai partagé sa pour vous mètre dans le mindset d un black hat et de comprendre la logique de comment il fait pour atteindre a sais fin ! Pour votre bien et le bien de notre communauté j aimerai que aucun man ne sois fait avec sais template 

---

## 🔱 Arborescence du Projet

Voici l'organisation de ce kit, présentée comme si vous utilisiez une commande `tree` dans votre terminal :

```bash
.
├── PenTestKit
│   ├── ad
│   │   └── Readme.md
│   ├── auditing
│   │   └── parse-docker-bench-security-json-file.py
│   ├── automation
│   │   └── nmap_auto.sh
│   ├── cracking
│   │   ├── Readme.md
│   │   ├── anonymous-ftp.sh
│   │   ├── brute-force-ftp-hydra.sh
│   │   ├── brute-force-ftp-medusa.sh
│   │   ├── brute-force-ftp.sh
│   │   ├── brute-force-rdp-hydra.sh
│   │   ├── brute-force-smtp-hydra.sh
│   │   ├── brute-force-smtp-medusa.sh
│   │   ├── brute-force-ssh-hydra.sh
│   │   ├── brute-force-ssh-medusa.sh
│   │   ├── create-password-list-from-rockyou-with-policy.sh
│   │   ├── crunch-charset.sh
│   │   ├── crunch-pattern.sh
│   │   ├── generate-wordlist-from-site.sh
│   │   ├── generate-wordlist.sh
│   │   ├── open-relay-smtp.sh
│   │   ├── oracle-login.sh
│   │   ├── smtp-users-enumeration.sh
│   │   └── ssh-bf.sh
│   ├── enumeration
│   │   └── citrix.list
│   ├── firewall
│   │   ├── extract-country-from-list-subnets.py
│   │   └── subnetslist.example
│   ├── generate-scripts-lists
│   │   ├── dirb-generate-scan.sh
│   │   ├── eyewitness-generate-url-list.sh
│   │   ├── generate-tcp-full-scan-from-live-hosts-fast-noping-nodns.sh
│   │   ├── generate-tcp-srv-scan-from-open-ports-fast-noping-nodns.sh
│   │   ├── generate-tcp-srv-scan-from-open-ports-noping-nodns.sh
│   │   ├── generate-tcp-srv-scan-from-open-ports-noping.sh
│   │   ├── generate-tcp-top1000-scan-from-live-hosts-fast-noping-nodns.sh
│   │   ├── generate-udp-full-scan-from-live-hosts-fast-noping-nodns.sh
│   │   ├── generate-udp-srv-scan-from-open-ports-fast-noping-nodns.sh
│   │   ├── generate-udp-srv-scan-from-open-ports-noping-nodns.sh
│   │   ├── generate-udp-srv-scan-from-open-ports-noping.sh
│   │   └── generate-udp-top1000-scan-from-live-hosts-fast-noping-nodns.sh
│   ├── grep
│   │   ├── grep-host-services-for-excel.sh
│   │   ├── grep-host-services.sh
│   │   ├── grep-list-hosts-and-open-ports-to-csv.sh
│   │   ├── grep-list-hosts-and-open-ports-to-matrix.sh
│   │   ├── grep-list-hosts-and-open-ports-to-txt.sh
│   │   ├── grep-list-hosts-and-open-ports.sh
│   │   ├── grep-list-hosts-having-open-ports.sh
│   │   ├── grep-list-hosts-open-ports-and-services-to-matrix.sh
│   │   ├── grep-list-hosts-open-ports-and-services-to-txt.sh
│   │   ├── grep-unique-hosts-with-open-ports-comma.sh
│   │   ├── grep-unique-live-hosts-comma.sh
│   │   ├── grep-unique-live-hosts-having-more-than-one-port-open.sh
│   │   ├── grep-unique-live-hosts.sh
│   │   ├── grep-unique-open-ports-comma.sh
│   │   ├── grep-unique-open-ports.sh
│   │   ├── grep-web-servers-by-knownports.sh
│   │   ├── grep-web-servers-to-links-txt.sh
│   │   ├── grep-web-servers-to-links.sh
│   │   └── grep-web-servers.sh
│   ├── ldap
│   │   ├── scan-enum4linux.sh
│   │   └── scan-ldapsearch.sh
│   ├── live-hosts
│   │   ├── discover-live-hosts-ack-from-list.sh
│   │   ├── discover-live-hosts-ack.sh
│   │   ├── discover-live-hosts-all-debug.sh
│   │   ├── discover-live-hosts-all.sh
│   │   ├── discover-live-hosts-icmp-echo-from-list.sh
│   │   ├── discover-live-hosts-icmp-echo.sh
│   │   ├── discover-live-hosts-netmask-request-discovery.sh
│   │   ├── discover-live-hosts-oses.sh
│   │   ├── discover-live-hosts-protocol-ping-from-list.sh
│   │   ├── discover-live-hosts-protocol-ping.sh
│   │   ├── discover-live-hosts-sctp-from-list.sh
│   │   ├── discover-live-hosts-sctp.sh
│   │   ├── discover-live-hosts-syn-from-list.sh
│   │   ├── discover-live-hosts-syn.sh
│   │   ├── discover-live-hosts-tcp-internet.sh
│   │   ├── discover-live-hosts-timestamp-from-list.sh
│   │   ├── discover-live-hosts-timestamp.sh
│   │   ├── discover-live-hosts-top100.sh
│   │   ├── discover-live-hosts-udp-from-list.sh
│   │   ├── discover-live-hosts-udp-internet.sh
│   │   ├── discover-live-hosts-udp.sh
│   │   ├── discover-local-live-hosts-arpscan.sh
│   │   ├── discover-local-live-hosts-netbios.sh
│   │   ├── discover-local-live-hosts-netdiscover.sh
│   │   ├── discover-local-live-hosts-passively-p0f.sh
│   │   ├── ping-from-linux.sh
│   │   └── ping.sh
│   ├── m365
│   │   └── Readme.md
│   ├── metasploit
│   │   ├── binding.md
│   │   ├── multi-handler.md
│   │   └── payloads.md
│   ├── misc
│   │   ├── helpful-commands.md
│   │   ├── openvas.md
│   │   ├── port-forwarding.md
│   │   ├── print-top-tcp-ports.sh
│   │   ├── print-top-udp-ports.sh
│   │   ├── responds-to-ping.sh
│   │   ├── socat.md
│   │   ├── ssh.md
│   │   └── stunnel.md
│   ├── mobile
│   │   └── Readme.md
│   ├── nessus
│   │   ├── extract-info-nessus.md
│   │   └── group-nessus-vulnerabilities.sh
│   ├── oracle
│   │   ├── odat-passwordguesser.sh
│   │   ├── odat-ping.sh
│   │   ├── odat-sidguesser.sh
│   │   ├── odat-status.sh
│   │   ├── odat-tnspoison.sh
│   │   ├── odat-version.sh
│   │   ├── oracle-tnscmd-ping.sh
│   │   ├── oracle-tnscmd-version.sh
│   │   └── scanner.sh
│   ├── phishing
│   │   └── dnstwist.sh
│   ├── port-scanning
│   │   ├── tcp
│   │   │   ├── full
│   │   │   │   ├── tcp-ports-scan-full-delay-nc.sh
│   │   │   │   ├── tcp-ports-scan-full-delay-sequential-fulltcpcon.sh
│   │   │   │   ├── tcp-ports-scan-full-delay-sequential-noping-fulltcpcon.sh
│   │   │   │   ├── tcp-ports-scan-full-delay-sequential-noping.sh
│   │   │   │   ├── tcp-ports-scan-full-delay-sequential.sh
│   │   │   │   ├── tcp-ports-scan-full-fast-noping-nodns.sh
│   │   │   │   ├── tcp-ports-scan-full-maxrate-noping.sh
│   │   │   │   ├── tcp-ports-scan-full-maxrate.sh
│   │   │   │   ├── tcp-ports-scan-full-nodns.sh
│   │   │   │   ├── tcp-ports-scan-full-noping-nodns.sh
│   │   │   │   ├── tcp-ports-scan-full-noping.sh
│   │   │   │   ├── tcp-ports-scan-full-super-fast-noping-nodns.sh
│   │   │   │   ├── tcp-ports-scan-full-with-services-noping-nodns-bypass-ids-ips.sh
│   │   │   │   └── tcp-ports-scan-full.sh
│   │   │   ├── services
│   │   │   │   ├── tcp-ports-services-scan-top400-noping.sh
│   │   │   │   ├── tcp-services-fast-scan-noping.sh
│   │   │   │   ├── tcp-services-scan-noping.sh
│   │   │   │   ├── tcp-services-scan-top1000-noping.sh
│   │   │   │   └── tcp-services-super-fast-scan-noping.sh
│   │   ├── tcp-ports-scan-common-slow-noping-nodns-ratelimited-stealth.sh
│   │   ├── tcp-ports-scan-delay-nc.sh
│   │   ├── tcp-ports-scan-known-exposed-web.sh
│   │   ├── tcp-ports-scan-nc.sh
│   │   ├── tcp-ports-scan-top-stealth-paranoid.sh
│   │   ├── tcp-ports-scan-top-stealth.sh
│   │   ├── tcp-ports-scan-top1000-fast-noping-nodns.sh
│   │   ├── tcp-ports-scan-top1000-maxrate-noping.sh
│   │   ├── tcp-ports-scan-top1000-maxrate.sh
│   │   ├── tcp-ports-scan-top1000-nodns.sh
│   │   ├── tcp-ports-scan-top1000-noping-nodns.sh
│   │   ├── tcp-ports-scan-top1000-noping.sh
│   │   ├── tcp-ports-scan-top1000-slow-noping-nodns-ratelimited-stealth.sh
│   │   ├── tcp-ports-scan-top1000-slow-noping-nodns.sh
│   │   ├── tcp-ports-scan-top1000-suprt-fast-noping-nodns.sh
│   │   ├── tcp-ports-scan-top1000.sh
│   │   ├── tcp-ports-scan-top2000-noping-nodns.sh
│   │   └── tcp-scan-web-server.sh
│   └── udp
│       ├── full
│       │   ├── udp-ports-scan-full-fast-noping-nodns.sh
│       │   ├── udp-ports-scan-full-nodns.sh
│       │   ├── udp-ports-scan-full-noping-nodns.sh
│       │   ├── udp-ports-scan-full-noping.sh
│       │   ├── udp-ports-scan-full-super-fast-noping-nodns.sh
│       │   └── udp-ports-scan-full.sh
│       ├── services
│       │   ├── udp-services-fast-scan-noping.sh
│       │   ├── udp-services-scan-noping.sh
│       │   ├── udp-services-scan-top1000-noping.sh
│       │   ├── udp-services-scan-top400-noping.sh
│       │   └── udp-services-super-fast-scan-noping.sh
│       ├── udp-ports-scan-common-noping-nodns-slow-ratelimited-stealthy.sh
│       ├── udp-ports-scan-known-exposed-web.sh
│       ├── udp-ports-scan-top100-unicornscan.sh
│       ├── udp-ports-scan-top1000-fast-noping-nodns.sh
│       ├── udp-ports-scan-top1000-nodns.sh
│       ├── udp-ports-scan-top1000-noping-nodns-slow-ratelimited-sleathy.sh
│       ├── udp-ports-scan-top1000-noping-nodns.sh
│       ├── udp-ports-scan-top1000-noping.sh
│       ├── udp-ports-scan-top1000-super-fast-noping-nodns.sh
│       └── udp-ports-scan-top1000.sh
├── reconnaissance
│   ├── ftp-banner.sh
│   ├── hostname.sh
│   ├── ip.sh
│   ├── ips.sh
│   ├── mx.sh
│   ├── nameservers.sh
│   ├── shodan
│   │   ├── LICENSE
│   │   ├── README.md
│   │   ├── __init__.py
│   │   ├── constantes.py
│   │   └── shodanhat.py
│   ├── smtp-banner.sh
│   ├── web-reconnaissance.py
│   ├── webrecon.sh
│   ├── whois.sh
│   └── zone-transfer.sh
├── sip
│   ├── scanner-svwar.sh
│   └── sip-dos.sh
├── skid
│   ├── README.md
│   └── scan-external-ip-range.sh
├── smb
│   ├── null-session.sh
│   ├── scan-enum4linux.sh
│   ├── scan-execute-command.sh
│   ├── scan-list-contents.sh
│   ├── scan-nbtscan.sh
│   ├── scan-share-permissions.sh
│   └── scan-smbclient.sh
├── smtp
│   └── user-enum.sh
├── snmp
│   ├── community.lst
│   ├── discover.sh
│   ├── scan.sh
│   └── walk.sh
├── sqli
│   ├── mssql.md
│   └── sqlmap.md
├── ssl
│   ├── ssl-scan.sh
│   └── tlssled.sh
├── web
│   ├── banner-grabbing-curl-http-proxy.sh
│   ├── banner-grabbing-curl-http.sh
│   ├── banner-grabbing-nc-http.sh
│   ├── banner-grabbing-nc.sh
│   ├── banner-grabbing-nmap-built-in.sh
│   ├── banner-grabbing-nmap-script.sh
│   ├── banner-grabbing-wget-http.sh
│   ├── check-urls.py
│   ├── compare-post-data.py
│   ├── content-type-checker.py
│   ├── curl-delete.sh
│   ├── curl-get.sh
│   ├── curl-options-proxy.sh
│   ├── curl-options.sh
│   ├── curl-post.sh
│   ├── curl-put.sh
│   ├── curl-robots.sh
│   ├── curl-trace.sh
│   ├── dir-scanner-dirsearch-big.sh
│   ├── dir-scanner-dirsearch-medium.sh
│   ├── dir-scanner-ffuf-timeout.sh
│   ├── dir-scanner-ffuf.sh
│   ├── dir-scanner-fine-tuned.sh
│   ├── dir-scanner-gobuster.sh
│   ├── dir-scanner-proxy.sh
│   ├── dir-scanner.sh
│   ├── extract-urls.py
│   ├── eyewitness.sh
│   ├── headers-checker.py
│   ├── html-to-png-screenshot.sh
│   ├── lists
│   │   ├── big.list
│   │   └── common-content-types.list
│   ├── nikto-scan-proxy.sh
│   ├── nikto-scan-useragent-proxy.sh
│   ├── nikto-scan-useragent.sh
│   ├── nikto-scan.sh
│   ├── nikto.md
│   ├── robots-ssl.sh
│   ├── robots.sh
│   ├── screenshot.sh
│   ├── web-app-framework.sh
│   ├── web-headers-malformed-2.sh
│   ├── web-headers-malformed.sh
│   ├── web-headers-null.sh
│   ├── web-recon.sh
│   └── wordpress-scan.sh
├── wifi
│   ├── wifi.md
│   └── wpa2.md
└── windows
    ├── Readme.md
    └── wmi.md
```






# 🛡️ PenTestKit : Le Guide du Pentester pour Mieux Défendre ⚔️

Bienvenue dans le **PenTestKit** ! Ce dépôt est une ressource précieuse pour quiconque souhaite comprendre les mécanismes d'attaque afin de mieux sécuriser les systèmes. Ici, chaque script et chaque fichier est un fragment de connaissance offensive, conçu pour simuler des scénarios réels et ainsi renforcer vos compétences défensives.

Naviguez à travers les différentes sections pour explorer les outils et techniques utilisés par les attaquants, et apprenez à anticiper et contrer leurs mouvements. Le but est de penser comme un adversaire pour bâtir des défenses impénétrables.

---

## 📁 Arborescence et Contenu

Voici un aperçu structuré des répertoires et des scripts contenus dans ce kit. Chaque lien vous mènera directement au fichier sur GitHub.

---

### 🗂️ `PenTestKit/`

* **[`ad/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/ad)**
    * [`Readme.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/ad/Readme.md) : Informations spécifiques sur les techniques liées à Active Directory.

* **[`auditing/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/auditing)**
    * [`parse-docker-bench-security-json-file.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/auditing/parse-docker-bench-security-json-file.py) : Script Python pour analyser les résultats JSON de Docker Bench Security, souvent utilisé pour identifier des failles de configuration. En tant qu'attaquant, cela permet de repérer rapidement les vulnérabilités par défaut des conteneurs. Pour la défense, utilisez cet outil pour automatiser l'audit et patcher rapidement les erreurs.

* **[`automation/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/automation)**
    * [`nmap_auto.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/automation/nmap_auto.sh) : Automatise les scans Nmap. Un attaquant l'utiliserait pour une reconnaissance rapide et efficace des réseaux cibles. Pour une défense proactive, comprendre comment ces scans sont automatisés permet de détecter des activités de reconnaissance non autorisées.

* **[`cracking/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/cracking)**
    * [`Readme.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/Readme.md) : Informations et stratégies pour le cassage de mots de passe et l'authentification.
    * [`anonymous-ftp.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/anonymous-ftp.sh) : Tente de se connecter à un serveur FTP de manière anonyme. Un attaquant cherche des partages non sécurisés. Les défenseurs doivent s'assurer que l'accès FTP anonyme est désactivé, sauf si strictement nécessaire et configuré avec des droits très limités.
    * [`brute-force-ftp-hydra.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/brute-force-ftp-hydra.sh) : Effectue une attaque par force brute sur FTP avec Hydra. L'attaquant essaie de deviner les identifiants. Les défenseurs doivent mettre en place des politiques de mots de passe robustes, des verrous de compte après échecs, et des systèmes de détection d'intrusion (IDS) pour repérer ces tentatives.
    * [`brute-force-ftp-medusa.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/brute-force-ftp-medusa.sh) : Effectue une attaque par force brute sur FTP avec Medusa. Similaire à Hydra, c'est une autre tactique de test d'identifiants. Pour se protéger, les mêmes mesures que pour Hydra s'appliquent, avec une vigilance particulière sur les logs d'authentification.
    * [`brute-force-ftp.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/brute-force-ftp.sh) : Script générique de force brute FTP. Ce script aide à comprendre les principes de base d'une attaque par force brute. La défense doit se concentrer sur la limitation du taux d'authentification et l'utilisation de l'authentification par clé.
    * [`brute-force-rdp-hydra.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/brute-force-rdp-hydra.sh) : Attaque par force brute RDP avec Hydra. Les attaquants ciblent RDP en raison de son accès direct aux systèmes. Pour se protéger, utiliser des mots de passe complexes, l'authentification multi-facteurs (MFA) et limiter l'exposition de RDP à Internet.
    * [`brute-force-smtp-hydra.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/brute-force-smtp-hydra.sh) : Attaque par force brute SMTP avec Hydra. Les attaquants tentent de compromettre les comptes e-mail. Les défenseurs doivent utiliser la MFA pour les services e-mail et surveiller les tentatives de connexion suspectes.
    * [`brute-force-smtp-medusa.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/brute-force-smtp-medusa.sh) : Attaque par force brute SMTP avec Medusa. Similaire à Hydra. La protection implique une surveillance attentive et des politiques d'authentification strictes.
    * [`brute-force-ssh-hydra.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/brute-force-ssh-hydra.sh) : Attaque par force brute SSH avec Hydra. SSH est une cible privilégiée pour l'accès à distance. La défense passe par l'authentification par clé SSH, la désactivation de l'authentification par mot de passe, et le blocage des tentatives après plusieurs échecs.
    * [`brute-force-ssh-medusa.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/brute-force-ssh-medusa.sh) : Attaque par force brute SSH avec Medusa. Même logique que pour Hydra. Il est crucial d'implémenter des protections multicouches.
    * [`create-password-list-from-rockyou-with-policy.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/create-password-list-from-rockyou-with-policy.sh) : Crée une liste de mots de passe à partir de Rockyou.txt en appliquant une politique. Utile pour les attaquants pour affiner leurs listes de mots de passe. Pour les défenseurs, cela souligne l'importance d'utiliser des mots de passe uniques et complexes qui ne se trouvent pas dans les listes courantes.
    * [`crunch-charset.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/crunch-charset.sh) : Génère des listes de mots de passe basées sur des jeux de caractères spécifiques avec Crunch. Un attaquant peut cibler des politiques de mots de passe faibles. Les défenseurs doivent encourager des mots de passe longs avec une diversité de caractères.
    * [`crunch-pattern.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/crunch-pattern.sh) : Génère des listes de mots de passe basées sur des motifs spécifiques avec Crunch. Montre comment les attaquants peuvent deviner des mots de passe basés sur des informations connues (e.g., date de naissance, nom d'entreprise). La sensibilisation des utilisateurs et les politiques de mots de passe strictes sont essentielles.
    * [`generate-wordlist-from-site.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/generate-wordlist-from-site.sh) : Génère une liste de mots à partir d'un site web. Un attaquant utilise cela pour créer des dictionnaires personnalisés basés sur le contenu d'une cible. Les défenseurs doivent s'assurer que les informations sensibles ne sont pas exposées publiquement.
    * [`generate-wordlist.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/generate-wordlist.sh) : Génère une liste de mots de passe générique. Illustre une technique de base pour créer des listes de mots de passe. La défense doit adopter des politiques de mots de passe qui rendent ces listes inefficaces.
    * [`open-relay-smtp.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/open-relay-smtp.sh) : Teste un serveur SMTP pour voir s'il est un "open relay". Un attaquant exploite cela pour envoyer du spam ou des e-mails de phishing anonymement. Les défenseurs doivent configurer les serveurs SMTP pour qu'ils ne soient pas des open relays.
    * [`oracle-login.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/oracle-login.sh) : Tente de se connecter à une base de données Oracle. Les bases de données sont des cibles critiques. La défense doit implémenter des mots de passe robustes, des verrous de compte et des contrôles d'accès stricts.
    * [`smtp-users-enumeration.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/smtp-users-enumeration.sh) : Énumère les utilisateurs SMTP. Les attaquants utilisent cela pour trouver des noms d'utilisateur valides avant une attaque par force brute. Les défenseurs doivent désactiver l'énumération des utilisateurs SMTP.
    * [`ssh-bf.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/cracking/ssh-bf.sh) : Script de force brute SSH. Un autre exemple de script pour tester la robustesse des identifiants SSH. La protection inclut des clés SSH, des limites de tentatives et un filtrage IP.

* **[`enumeration/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/enumeration)**
    * [`citrix.list`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/enumeration/citrix.list) : Une liste de chemins ou de ressources couramment trouvées sur les systèmes Citrix. Les attaquants l'utilisent pour cibler des vulnérabilités connues dans les environnements Citrix. Les défenseurs doivent s'assurer que les systèmes Citrix sont mis à jour et configurés de manière sécurisée, en cachant ou protégeant les chemins sensibles.

* **[`firewall/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/firewall)**
    * [`extract-country-from-list-subnets.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/firewall/extract-country-from-list-subnets.py) : Extrait les pays à partir d'une liste de sous-réseaux. Les attaquants pourraient utiliser cela pour cibler des régions spécifiques ou pour l'évasion de géolocalisation. Les défenseurs peuvent l'utiliser pour mettre en place des règles de firewall basées sur la géolocalisation.
    * [`subnetslist.example`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/firewall/subnetslist.example) : Exemple de liste de sous-réseaux.

* **[`generate-scripts-lists/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/generate-scripts-lists)**
    * [`dirb-generate-scan.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/dirb-generate-scan.sh) : Génère des commandes Dirb pour scanner des répertoires web. Un attaquant automatise la recherche de chemins cachés. Les défenseurs doivent s'assurer que les répertoires sensibles sont protégés ou inaccessibles.
    * [`eyewitness-generate-url-list.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/eyewitness-generate-url-list.sh) : Génère une liste d'URLs pour Eyewitness (pour les captures d'écran). Les attaquants l'utilisent pour avoir une vue d'ensemble rapide des cibles web. Les défenseurs peuvent s'inspirer de cette technique pour identifier les surfaces d'attaque exposées.
    * [`generate-tcp-full-scan-from-live-hosts-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-tcp-full-scan-from-live-hosts-fast-noping-nodns.sh) : Génère des commandes Nmap pour un scan TCP complet rapide. L'attaquant cherche tous les ports ouverts. Les défenseurs doivent s'assurer qu'aucun port inutile n'est exposé et que les firewalls sont correctement configurés.
    * [`generate-tcp-srv-scan-from-open-ports-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-tcp-srv-scan-from-open-ports-fast-noping-nodns.sh) : Génère des commandes pour un scan de services TCP rapide à partir de ports ouverts. Les attaquants identifient les versions de services pour cibler des vulnérabilités. Les défenseurs doivent masquer les versions des services ou s'assurer qu'elles sont à jour.
    * [`generate-tcp-srv-scan-from-open-ports-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-tcp-srv-scan-from-open-ports-noping-nodns.sh) : Similaire au précédent, mais sans ping ni résolution DNS. Un attaquant utilise ces techniques pour rester discret. Les défenseurs doivent mettre en place une surveillance du trafic réseau.
    * [`generate-tcp-srv-scan-from-open-ports-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-tcp-srv-scan-from-open-ports-noping.sh) : Scan de services TCP sans ping.
    * [`generate-tcp-top1000-scan-from-live-hosts-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-tcp-top1000-scan-from-live-hosts-fast-noping-nodns.sh) : Génère un scan Nmap des 1000 ports TCP les plus courants. Les attaquants cherchent les services les plus probables. Les défenseurs doivent se concentrer sur la sécurisation des ports couramment exploités.
    * [`generate-udp-full-scan-from-live-hosts-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-udp-full-scan-from-live-hosts-fast-noping-nodns.sh) : Génère un scan UDP complet rapide. Les services UDP sont souvent oubliés par les défenseurs.
    * [`generate-udp-srv-scan-from-open-ports-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-udp-srv-scan-from-open-ports-fast-noping-nodns.sh) : Génère un scan de services UDP rapide.
    * [`generate-udp-srv-scan-from-open-ports-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-udp-srv-scan-from-open-ports-noping-nodns.sh) : Scan de services UDP sans ping ni DNS.
    * [`generate-udp-srv-scan-from-open-ports-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-udp-srv-scan-from-open-ports-noping.sh) : Scan de services UDP sans ping.
    * [`generate-udp-top1000-scan-from-live-hosts-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/generate-scripts-lists/generate-udp-top1000-scan-from-live-hosts-fast-noping-nodns.sh) : Génère un scan UDP des 1000 ports les plus courants. Les services UDP comme DNS, SNMP, et NTP peuvent être des points d'entrée si mal configurés.

* **[`grep/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/grep)**
    * [`grep-host-services-for-excel.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-host-services-for-excel.sh) : Extrait les services d'hôtes pour un formatage Excel. Un attaquant utilise cela pour organiser les données de reconnaissance. Les défenseurs peuvent s'en servir pour documenter leur propre inventaire de services.
    * [`grep-host-services.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-host-services.sh) : Extrait les services d'hôtes.
    * [`grep-list-hosts-and-open-ports-to-csv.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-list-hosts-and-open-ports-to-csv.sh) : Convertit la liste des hôtes et ports ouverts en CSV.
    * [`grep-list-hosts-and-open-ports-to-matrix.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-list-hosts-and-open-ports-to-matrix.sh) : Convertit en format matriciel.
    * [`grep-list-hosts-and-open-ports-to-txt.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-list-hosts-and-open-ports-to-txt.sh) : Convertit en fichier texte.
    * [`grep-list-hosts-and-open-ports.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-list-hosts-and-open-ports.sh) : Liste les hôtes et ports ouverts. Ces scripts de `grep` sont utilisés par les attaquants pour affiner et organiser les résultats de scan, rendant la phase de reconnaissance plus efficace. Les défenseurs peuvent utiliser des techniques similaires pour analyser leurs propres scans de vulnérabilités et identifier les lacunes.
    * [`grep-list-hosts-having-open-ports.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-list-hosts-having-open-ports.sh) : Liste les hôtes ayant des ports ouverts.
    * [`grep-list-hosts-open-ports-and-services-to-matrix.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-list-hosts-open-ports-and-services-to-matrix.sh) : Liste hôtes, ports et services en matriciel.
    * [`grep-list-hosts-open-ports-and-services-to-txt.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-list-hosts-open-ports-and-services-to-txt.sh) : Liste hôtes, ports et services en texte.
    * [`grep-unique-hosts-with-open-ports-comma.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-unique-hosts-with-open-ports-comma.sh) : Liste les hôtes uniques avec ports ouverts (séparés par des virgules).
    * [`grep-unique-live-hosts-comma.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-unique-live-hosts-comma.sh) : Liste les hôtes uniques vivants (séparés par des virgules).
    * [`grep-unique-live-hosts-having-more-than-one-port-open.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-unique-live-hosts-having-more-than-one-port-open.sh) : Liste les hôtes uniques ayant plus d'un port ouvert.
    * [`grep-unique-live-hosts.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-unique-live-hosts.sh) : Liste les hôtes uniques vivants.
    * [`grep-unique-open-ports-comma.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-unique-open-ports-comma.sh) : Liste les ports uniques ouverts (séparés par des virgules).
    * [`grep-unique-open-ports.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-unique-open-ports.sh) : Liste les ports uniques ouverts.
    * [`grep-web-servers-by-knownports.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-web-servers-by-knownports.sh) : Grep les serveurs web par ports connus.
    * [`grep-web-servers-to-links-txt.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-web-servers-to-links-txt.sh) : Convertit les serveurs web en liens texte.
    * [`grep-web-servers-to-links.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-web-servers-to-links.sh) : Convertit les serveurs web en liens.
    * [`grep-web-servers.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/grep/grep-web-servers.sh) : Grep les serveurs web.

* **[`ldap/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/ldap)**
    * [`scan-enum4linux.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/ldap/scan-enum4linux.sh) : Scanne un système Windows avec enum4linux pour énumérer les utilisateurs et les partages. Un attaquant cherche des informations sur l'AD et les comptes. Les défenseurs doivent s'assurer que les permissions sont minimales et que les informations sensibles ne sont pas énumérables.
    * [`scan-ldapsearch.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/ldap/scan-ldapsearch.sh) : Scanne un serveur LDAP avec ldapsearch. LDAP peut révéler des informations critiques sur l'infrastructure. Les défenseurs doivent sécuriser LDAP avec SSL/TLS et des ACL strictes.

* **[`live-hosts/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/live-hosts)**
    * [`discover-live-hosts-ack-from-list.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-ack-from-list.sh) : Découvre les hôtes vivants via des paquets ACK à partir d'une liste.
    * [`discover-live-hosts-ack.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-ack.sh) : Découvre les hôtes vivants via des paquets ACK.
    * [`discover-live-hosts-all-debug.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-all-debug.sh) : Découvre tous les hôtes vivants (mode debug).
    * [`discover-live-hosts-all.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-all.sh) : Découvre tous les hôtes vivants.
    * [`discover-live-hosts-icmp-echo-from-list.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-icmp-echo-from-list.sh) : Découvre les hôtes vivants via ICMP Echo à partir d'une liste.
    * [`discover-live-hosts-icmp-echo.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-icmp-echo.sh) : Découvre les hôtes vivants via ICMP Echo.
    * [`discover-live-hosts-netmask-request-discovery.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-netmask-request-discovery.sh) : Découvre les hôtes vivants via des requêtes de masque de réseau.
    * [`discover-live-hosts-oses.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-oses.sh) : Découvre les hôtes vivants et leurs OS. Ces scripts sont des outils de reconnaissance primordiaux pour un attaquant pour cartographier un réseau et identifier les cibles potentielles. Les défenseurs peuvent utiliser des IDS/IPS pour détecter ces activités de balayage ou désactiver la réponse aux requêtes de reconnaissance inutiles.
    * [`discover-live-hosts-protocol-ping-from-list.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-protocol-ping-from-list.sh) : Découvre les hôtes vivants via ping protocolaire à partir d'une liste.
    * [`discover-live-hosts-protocol-ping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-protocol-ping.sh) : Découvre les hôtes vivants via ping protocolaire.
    * [`discover-live-hosts-sctp-from-list.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-sctp-from-list.sh) : Découvre les hôtes vivants via SCTP à partir d'une liste.
    * [`discover-live-hosts-sctp.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-sctp.sh) : Découvre les hôtes vivants via SCTP.
    * [`discover-live-hosts-syn-from-list.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-syn-from-list.sh) : Découvre les hôtes vivants via SYN à partir d'une liste.
    * [`discover-live-hosts-syn.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-syn.sh) : Découvre les hôtes vivants via SYN.
    * [`discover-live-hosts-tcp-internet.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-tcp-internet.sh) : Découvre les hôtes vivants TCP sur Internet.
    * [`discover-live-hosts-timestamp-from-list.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-timestamp-from-list.sh) : Découvre les hôtes vivants via timestamp à partir d'une liste.
    * [`discover-live-hosts-timestamp.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-timestamp.sh) : Découvre les hôtes vivants via timestamp.
    * [`discover-live-hosts-top100.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-top100.sh) : Découvre les hôtes vivants via les 100 ports les plus courants.
    * [`discover-live-hosts-udp-from-list.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-udp-from-list.sh) : Découvre les hôtes vivants via UDP à partir d'une liste.
    * [`discover-live-hosts-udp-internet.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-udp-internet.sh) : Découvre les hôtes vivants UDP sur Internet.
    * [`discover-live-hosts-udp.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-live-hosts-udp.sh) : Découvre les hôtes vivants via UDP.
    * [`discover-local-live-hosts-arpscan.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-local-live-hosts-arpscan.sh) : Découvre les hôtes locaux vivants via ARP scan.
    * [`discover-local-live-hosts-netbios.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-local-live-hosts-netbios.sh) : Découvre les hôtes locaux vivants via NetBIOS.
    * [`discover-local-live-hosts-netdiscover.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-local-live-hosts-netdiscover.sh) : Découvre les hôtes locaux vivants via Netdiscover.
    * [`discover-local-live-hosts-passively-p0f.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/discover-local-live-hosts-passively-p0f.sh) : Découvre passivement les hôtes locaux vivants via p0f.
    * [`ping-from-linux.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/ping-from-linux.sh) : Exécute un ping depuis Linux.
    * [`ping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/live-hosts/ping.sh) : Exécute un ping simple.

* **[`m365/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/m365)**
    * [`Readme.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/m365/Readme.md) : Informations sur l'évaluation de la sécurité des environnements Microsoft 365.

* **[`metasploit/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/metasploit)**
    * [`binding.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/metasploit/binding.md) : Explication sur les "bind shells" avec Metasploit.
    * [`multi-handler.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/metasploit/multi-handler.md) : Explication du module `multi/handler` de Metasploit.
    * [`payloads.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/metasploit/payloads.md) : Détails sur les différents payloads Metasploit.

* **[`misc/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/misc)**
    * [`helpful-commands.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/misc/helpful-commands.md) : Commandes diverses et utiles.
    * [`openvas.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/misc/openvas.md) : Notes sur l'utilisation d'OpenVAS.
    * [`port-forwarding.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/misc/port-forwarding.md) : Explication sur le "port forwarding".
    * [`print-top-tcp-ports.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/misc/print-top-tcp-ports.sh) : Affiche les ports TCP les plus courants. Utile pour les attaquants pour affiner les scans. Les défenseurs peuvent s'assurer que ces ports sont particulièrement bien surveillés et sécurisés.
    * [`print-top-udp-ports.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/misc/print-top-udp-ports.sh) : Affiche les ports UDP les plus courants. Similaire aux ports TCP, les ports UDP nécessitent une attention particulière pour la défense.
    * [`responds-to-ping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/misc/responds-to-ping.sh) : Vérifie si un hôte répond au ping. Les attaquants l'utilisent pour vérifier la vivacité d'une cible. Les défenseurs peuvent configurer les firewalls pour ne pas répondre aux pings si ce n'est pas nécessaire.
    * [`socat.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/misc/socat.md) : Notes sur l'utilisation de Socat.
    * [`ssh.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/misc/ssh.md) : Notes sur SSH.
    * [`stunnel.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/misc/stunnel.md) : Notes sur Stunnel.

* **[`mobile/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/mobile)**
    * [`Readme.md`](https://github.com/USB3POINT0/To-know/blob/master/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/mobile/Readme.md) : Informations sur la sécurité mobile.

* **[`nessus/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/nessus)**
    * [`extract-info-nessus.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/nessus/extract-info-nessus.md) : Notes sur l'extraction d'informations de Nessus.
    * [`group-nessus-vulnerabilities.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/nessus/group-nessus-vulnerabilities.sh) : Regroupe les vulnérabilités Nessus. Un attaquant peut utiliser les rapports Nessus (s'ils les obtiennent) pour identifier rapidement les points faibles. Les défenseurs doivent automatiser l'analyse des rapports de vulnérabilité pour prioriser les correctifs.

* **[`oracle/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/oracle)**
    * [`odat-passwordguesser.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/oracle/odat-passwordguesser.sh) : Tente de deviner les mots de passe Oracle avec ODAT.
    * [`odat-ping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/oracle/odat-ping.sh) : Effectue un ping Oracle avec ODAT.
    * [`odat-sidguesser.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/oracle/odat-sidguesser.sh) : Tente de deviner les SIDs Oracle avec ODAT.
    * [`odat-status.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/oracle/odat-status.sh) : Vérifie le statut d'une base de données Oracle avec ODAT.
    * [`odat-tnspoison.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/oracle/odat-tnspoison.sh) : Effectue une attaque de type TNS Poisoning avec ODAT.
    * [`odat-version.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/oracle/odat-version.sh) : Récupère la version d'Oracle avec ODAT.
    * [`oracle-tnscmd-ping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/oracle/oracle-tnscmd-ping.sh) : Effectue un ping via tnscmd.
    * [`oracle-tnscmd-version.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/oracle/oracle-tnscmd-version.sh) : Récupère la version via tnscmd. Ces scripts sont des outils d'attaque spécifiques à Oracle. Pour les défenseurs, ils mettent en évidence la nécessité de sécuriser les bases de données Oracle avec des mots de passe forts, des patchs réguliers et une configuration TNS sécurisée.
    * [`scanner.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/oracle/scanner.sh) : Lance un scanner générique pour Oracle.

* **[`phishing/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/phishing)**
    * [`dnstwist.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/phishing/dnstwist.sh) : Utilise dnstwist pour identifier des domaines similaires et potentiellement utilisés pour le phishing. Un attaquant l'utilise pour créer des campagnes de phishing crédibles. Les défenseurs peuvent surveiller ces domaines pour anticiper les attaques et alerter les utilisateurs.

* **[`port-scanning/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/port-scanning)**
    * **[`tcp/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/port-scanning/tcp)**
        * **[`full/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/port-scanning/tcp/full)**
            * [`tcp-ports-scan-full-delay-nc.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-delay-nc.sh) : Scan TCP complet avec délai via Netcat.
            * [`tcp-ports-scan-full-delay-sequential-fulltcpcon.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-delay-sequential-fulltcpcon.sh) : Scan TCP complet séquentiel avec délai.
            * [`tcp-ports-scan-full-delay-sequential-noping-fulltcpcon.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-delay-sequential-noping-fulltcpcon.sh) : Scan TCP complet séquentiel avec délai (sans ping).
            * [`tcp-ports-scan-full-delay-sequential-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-delay-sequential-noping.sh) : Scan TCP complet séquentiel avec délai (sans ping).
            * [`tcp-ports-scan-full-delay-sequential.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-delay-sequential.sh) : Scan TCP complet séquentiel avec délai.
            * [`tcp-ports-scan-full-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-fast-noping-nodns.sh) : Scan TCP complet rapide (sans ping ni DNS).
            * [`tcp-ports-scan-full-maxrate-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-maxrate-noping.sh) : Scan TCP complet à taux max (sans ping).
            * [`tcp-ports-scan-full-maxrate.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-maxrate.sh) : Scan TCP complet à taux max.
            * [`tcp-ports-scan-full-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-nodns.sh) : Scan TCP complet (sans DNS).
            * [`tcp-ports-scan-full-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-noping-nodns.sh) : Scan TCP complet (sans ping ni DNS).
            * [`tcp-ports-scan-full-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-noping.sh) : Scan TCP complet (sans ping).
            * [`tcp-ports-scan-full-super-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-super-fast-noping-nodns.sh) : Scan TCP complet super rapide (sans ping ni DNS).
            * [`tcp-ports-scan-full-with-services-noping-nodns-bypass-ids-ips.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full-with-services-noping-nodns-bypass-ids-ips.sh) : Scan TCP complet avec services (sans ping ni DNS, bypass IDS/IPS).
            * [`tcp-ports-scan-full.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/full/tcp-ports-scan-full.sh) : Scan TCP complet. Tous ces scripts de scan TCP sont essentiels pour les attaquants afin d'identifier les services exposés et les versions vulnérables. Pour la défense, comprendre ces techniques permet de configurer des firewalls pour limiter les scans, utiliser des honeyports, et surveiller activement les tentatives de scan.

        * **[`services/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/port-scanning/tcp/services)**
            * [`tcp-ports-services-scan-top400-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/services/tcp-ports-services-scan-top400-noping.sh) : Scan de services TCP des 400 ports les plus courants (sans ping).
            * [`tcp-services-fast-scan-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/services/tcp-services-fast-scan-noping.sh) : Scan de services TCP rapide (sans ping).
            * [`tcp-services-scan-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/services/tcp-services-scan-noping.sh) : Scan de services TCP (sans ping).
            * [`tcp-services-scan-top1000-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/services/tcp-services-scan-top1000-noping.sh) : Scan de services TCP des 1000 ports les plus courants (sans ping).
            * [`tcp-services-super-fast-scan-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp/services/tcp-services-super-fast-scan-noping.sh) : Scan de services TCP super rapide (sans ping). Ces scripts de scan de services permettent aux attaquants d'identifier précisément les logiciels et leurs versions pour cibler des exploits spécifiques. Les défenseurs doivent maintenir tous les services à jour et limiter l'exposition des informations de version.

    * [`tcp-ports-scan-common-slow-noping-nodns-ratelimited-stealth.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-common-slow-noping-nodns-ratelimited-stealth.sh) : Scan TCP lent et furtif des ports courants. Un attaquant cherche à éviter la détection. Les défenseurs doivent implémenter des systèmes de détection d'anomalies basés sur le comportement plutôt que sur les signatures.
    * [`tcp-ports-scan-delay-nc.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-delay-nc.sh) : Scan TCP avec délai via Netcat.
    * [`tcp-ports-scan-known-exposed-web.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-known-exposed-web.sh) : Scan des ports web connus et exposés.
    * [`tcp-ports-scan-nc.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-nc.sh) : Scan TCP via Netcat.
    * [`tcp-ports-scan-top-stealth-paranoid.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top-stealth-paranoid.sh) : Scan furtif "paranoid" des ports top.
    * [`tcp-ports-scan-top-stealth.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top-stealth.sh) : Scan furtif des ports top.
    * [`tcp-ports-scan-top1000-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000-fast-noping-nodns.sh) : Scan TCP des 1000 ports les plus courants (rapide, sans ping ni DNS).
    * [`tcp-ports-scan-top1000-maxrate-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000-maxrate-noping.sh) : Scan TCP des 1000 ports les plus courants à taux max (sans ping).
    * [`tcp-ports-scan-top1000-maxrate.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000-maxrate.sh) : Scan TCP des 1000 ports les plus courants à taux max.
    * [`tcp-ports-scan-top1000-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000-nodns.sh) : Scan TCP des 1000 ports les plus courants (sans DNS).
    * [`tcp-ports-scan-top1000-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000-noping-nodns.sh) : Scan TCP des 1000 ports les plus courants (sans ping ni DNS).
    * [`tcp-ports-scan-top1000-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000-noping.sh) : Scan TCP des 1000 ports les plus courants (sans ping).
    * [`tcp-ports-scan-top1000-slow-noping-nodns-ratelimited-stealth.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000-slow-noping-nodns-ratelimited-stealth.sh) : Scan TCP lent et furtif des 1000 ports les plus courants.
    * [`tcp-ports-scan-top1000-slow-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000-slow-noping-nodns.sh) : Scan TCP lent des 1000 ports les plus courants (sans ping ni DNS).
    * [`tcp-ports-scan-top1000-suprt-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000-suprt-fast-noping-nodns.sh) : Scan TCP super rapide des 1000 ports les plus courants (sans ping ni DNS).
    * [`tcp-ports-scan-top1000.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top1000.sh) : Scan TCP des 1000 ports les plus courants.
    * [`tcp-ports-scan-top2000-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-ports-scan-top2000-noping-nodns.sh) : Scan TCP des 2000 ports les plus courants (sans ping ni DNS).
    * [`tcp-scan-web-server.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/tcp-scan-web-server.sh) : Scan de serveurs web TCP.

    * **[`udp/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/port-scanning/udp)**
        * **[`full/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/port-scanning/udp/full)**
            * [`udp-ports-scan-full-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/full/udp-ports-scan-full-fast-noping-nodns.sh) : Scan UDP complet rapide (sans ping ni DNS).
            * [`udp-ports-scan-full-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/full/udp-ports-scan-full-nodns.sh) : Scan UDP complet (sans DNS).
            * [`udp-ports-scan-full-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/full/udp-ports-scan-full-noping-nodns.sh) : Scan UDP complet (sans ping ni DNS).
            * [`udp-ports-scan-full-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/full/udp-ports-scan-full-noping.sh) : Scan UDP complet (sans ping).
            * [`udp-ports-scan-full-super-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/full/udp-ports-scan-full-super-fast-noping-nodns.sh) : Scan UDP complet super rapide (sans ping ni DNS).
            * [`udp-ports-scan-full.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/full/udp-ports-scan-full.sh) : Scan UDP complet. Les scans UDP sont souvent négligés, mais peuvent révéler des services vulnérables. La défense doit auditer tous les services UDP et les restreindre.

        * **[`services/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/port-scanning/udp/services)**
            * [`udp-services-fast-scan-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/services/udp-services-fast-scan-noping.sh) : Scan de services UDP rapide (sans ping).
            * [`udp-services-scan-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/services/udp-services-scan-noping.sh) : Scan de services UDP (sans ping).
            * [`udp-services-scan-top1000-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/services/udp-services-scan-top1000-noping.sh) : Scan de services UDP des 1000 ports les plus courants (sans ping).
            * [`udp-services-scan-top400-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/services/udp-services-scan-top400-noping.sh) : Scan de services UDP des 400 ports les plus courants (sans ping).
            * [`udp-services-super-fast-scan-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/services/udp-services-super-fast-scan-noping.sh) : Scan de services UDP super rapide (sans ping). Ces scripts permettent d'identifier les services UDP pour lesquels des exploits peuvent exister. La défense nécessite une configuration robuste des services UDP et un patching régulier.

        * [`udp-ports-scan-common-noping-nodns-slow-ratelimited-stealthy.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-common-noping-nodns-slow-ratelimited-stealthy.sh) : Scan UDP commun, lent, et furtif. Un attaquant l'utilise pour éviter les détections. La défense doit rechercher des anomalies de trafic même à faible volume.
        * [`udp-ports-scan-known-exposed-web.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-known-exposed-web.sh) : Scan UDP des ports web connus et exposés.
        * [`udp-ports-scan-top100-unicornscan.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-top100-unicornscan.sh) : Scan UDP des 100 ports les plus courants avec Unicornscan.
        * [`udp-ports-scan-top1000-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-top1000-fast-noping-nodns.sh) : Scan UDP des 1000 ports les plus courants (rapide, sans ping ni DNS).
        * [`udp-ports-scan-top1000-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-top1000-nodns.sh) : Scan UDP des 1000 ports les plus courants (sans DNS).
        * [`udp-ports-scan-top1000-noping-nodns-slow-ratelimited-sleathy.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-top1000-noping-nodns-slow-ratelimited-sleathy.sh) : Scan UDP lent et furtif des 1000 ports les plus courants.
        * [`udp-ports-scan-top1000-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-top1000-noping-nodns.sh) : Scan UDP des 1000 ports les plus courants (sans ping ni DNS).
        * [`udp-ports-scan-top1000-noping.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-top1000-noping.sh) : Scan UDP des 1000 ports les plus courants (sans ping).
        * [`udp-ports-scan-top1000-super-fast-noping-nodns.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-top1000-super-fast-noping-nodns.sh) : Scan UDP super rapide des 1000 ports les plus courants (sans ping ni DNS).
        * [`udp-ports-scan-top1000.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/port-scanning/udp/udp-ports-scan-top1000.sh) : Scan UDP des 1000 ports les plus courants.

* **[`reconnaissance/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/reconnaissance)**
    * [`ftp-banner.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/ftp-banner.sh) : Récupère la bannière d'un serveur FTP. Un attaquant cherche des informations de version pour trouver des exploits connus. Les défenseurs doivent masquer les bannières ou s'assurer que les versions sont à jour.
    * [`hostname.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/hostname.sh) : Récupère le nom d'hôte d'une IP.
    * [`ip.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/ip.sh) : Récupère l'adresse IP d'un domaine.
    * [`ips.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/ips.sh) : Récupère les IPs associées à un domaine.
    * [`mx.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/mx.sh) : Récupère les enregistrements MX d'un domaine.
    * [`nameservers.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/nameservers.sh) : Récupère les serveurs de noms d'un domaine.
    * **[`shodan/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/reconnaissance/shodan)**
        * [`LICENSE`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/shodan/LICENSE)
        * [`README.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/shodan/README.md)
        * [`__init__.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/shodan/__init__.py)
        * [`constantes.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/shodan/constantes.py)
        * [`shodanhat.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/shodan/shodanhat.py) : Script Python pour interroger Shodan, un moteur de recherche pour les appareils connectés. Un attaquant utilise Shodan pour trouver des cibles exposées sur Internet. Les défenseurs doivent surveiller la présence de leurs actifs sur Shodan et corriger toute exposition involontaire.
    * [`smtp-banner.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/smtp-banner.sh) : Récupère la bannière d'un serveur SMTP. Les bannières révèlent des informations sur le logiciel et sa version.
    * [`web-reconnaissance.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/web-reconnaissance.py) : Script Python pour la reconnaissance web.
    * [`webrecon.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/webrecon.sh) : Script de reconnaissance web générique. Ces scripts sont des outils de reconnaissance passive et active. Les défenseurs doivent s'assurer que les informations accessibles publiquement ne peuvent pas être exploitées et mettre en place des mesures anti-reconnaissance.
    * [`whois.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/whois.sh) : Effectue une requête Whois sur un domaine. Whois peut révéler des informations de contact et d'enregistrement, utiles pour le social engineering ou la recherche de vulnérabilités. Les défenseurs devraient utiliser des services de protection de la vie privée pour leurs enregistrements de domaine.
    * [`zone-transfer.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/reconnaissance/zone-transfer.sh) : Tente un transfert de zone DNS. Un transfert de zone réussi donne à l'attaquant une liste complète des hôtes et sous-domaines. Les défenseurs doivent désactiver les transferts de zone non autorisés.

* **[`sip/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/sip)**
    * [`scanner-svwar.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/sip/scanner-svwar.sh) : Scanne les systèmes SIP avec Svwar. Un attaquant l'utilise pour identifier des extensions SIP valides ou des vulnérabilités dans les systèmes VoIP. Les défenseurs doivent sécuriser leurs infrastructures SIP avec des mots de passe forts, des ACL et des firewalls.
    * [`sip-dos.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/sip/sip-dos.sh) : Effectue une attaque DoS sur SIP. Un attaquant peut perturber les communications VoIP. Les défenseurs doivent mettre en place des protections contre les attaques DoS et s'assurer que les systèmes SIP sont résilients.

* **[`skid/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/skid)**
    * [`README.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/skid/README.md)
    * [`scan-external-ip-range.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/skid/scan-external-ip-range.sh) : Scanne une plage d'IP externes. Un attaquant l'utilise pour trouver des cibles potentielles sur Internet. Les défenseurs doivent avoir une visibilité complète sur leurs actifs exposés et les sécuriser.

* **[`smb/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/smb)**
    * [`null-session.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/smb/null-session.sh) : Tente d'établir une session nulle SMB. Les sessions nulles peuvent permettre l'énumération d'utilisateurs et de partages. Les défenseurs doivent désactiver les sessions nulles SMB sur les systèmes Windows et Linux.
    * [`scan-enum4linux.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/smb/scan-enum4linux.sh) : Scanne un système Windows avec enum4linux pour SMB.
    * [`scan-execute-command.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/smb/scan-execute-command.sh) : Tente d'exécuter une commande à distance via SMB.
    * [`scan-list-contents.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/smb/scan-list-contents.sh) : Liste le contenu des partages SMB.
    * [`scan-nbtscan.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/smb/scan-nbtscan.sh) : Scanne avec nbtscan.
    * [`scan-share-permissions.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/smb/scan-share-permissions.sh) : Scanne les permissions des partages SMB.
    * [`scan-smbclient.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/smb/scan-smbclient.sh) : Scanne avec smbclient. Ces scripts SMB sont des outils d'énumération et d'exploitation courants. Les défenseurs doivent s'assurer que les partages SMB sont configurés avec les permissions minimales, et que les services SMB sont patchés et non exposés inutilement.

* **[`smtp/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/smtp)**
    * [`user-enum.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/smtp/user-enum.sh) : Énumère les utilisateurs SMTP. Similaire au cracking, cette énumération peut révéler des noms d'utilisateur valides. Les défenseurs doivent désactiver ou restreindre cette fonctionnalité.

* **[`snmp/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/snmp)**
    * [`community.lst`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/snmp/community.lst) : Liste de chaînes de communauté SNMP courantes.
    * [`discover.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/snmp/discover.sh) : Découvre les périphériques SNMP.
    * [`scan.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/snmp/scan.sh) : Scanne les périphériques SNMP.
    * [`walk.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/snmp/walk.sh) : Effectue un "SNMP walk". Les services SNMP peuvent exposer des informations système détaillées. Les défenseurs doivent changer les chaînes de communauté par défaut, restreindre l'accès SNMP et limiter les informations exposées.

* **[`sqli/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/sqli)**
    * [`mssql.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/sqli/mssql.md) : Notes sur les injections SQL dans MS SQL.
    * [`sqlmap.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/sqli/sqlmap.md) : Notes sur l'utilisation de Sqlmap.

* **[`ssl/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/ssl)**
    * [`ssl-scan.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/ssl/ssl-scan.sh) : Scanne les configurations SSL/TLS. Un attaquant l'utilise pour identifier des protocoles ou chiffrements faibles. Les défenseurs doivent configurer leurs serveurs pour n'utiliser que les protocoles et suites de chiffrement forts.
    * [`tlssled.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/ssl/tlssled.sh) : Lance un scan TLS avec tlssled.

* **[`web/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/web)**
    * [`banner-grabbing-curl-http-proxy.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/banner-grabbing-curl-http-proxy.sh) : Récupère les bannières HTTP via Curl avec proxy.
    * [`banner-grabbing-curl-http.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/banner-grabbing-curl-http.sh) : Récupère les bannières HTTP via Curl.
    * [`banner-grabbing-nc-http.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/banner-grabbing-nc-http.sh) : Récupère les bannières HTTP via Netcat.
    * [`banner-grabbing-nc.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/banner-grabbing-nc.sh) : Récupère les bannières via Netcat.
    * [`banner-grabbing-nmap-built-in.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/banner-grabbing-nmap-built-in.sh) : Récupère les bannières via les fonctions Nmap intégrées.
    * [`banner-grabbing-nmap-script.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/banner-grabbing-nmap-script.sh) : Récupère les bannières via un script Nmap.
    * [`banner-grabbing-wget-http.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/banner-grabbing-wget-http.sh) : Récupère les bannières HTTP via Wget. Ces scripts de "banner grabbing" sont utilisés pour identifier la technologie et la version des serveurs web. Les défenseurs doivent masquer ou généraliser les bannières pour réduire la surface d'information.
    * [`check-urls.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/check-urls.py) : Vérifie la validité d'une liste d'URLs.
    * [`compare-post-data.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/compare-post-data.py) : Compare des données POST.
    * [`content-type-checker.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/content-type-checker.py) : Vérifie le Content-Type des réponses HTTP.
    * [`curl-delete.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/curl-delete.sh) : Effectue une requête HTTP DELETE avec Curl.
    * [`curl-get.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/curl-get.sh) : Effectue une requête HTTP GET avec Curl.
    * [`curl-options-proxy.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/curl-options-proxy.sh) : Requêtes Curl avec options et proxy.
    * [`curl-options.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/curl-options.sh) : Requêtes Curl avec options.
    * [`curl-post.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/curl-post.sh) : Effectue une requête HTTP POST avec Curl.
    * [`curl-put.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/curl-put.sh) : Effectue une requête HTTP PUT avec Curl.
    * [`curl-robots.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/curl-robots.sh) : Récupère le fichier robots.txt avec Curl.
    * [`curl-trace.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/curl-trace.sh) : Effectue une requête HTTP TRACE avec Curl. Ces scripts exploitent les méthodes HTTP et les fichiers de configuration web. Les défenseurs doivent s'assurer que les méthodes HTTP non utilisées sont désactivées et que les fichiers sensibles comme `robots.txt` ne révèlent pas d'informations critiques.
    * [`dir-scanner-dirsearch-big.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/dir-scanner-dirsearch-big.sh) : Scan de répertoires avec Dirsearch (grande liste).
    * [`dir-scanner-dirsearch-medium.sh`](https://Hgithub.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/dir-scanner-dirsearch-medium.sh) : Scan de répertoires avec Dirsearch (liste moyenne).
    * [`dir-scanner-ffuf-timeout.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/dir-scanner-ffuf-timeout.sh) : Scan de répertoires avec Ffuf (avec timeout).
    * [`dir-scanner-ffuf.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/dir-scanner-ffuf.sh) : Scan de répertoires avec Ffuf.
    * [`dir-scanner-fine-tuned.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/dir-scanner-fine-tuned.sh) : Scan de répertoires affiné.
    * [`dir-scanner-gobuster.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/dir-scanner-gobuster.sh) : Scan de répertoires avec Gobuster.
    * [`dir-scanner-proxy.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/dir-scanner-proxy.sh) : Scan de répertoires avec proxy.
    * [`dir-scanner.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/dir-scanner.sh) : Scan de répertoires générique. Ces scanners de répertoires cherchent des fichiers et répertoires cachés ou non répertoriés. Les défenseurs doivent s'assurer que les fichiers sensibles ne sont pas accessibles et que les répertoires inutiles sont supprimés ou protégés.
    * [`extract-urls.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/extract-urls.py) : Extrait les URLs d'une page web.
    * [`eyewitness.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/eyewitness.sh) : Lance Eyewitness pour la capture d'écrans de sites web.
    * [`headers-checker.py`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/headers-checker.py) : Vérifie les en-têtes HTTP.
    * [`html-to-png-screenshot.sh`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/html-to-png-screenshot.sh) : Convertit le HTML en capture d'écran PNG.
    * **[`lists/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/web/lists)**
        * [`big.list`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/lists/big.list)
        * [`common-content-types.list`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/lists/common-content-types.list)
    * [`nikto-scan-proxy.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/nikto-scan-proxy.sh) : Scan Nikto avec proxy.
    * [`nikto-scan-useragent-proxy.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/nikto-scan-useragent-proxy.sh) : Scan Nikto avec user-agent et proxy.
    * [`nikto-scan-useragent.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/nikto-scan-useragent.sh) : Scan Nikto avec user-agent.
    * [`nikto-scan.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/nikto-scan.sh) : Scan Nikto générique. Les scans Nikto identifient des milliers de vulnérabilités connues dans les serveurs web. Les défenseurs doivent exécuter régulièrement Nikto sur leurs propres systèmes pour identifier et corriger ces vulnérabilités.
    * [`nikto.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/nikto.md) : Notes sur Nikto.
    * [`robots-ssl.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/robots-ssl.sh) : Récupère le fichier robots.txt via HTTPS.
    * [`robots.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/robots.sh) : Récupère le fichier robots.txt.
    * [`screenshot.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/screenshot.sh) : Prend une capture d'écran d'une page web.
    * [`web-app-framework.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/web-app-framework.sh) : Détecte le framework d'une application web.
    * [`web-headers-malformed-2.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/web-headers-malformed-2.sh) : Envoie des en-têtes HTTP malformés (version 2).
    * [`web-headers-malformed.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/web-headers-malformed.sh) : Envoie des en-têtes HTTP malformés.
    * [`web-headers-null.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/web-headers-null.sh) : Envoie des en-têtes HTTP nuls. Ces scripts testent la robustesse des serveurs web face à des requêtes malveillantes. Les défenseurs doivent valider et nettoyer toutes les entrées utilisateur et s'assurer que les serveurs gèrent correctement les requêtes non conformes.
    * [`web-recon.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/web-recon.sh) : Effectue une reconnaissance web générique.
    * [`wordpress-scan.sh`](https://github.com/USB3POINT0/To-know/blob://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/web/wordpress-scan.sh) : Scanne les installations WordPress. WordPress est une cible fréquente. Les défenseurs doivent garder WordPress, les thèmes et les plugins à jour, et utiliser des plugins de sécurité.

* **[`wifi/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/wifi)**
    * [`wifi.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/wifi/wifi.md) : Notes sur les audits de sécurité Wi-Fi.
    * [`wpa2.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/wifi/wpa2.md) : Notes sur la sécurité WPA2.

* **[`windows/`](https://github.com/USB3POINT0/To-know/tree/master/demo-script/PenTestKit/windows)**
    * [`Readme.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/windows/Readme.md) : Informations sur l'évaluation de la sécurité des systèmes Windows.
    * [`wmi.md`](https://github.com/USB3POINT0/To-know/blob/master/demo-script/PenTestKit/windows/wmi.md) : Notes sur l'utilisation de WMI pour l'énumération ou l'exécution de commandes.

---

## 💡 Comment utiliser ce guide ?

Ce dépôt est conçu pour être un environnement d'apprentissage pratique. Pour chaque script ou technique, nous vous encourageons à :

1.  **Comprendre l'objectif offensif :** Quel type d'information l'attaquant cherche-t-il ? Quel type de vulnérabilité est ciblé ?
2.  **Exécuter et observer :** Si possible, testez ces scripts dans un environnement contrôlé (votre propre labo de test) pour voir leur fonctionnement en direct.
3.  **Réfléchir à la défense :** Une fois que vous comprenez la technique d'attaque, demandez-vous :
    * Comment pourrais-je détecter cette attaque ? (Ex: via les logs, des IDS/IPS)
    * Comment pourrais-je prévenir cette attaque ? (Ex: patching, configuration sécurisée, segmentation réseau)
    * Quelles sont les meilleures pratiques pour renforcer cette facette de mon système ?

---

Le savoir est votre meilleure arme, qu'il soit offensif ou défensif. Utilisez ce kit pour affûter vos compétences et devenir un gardien plus avisé de la cybersécurité !

