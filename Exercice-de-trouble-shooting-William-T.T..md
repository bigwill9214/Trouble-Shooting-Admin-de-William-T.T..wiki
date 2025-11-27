Welcome to the Trouble-Shooting-Admin-de-William-T.T. wiki!


# 1. Symptôme observé 
<img width="779" height="545" alt="github" src="https://github.com/user-attachments/assets/ceefabab-1995-479b-a689-cb25d4ab4b41" />

On observe ici des difficultés d’accès à internet et aux services internes de l’entreprise.
Donc le problème provient du DNS server puisque la connectivité ip fonctionne bel et bien.
Sur le poste "direction", j’ai simulé une navigation en faisant : "ping [www.google.com](http://www.google.com/) " Le ping a échoué, ce qui confirme le problème de connexion.

# 2. Collecte des symptômes/ Analyses Wireshark 

## 2.a. Adresse ip (vérification simple et efficace) 

Outil utilisé : exécution de la commande ip a sur la machine direction.
Objectif est de vérifier que le poste a bien reçu une adresse IP valide via le serveur DHCP.
Résultat attendu : le poste doit disposer d’une adresse appartenant au réseau interne.
Résultat obtenu : une adresse IP correcte a été attribuée au poste.

## 2.b. ping (pour tester la connexion internet)

Depuis le poste de la direction, un test de connectivité Internet a été réalisé à l’aide de la commande ping, notamment vers l’adresse 8.8.8.8 et vers [www.google.com](http://www.google.com/)
. Le ping vers 8.8.8.8 a répondu correctement, confirmant que la machine dispose bien d’une connectivité IP fonctionnelle vers Internet.

Résultat obtenu: Le ping échoue, le nom de domaine n'est pas résolu.



# 3. Configuration BIND 

Lors de l’inspection du fichier de configuration du serveur resolver, situé dans /etc/bind/named.conf, plusieurs anomalies ont été identifiées.
Le paramètre allow-recursion contient une adresse réseau incorrecte : “192.168.1.0” au lieu du réseau réel de l’entreprise “192.168.0.0”. L’anomalie est donc confirmée au niveau du serveur DNS.

`allow-recursion {`
    `192.168.1.0/24;`
    `127.0.0.1/32;`
`};`


<img width="1206" height="754" alt="image" src="https://github.com/user-attachments/assets/b0b9692c-799a-4cea-841d-0c42b8db672d" />


# 4. Problème identifié

Etant donné que le problème provient du Dns server, Depuis le poste de la direction, l’outil dig a été utilisé pour interroger le serveur DNS (192.168.0.2) au sujet de [www.google.com](http://www.google.com/); alors qu’une réponse valide contenant l’adresse IP du site était attendue, le serveur a renvoyé le message “recursion requested but not available”, indiquant qu’il ne prend pas en charge les requêtes récursives et ne peut donc pas résoudre ce nom de domaine.

Cependant, les postes clients utilisés dans l’infrastructure se trouvent sur le réseau 192.168.0.0/24.
Ainsi, ces derniers ne sont pas autorisés à effectuer des requêtes récursives auprès du serveur DNS.
Par conséquent, BIND refuse systématiquement leurs requêtes en renvoyant une réponse de type "Refused".


# 5. Correction 


**La première correction a consisté à autoriser le bon réseau dans le paramètre *allow-recursion*, en y ajoutant les plages 192.168.0.0/24 et 127.0.0.1/32. La seconde correction a été d’intégrer des serveurs *forwarders* (1.1.1.1 et 8.8.8.8) et d’activer l’option *forward only* afin de forcer l’utilisation de ces serveurs pour la résolution externe.**


<img width="1316" height="693" alt="image" src="https://github.com/user-attachments/assets/1dea2f72-0573-466c-bf02-37b2a39b3e1d" />



# 6. Conclusion

L’origine du problème provenait de deux erreurs de configuration : 

D’une part le paramètre _**allow-recursion était associé au mauvais réseau**_ (192.168.1.0/24), et d’autre part _**aucun serveur forwarder n’était défini**_ et l’option forward only était absente. 
Après avoir corrigé ces paramètres et redémarré le service, la résolution DNS fonctionne désormais correctement.


En fin de compte: 
<img width="1759" height="780" alt="image" src="https://github.com/user-attachments/assets/50b25f1a-2e87-47a8-beb0-886cfd032adf" />






