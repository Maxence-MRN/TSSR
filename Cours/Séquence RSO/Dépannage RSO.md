# Dépannage RSO
## Troubleshoot IP
### Démarche
1. Recueillir : Que constate l'utilisateur ? Depuis quand ? Qu'est-ce qui a changé ?
2. Délimiter : Un poste, un service, tous ? Reproductible ? Un poste témoin?
3. Hypothèse : Quelle couche explique le symptôme ? Quoi tester d'abord ?
4. Test : Un test = une question = une commande. Résultat noté.
5. Corriger : Un changement à la fois, état avant noté, config persistante corrigée.
6. Vérifier : Symptôme disparu ? Rien d'autre de cassé ? L'utilisateur confirme ?
7. Documenter : Symptôme, test, cause, action, vérification, durée.
**Le carnet de diagnostic suit toute la démarche**  
  
### Modèle OSI
7. Application
6. Présentation
5. Session
4. Transport
3. Réseau
2. Liaison
1. Physique
*Test réussi à la couche n* (Les couches 1 à n fonctionnent, on y revient pas)
*Test raté à la couche n ou en dessous* (????)
????????
  
### Appliquer un méthode

*3 méthodes, un critère de choix* :
- Ascendante : 
  - Rien ne fonctionne, RSO ou matériel
  - Couche par couche, en commençant par les basses et on remonte avec les tests
- Descendante :
  - Une application ou site précis ne marche pas, le reste semble normal
  - On test les couches hautes
- Diviser pour mieux régner
  - Cause inconnue
  - Tests multiples à faire en fonction des diagnostics
## Commandes utiles
### Echelle de Diagnostic

**VOIR LE COURS POUR TABLEAU**

### Routine du Ping

**VOIR LE COURS POUR TABLEAU**
**Un ping qui échoue ne prouve rien à lui seul : Windows bloque l'écho ICMP entrant. Penser à *arp -a, Test-NetConnection -Port, nmap -sn***

## Windows
### Configuration et connectivité

**VOIR LE COURS POUR TABLEAU**

### DHCP, DNS, Ports et Web

**VOIR LE COURS POUR TABLEAU**

### Service et journeaux

**VOIR LE COURS POUR TABLEAU**

## Linux

### Configuration et connectivité

**VOIR LE COURS POUR TABLEAU**

### Portes et fichiers de configuration

**VOIR LE COURS POUR TABLEAU**

## Nmap & TCPdump

### Nmap

**VOIR LE COURS POUR TABLEAU**

- Open : SYN -> SYN-ACK
  - Un service écoute et le port est joignable
- Closed : SYN -> RST
  - L'hôte répond, mais pas de service en écoute
- Filtered : SYN -> SILENCE
  - Un FW abandonne le paquet
  
### Wireshark et TCPDump

**VOIR LE COURS POUR TABLEAU**

### Ports Importants

- DHCP : UDP 67/68
- HTTP : TCP 80
- HTTPS : TCP 443
- SSH : TCP 22
- RDP : TCP 3389
- SMB : TCP 445
- DNS : UDP/TCP 53

## IP Scanner

### Cadre légal

**Scanner un RSO sans autorisation peut constituer une intrusion. On ne scan que le labo tssr.man ou un RSO pour lequel on a une autorisation écrite**

### Quand utiliser quoi ?
- IPscanner :
  - Pour avoir une vue d'ensemble graphique
  - Ne dit rien des ports : Rôle de Nmap
  - Pour un inventaire rapide et trouver un doublon d'adresse
- NMAP :
  - Précis, indique les ports

## Cisco Paquet Tracer 
### Commandes principales

**VOIR LE COURS POUR TABLEAU**

## Conclusion

### Cheminement général
- Documentation en 6 étapes:
  - **VOIR LE COURS POUR TABLEAU**

### A retenir

**VOIR LE COURS POUR TABLEAU**
