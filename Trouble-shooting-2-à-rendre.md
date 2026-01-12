# Trouble shooting à rendre 

* Auteur(s) : Tala Tawembe William
* Date :28/12/2025

##  Bug Report
### Symptômes observé(s)
Les employés signalent des difficultés à accéder à leurs courriels à l’aide du client de messagerie mutt.
 
Le serveur de messagerie fonctionne sous Linux (Ubuntu) et utilise Postfix (version 3.4.13) pour assurer l’envoi et la gestion des courriels.

Les postes clients sont également équipés de Linux (Ubuntu). Les utilisateurs accèdent à leur messagerie via le client mail en ligne de commande mutt.

La communication entre les clients et le serveur s’effectue à l’aide du protocole SMTP, dans sa version non sécurisée, en passant par le port 25.

# Collecte de symptômes 
## Outil 1 – ip a

* la machine utilisé est le serveur mail
* le but est de vérifier que le serveur possède une adresse IP valide

Résultat obtenu :
<img width="1741" height="599" alt="Capture d&#39;écran 2026-01-12 121943" src="https://github.com/user-attachments/assets/392d38c8-a7cb-43f6-bde3-3eab5bc0ce2b" />
Le serveur dispose bien d’une adresse IP configurée.

## Outil 2 – ping

* La machine utilisée est le poste directeur.

* le but est de vérifier la connectivité réseau vers le serveur mail.

Résultat obtenu :

<img width="1023" height="315" alt="Capture d&#39;écran 2026-01-12 144418" src="https://github.com/user-attachments/assets/29ccaccc-60d1-4a42-9ac8-4b1cec318619" />

Le serveur mail répond correctement.

## Outil 3 – netstat -nltp
* La machine utilisée est le serveur mail.
* le but est de vérifier si le service SMTP écoute sur le port 25.

Résultat obtenu :

<img width="1121" height="178" alt="Capture d&#39;écran 2026-01-12 144721" src="https://github.com/user-attachments/assets/bf1280a3-833e-47b1-b95d-c045d18da1a7" />

Postfix écoute bien sur le port 25.

## Outil 4 – Envoi d’un mail avec mutt
* La machine utilisée est le poste directeur

* Action : je vais envoyer un mail vers root server 

Résultat obtenu :

<img width="821" height="448" alt="Capture d&#39;écran 2026-01-12 145635" src="https://github.com/user-attachments/assets/2a14ce25-964c-4cac-8c00-b06000ec3274" />

Après l’envoie depuis le poste directeur je remarque qu'il ne fonctionne pas très bien.







