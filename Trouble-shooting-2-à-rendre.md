# Trouble shooting à rendre 

* Auteur(s) : Tala Tawembe William
* Date :03/01/2025
* Pas d'utilisation d'IAG 

##  1. Bug Report
### Symptômes observé(s)
Les employés signalent des difficultés à accéder à leurs courriels à l’aide du client de messagerie mutt.
 
Le serveur de messagerie fonctionne sous Linux (Ubuntu) et utilise Postfix (version 3.4.13) pour assurer l’envoi et la gestion des courriels.

Les postes clients sont également équipés de Linux (Ubuntu). Les utilisateurs accèdent à leur messagerie via le client mail en ligne de commande mutt.

La communication entre les clients et le serveur s’effectue à l’aide du protocole SMTP, dans sa version non sécurisée, en passant par le port 25.

# 2. Collecte de symptômes 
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

Après un envoie depuis le poste directeur je remarque qu'il ne fonctionne pas très bien.

## Outil 5 – Logs Postfix
* La machine utilisée ici est le serveur mail
* Commande utilisée : tail -f /var/log/postfix.log

Résultat obtenu :

<img width="1658" height="455" alt="Capture d&#39;écran 2026-01-12 213400" src="https://github.com/user-attachments/assets/30b91064-57df-4af8-a429-24c32bc0daa1" />

A présent, les mails envoyés sont bien traités et déposés dans les boîtes aux lettres locales.

## Outil 6 – Wireshark
* La machine utilisée ici poste mail
* Le But est de vérifier le trafic SMTP entre le poste client et le serveur

Résultat obtenu :

<img width="820" height="373" alt="Capture d&#39;écran 2026-01-12 213424" src="https://github.com/user-attachments/assets/54772a2e-8e73-44d8-a610-93245951ed96" />

On constate que le flux SMTP est correct et les paquets sont transmis sans erreur.

## Outil 7 – mutt
* La machine utilisée est le poste mail
* Ici le but est de vérifier que Mutt peut lire les mails

Résultat obtenu :

<img width="837" height="930" alt="Capture d&#39;écran 2026-01-12 222245" src="https://github.com/user-attachments/assets/e169f987-10a0-422f-a5bd-13a6c8373f7b" />

Je remarque que le Mutt fonctionne parfaitement sur le serveur et peut lire les mails présents dans /var/mail.


## Outil 8 – ls -la ~/.muttrc
* La machine utilisée est le poste mail
* Le but est de vérifier la configuration personnelle de Mutt pour l’utilisateur root

Résultat obtenu :

<img width="832" height="84" alt="Capture d&#39;écran 2026-01-12 215336" src="https://github.com/user-attachments/assets/98229fee-329f-4cd9-a958-2c91e2e4ea3e" />


> ls: cannot access '/root/.muttrc': No such file or directory


## 3. Identification et description du problème
### Hypothèse
Après avoir constaté que Mutt fonctionnait correctement sur le serveur mail, j’ai décidé de vérifier les fichiers de configuration de Mutt sur les postes clients, car certains utilisateurs se plaignaient de ne pas pouvoir lire leurs mails.
En explorant les postes, je me rends compte que les fichiers de configuration personnels de Mutt (~/.muttrc) n’existent pas pour ces utilisateurs. Cela signifie que Mutt utilise uniquement la configuration globale.

### Hypothèse principale :

Le problème ne vient pas du serveur mail ni de Postfix, puisque :

* Les mails sont bien déposés dans /var/mail.
* Le serveur écoute correctement sur le port SMTP.
* Les envois et réceptions via Mutt fonctionnent parfaitement sur le serveur.
Hypothèses possibles pour le problème rencontré par les utilisateurs :

Absence de configuration personnelle de Mutt sur les postes clients.

Sans ~/.muttrc, Mutt peut ne pas savoir où chercher les boîtes aux lettres locales.

Certaines options nécessaires pour afficher correctement les mails peuvent manquer.

Permissions des fichiers de boîte aux lettres.

Si les fichiers dans /var/mail ne sont pas accessibles à l’utilisateur, Mutt ne pourra pas les lire.

Différences entre environnements utilisateurs.

Les utilisateurs peuvent avoir des profils différents ou utiliser des chemins personnalisés pour leurs mails.

Certains clients peuvent ne pas avoir les dossiers /var/mail correctement montés ou accessibles.

### Conclusion
j'observe donc après résolution du bug que le problème signalé par les utilisateurs est dû aux postes clients et à leur configuration personnelle de Mutt.

## 4. Proposition de solution
Créer ou vérifier les fichiers de configuration personnels de Mutt pour les utilisateurs

Bien que Mutt fonctionne avec la configuration globale, il est conseillé de créer un fichier ~/.muttrc pour chaque utilisateur afin d’éviter tout doute ou comportement inattendu.

Exemple minimal de fichier ~/.muttrc pour un utilisateur :

### ~/.muttrc

> set spoolfile=/var/mail/$USER

> set folder=/Mail

> set mbox_type=mbox

> set record=/Sent

> set postponed=~/Drafts

> set sort=threads

Tester la lecture des mails avec Mutt

Sur le poste client, lancer Mutt :

Vérifier que la boîte aux lettres s’affiche correctement et que les mails sont lisibles.

<img width="503" height="53" alt="Capture d&#39;écran 2026-01-12 221722" src="https://github.com/user-attachments/assets/85a5baa1-9926-49db-a8e7-bfe559d93b8c" />

<img width="840" height="957" alt="Capture d&#39;écran 2026-01-12 222222" src="https://github.com/user-attachments/assets/f276997e-f418-4a17-bbe9-9cecb1a199fb" />














