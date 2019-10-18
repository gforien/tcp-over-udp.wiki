## Fonctionnalités du projet actuel

| Fonctionnalités | Etat |
|-----------------|------------------------|
| Communication UDP | ✅ |
| Transfert de fichier | ✅ |
| Fenêtre à taille variable | ❌ |
| Vérification des ACK et numéros de séquence | ✅ |
| Slow start | ❌ |
| Congestion avoidance | ❌ |
| Fast retransmit | ❌ |
| Fast recovery | ❌ |
| Selective acknowledgments | ❌ |

## Header TCP
Chaque ligne de l'en-tête contient 4 octets, l'en-tête complet fait 20 octets
- port source (2 octets) + ports destination (2 octets)
- numéro de séquence (4 octets)
- numéro d'acquittement (4 octets)
- data offset (4 bits) + reserved (3 bits) + control flags (9 bits) + taille de la fenêtre (2 octets)
- checksum (2 octets) + pointeur urgent (2 octets)

Pour avoir des appels non-bloquants à recvfrom(), on peut :
- utiliser select()
- ajouter une option O_NONBLOCKING à la socket
- ajouter une option SO_RVCTIMEO à la socket
