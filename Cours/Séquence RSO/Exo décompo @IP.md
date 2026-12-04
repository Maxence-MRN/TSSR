# Décompo de 192.168.0.1/24

- @IP :       192.168.0.1         11000000.10101000.00000000. 00000001
- Netmask :   255.255.255.0       11111111.11111111.11111111. 00000000  
**Donc** :
- RSO :     192.168.0.0                    11000000.10101000.00000000. 00000000 Car tous les bits du NetID sont à 0
- Broadcast : 192.168.255                  11000000.10101000.00000000. 11111111 Car tous les bits du NetID sont à 1
- 1st adress: 192.168.0.1                  11000000.10101000.00000000. 00000001
- Last :      192.168.254                  11000000.10101000.00000000. 11111110
- Nb Host max : 32-24 = 8 -> 2^8-2=256-2=254 Sur ce RSO

**ATTENTION :**
Cet exemple est simplifié.
Une @dresse RSO n'est pas toujours à 0 (c'est selon la taille du RSO), **MAIS** sera TOUJOURS PAIR, donc ne terminera jamais avec le dernier bit à 1.
  
# Décompo de 192.168.1.130/26

- @IP : 192.168.1.130           11000000.10101000.00000001.10 000010
- Netmask : 255.255.255.192     11111111.11111111.11111111.11 000000  
**DONC**
- RSO : 192.168.1.128             11000000.10101000.00000001.10 000000
- Broadcast : 192.168.1.191      11000000.10101000.00000001.10 111111
- 1st adress : 192.168.1.129        11000000.10101000.00000001.10 000001
- Last :    192.168.1.190           11000000.10101000.00000001.11 111110
- Nb Host max : 32-26 = 6 -> 2^6-2 = 64-62
  
# Décompo de 172.16.45.200/20

- @IP : 172.16.45.200           10100000.00010000.0010 1001.11001000
- Netmask : 255.255.240.0       11111111.11111111.1111 0000.00000000
**DONC**
- RSO : 172.16.32.0             10100000.00010000.0010 0000.00000000
- Broadcast : 172.16.47.255     10100000.00010000.0010 1111.11111111
- 1st Adress : 172.16.45.1      10100000.00010000.0010 0000.00000001
- Last : 182.16.47.254          10100000.00010000.0010 1111.11111110
- Nb Host Max : 32-20 = 12 -> 2^12-2 = 4096-2 = 4094

# Décompo subnetting

l'admin RSO de IT-Michu demande de segmenter le RSO de l'entreprise.
Il y a 666 postes dans le RZO à plat 172.16.0.0/21 :
- 666 devices au service Call
- 444 devives au service Vente
- 222 devices au service Stratif (Plus 60 futurs)
- 33 devices au service compta
- 18 devices au service IT
- 2 devices au service Point à Point

**Proposer une segmentation possible, sachant qu'on prévoit 60 ouvertures de postes dans le RSO stratif.

*Test avec IPcalc*


# Avant OSI

Pour chacun, donner dans le **format ipcalc** : masque (décimal + CIDR), Network, Broadcast, HostMin, HostMax, Hosts/Net, avec la représentation binaire et la frontière réseau/hôte.

1. `192.168.5.200/25`

- Classe C - Adresse privée
- @IP : 192.168.5.200           11000000.10101000.00000101.11001000
- Netmask : 255.255.128.0       11111111.11111111.11111111.1 0000000
**DONC**
- RSO : 192.168.5.128           11000000.10101000.00000101.1 0000000
- Broadcast : 192.168.5.255     11000000.10101000.00000101.1 1111111
- 1st Adress : 192.168.5.129      11000000.10101000.00000101.1 0000001
- Last : 192.168.127.254        11000000.10101000.00000101.1 1111110
- Nb Host Max : 32-25 = 7 -> 2^7-2 = 128-2 = 126


2. `172.20.100.5/22`

- Classe B - Addresse privée
- @IP : 172.20.100.5            11000000.10101000.00000101.11001000
- Netmask : 255.255.252.0       11111111.11111111.111111 00.00000000
**DONC**
- RSO : 172.20.4.0              11000000.10101000.000001 00.00000000
- Broadcast : 172.20.7.255      11000000.10101000.000001 11.11111111
- 1st Adress : 172.20.4.1       11000000.10101000.000001 00.00000001
- Last : 172.20.7.254           11000000.10101000.000001 11.11111110
- Nb Host Max : 32-22 = 10 -> 2^10-2 = 1024-2 = 1022


3. `10.45.67.89/12`

- Classe A - Addresse Privée
- @IP : 10.45.67.89             00001010.00101101.01000011.01011001
- Netmask : 255.240.0.0         11111111.1111 0000.00000000.00000000
- **Donc**
- RSO : 10.32.0.0               00001010.0010 0000.00000000.00000000
- Broadcast : 10.47.255.255     00001010.0010 1111.11111111.11111111
- 1st Adress : 10.32.0.1        00001010.0010 0000.00000000.00000001
- Last : 10.47.255.254          00001010.0010 1111.11111111.11111110
- Nb Host Max : 32-12 = 20 -> 2^20-2 = 1 048 576-2 = 1 048 574


4. `10.1.1.1 255.255.255.224` (retrouver le CIDR)

Classe A - Addresse Privée *CIDR demandé : 27*
- @IP : 10.1.1.1                00001010.00000001.00000001.00000001
- Netmask :255.255.224          11111111.11111111.11111111.111 00000
- **Donc**
- RSO : 10.1.1.0                00001010.00000001.00000001.000 00000
- Broadcast : 10.1.1.31         00001010.00000001.00000001.000 11111
- 1st Adress : 10.1.1.1         00001010.00000001.00000001.000 00001
- Last : 10.1.1.30              00001010.00000001.00000001.000 11110
- Nb Host Max : 32 - 27 = 5 -> 2^5 - 2 = 32 -2 = 30


5. Quel masque minimal faut-il pour accueillir **50 machines** ? **500 machines** ?
   -    Pour 50 : /26
   -    Pour 500 : /23

6. `192.168.1.70` et `192.168.1.130` avec le masque `/25` sont-elles dans le même réseau ?

-   @IP :       192.168.1.70                11000000.10101000.00000001.01000110
-   Netmask :   255.255.255.128             11111111.11111111.11111111.1 0000000
-   **Donc**
-   RSO :       192.168.1.0                 11000000.10101000.00000001.0 0000000
-   Broadcast : 192.168.1.127               11000000.10101000.00000001.0 1111111
-   1st Adress :192.168.1.1
-   Last :      192.168.1.162

**Les deux adresses ne peuvent pas être dans le même RSO**


7. Découper `192.168.10.0/24` en **8 sous-réseaux égaux** : masque, réseaux, plages et broadcasts.

*Pour diviser en 8, il faut monter le masque de 3 (car masque +1 = host max/2)
- @IP : 192.168.10.0         11000000.10101000.00001010.00000000
- Netmask : 255.255.255.0    11111111.11111111.11111111 .00000000
- **Donc**
- RSO : 192.168.10.0         11000000.10101000.00001010 .00000000
- Broadcast : 192.168.10.255  11000000.10101000.00001010 .11111111
- 1st Adress : 192.168.10.1
- Last :    192.168.254

*   Subnets : On a divisé en 8, donc il y a 30 host + les deux adresses RZO et Broad. On va de 32 en 32.
    *   Sub 1 :
- Netmask : 255.255.255.224 11111111.11111111.11111111.111 00000
- Network : 192.168.10.0    11000000.10101000.00001010.000 00000
- Broadcast : 192.168.10.31 11000000.10101000.00001010.000 11111
- 1st Adress : 192.168.10.1 11000000.10101000.00001010.000 00001
- Last : 192.168.10.30 11000000.10101000.00001010.000 11110
    *   Sub2 :
- Fourchette : de 192.168.10.32 à 192.168.10.63 /27
- *Etc...*

8. VLSM à partir de `10.0.0.0/24` : un réseau de 100 hôtes, un de 50, un de 25, deux liaisons point à point.
- Parti de 10.0.0.0/24 :
  - pour 100 hôtes, il suffit de faire mask +1 (capacité 128) = 10.0.0.0/25 à 10.0.0.127/25 (broadcast inclus)
  - Pour 50 hôtes, on redivise, donc mask +1 (car capacité 64 suffisant) = 10.0.0.128/26 à 10.0.0.191/26 (broadcast inclus)
  - Pour 25 hôtes, on redivise, donc mask +1 (car capacité 32 suffisant) = 10.0.0.192/27 à 10.0.0.223/27 (broadcast inclus)
  - Pour PP, soit 2 hôtes, on redivise pour chercher une capacité de 2 (donc mask en /30) = 10.0.0.224/30 à 10.0.0.227/30 (Broad inclus)
  - Pour un deuxième PP, on a encore la place de rentrer le même mask, donc on refait un /30 (espace non employé par un /28 et /29) = 10.0.0.228/30 à 10.0.0.231/30 (broad inclus)
  
  
9.  L'adresse `192.168.1.64/26` est-elle une adresse d'hôte valide ? Et `192.168.1.127/26` ?
Non. Dans le premier cas, ça correspond à une adresse RZO, dans le second, une @ Broadcast

10.  Abréger `2001:0db8:0000:0000:0000:ff00:0042:8329`.