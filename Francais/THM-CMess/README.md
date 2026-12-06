# CMesS

> **Note :** les flags, mots de passe et hashs ont été volontairement masqués.

## Infos 
- **site** : tryhackme.com
- **Difficulté** : medium

**Description** :

Can you root this Gila CMS box?

Please add 10.130.132.234 cmess.thm to /etc/hosts

Please also note that this box does not require brute forcing!

# Solution:

Je commence par faire un scan nmap :

![alt text](Images/Image1.png)

C'est un serveur Linux qui héberge un serveur web sur le port 80 et le service SSH sur le port 22.

J'accède à la page web. Le site tourne sur le CMS ``Gila`` :

![alt text](Images/Image2.png)

![alt text](Images/Image7.png)


J'essaie d'accéder aux répertoires mentionnés dans robots.txt, mais tous renvoient un accès refusé (403) :

![alt text](Images/Image3.png)

![alt text](Images/Image4.png)

![alt text](Images/Image5.png)

Je lance ensuite une énumération de répertoires avec gobuster (j'ai utilisé l'option ``--exclude-length 4098`` pour filtrer les faux positifs : les réponses de cette taille correspondaient toutes à la page d'accueil du site) :

![alt text](Images/Image6.png)

Je vois beaucoup de répertoires intéressants, comme api, qui ne semble pas répondre à nos requêtes :

![alt text](Images/Image8.png)

Mais le plus intéressant est le répertoire admin, qui expose un panneau de connexion accessible :

![alt text](Images/Image9.png)

Après avoir essayé des injections SQL, des XSS, etc. sans succès, je décide de prendre l'indice de TryHackMe :

![alt text](Images/Image10.png)

J'énumère donc les sous-domaines (vhosts) de ``cmess.thm`` :

![alt text](Images/Image11.png)

L'un d'eux, ``dev.cmess.thm``, se distingue par la taille de sa réponse : seulement 934 octets, tandis que les autres dépassent tous 3000. Après l'avoir ajouté à /etc/hosts, on peut accéder à ce site :

![alt text](Images/Image12.png)

C'est une conversation entre le support et andre. Le mot de passe ``********`` y apparaît en clair et je l'utilise pour me connecter au panneau d'administration de cmess :

![alt text](Images/Image13.png)

Une fois dans le panneau d'administration, on peut voir la version de Gila CMS. Je cherche s'il existe des vulnérabilités connues pour cette version :

![alt text](Images/Image14.png)

Un exploit existe bien pour la version ``1.10.9`` (RCE authentifiée) et je l'utilise :

![alt text](Images/Image15.png)

Il fonctionne ! On obtient un reverse shell sur le port 4444 :

![alt text](Images/Image16.png)

Maintenant il faut trouver le flag user.txt. Je commence par lister les fichiers du répertoire courant et je me rends compte que ce sont ceux du site web (la racine web) :

![alt text](Images/Image17.png)

![alt text](Images/Image18.png)

La réponse n'est pas ici. J'énumère le système en détail, notamment les utilisateurs :

![alt text](Images/Image19.png)

L'utilisateur andre est également présent sur le serveur. J'essaie donc de me connecter en tant que cet utilisateur avec le même mot de passe ``********`` (réutilisation de mot de passe), sans succès :

![alt text](Images/Image20.png)

Je recherche les binaires SUID et SGID accessibles à l'utilisateur www-data, mais rien d'intéressant n'apparaît :

![alt text](Images/Image21.png)

![alt text](Images/Image22.png)

Je regarde également la crontab et ce que je peux exécuter en tant que andre ou root. Une tâche cron est effectivement présente, mais elle servira dans la 2ème partie du CTF pour passer de l'utilisateur andre à root, et ``sudo -l`` nécessite un mot de passe :

![alt text](Images/Image23.png)

![alt text](Images/Image24.png)

Je décide donc de revenir à mon point de départ et remarque que j'ai oublié de regarder les fichiers de configuration de Gila. Je trouve des identifiants de base de données en clair dans le fichier ``config.php`` :

![alt text](Images/Image25.png)

J'essaie de les utiliser pour me connecter en tant que root, sans succès. Mais ils doivent bien servir à quelque chose. Je vérifie si un SGBD tourne sur la machine, comme ``MariaDB`` ou ``MySQL`` :

![alt text](Images/Image26.png)

Il y a bel et bien un serveur MySQL. Je m'y connecte et trouve la table des utilisateurs :

![alt text](Images/Image27.png)

Dans cette table, je trouve le hash du mot de passe d'andre :

![alt text](Images/Image28.png)

Il me suffit simplement de casser le hash avec une wordlist puis de me connecter en tant qu'andre, n'est-ce pas ? Je lance donc John the Ripper avec la wordlist ``rockyou.txt`` :

![alt text](Images/Image29.png)

Mais très vite je réalise que ce n'est pas réaliste : le temps estimé est de 10 jours (l'algorithme de hachage, bcrypt, est volontairement lent) et je ne sais même pas si le mot de passe d'andre est présent dans rockyou.txt.

Peut-être que j'ai raté quelque chose ? Je décide donc d'explorer le système plus en profondeur, répertoire par répertoire, et je trouve quelque chose d'intéressant dans le répertoire /opt : un fichier caché nommé ``.password.bak`` :

![alt text](Images/Image30.png)

Dans ce fichier se trouve le mot de passe d'andre ``********`` et je me connecte en tant qu'andre. J'accède ensuite au répertoire personnel d'andre, dans lequel se trouve le fichier user.txt avec le premier flag ``thm{REDACTED}``:

![alt text](Images/Image31.png)


Maintenant il faut passer root. Je sais déjà qu'il existe une tâche cron exploitable pour cela :

![alt text](Images/Image23.png)

Cette tâche, exécutée en tant que root, archive tout le contenu du répertoire /home/andre/backup et place l'archive dans /tmp sous le nom andre_backup.tar.gz.

Il y a également une note dans le répertoire backup qui le confirme :

![alt text](Images/Image32.png)

Ma première réaction a été de créer un reverse shell dans le répertoire backup d'andre, d'attendre que la tâche cron l'archive, puis d'extraire l'archive et d'exécuter le script pour obtenir un shell en tant que root :

![alt text](Images/Image33.png)

![alt text](Images/Image34.png)

Sans succès : le script est exécuté par andre, donc le shell tourne toujours avec ses privilèges :

![alt text](Images/Image35.png)

Je décide donc de me renseigner sur les techniques d'élévation de privilèges avec tar et je trouve une page [HackTricks](https://hacktricks.wiki/en/linux-hardening/interesting-files-permissions/wildcards-spare-tricks.html) sur l'injection de wildcards :

![alt text](Images/Image36.png)

Le wildcard ``*`` à la fin de la commande tar est développé par le shell en la liste des noms de fichiers présents dans le répertoire backup. Tous ces noms deviennent donc des arguments de la commande, et un nom de fichier commençant par ``--`` est interprété par tar comme une option.

On peut exploiter cette tâche cron en créant des fichiers aux noms spécifiques pour faire exécuter notre code par root.

Je crée donc deux fichiers ayant les noms suivants :

- --checkpoint=1
- --checkpoint-action=exec=sh shell.sh

![alt text](Images/Image37.png)

![alt text](Images/Image38.png)

Enfin, je crée le fichier shell.sh contenant un reverse shell, qui devrait s'exécuter en tant que root :

![alt text](Images/Image39.png)

Et bingo, je reçois une connexion sur le port 1234 :

![alt text](Images/Image40.png)

Je suis bien root et j'obtiens le second flag ``thm{REDACTED}``.

Ce challenge combinait web et élévation de privilèges. L'énumération de sous-domaines est peu fréquente dans les CTF et le rabbit hole de l'élévation de privilèges était brillamment conçu. J'ai beaucoup apprécié ce challenge car il m'a poussé à toujours chercher plus loin et à redoubler de créativité.
En conclusion, très bon challenge, l'idée de rabbit hole pourrait être réutilisée. (Pas trop profond tout de même pour ne pas trop frustrer le challenger)