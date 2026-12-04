# Cheat Sheet - Well-Known Ports (0-1023)

## Ports Réseau les Plus Utilisés

| Port | Protocole | Service | Description |
|--------|----------|-----------|-------------|
| 20 | TCP | FTP Data | Transfert de données FTP |
| 21 | TCP | FTP Control | Contrôle FTP |
| 22 | TCP | SSH | Connexion distante sécurisée |
| 23 | TCP | Telnet | Connexion distante non chiffrée |
| 25 | TCP | SMTP | Envoi d'e-mails |
| 53 | TCP/UDP | DNS | Résolution de noms |
| 67 | UDP | DHCP Server | Attribution d'adresses IP |
| 68 | UDP | DHCP Client | Réception d'adresse IP |
| 69 | UDP | TFTP | Transfert de fichiers simplifié |
| 80 | TCP | HTTP | Navigation Web |
| 88 | TCP/UDP | Kerberos | Authentification Active Directory |
| 110 | TCP | POP3 | Récupération d'e-mails |
| 111 | TCP/UDP | RPCbind | Services RPC Unix/Linux |
| 123 | UDP | NTP | Synchronisation horaire |
| 135 | TCP | MS RPC | Appels de procédures à distance Microsoft |
| 137 | UDP | NetBIOS-NS | Résolution de noms NetBIOS |
| 138 | UDP | NetBIOS-DGM | Service Datagramme NetBIOS |
| 139 | TCP | NetBIOS-SSN | Partage Windows ancien |
| 143 | TCP | IMAP | Consultation d'e-mails |
| 161 | UDP | SNMP | Supervision réseau |
| 162 | UDP | SNMP Trap | Alertes SNMP |
| 179 | TCP | BGP | Routage Internet |
| 389 | TCP/UDP | LDAP | Annuaire Active Directory |
| 427 | TCP/UDP | SLP | Service Location Protocol |
| 443 | TCP | HTTPS | Navigation Web sécurisée |
| 445 | TCP | SMB/CIFS | Partage Windows moderne |
| 464 | TCP/UDP | Kerberos Change Password | Changement de mot de passe Kerberos |
| 514 | UDP | Syslog | Journalisation réseau |
| 515 | TCP | LPD/LPR | Impression réseau |
| 520 | UDP | RIP | Routage dynamique |
| 548 | TCP | AFP | Partage Apple |
| 554 | TCP/UDP | RTSP | Streaming multimédia |
| 587 | TCP | SMTP Submission | Envoi sécurisé d'e-mails |
| 631 | TCP/UDP | IPP | Impression Internet |
| 636 | TCP | LDAPS | LDAP sécurisé |
| 873 | TCP | Rsync | Synchronisation de fichiers |
| 902 | TCP/UDP | VMware ESXi | Gestion VM |
| 989 | TCP | FTPS Data | FTP sécurisé (données) |
| 990 | TCP | FTPS Control | FTP sécurisé (contrôle) |
| 993 | TCP | IMAPS | IMAP sécurisé |
| 995 | TCP | POP3S | POP3 sécurisé |

---

# Active Directory Essentials

| Port | Protocole | Service |
|--------|----------|-----------|
| 53 | TCP/UDP | DNS |
| 88 | TCP/UDP | Kerberos |
| 123 | UDP | NTP |
| 135 | TCP | RPC Endpoint Mapper |
| 137-139 | TCP/UDP | NetBIOS |
| 389 | TCP/UDP | LDAP |
| 445 | TCP | SMB |
| 464 | TCP/UDP | Kerberos Password Change |
| 636 | TCP | LDAPS |
| 3268 | TCP | Global Catalog |
| 3269 | TCP | Global Catalog SSL |

---

# Services Mail

| Port | Service |
|--------|---------|
| 25 | SMTP |
| 110 | POP3 |
| 143 | IMAP |
| 465 | SMTPS |
| 587 | SMTP Submission |
| 993 | IMAPS |
| 995 | POP3S |

---

# Services Web

| Port | Service |
|--------|---------|
| 80 | HTTP |
| 443 | HTTPS |
| 8080 | HTTP Alternate |
| 8443 | HTTPS Alternate |

---

# Services de Prise en Main à Distance

| Port | Service |
|--------|---------|
| 22 | SSH |
| 23 | Telnet |
| 3389 | RDP |
| 5900 | VNC |
| 5985 | WinRM HTTP |
| 5986 | WinRM HTTPS |

---

# Services de Virtualisation

| Port | Service |
|--------|---------|
| 902 | VMware ESXi |
| 903 | VMware Console |
| 2375 | Docker API |
| 2376 | Docker API TLS |

---

# À Connaître pour le Pentesting / TryHackMe

```bash
21   FTP
22   SSH
23   Telnet
25   SMTP
53   DNS
80   HTTP
110  POP3
111  RPCbind
135  MSRPC
139  NetBIOS
143  IMAP
161  SNMP
389  LDAP
443  HTTPS
445  SMB
993  IMAPS
995  POP3S
1433 MSSQL
1521 Oracle DB
2049 NFS
3306 MySQL
3389 RDP
5432 PostgreSQL
5900 VNC
6379 Redis
8080 HTTP Proxy/Tomcat
```

---

# Astuce Nmap

```bash
# Scan des 1000 ports les plus courants
nmap IP

# Scan de tous les ports TCP
nmap -p- IP

# Détection des versions
nmap -sV IP

# Détection des services et de l'OS
nmap -A IP

# Scan UDP
nmap -sU IP

# Scan des ports AD
nmap -p 53,88,135,139,389,445,464,636,3268,3269 IP
```

---

# Classification des Ports

| Plage | Nom |
|---------|------|
| 0 - 1023 | Well-Known Ports |
| 1024 - 49151 | Registered Ports |
| 49152 - 65535 | Dynamic / Private Ports |

> **À retenir pour les examens et le terrain :**
>
> - **22** = SSH
> - **53** = DNS
> - **80** = HTTP
> - **88** = Kerberos
> - **123** = NTP
> - **389** = LDAP
> - **443** = HTTPS
> - **445** = SMB
> - **3389** = RDP
> - **3306** = MySQL
> - **5432** = PostgreSQL

## Un listing complet des ports ouvert sur poste Windows

C:\Windows\System32\drivers\etc
Fichiers services, ouvert sous bloc note