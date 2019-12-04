| | | Scénario 1 | Scénario 2 | Scénario 3 |
|---------|---------------|-----|-----|---|
| [v1.4](https://github.com/gforien/tgv-over-udp/releases/tag/v1.4) | Slow start | 123 Mb/s | 31 Mb/s | 5 Mb/s |

Point d'avancement (1-déc) :
- on a rarerement un cwnd > 5
- à voir s'il faut privilégier slow start ou congestion avoidance mais ça ne servira à rien de passer de l'un a l'autre
- implémenter fast retransmit / selective ackowledgements pourrait changer pas mal de choses
- ça serait stylé de faire une analyse des paramètres avec score et faire varier les scénarios
- tester le script sur les machines de TC parce que hostname et pgrep ne marchent pas du tout

Mesures du débit (4-déc) :
-On fait varier cwnd : n'influe pas beaucoup le débit
Mais avec une petite fenêtre, on a un débit plus constant sur les différentes tentatives.
Test indépendants : meilleures perf pour
bufferSize=1200
timeout=4
cwnd=39
maxAckDuplique=3

debit max = 258 Mb/s
debit moyen = 207 Mb/s