## Fonctionnalités du projet actuel

| Fonctionnalités | Etat |
|-----------------|------------------------|
| Contraintes du projet (avoir un makefile, 3 scénarios, transmettre un fichier quelconque) | ✅ |
| Communication UDP sur différents ports | ✅ |
| Gestion multi-clients | ✅ |
| Messages SYN, SYNACK, ACK, FIN| ✅ |
| Transfert de fichier | ✅ |
| Messages de log bien clairs | ✅ |
| Vérification des ACK et numéros de séquence | ✅ |
| Fenêtre à taille variable | ✅ |
| Gérer le multithread avec un ThreadPool | ✅ |
| Gérer les paquets droppés (ACK redondant) | ✅ |
| Gérer les ACK reçus pas dans l'ordre | ✅ |
| Slow start | ✅ |
| Congestion avoidance | ❌ |
| Fast retransmit | ❌ |
| Fast recovery | ❌ |
| Selective acknowledgments | ❌ |
| Automatisation des tests | ⏳ |
| Exporter des données pour tracer des courbes avec gnuplot| ❌ |
| Limiter les pertes de performances (new String / new byte[] à répétition)| ❌ |

##
⚠️ est-ce que deux clients simultanés peuvent accéder au même fichier ?
⚠️ quelle taille de fichier doit être supportée ?
##
Header TCP
Chaque ligne de l'en-tête contient 4 octets, l'en-tête complet fait 20 octets
- port source (2 octets) + ports destination (2 octets)
- numéro de séquence (4 octets)
- numéro d'acquittement (4 octets)
- data offset (4 bits) + reserved (3 bits) + control flags (9 bits) + taille de la fenêtre (2 octets)
- checksum (2 octets) + pointeur urgent (2 octets)
##
Pour avoir des appels non-bloquants à recvfrom(), on peut :
- utiliser select()
- ajouter une option O_NONBLOCKING à la socket
- ajouter une option SO_RVCTIMEO à la socket
##
En tant que serveur on peut détecter 2 types d'erreurs :
- après avoir envoyé le paquet n°3 on ne reçoit pas ACK_3
- après avoir envoyé les paquets 1-5 on reçoit ACK_2, ACK_2, ACK_2
##
Le client acquitte toujours le dernier paquet reçu.
##
La taille maximale d'un paquet sera donnée par le MTU qui circule sur la couche 1 ($ ifconfig)
Pour avoir de bonnes performances il faudra mettre une taille inférieure au MTU en prenant en compte les encapsulations. 
##
Fast-retransmit = on attend d'avoir reçu trois ACK en retard pour ré-émettre le paquet 3.