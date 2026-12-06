# CyberLens

> **Note :** les flags, mots de passe et hashs ont été volontairement masqués.

## Infos 
- **site** : tryhackme.com
- **Difficulté** : easy

**Description** : 


Welcome to the clandestine world of CyberLens, where shadows dance amidst the digital domain and metadata reveals the secrets that lie concealed within every image. As you embark on this thrilling journey, prepare to unveil the hidden matrix of information that lurks beneath the surface, for here at CyberLens, we make metadata our playground.

In this labyrinthine realm of cyber security, we have mastered the arcane arts of digital forensics and image analysis. Armed with advanced techniques and cutting-edge tools, we delve into the very fabric of digital images, peeling back layers of information to expose the unseen stories they yearn to tell.

Picture yourself as a modern-day investigator, equipped not only with technical prowess but also with a keen eye for detail. Our team of elite experts will guide you through the intricate paths of image analysis, where file structures and data patterns provide valuable insights into the origins and nature of digital artifacts.

At CyberLens, we believe that every pixel holds a story, and it is our mission to decipher those stories and extract the truth. Join us on this exciting adventure as we navigate the digital landscape and uncover the hidden narratives that await us at every turn.

Can you exploit the CyberLens web server and discover the hidden flags? 
 

>Format du flag : THM{Som3thing}

# Solution :

On commence par lancer un scan nmap sur l'IP cible :

![alt text](Images/Image1.png)

C'est une machine Windows avec un serveur HTTP (port 80) et le service RDP (port 3389) exposés.

Ensuite, on accède au site web de CyberLens :

![alt text](Images/Image2.png)

Rien qui ne saute aux yeux, donc on continue l'exploration du site:

![alt text](Images/Image3.png)

Ma première intuition a été de générer un reverse shell et de l'uploader via le formulaire d'upload, sans succès :

![alt text](Images/Image4.png)

J'ai ensuite lancé une énumération de répertoires avec gobuster et j'ai découvert certains répertoires intéressants :

![alt text](Images/Image6.png)

J'ai donc exploré le répertoire /js et j'ai remarqué que le site faisait appel au port 61777, que je n'avais pas inclus dans mon scan nmap (qui ne couvre par défaut que les 1000 ports les plus courants). J'ai donc relancé un nmap sur l'ensemble des ports (-p-) :

![alt text](Images/Image7.png)

Le port 61777 hébergeait également un service HTTP : ``Apache Tika 1.17 Server`` :

![alt text](Images/Image17.png)

J'ai recherché sur ``Exploit-DB`` s'il existait des exploits pour la version d'Apache du port 80 et la version de Tika du port 61777, et j'ai trouvé qu'une vulnérabilité d'injection de commandes (CVE-2018-1335) affectait Tika < 1.18 :

![alt text](Images/Image9.png)

J'ai ensuite utilisé Metasploit pour exploiter cette vulnérabilité :

![alt text](Images/Image8.png)

Et on trouve le premier flag:

![alt text](Images/Image18.png)

user.txt: ``THM{REDACTED}``

Ensuite, je savais qu'il fallait effectuer une élévation de privilèges mais je ne savais pas comment m'y prendre, donc j'ai utilisé l'indice de THM :

![alt text](Images/Image11.png)

Il faut donc que je me connecte en RDP, mais pour cela il faut des identifiants. Je recherche donc tous les fichiers .txt présents dans le répertoire de CyberLens et je les trouve dans le fichier ``CyberLens-Management.txt`` :

![alt text](Images/Image10.png)

![alt text](Images/Image12.png)

À partir de là, j'essaie de me connecter en RDP, sans succès :

![alt text](Images/Image19.png)

Je me connecte donc grâce à xfreerdp :

![alt text](Images/Image20.png)

![alt text](Images/Image14.png)

Une fois sur la machine, j'énumère mes privilèges et la version de Windows pour déterminer si elle est affectée par des vulnérabilités connues :

![alt text](Images/Image13.png)

Je n'ai rien trouvé, donc j'utilise ``WinPEAS`` :

![alt text](Images/Image15.png)

WinPEAS trouve quelque chose d'intéressant : la politique ``AlwaysInstallElevated`` est activée, ce qui permet à n'importe quel utilisateur d'installer des paquets .msi avec les privilèges SYSTEM :

![alt text](Images/Image21.png)

En exécutant un .msi contenant un reverse shell, j'obtiendrais donc un shell avec les privilèges SYSTEM sur la machine. C'est exactement ce que j'ai fait en m'inspirant de la documentation de ``HackTricks`` :

![alt text](Images/Image16.png)

Je génère mon payload reverse shell au format .msi, je l'exécute sur la machine Windows et j'obtiens un shell avec les privilèges administrateur :

![alt text](Images/Image22.png)

![alt text](Images/Image23.png)

J'obtiens le dernier flag:

![alt text](Images/Image24.png)

admin: ``THM{REDACTED}``