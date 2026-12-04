# Adressage IP, modèle OSI et suite TCP/IP
Prérequis : numération binaire (conversion décimal ↔ binaire, opérations ET / OU / NON).

---

## Sommaire

1. [Partie 1 — L'adressage IPv4](#partie-1--ladressage-ipv4)
   - 1.1 Anatomie d'une adresse IPv4
   - 1.2 Le masque de sous-réseau (netmask)
   - 1.3 Décomposer une adresse à la manière d'ipcalc
   - 1.4 Méthodes de calcul rapide
   - 1.5 Découpage en sous-réseaux (subnetting)
   - 1.6 Classes, adresses privées et adresses spéciales
   - 1.7 Introduction à IPv6
   - 1.8 Exercices
2. [Partie 2 — Le modèle OSI et l'architecture TCP/IP](#partie-2--le-modèle-osi-et-larchitecture-tcpip)
3. [Partie 3 — Les protocoles de la suite TCP/IP](#partie-3--les-protocoles-de-la-suite-tcpip)
4. [Corrigés des exercices](#corrigés-des-exercices)
5. [Aide-mémoire](#aide-mémoire)

---

# Partie 1 — L'adressage IPv4

## 1.1 Anatomie d'une adresse IPv4

Une adresse IPv4 est un nombre de **32 bits**. Pour la rendre lisible, on la découpe en **4 octets** (8 bits chacun), écrits en décimal et séparés par des points : c'est la *notation décimale pointée*.

```
 Adresse en décimal pointé :      192  .  168  .   10  .   37
                                   |       |       |       |
                                   v       v       v       v
 Adresse en binaire        :  11000000.10101000.00001010.00100101
                              \______/ \______/ \______/ \______/
                               octet 1  octet 2  octet 3  octet 4
                               (8 bits) (8 bits) (8 bits) (8 bits)

 Total : 4 x 8 = 32 bits
```

Chaque octet va de `00000000` (0) à `11111111` (255). Il n'existe donc **jamais** de valeur supérieure à 255 dans une adresse IPv4.

### Rappel : poids des bits dans un octet

```
 Position du bit :   7    6    5    4    3    2    1    0
 Poids           :  128   64   32   16    8    4    2    1
                    ----------------------------------------
 Exemple 37      :   0    0    1    0    0    1    0    1
                          32 + 4 + 1 = 37
 Exemple 192     :   1    1    0    0    0    0    0    0
                          128 + 64 = 192
```

### Les deux parties d'une adresse IP

Toute adresse IP contient **deux informations** :

- une partie **réseau** (*network ID*) : identifie le réseau ;
- une partie **hôte** (*host ID*) : identifie la machine dans ce réseau.

```
 Adresse IP :  | <------- partie RESEAU -------> | <--- partie HOTE ---> |
               |      identifie le réseau        |  identifie la machine |
```

La frontière entre les deux n'est **pas visible** dans l'adresse elle-même. C'est le **masque de sous-réseau** qui la définit.

---

## 1.2 Le masque de sous-réseau (netmask)

### Définition

Le masque est lui aussi un nombre de 32 bits, écrit comme une adresse IP. Il obéit à une règle stricte :

> Il est composé de **N bits à 1 consécutifs** suivis de **(32 - N) bits à 0**.

- Les bits à **1** désignent la partie **réseau**.
- Les bits à **0** désignent la partie **hôte**.

```
 Masque 255.255.255.0 :

   11111111 . 11111111 . 11111111 . 00000000
   \_______________________________/ \______/
        24 bits à 1 = RESEAU          8 bits à 0 = HOTE
```

### Les deux notations

| Notation | Exemple | Signification |
|---|---|---|
| Décimale pointée | `255.255.255.0` | le masque écrit comme une adresse |
| **CIDR** (préfixe) | `/24` | nombre de bits à 1 |

On écrit donc indifféremment `192.168.10.37 255.255.255.0` ou `192.168.10.37/24`.

### Masques valides : un octet de masque ne prend que 9 valeurs

```
 Bits à 1 dans l'octet |  Binaire  | Décimal
 -----------------------+-----------+--------
          0             | 00000000  |    0
          1             | 10000000  |  128
          2             | 11000000  |  192
          3             | 11100000  |  224
          4             | 11110000  |  240
          5             | 11111000  |  248
          6             | 11111100  |  252
          7             | 11111110  |  254
          8             | 11111111  |  255
```

`255.255.255.100` n'est **pas** un masque valide (100 = `01100100`, les 1 ne sont pas consécutifs depuis la gauche).

### Table des masques courants

| CIDR | Masque | Bits hôtes | Adresses | Hôtes utilisables |
|---|---|---|---|---|
| /8  | 255.0.0.0       | 24 | 16 777 216 | 16 777 214 |
| /16 | 255.255.0.0     | 16 | 65 536     | 65 534 |
| /20 | 255.255.240.0   | 12 | 4 096      | 4 094 |
| /22 | 255.255.252.0   | 10 | 1 024      | 1 022 |
| /24 | 255.255.255.0   | 8  | 256        | 254 |
| /25 | 255.255.255.128 | 7  | 128        | 126 |
| /26 | 255.255.255.192 | 6  | 64         | 62 |
| /27 | 255.255.255.224 | 5  | 32         | 30 |
| /28 | 255.255.255.240 | 4  | 16         | 14 |
| /29 | 255.255.255.248 | 3  | 8          | 6 |
| /30 | 255.255.255.252 | 2  | 4          | 2 |
| /31 | 255.255.255.254 | 1  | 2          | 2 (liaison point à point, RFC 3021) |
| /32 | 255.255.255.255 | 0  | 1          | 1 (adresse d'hôte unique) |

**Formule** : avec `h` bits d'hôte, il y a `2^h` adresses dont `2^h - 2` utilisables
(on retire l'adresse de réseau et l'adresse de broadcast).

### Annexe : Le masque générique (wildcard)

Le **wildcard** est le **complément** (NON bit à bit) du masque. Il est utilisé dans les ACL Cisco et dans OSPF.

```
 Masque    255.255.255.0   =  11111111.11111111.11111111.00000000
 NON  ->                      00000000.00000000.00000000.11111111
 Wildcard    0.  0.  0.255
```

Astuce : `wildcard = 255.255.255.255 - masque`, octet par octet.

---

## 1.3 Décomposer une adresse à la manière d'ipcalc

L'outil **ipcalc** (version web de Krischan Jodies : <https://jodies.de/ipcalc>, et commande `ipcalc` sous Linux) présente tous les résultats sous la même forme. Savoir **reproduire à la main** ce tableau est l'objectif de cette partie.

### Le format de sortie d'ipcalc

Pour `192.168.10.37/24`, ipcalc affiche (le format exact varie légèrement selon la version) :

```
Address:   192.168.10.37        11000000.10101000.00001010. 00100101
Netmask:   255.255.255.0 = 24   11111111.11111111.11111111. 00000000
Wildcard:  0.0.0.255            00000000.00000000.00000000. 11111111
=>
Network:   192.168.10.0/24      11000000.10101000.00001010. 00000000 (Class C)
Broadcast: 192.168.10.255       11000000.10101000.00001010. 11111111
HostMin:   192.168.10.1         11000000.10101000.00001010. 00000001
HostMax:   192.168.10.254       11000000.10101000.00001010. 11111110
Hosts/Net: 254                   (Private Internet)
```

**Point clé de lecture** : ipcalc insère un **espace dans la représentation binaire, exactement à la frontière réseau / hôte**. À gauche de l'espace, les bits réseau ; à droite, les bits hôte.

```
   11000000.10101000.00001010. 00100101
   \_______________________/  \______/
        24 bits RESEAU         8 bits HOTE
                            ^
                            |
                  frontière marquée par l'espace
```

Quand la frontière tombe **au milieu d'un octet** (masque non multiple de 8), l'espace apparaît au milieu de l'octet, par exemple `10101100.00010000.0010 1101.11001000` pour un /20.

### Méthode en 7 étapes

Reprenons `192.168.10.37/24`, puis traitons un cas plus difficile.

```
 ETAPE 1 : convertir l'adresse en binaire
 ETAPE 2 : écrire le masque en binaire (N bits à 1, puis des 0)
 ETAPE 3 : placer la frontière réseau/hôte
 ETAPE 4 : NETWORK   = Adresse ET Masque        (bits hôte -> tous à 0)
 ETAPE 5 : BROADCAST = bits hôte tous à 1
 ETAPE 6 : HostMin   = Network + 1 ;  HostMax = Broadcast - 1
 ETAPE 7 : Hosts/Net = 2^(bits hôte) - 2
```

### Exemple A — `192.168.10.37/24` (frontière sur un octet)

```
 Adresse   : 11000000.10101000.00001010.00100101   = 192.168.10.37
 Masque /24: 11111111.11111111.11111111.00000000   = 255.255.255.0
             ------------------------------------  ET bit à bit
 Network   : 11000000.10101000.00001010.00000000   = 192.168.10.0

 Broadcast : 11000000.10101000.00001010.11111111   = 192.168.10.255
 HostMin   : 11000000.10101000.00001010.00000001   = 192.168.10.1
 HostMax   : 11000000.10101000.00001010.11111110   = 192.168.10.254
 Hosts/Net : 2^8 - 2 = 254
```

### Exemple B — `192.168.1.130/26` (frontière au milieu du dernier octet)

C'est le cas qui pose problème aux étudiants : travaillons uniquement sur l'octet concerné (le 4e).

```
 /26 = 26 bits à 1 = 3 octets complets (24) + 2 bits dans le 4e octet
 Masque : 11111111.11111111.11111111.11 000000   = 255.255.255.192
                                      ^^ ^^^^^^
                                      |  6 bits HOTE
                                      2 bits RESEAU dans cet octet

 Adresse (4e octet) : 130 = 1 0 | 0 0 0 0 1 0
                              ^^   ^^^^^^^^^^
                           réseau     hôte

 Address:   192.168.1.130        11000000.10101000.00000001.10 000010
 Netmask:   255.255.255.192 = 26 11111111.11111111.11111111.11 000000
 Wildcard:  0.0.0.63             00000000.00000000.00000000.00 111111
 =>
 Network:   192.168.1.128/26     11000000.10101000.00000001.10 000000
 Broadcast: 192.168.1.191        11000000.10101000.00000001.10 111111
 HostMin:   192.168.1.129        11000000.10101000.00000001.10 000001
 HostMax:   192.168.1.190        11000000.10101000.00000001.10 111110
 Hosts/Net: 62                   (2^6 - 2)
```

Vérification de la lecture : les deux premiers bits du 4e octet (`10`) sont **figés** pour tout le réseau ; les 6 autres varient de `000000` à `111111`, soit de `.128` à `.191`.

### Exemple C — `172.16.45.200/20` (frontière au milieu du 3e octet)

```
 /20 = 16 bits (2 octets) + 4 bits dans le 3e octet

 Address:   172.16.45.200         10101100.00010000.0010 1101.11001000
 Netmask:   255.255.240.0 = 20    11111111.11111111.1111 0000.00000000
 Wildcard:  0.0.15.255            00000000.00000000.0000 1111.11111111
 =>
 Network:   172.16.32.0/20        10101100.00010000.0010 0000.00000000
 Broadcast: 172.16.47.255         10101100.00010000.0010 1111.11111111
 HostMin:   172.16.32.1           10101100.00010000.0010 0000.00000001
 HostMax:   172.16.47.254         10101100.00010000.0010 1111.11111110
 Hosts/Net: 4094                  (2^12 - 2)
```

Détail du 3e octet : `45 = 0010 1101`. On garde les 4 premiers bits (`0010`), on met le reste à 0 pour le réseau (`0010 0000` = 32) et à 1 pour le broadcast (`0010 1111` = 47).

### Visualisation : le ET logique qui donne l'adresse réseau

```
        Adresse IP   :  1 1 0 0 0 0 0 0 . 1 0 1 0 1 0 0 0 . ...
                         ET ET ET ET ET ET ET ET   ...
        Masque       :  1 1 1 1 1 1 1 1 . 1 1 1 1 1 1 1 1 . ...
                        ---------------------------------------
        Réseau       :  1 1 0 0 0 0 0 0 . 1 0 1 0 1 0 0 0 . ...

        Règle :   1 ET x = x          (le bit est conservé)
                  0 ET x = 0          (le bit est effacé)
```

### Rôle des quatre adresses remarquables d'un réseau

```
   192.168.1.128/26  (exemple B)

   .128                 .129  ...............  .190                 .191
    |                    |                      |                    |
 +------+   +------------------------------------------+       +-----------+
 |RESEAU|   |      adresses attribuables aux hôtes     |       | BROADCAST |
 +------+   +------------------------------------------+       +-----------+
 identifie   HostMin                          HostMax            diffusion
 le réseau   (1re machine)                (dernière machine)     à tous les hôtes
 (non attribuable)                                              (non attribuable)
```

---

## 1.4 Méthodes de calcul rapide

### Méthode du « pas » (magic number / taille de bloc)

Quand la frontière est dans un octet, ce dernier est **découpé en blocs de taille fixe**.

```
   Taille du bloc = 256 - (valeur du masque dans l'octet concerné)
```

| Masque (octet) | /  | Taille du bloc |
|---|---|---|
| 128 | /25, /9, /17 | 128 |
| 192 | /26, /10, /18 | 64 |
| 224 | /27, /11, /19 | 32 |
| 240 | /28, /12, /20 | 16 |
| 248 | /29, /13, /21 | 8 |
| 252 | /30, /14, /22 | 4 |

**Application** : `192.168.1.130/26` -> bloc de 64 (`256 - 192`).

```
 Les réseaux du 4e octet commencent à :  0 , 64 , 128 , 192
                                         |    |     |     |
 130 est compris entre 128 et 191   ---------------+
 => Network = .128   Broadcast = .191 (début du bloc suivant - 1)
```

**Application** : `172.16.45.200/20` -> octet concerné = le 3e, masque 240, bloc de 16.

```
 Réseaux du 3e octet : 0, 16, 32, 48 ...    45 est entre 32 et 47
 => Network = 172.16.32.0    Broadcast = 172.16.47.255
```

### Retrouver le nombre de bits hôtes à partir du nombre de machines

```
   Besoin de H hôtes  ->  trouver le plus petit h tel que 2^h - 2 >= H

   H = 50  -> 2^5 - 2 = 30 (insuffisant) ; 2^6 - 2 = 62 (OK)  -> h = 6 -> /26
   H = 500 -> 2^9 - 2 = 510 (OK)                              -> h = 9 -> /23
```

Rappel : préfixe = `32 - h`.

### Deux machines sont-elles dans le même réseau ?

On calcule l'adresse réseau de chacune **avec le même masque** et on compare.

```
 A = 192.168.1.70 /25  ->  70  = 0|1000110  -> réseau .0    (bloc 0-127)
 B = 192.168.1.130/25  ->  130 = 1|0000010  -> réseau .128  (bloc 128-255)
 Résultats différents => réseaux différents => il faut un routeur pour communiquer.
```

---

## 1.5 Découpage en sous-réseaux (subnetting)

### Principe : emprunter des bits à la partie hôte

On **prolonge le masque** : on transforme des bits d'hôte en bits de **sous-réseau**.

```
 Réseau de départ : 192.168.1.0/24

   Partie réseau (24 bits)      | hôte (8 bits)
   11000000.10101000.00000001   | 00000000

 On emprunte 2 bits -> nouveau masque /26

   Partie réseau (24 bits)      | SR | hôte (6 bits)
   11000000.10101000.00000001   | 00 | 000000
                                | 01 | 000000
                                | 10 | 000000
                                | 11 | 000000
                                  ^^
                    2 bits empruntés -> 2^2 = 4 sous-réseaux
```

### Format ipcalc pour le découpage : `ipcalc 192.168.1.0/24 /26`

ipcalc affiche le réseau d'origine, puis le **nouveau masque**, et enfin chaque sous-réseau. Les bits empruntés sont ceux qui séparent l'ancienne frontière de la nouvelle :

```
Netmask:   255.255.255.0 = 24        11111111.11111111.11111111. 00000000
Netmask 2: 255.255.255.192 = 26      11111111.11111111.11111111.11 000000
                                                                ^^
                                                    bits de sous-réseau

Subnet 1:  Network   192.168.1.0/26     ...00000001.00 000000
           Broadcast 192.168.1.63       ...00000001.00 111111
           HostMin   192.168.1.1        HostMax 192.168.1.62     Hosts: 62

Subnet 2:  Network   192.168.1.64/26    ...00000001.01 000000
           Broadcast 192.168.1.127      ...00000001.01 111111
           HostMin   192.168.1.65       HostMax 192.168.1.126    Hosts: 62

Subnet 3:  Network   192.168.1.128/26   ...00000001.10 000000
           Broadcast 192.168.1.191      ...00000001.10 111111
           HostMin   192.168.1.129      HostMax 192.168.1.190    Hosts: 62

Subnet 4:  Network   192.168.1.192/26   ...00000001.11 000000
           Broadcast 192.168.1.255      ...00000001.11 111111
           HostMin   192.168.1.193      HostMax 192.168.1.254    Hosts: 62

Subnets: 4        Hosts: 4 x 62 = 248
```

Remarquez que 248 < 254 : chaque sous-réseau « consomme » 2 adresses (réseau + broadcast), donc le découpage fait **perdre** des adresses utilisables.

### Représentation graphique du découpage

```
 192.168.1.0/24  (256 adresses)
 |----------------------------------------------------------------|
 0                                                              255

 Découpé en 4 x /26 (64 adresses chacune)

 |---------------|---------------|---------------|---------------|
 0              63 64           127 128          191 192         255
 .0/26            .64/26          .128/26          .192/26
 hôtes .1-.62     hôtes .65-.126  hôtes .129-.190  hôtes .193-.254
```

### Découpage à tailles variables (VLSM)

On n'est pas obligé de créer des sous-réseaux de même taille. Exemple : adapter les sous-réseaux aux besoins réels à partir de `192.168.1.0/24`.

| Service | Besoin | Masque | Réseau attribué | Plage | Broadcast |
|---|---|---|---|---|---|
| Production | 100 hôtes | /25 (126) | 192.168.1.0/25 | .1 - .126 | .127 |
| Administration | 50 hôtes | /26 (62) | 192.168.1.128/26 | .129 - .190 | .191 |
| Serveurs | 20 hôtes | /27 (30) | 192.168.1.192/27 | .193 - .222 | .223 |
| Liaison routeurs | 2 hôtes | /30 (2) | 192.168.1.224/30 | .225 - .226 | .227 |

**Règle d'or du VLSM** : on traite d'abord les **plus gros besoins**, on place chaque bloc à la suite du précédent, et chaque réseau doit commencer à un multiple de sa propre taille.  
**De fait, lors d'un découpage, on calcule la division du net en subnet selon la taille effective dudit subnet, ET PAS SELON LE NOMBRE DE MACHINES PREVUES à affecter.**
*Voir Exo décompo pour exemple*

```
 0         128        192   224 228                          256
 |----------|----------|-----|--|--------------------------|
 | Prod /25 | Admin /26|Serv |LS|     libre pour la suite   |
 |  (128)   |   (64)   |/27  |/30|                          |
```

---

## 1.6 Classes, adresses privées et adresses spéciales

### Les anciennes classes (adressage *classful*)

Avant le CIDR (1993), la classe se déduisait des premiers bits. ipcalc l'affiche encore par habitude.

```
 Classe A :  0xxxxxxx . ........ . ........ . ........     1.0.0.0   -> 126.255.255.255   (/8 par défaut)
 Classe B :  10xxxxxx . xxxxxxxx . ........ . ........   128.0.0.0   -> 191.255.255.255   (/16 par défaut)
 Classe C :  110xxxxx . xxxxxxxx . xxxxxxxx . ........   192.0.0.0   -> 223.255.255.255   (/24 par défaut)
 Classe D :  1110xxxx . ........                         224.0.0.0   -> 239.255.255.255   (multicast)
 Classe E :  1111xxxx . ........                         240.0.0.0   -> 255.255.255.255   (réservé)

 x = bits réseau       . = bits hôte
```

| Classe | Premier octet | Masque par défaut | Usage |
|---|---|---|---|
| A | 1 - 126 | /8 | très grands réseaux |
| B | 128 - 191 | /16 | grands réseaux |
| C | 192 - 223 | /24 | petits réseaux |
| D | 224 - 239 | - | multicast |
| E | 240 - 255 | - | expérimental |

Aujourd'hui l'adressage est **classless** (CIDR) : seul le masque compte.

### Adresses privées (RFC 1918)

Non routées sur Internet, réutilisables librement en interne (avec NAT pour sortir).

| Plage | Préfixe | Nombre d'adresses |
|---|---|---|
| 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 | 16 777 216 |
| 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 | 1 048 576 |
| 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 | 65 536 |

### Autres plages spéciales

| Plage | Rôle |
|---|---|
| `0.0.0.0/8` | « cette machine / ce réseau » ; `0.0.0.0/0` = route par défaut |
| `127.0.0.0/8` | **loopback** (`127.0.0.1` = *localhost*) |
| `169.254.0.0/16` | **APIPA / link-local** : auto-adressage quand aucun DHCP ne répond |
| `100.64.0.0/10` | espace partagé des opérateurs (CGNAT, RFC 6598) |
| `224.0.0.0/4` | multicast |
| `255.255.255.255` | broadcast limité (tout le segment local) |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | adresses de documentation |

### Types de communication

```
 UNICAST            BROADCAST               MULTICAST
 1 -> 1             1 -> tous               1 -> un groupe

   A ----> B          A ----> B               A ----> B  (abonné)
                         \--> C                  \--> C  (abonné)
                         \--> D                   X--> D (non abonné)
```

---

## 1.7 Introduction à IPv6

IPv4 (32 bits, ~4,3 milliards d'adresses) est épuisé. IPv6 utilise **128 bits**, écrits en **8 groupes de 16 bits en hexadécimal**.

```
 2001:0db8:85a3:0000:0000:8a2e:0370:7334
 \__/ \__/ \__/ \__/ \__/ \__/ \__/ \__/
  16   16   16   16   16   16   16   16   = 128 bits
```

**Règles d'abréviation** :
1. On peut supprimer les zéros de tête d'un groupe : `0db8` -> `db8`.
2. Une seule suite de groupes à zéro peut être remplacée par `::`.

```
 2001:0db8:85a3:0000:0000:8a2e:0370:7334
 2001:db8:85a3::8a2e:370:7334                    (forme abrégée)
```

```
 Adresse IPv6 unicast globale typique :

 |   48 bits    | 16 bits  |        64 bits          |
 | préfixe      | ID de    |   identifiant d'interface|
 | global       | sous-rés.|                         |
 |<------------ /64 : le réseau ----->|<-- hôte --->|
```

| Préfixe | Type |
|---|---|
| `::1/128` | loopback |
| `fe80::/10` | link-local (obligatoire sur chaque interface) |
| `fc00::/7` | adresses locales uniques (ULA, équivalent du privé) |
| `2000::/3` | unicast global |
| `ff00::/8` | multicast (IPv6 n'a **pas de broadcast**) |

Un sous-réseau IPv6 standard est un **/64**.

---

## 1.8 Exercices

Pour chacun, donner dans le **format ipcalc** : masque (décimal + CIDR), wildcard, Network, Broadcast, HostMin, HostMax, Hosts/Net, avec la représentation binaire et la frontière réseau/hôte.

1. `192.168.5.200/25`
2. `172.20.100.5/22`
3. `10.45.67.89/12`
4. `10.1.1.1 255.255.255.224` (retrouver le CIDR)
5. Quel masque minimal faut-il pour accueillir **50 machines** ? **500 machines** ?
6. `192.168.1.70` et `192.168.1.130` avec le masque `/25` sont-elles dans le même réseau ?
7. Découper `192.168.10.0/24` en **8 sous-réseaux égaux** : masque, réseaux, plages et broadcasts.
8. VLSM à partir de `10.0.0.0/24` : un réseau de 100 hôtes, un de 50, un de 25, deux liaisons point à point.
9. L'adresse `192.168.1.64/26` est-elle une adresse d'hôte valide ? Et `192.168.1.127/26` ?
10. Abréger `2001:0db8:0000:0000:0000:ff00:0042:8329`.

(Corrigés en fin de document.)

---

# Partie 2 — Le modèle OSI et l'architecture TCP/IP

## 2.1 Pourquoi des modèles en couches ?

Faire communiquer deux machines est un problème complexe : on le **découpe en couches**, chacune ayant un rôle précis et ne dialoguant qu'avec les couches adjacentes.

Avantages :
- **Interopérabilité** : des constructeurs différents peuvent fabriquer des couches compatibles.
- **Modularité** : on peut changer une technologie (ex. Wi-Fi -> Ethernet) sans toucher aux autres couches.
- **Dépannage** : on isole un problème couche par couche.

## 2.2 Le modèle OSI (7 couches)

OSI (*Open Systems Interconnection*) a été normalisé par l'ISO. C'est un **modèle de référence**, utilisé comme vocabulaire commun.

```
 +-----+--------------+-------------------------------+--------------------+
 |  N° | Couche       | Rôle                          | Unité de données   |
 +-----+--------------+-------------------------------+--------------------+
 |  7  | Application  | Interface avec l'application  | Données            |
 +-----+--------------+-------------------------------+--------------------+
 |  6  | Présentation | Format, chiffrement,          | Données            |
 |     |              | compression, codage           |                    |
 +-----+--------------+-------------------------------+--------------------+
 |  5  | Session      | Ouverture, maintien et        | Données            |
 |     |              | fermeture des dialogues       |                    |
 +-----+--------------+-------------------------------+--------------------+
 |  4  | Transport    | Communication de bout en bout,| Segment (TCP)      |
 |     |              | fiabilité, ports              | Datagramme (UDP)   |
 +-----+--------------+-------------------------------+--------------------+
 |  3  | Réseau       | Adressage logique, routage    | Paquet             |
 +-----+--------------+-------------------------------+--------------------+
 |  2  | Liaison de   | Adressage physique (MAC),     | Trame              |
 |     | données      | accès au support, détection   |                    |
 |     |              | d'erreurs                     |                    |
 +-----+--------------+-------------------------------+--------------------+
 |  1  | Physique     | Transmission des bits sur le  | Bits               |
 |     |              | support (câble, ondes)        |                    |
 +-----+--------------+-------------------------------+--------------------+
```

Moyens mnémotechniques (de la couche 7 à 1) : *« **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing »*. En français, de 1 à 7 : « **P**our **L**e **R**éseau, **T**ransmettez **S**ur **P**ort **A**ppropriés ».

### Détail et équipements par couche

| Couche | Fonctions détaillées | Adresse / identifiant | Équipements | Exemples de protocoles / normes |
|---|---|---|---|---|
| 7 Application | services réseau pour les applications | URL, nom DNS | passerelles applicatives, proxy, pare-feu applicatif | HTTP, DNS, SMTP, FTP, SSH |
| 6 Présentation | encodage (ASCII, UTF-8), chiffrement, compression | - | - | TLS (en partie), JPEG, MPEG |
| 5 Session | synchronisation, reprise de dialogue | - | - | NetBIOS, RPC, sessions TLS |
| 4 Transport | segmentation, contrôle de flux et d'erreurs, multiplexage | **numéro de port** | pare-feu (filtrage par port) | TCP, UDP |
| 3 Réseau | adressage, routage, fragmentation | **adresse IP** | **routeur**, switch de niveau 3 | IP, ICMP, OSPF |
| 2 Liaison | trames, adressage local, contrôle d'accès au média | **adresse MAC** | **switch**, pont, carte réseau | Ethernet, Wi-Fi, ARP, PPP |
| 1 Physique | signaux électriques, optiques, radio ; connecteurs | - | câbles, hub, répéteur, fibre | RJ45, fibre, 802.11 (radio) |

### Les deux grandes familles de couches

```
   COUCHES HAUTES (applications)          COUCHES BASSES (transport des données)
 +--------------------------------+   +----------------------------------------+
 | 7 Application                  |   | 4 Transport                            |
 | 6 Présentation                 |   | 3 Réseau                               |
 | 5 Session                      |   | 2 Liaison de données                   |
 |  -> dialoguent avec            |   | 1 Physique                             |
 |     l'utilisateur / le logiciel|   |  -> acheminent les données             |
 +--------------------------------+   +----------------------------------------+
```

## 2.3 L'architecture TCP/IP

TCP/IP est le modèle **réellement implémenté** sur Internet. Il est plus simple : **4 couches** (parfois présenté à 5 en regroupant Accès réseau en Physique + Liaison).

### Correspondance OSI <-> TCP/IP

```
         MODELE OSI                      MODELE TCP/IP
 +-----------------------+       +-----------------------------+
 | 7  Application        |       |                             |
 +-----------------------+       |                             |
 | 6  Présentation       |  ===> |        APPLICATION          |
 +-----------------------+       |  (HTTP, DNS, SMTP, SSH ...) |
 | 5  Session            |       |                             |
 +-----------------------+       +-----------------------------+
 | 4  Transport          |  ===> |        TRANSPORT            |
 |                       |       |        (TCP, UDP)           |
 +-----------------------+       +-----------------------------+
 | 3  Réseau             |  ===> |        INTERNET            |
 |                       |       |   (IP, ICMP, ARP*, IGMP)    |
 +-----------------------+       +-----------------------------+
 | 2  Liaison de données |       |                             |
 +-----------------------+  ===> |        ACCES RESEAU         |
 | 1  Physique           |       |   (Ethernet, Wi-Fi ...)     |
 +-----------------------+       +-----------------------------+

 * ARP est à cheval entre couche 2 et 3 (souvent classé en couche 2/3).
```

| Couche TCP/IP | Rôle |
|---|---|
| **Application** | regroupe toutes les fonctions applicatives (OSI 5-6-7) |
| **Transport** | communication de processus à processus (ports), fiabilité optionnelle |
| **Internet** | adressage IP et routage entre réseaux |
| **Accès réseau** | tout ce qui concerne le lien local (trames, MAC, support physique) |

## 2.4 L'encapsulation et la décapsulation

Lors de l'envoi, chaque couche **ajoute son en-tête** (*header*) aux données reçues de la couche supérieure : c'est l'**encapsulation**. À la réception, chaque couche **retire** son en-tête : c'est la **décapsulation**.

```
   MACHINE A (émetteur)                              MACHINE B (récepteur)

 Application   [          DONNEES          ]    ^    Application
                         |                       |
 Transport     [ En-tête TCP |  DONNEES    ]     |    Transport
                         |        = SEGMENT      |
 Internet      [ En-tête IP | En-tête TCP | DONNEES ]  Internet
                         |        = PAQUET       |
 Accès réseau  [ En-tête | En-tête IP | En-tête TCP | DONNEES | FCS ]
                 Ethernet                = TRAME
                         |                       |
                         v                       |
                 Bits sur le support  ---------->+
                 (010110101...)
```

Vue en « poupées russes » :

```
 +-----------------------------------------------------------------+
 | Trame Ethernet                                                  |
 | +-------------------------------------------------------------+ |
 | | Paquet IP                                                   | |
 | | +---------------------------------------------------------+ | |
 | | | Segment TCP                                             | | |
 | | | +-----------------------------------------------------+ | | |
 | | | |  Données applicatives (ex : requête HTTP)           | | | |
 | | | +-----------------------------------------------------+ | | |
 | | +---------------------------------------------------------+ | |
 | +-------------------------------------------------------------+ |
 +-----------------------------------------------------------------+
```

### Adressage par couche : qui identifie quoi ?

```
 Couche 4 (Transport) : PORT          -> quelle APPLICATION sur la machine ?
 Couche 3 (Réseau)    : ADRESSE IP    -> quelle MACHINE sur quel RESEAU ?
 Couche 2 (Liaison)   : ADRESSE MAC   -> quelle INTERFACE sur le lien LOCAL ?

   Un colis : ...le n° d'appartement (port)  -> l'adresse postale (IP)
              ...la porte d'entrée voisine (MAC, saut par saut)
```

### Ce qui change (ou non) pendant le trajet à travers un routeur

```
  PC A ----------- Routeur ----------- PC B
  IP A                                  IP B
  MAC A -> MAC R1    MAC R2 -> MAC B

  Adresses IP  (source/destination) : INCHANGEES de bout en bout
  Adresses MAC (source/destination) : REECRITES à chaque saut (chaque réseau local)
```

---

# Partie 3 — Les protocoles de la suite TCP/IP

## 3.1 Vue d'ensemble

```
 +-------------------------------------------------------------------------+
 | APPLICATION | HTTP  HTTPS  FTP  SSH  Telnet  SMTP  POP3  IMAP  DNS DHCP |
 |             | SNMP  NTP  SMB  LDAP                                      |
 +-------------------------------------------------------------------------+
 | TRANSPORT   |               TCP                |          UDP          |
 +-------------------------------------------------------------------------+
 | INTERNET    |       IPv4 / IPv6      |    ICMP / ICMPv6   |    IGMP     |
 |             |   OSPF, BGP (routage) -----> transportés par IP/TCP       |
 +-------------------------------------------------------------------------+
 | ACCES       |   ARP (IPv4)  |  Ethernet  |  Wi-Fi  |  PPP  | VLAN 802.1Q|
 | RESEAU      |   NDP (IPv6)                                              |
 +-------------------------------------------------------------------------+
```

---

## 3.2 Couche Accès réseau : Ethernet et ARP

### La trame Ethernet II

```
 +----------+--------+--------+----------+------------------+-------+
 | Préambule| MAC    | MAC    | EtherType|     Données      |  FCS  |
 | + SFD    | dest.  | source |          |   (46-1500 octets)|       |
 | 8 octets | 6 oct. | 6 oct. | 2 oct.   |                  | 4 oct.|
 +----------+--------+--------+----------+------------------+-------+
                     <-------- En-tête : 14 octets -------->
```

- **Adresse MAC** : 48 bits, écrite en hexadécimal (`3C:52:82:AB:12:EF`). Les 24 premiers bits identifient le constructeur (OUI), les 24 derniers l'interface.
- **EtherType** : indique le protocole encapsulé (`0x0800` = IPv4, `0x0806` = ARP, `0x86DD` = IPv6, `0x8100` = VLAN).
- **FCS** : somme de contrôle (CRC) pour détecter les erreurs.
- **MTU** Ethernet : 1500 octets de données utiles.
- Adresse de broadcast MAC : `FF:FF:FF:FF:FF:FF`.

### ARP (*Address Resolution Protocol*)

**Problème** : pour envoyer une trame, il faut la **MAC** du destinataire, alors qu'on ne connaît que son **IP**. ARP fait la correspondance IP -> MAC **sur le réseau local**.

```
  PC A (192.168.1.10)                              PC B (192.168.1.20)
  MAC AA:AA:AA:AA:AA:AA                            MAC BB:BB:BB:BB:BB:BB

        |  ARP Request  (BROADCAST  FF:FF:FF:FF:FF:FF)   |
        |  "Qui a 192.168.1.20 ? Répondre à 192.168.1.10"|
        |----------------------------------------------->|  (reçu par TOUS)
        |                                                |
        |  ARP Reply  (UNICAST vers AA:AA:AA:AA:AA:AA)   |
        |  "192.168.1.20 est à BB:BB:BB:BB:BB:BB"        |
        |<-----------------------------------------------|
        |                                                |
   A mémorise dans son CACHE ARP :  192.168.1.20 -> BB:BB:BB:BB:BB:BB
```

Si la destination est **hors du réseau local**, la machine fait une requête ARP pour l'adresse de sa **passerelle par défaut** (routeur), pas pour la destination finale.

Commandes : `arp -a` (Windows/Linux), `ip neigh` (Linux).

**Remarque** : IPv6 remplace ARP par **NDP** (*Neighbor Discovery Protocol*, via ICMPv6).

---

## 3.3 Couche Internet : IP, ICMP

### Le paquet IPv4

```
  0                   1                   2                   3
  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 |Version|  IHL  |      DSCP/ECN |         Longueur totale       |
 +-------+-------+---------------+-+-+-+-----------------------+
 |        Identification         |F|D|M|   Fragment Offset     |
 +---------------+---------------+-+-+-+-----------------------+
 |      TTL      |   Protocole   |       Somme de contrôle       |
 +---------------+---------------+-------------------------------+
 |                        Adresse IP source                      |
 +---------------------------------------------------------------+
 |                     Adresse IP destination                    |
 +---------------------------------------------------------------+
 |                    Options (facultatif) + bourrage            |
 +---------------------------------------------------------------+
 |                           DONNEES                             |
 +---------------------------------------------------------------+
```

| Champ | Taille | Rôle |
|---|---|---|
| Version | 4 bits | `4` pour IPv4 |
| IHL | 4 bits | longueur de l'en-tête en mots de 32 bits (min 5 = 20 octets) |
| DSCP/ECN | 8 bits | qualité de service, notification de congestion |
| Longueur totale | 16 bits | en-tête + données, en octets (max 65 535) |
| Identification, Flags, Fragment Offset | 16 + 3 + 13 bits | **fragmentation** (DF = ne pas fragmenter, MF = d'autres fragments suivent) |
| **TTL** | 8 bits | durée de vie : décrémenté à chaque routeur ; à 0 le paquet est détruit (évite les boucles) |
| **Protocole** | 8 bits | protocole transporté : `1` ICMP, `6` TCP, `17` UDP |
| Somme de contrôle | 16 bits | vérifie uniquement l'**en-tête** |
| Adresse source / destination | 32 bits chacune | adresses IPv4 |

### Fragmentation et MTU

Si un paquet dépasse le **MTU** du lien, il est découpé en fragments (sauf si DF=1, auquel cas il est détruit et un message ICMP est renvoyé).

```
 Paquet de 4000 octets, MTU = 1500 :

 +---------------------------------------------------+
 |                 Paquet d'origine                   |
 +---------------------------------------------------+
        |
        v
 +----------------+  +----------------+  +--------+
 | Fragment 1     |  | Fragment 2     |  | Frag. 3|
 | MF=1 offset=0  |  | MF=1 offset=185|  | MF=0   |
 +----------------+  +----------------+  +--------+
 (réassemblage uniquement par la machine DESTINATAIRE)
```

### Le routage : comment un hôte décide

```
  Un hôte A veut joindre une IP destination D. Il applique son masque :

   D est dans MON réseau ? (A.réseau == D.réseau)
        |                                     |
       OUI                                   NON
        |                                     |
  ARP de D directement                 ARP de la PASSERELLE
  et envoi de la trame à D             et envoi de la trame au routeur
```

Un routeur consulte sa **table de routage** et choisit la route dont le préfixe est le **plus long** qui contient l'adresse (*longest prefix match*).

```
 Table de routage :
   10.0.0.0/8       -> via 192.168.1.1
   10.1.0.0/16      -> via 192.168.1.2
   0.0.0.0/0        -> via 192.168.1.254   (route par défaut)

 Destination 10.1.5.9 :  correspond à /8 ET à /16 et /0  ->  on choisit /16
```

### ICMP (*Internet Control Message Protocol*)

ICMP est le protocole de **diagnostic et de signalisation d'erreurs** d'IP (IP protocole 1). Il ne transporte pas de données utilisateur.

| Type | Code | Message | Usage |
|---|---|---|---|
| 0 | 0 | Echo Reply | réponse au `ping` |
| 3 | 0 | Network Unreachable | réseau inaccessible |
| 3 | 1 | Host Unreachable | hôte inaccessible |
| 3 | 3 | Port Unreachable | aucun service sur ce port UDP |
| 8 | 0 | Echo Request | `ping` |
| 11 | 0 | Time Exceeded (TTL) | utilisé par `traceroute` |

```
  ping :                              traceroute (principe) :

  A ---- Echo Request ---> B          A -- TTL=1 --> R1  (TTL=0 : R1 renvoie "Time Exceeded")
  A <---- Echo Reply ----- B          A -- TTL=2 --> R1 --> R2 (R2 renvoie "Time Exceeded")
                                      A -- TTL=3 --> R1 --> R2 --> B (B répond)
                                      => on découvre chaque routeur du chemin
```

---

## 3.4 Couche Transport : TCP et UDP

### Rôle commun : les ports

Le **numéro de port** (16 bits, 0 à 65 535) identifie l'application sur la machine. Un **socket** = IP + port + protocole.

```
  Connexion identifiée par 5 éléments (le « 5-uplet ») :

  [ protocole ; IP source ; port source ; IP destination ; port destination ]
  [   TCP     ; 192.168.1.10 ; 51234   ;  93.184.216.34  ;   443         ]
```

| Plage | Nom | Usage |
|---|---|---|
| 0 - 1023 | ports **bien connus** (*well-known*) | services standard (nécessitent des droits sur Unix) |
| 1024 - 49151 | ports **enregistrés** | applications |
| 49152 - 65535 | ports **dynamiques / éphémères** | ports source côté client |

### UDP (*User Datagram Protocol*) — simple et rapide

**Sans connexion**, sans garantie : pas d'accusé de réception, pas de réordonnancement, pas de retransmission.

```
 +-------------------+-------------------+
 |  Port source      |  Port destination |   16 bits chacun
 +-------------------+-------------------+
 |  Longueur         |  Somme de contrôle|   16 bits chacun
 +-------------------+-------------------+
 |                DONNEES                |
 +---------------------------------------+
   En-tête total : 8 octets seulement
```

Usages : DNS, DHCP, streaming, voix sur IP, jeux en ligne, SNMP, NTP (là où la rapidité prime sur la fiabilité).

### TCP (*Transmission Control Protocol*) — fiable, orienté connexion

TCP garantit : **établissement de connexion**, **ordre** des données, **détection de pertes et retransmission**, **contrôle de flux**, **contrôle de congestion**.

```
  0                   1                   2                   3
  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 |          Port source          |       Port destination        |
 +-------------------------------+-------------------------------+
 |                      Numéro de séquence                       |
 +---------------------------------------------------------------+
 |                  Numéro d'accusé de réception (ACK)           |
 +-------+-----+-+-+-+-+-+-+-+---+-------------------------------+
 | Offset|Réser|C|E|U|A|P|R|S|F |          Fenêtre              |
 |       | vé  |W|C|R|C|S|S|Y|I |                               |
 |       |     |R|E|G|K|H|T|N|N |                               |
 +-------+-----+-+-+-+-+-+-+-+---+-------------------------------+
 |      Somme de contrôle        |       Pointeur d'urgence      |
 +-------------------------------+-------------------------------+
 |                 Options (facultatif)                          |
 +---------------------------------------------------------------+
 |                           DONNEES                             |
 +---------------------------------------------------------------+
   En-tête : 20 octets minimum
```

**Drapeaux (flags) essentiels** :

| Flag | Signification |
|---|---|
| **SYN** | demande d'ouverture de connexion (synchronisation des numéros de séquence) |
| **ACK** | accusé de réception (champ ACK valide) |
| **FIN** | fermeture propre de la connexion |
| **RST** | réinitialisation brutale (connexion refusée ou anormale) |
| **PSH** | transmettre immédiatement les données à l'application |
| **URG** | donnée urgente |

### L'ouverture de connexion : le *three-way handshake*

```
      CLIENT                                      SERVEUR
    (port 51234)                                 (port 80)
        |                                            |
        |-------- SYN, seq=x ----------------------->|   1) "Je veux me connecter"
        |                                            |
        |<------- SYN+ACK, seq=y, ack=x+1 -----------|   2) "OK, moi aussi"
        |                                            |
        |-------- ACK, seq=x+1, ack=y+1 ------------>|   3) "Reçu, c'est parti"
        |                                            |
        |============ Echange de données =============|
```

### La fermeture de connexion

```
      CLIENT                                      SERVEUR
        |-------- FIN, seq=u ----------------------->|   "J'ai fini d'envoyer"
        |<------- ACK, ack=u+1 -----------------------|
        |<------- FIN, seq=v -------------------------|   "Moi aussi j'ai fini"
        |-------- ACK, ack=v+1 ----------------------->|
        |                                            |
              (Connexion fermée)

  Une fermeture brutale utilise RST à la place.
```

### Fiabilité : numéros de séquence, ACK, retransmission

```
   EMETTEUR                              RECEPTEUR
      |--- Segment seq=1000 (500 o) ------->|
      |<-- ACK ack=1500 --------------------|   "J'ai tout reçu jusqu'à 1499"
      |--- Segment seq=1500 (500 o) ---X    |   (perdu)
      |      ... temporisation (timeout) ...|
      |--- Segment seq=1500 (500 o) ------->|   RETRANSMISSION
      |<-- ACK ack=2000 --------------------|
```

### Contrôle de flux : la fenêtre glissante

Le récepteur annonce dans le champ **Fenêtre** la quantité de données qu'il peut recevoir. L'émetteur ne dépasse pas cette valeur sans accusé.

```
   Données à envoyer :  [1][2][3][4][5][6][7][8][9]...
                         ^^^^^^^^^^^^^^^
                         |_ déjà acquittés
                              [4][5][6][7]   <- fenêtre courante (peut envoyer)
                                          [8][9]... <- pas encore autorisés
   Quand un ACK arrive, la fenêtre "glisse" vers la droite.
```

### TCP vs UDP

| Critère | TCP | UDP |
|---|---|---|
| Connexion | oui (3-way handshake) | non |
| Fiabilité | oui (ACK, retransmission) | non |
| Ordre des données | garanti | non garanti |
| Contrôle de flux / congestion | oui | non |
| En-tête | 20 octets minimum | 8 octets |
| Vitesse / surcoût | plus lent | plus rapide, léger |
| Exemples | web, mail, SSH, FTP | DNS, DHCP, VoIP, vidéo en direct |

---

## 3.5 Couche Application : les protocoles essentiels

### Table des ports à connaître par coeur

| Port | Protocole | Transport | Rôle |
|---|---|---|---|
| 20 / 21 | **FTP** | TCP | transfert de fichiers (20 données, 21 commandes) |
| 22 | **SSH** | TCP | accès distant sécurisé, SFTP/SCP |
| 23 | **Telnet** | TCP | accès distant **non chiffré** (à proscrire) |
| 25 | **SMTP** | TCP | envoi de courriers entre serveurs |
| 53 | **DNS** | UDP (TCP pour gros transferts) | résolution de noms |
| 67 / 68 | **DHCP** | UDP | attribution automatique d'adresses (67 serveur, 68 client) |
| 69 | **TFTP** | UDP | transfert de fichiers simplifié |
| 80 | **HTTP** | TCP | web non chiffré |
| 110 | **POP3** | TCP | récupération du courrier |
| 123 | **NTP** | UDP | synchronisation de l'heure |
| 143 | **IMAP** | TCP | accès au courrier sur le serveur |
| 161 / 162 | **SNMP** | UDP | supervision réseau |
| 389 | **LDAP** | TCP | annuaire |
| 443 | **HTTPS** | TCP | web chiffré (TLS) |
| 445 | **SMB** | TCP | partage de fichiers Windows |
| 587 / 993 / 995 | SMTP soumission / IMAPS / POP3S | TCP | versions sécurisées du courrier |
| 3389 | **RDP** | TCP | bureau à distance Windows |

### DHCP (*Dynamic Host Configuration Protocol*)

DHCP fournit automatiquement à un client : **adresse IP, masque, passerelle, serveurs DNS, durée de bail**. Le processus se nomme **DORA**.

```
     CLIENT (sans IP)                              SERVEUR DHCP
   (0.0.0.0, port 68)                         (192.168.1.1, port 67)
          |                                           |
          |--- 1) DHCP DISCOVER  (broadcast) -------->|   "Y a-t-il un serveur DHCP ?"
          |                                           |
          |<-- 2) DHCP OFFER  ------------------------|   "Je te propose 192.168.1.50/24"
          |                                           |
          |--- 3) DHCP REQUEST  (broadcast) --------->|   "J'accepte cette adresse"
          |                                           |
          |<-- 4) DHCP ACK  --------------------------|   "Confirmé : bail de 24 h"
          |                                           |
   Le client configure l'interface : IP + masque + passerelle + DNS
```

- Le client utilise `0.0.0.0` comme source et `255.255.255.255` comme destination au début.
- Si aucun serveur ne répond, Windows (et d'autres systèmes) s'auto-attribuent une adresse `169.254.x.x` (APIPA).
- Un **relais DHCP** (*DHCP relay / ip helper-address*) permet à un serveur d'être sur un autre réseau.

### DNS (*Domain Name System*)

DNS traduit un **nom** (`www.exemple.fr`) en **adresse IP** (et inversement). C'est un annuaire **distribué et hiérarchique**.

```
                         . (racine)
                         |
        +----------------+----------------+
       .com             .fr             .org      <- domaines de premier niveau (TLD)
                         |
                    +----+-----+
                exemple.fr   autre.fr             <- domaines de second niveau
                    |
             +------+------+
        www.exemple.fr   mail.exemple.fr          <- noms d'hôtes (FQDN)
```

**Résolution d'un nom** :

```
  Client            Résolveur DNS           Racine    Serveur .fr   Serveur exemple.fr
 (navigateur)       (box / FAI / 8.8.8.8)
     |                    |                    |            |               |
     |-- www.exemple.fr ->|                    |            |               |
     |                    |--- "www.exemple.fr ?" -------->|               |
     |                    |<-- "demande aux serveurs .fr" -|               |
     |                    |--------- "www.exemple.fr ?" --->|              |
     |                    |<-------- "demande à ns.exemple.fr" -|           |
     |                    |------------------ "www.exemple.fr ?" --------->|
     |                    |<----------------- "IP = 203.0.113.10" ----------|
     |<-- 203.0.113.10 ---|   (réponse mise en CACHE selon le TTL)
```

| Type d'enregistrement | Rôle |
|---|---|
| **A** | nom -> adresse IPv4 |
| **AAAA** | nom -> adresse IPv6 |
| **CNAME** | alias vers un autre nom |
| **MX** | serveur de messagerie du domaine |
| **NS** | serveurs de noms du domaine |
| **PTR** | adresse IP -> nom (résolution inverse) |
| **TXT** | texte libre (SPF, vérifications) |
| **SOA** | informations d'autorité sur la zone |

Outils : `nslookup`, `dig`, `host`.

### HTTP et HTTPS

HTTP fonctionne en **requête / réponse** au-dessus de TCP. HTTPS = HTTP dans un tunnel chiffré **TLS** (port 443).

```
   CLIENT (navigateur)                          SERVEUR WEB
         |                                          |
         |  GET /index.html HTTP/1.1                |
         |  Host: www.exemple.fr                    |
         |----------------------------------------->|
         |                                          |
         |  HTTP/1.1 200 OK                         |
         |  Content-Type: text/html                 |
         |  <html> ... </html>                      |
         |<-----------------------------------------|
```

| Méthode | Usage |
|---|---|
| GET | lire une ressource |
| POST | envoyer des données |
| PUT / PATCH | remplacer / modifier |
| DELETE | supprimer |

| Code | Famille | Exemples |
|---|---|---|
| 1xx | information | 100 Continue |
| 2xx | succès | **200** OK, 201 Created |
| 3xx | redirection | 301 Moved, 302 Found |
| 4xx | erreur client | **403** Forbidden, **404** Not Found |
| 5xx | erreur serveur | **500** Internal Error, 503 Unavailable |

### Les protocoles de messagerie

```
   Expéditeur            Serveur SMTP         Serveur SMTP          Boîte aux lettres
  (client mail)           de l'émetteur       du destinataire        (serveur POP3/IMAP)
       |----- SMTP --------->|------- SMTP -------->|                      |
                                                    |----- stockage ------>|
                                                                           |
                                                      Destinataire <-- POP3 / IMAP --|
```

- **SMTP** : **envoi** (et relais entre serveurs).
- **POP3** : **télécharge** les messages (et les supprime généralement du serveur).
- **IMAP** : **gère** les messages **sur le serveur** (synchronisation multi-appareils).

### SSH, Telnet, FTP

- **SSH** (22) : accès distant **chiffré** et authentifié, remplace Telnet ; sert aussi à transférer des fichiers (SCP, SFTP) et à créer des tunnels.
- **Telnet** (23) : texte **en clair** (mots de passe visibles sur le réseau) -> à ne plus utiliser.
- **FTP** (20/21) : transfert de fichiers avec **deux connexions** (commandes et données), **en clair**.

```
   FTP actif :                                  FTP passif :
   Client ===(commandes)==> Serveur:21          Client ===(commandes)==> Serveur:21
   Client:Pn <==(données)=== Serveur:20         Client ===(données)====> Serveur:Pn
   (le serveur ouvre la connexion de données)   (le client ouvre les deux : mieux avec un pare-feu)
```

### NAT / PAT (traduction d'adresses)

Le **NAT** remplace les adresses privées par une adresse publique à la sortie du réseau. Le **PAT** (NAT *overload*) permet à **plusieurs hôtes de partager une seule IP publique** en distinguant les flux par le **port source**.

```
  RESEAU PRIVE                      ROUTEUR NAT                       INTERNET

  192.168.1.10:51000  ---->  Table de traduction  ---->  203.0.113.5:40001  -> serveur
  192.168.1.11:51000  ---->  192.168.1.10:51000 <-> 203.0.113.5:40001
                             192.168.1.11:51000 <-> 203.0.113.5:40002
                                                  ---->  203.0.113.5:40002  -> serveur
```

---

## 3.6 Scénario complet : « j'ouvre une page web »

Suivons ce qui se passe quand `192.168.1.10/24` (passerelle `192.168.1.1`, DNS `192.168.1.1`) ouvre `http://www.exemple.fr`.

```
 1. DHCP   (déjà fait)    : le PC a son IP, son masque, sa passerelle, son DNS
 2. DNS    : "www.exemple.fr ?"  ->  203.0.113.10
 3. IP     : 203.0.113.10 est HORS du réseau 192.168.1.0/24 -> envoi à la passerelle
 4. ARP    : "Qui a 192.168.1.1 ?"  ->  MAC du routeur
 5. TCP    : three-way handshake vers 203.0.113.10:80 (SYN, SYN+ACK, ACK)
 6. HTTP   : GET /  puis réponse 200 OK avec la page
 7. TCP    : fermeture de la connexion (FIN / ACK)
```

```
  PC ---- ARP ----> Routeur ---- Internet ----> Serveur web
  |  1.DNS (UDP/53) ----------------------------------->  (via le résolveur)
  |  2.SYN ----------------------------------------------->
  |  <---------------------------------------- 3.SYN+ACK
  |  4.ACK ----------------------------------------------->
  |  5.GET / --------------------------------------------->
  |  <---------------------------------------- 6.200 OK + HTML
```

### Outils de diagnostic par couche

| Couche | Commande | Vérifie |
|---|---|---|
| 1 | LED, testeur de câble, `ethtool` | lien physique |
| 2 | `arp -a`, `ip neigh` | résolution MAC |
| 3 | `ip a` / `ipconfig`, `ping`, `traceroute` / `tracert`, `ip route` | adressage, routage |
| 4 | `ss -tuln` / `netstat -an`, `nc`, `nmap` | ports ouverts, connexions |
| 7 | `nslookup`, `dig`, `curl` | DNS, HTTP |

### Travaux pratiques suggérés (Wireshark)

1. Capturer un `ping` : repérer ICMP Echo Request/Reply, TTL, adresses MAC et IP.
2. Capturer une **requête ARP** après `arp -d` : identifier broadcast et unicast.
3. Capturer une **connexion HTTP** : retrouver le three-way handshake et les numéros de séquence.
4. Capturer **DHCP DORA** (`ipconfig /release` puis `/renew`, ou `dhclient -r`).
5. Capturer une **requête DNS** : repérer le type d'enregistrement et le TTL de la réponse.
6. Comparer les adresses MAC avant/après un routeur pour constater la réécriture à chaque saut.

---

# Corrigés des exercices

### Exercice 1 — `192.168.5.200/25`
```
Address:   192.168.5.200         11000000.10101000.00000101.1 1001000
Netmask:   255.255.255.128 = 25  11111111.11111111.11111111.1 0000000
Wildcard:  0.0.0.127             00000000.00000000.00000000.0 1111111
=>
Network:   192.168.5.128/25      11000000.10101000.00000101.1 0000000
Broadcast: 192.168.5.255         11000000.10101000.00000101.1 1111111
HostMin:   192.168.5.129         11000000.10101000.00000101.1 0000001
HostMax:   192.168.5.254         11000000.10101000.00000101.1 1111110
Hosts/Net: 126
```

### Exercice 2 — `172.20.100.5/22`
```
Address:   172.20.100.5          10101100.00010100.011001 00.00000101
Netmask:   255.255.252.0 = 22    11111111.11111111.111111 00.00000000
Wildcard:  0.0.3.255             00000000.00000000.000000 11.11111111
=>
Network:   172.20.100.0/22       10101100.00010100.011001 00.00000000
Broadcast: 172.20.103.255        10101100.00010100.011001 11.11111111
HostMin:   172.20.100.1          10101100.00010100.011001 00.00000001
HostMax:   172.20.103.254        10101100.00010100.011001 11.11111110
Hosts/Net: 1022
```
(Bloc de 4 dans le 3e octet : 100, 104... donc 100-103.)

### Exercice 3 — `10.45.67.89/12`
```
Address:   10.45.67.89           00001010.0010 1101.01000011.01011001
Netmask:   255.240.0.0 = 12      11111111.1111 0000.00000000.00000000
Wildcard:  0.15.255.255          00000000.0000 1111.11111111.11111111
=>
Network:   10.32.0.0/12          00001010.0010 0000.00000000.00000000
Broadcast: 10.47.255.255         00001010.0010 1111.11111111.11111111
HostMin:   10.32.0.1
HostMax:   10.47.255.254
Hosts/Net: 1 048 574             (2^20 - 2)
```

### Exercice 4 — `255.255.255.224`
`224 = 11100000` -> 3 bits à 1 dans le 4e octet -> 24 + 3 = **/27**. Réseau de 32 adresses (30 hôtes). `10.1.1.1/27` -> Network `10.1.1.0`, Broadcast `10.1.1.31`, hôtes `.1` à `.30`.

### Exercice 5
- 50 machines : `2^6 - 2 = 62 >= 50` -> 6 bits hôtes -> **/26** (255.255.255.192).
- 500 machines : `2^9 - 2 = 510 >= 500` -> 9 bits hôtes -> **/23** (255.255.254.0).

### Exercice 6
Bloc de 128 : `.70` appartient à `192.168.1.0/25` (0-127), `.130` appartient à `192.168.1.128/25` (128-255). **Réseaux différents** : un routeur est nécessaire.

### Exercice 7 — 8 sous-réseaux de `192.168.10.0/24`
`2^3 = 8` -> on emprunte 3 bits -> **/27** (255.255.255.224), bloc de 32, 30 hôtes chacun.

| N° | Réseau | Hôtes | Broadcast |
|---|---|---|---|
| 1 | 192.168.10.0/27 | .1 - .30 | .31 |
| 2 | 192.168.10.32/27 | .33 - .62 | .63 |
| 3 | 192.168.10.64/27 | .65 - .94 | .95 |
| 4 | 192.168.10.96/27 | .97 - .126 | .127 |
| 5 | 192.168.10.128/27 | .129 - .158 | .159 |
| 6 | 192.168.10.160/27 | .161 - .190 | .191 |
| 7 | 192.168.10.192/27 | .193 - .222 | .223 |
| 8 | 192.168.10.224/27 | .225 - .254 | .255 |

### Exercice 8 — VLSM sur `10.0.0.0/24`

| Besoin | Masque | Réseau | Hôtes | Broadcast |
|---|---|---|---|---|
| 100 hôtes | /25 (126) | 10.0.0.0/25 | .1 - .126 | .127 |
| 50 hôtes | /26 (62) | 10.0.0.128/26 | .129 - .190 | .191 |
| 25 hôtes | /27 (30) | 10.0.0.192/27 | .193 - .222 | .223 |
| Liaison 1 | /30 (2) | 10.0.0.224/30 | .225 - .226 | .227 |
| Liaison 2 | /30 (2) | 10.0.0.228/30 | .229 - .230 | .231 |

Il reste `10.0.0.232` à `10.0.0.255` disponible pour de futurs besoins.

### Exercice 9 — `/26` : blocs de 64
- `192.168.1.64/26` est l'**adresse du réseau** (bits hôtes tous à 0) -> **non valide** pour un hôte.
- `192.168.1.127/26` est l'**adresse de broadcast** du réseau `.64/26` (bits hôtes tous à 1) -> **non valide** pour un hôte.

### Exercice 10 — IPv6
`2001:0db8:0000:0000:0000:ff00:0042:8329` -> `2001:db8::ff00:42:8329`

---

# Aide-mémoire

### Méthode de décomposition ipcalc (à réciter)

```
 1. Adresse en binaire, octet par octet
 2. Masque : N bits à 1 puis 0  (marquer la frontière par un espace)
 3. Network   = Adresse ET Masque          (bits hôte à 0)
 4. Broadcast = bits hôte à 1
 5. HostMin   = Network + 1
 6. HostMax   = Broadcast - 1
 7. Hosts/Net = 2^(32 - N) - 2
 8. Wildcard  = complément du masque
```

### Valeurs à connaître

```
 Poids des bits : 128 64 32 16 8 4 2 1
 Octets de masque : 128 192 224 240 248 252 254 255
 Taille du bloc  = 256 - octet de masque
 Hôtes utilisables = 2^h - 2
```

### Les 7 couches et leurs unités

```
 7 Application   | Données
 6 Présentation  | Données
 5 Session       | Données
 4 Transport     | Segment / Datagramme   | PORT
 3 Réseau        | Paquet                 | IP
 2 Liaison       | Trame                  | MAC
 1 Physique      | Bits
```

### Protocoles et transport

```
 TCP : HTTP(80) HTTPS(443) SSH(22) FTP(21) SMTP(25) POP3(110) IMAP(143) RDP(3389)
 UDP : DNS(53) DHCP(67/68) TFTP(69) NTP(123) SNMP(161)
 DNS : UDP en général, TCP pour les gros transferts de zone ou réponses volumineuses
```

### Ressources

- Calculateur d'adresses : <https://jodies.de/ipcalc>
- RFC 791 (IPv4), RFC 793 / 9293 (TCP), RFC 768 (UDP), RFC 1918 (adresses privées), RFC 4632 (CIDR), RFC 8200 (IPv6)
- Wireshark : <https://www.wireshark.org>
