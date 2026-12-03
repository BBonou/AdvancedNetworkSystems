<img src="./images/media/image1.png"
style="width:6.5in;height:2.35in" />

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><strong>RAPPORT DE
LABORATOIRE</strong></p>
<p>Systèmes Réseaux Avancés</p>
<p><strong>TP SSH - RDP - VNC noVNC</strong></p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th><p>Étudiant</p>
<p>BONOU Bidossessi Benariel</p>
<p>L3 GLSI B – Semestre 5</p></th>
<th><p>Date de rendu</p>
<p><strong>25 novembre 2026</strong></p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Objectifs du TP</strong></p>
<ol type="1">
<li><p><strong>SSH :</strong></p></li>
</ol>
<ul>
<li><p>Installer et démarrer un serveur SSH ;</p></li>
<li><p>Se connecter au serveur depuis un client ;</p></li>
<li><p>Configurer l’authentification par clés SSH ;</p></li>
<li><p>Créer un tunnel SSH pour sécuriser le trafic d’un service (web,
base de données) ;</p></li>
</ul>
<ol start="2" type="1">
<li><p><strong>RDP :</strong></p></li>
</ol>
<ul>
<li><p>Configurer et utiliser RDP</p></li>
</ul>
<ol start="3" type="1">
<li><p><strong>VCN/noVCN</strong></p></li>
</ol>
<ul>
<li><p>Installer et configurer un serveur VNC (Tiger VNC) et un
environnement de bureau légé (XFCE);</p></li>
<li><p>Se connecter depuis un client VNC et valider la prise de contrôle
à distance;</p></li>
<li><p>Chiffrer le trafic VNC avec un tunnel SSH;</p></li>
<li><p>Déployer noVNC pour un accès par navigateur, puis le rendre
persistant au redémarrage ;</p></li>
<li><p>Comprendre le rôle de websockify et comparer noVNC aux clients
VNC natifs.</p></li>
</ul></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# TP SSH

## 1.1 Introduction

SSH (Secure Shell) est un protocole qui permet d’ouvrir une session sur
une machine distante, de transférer des fichiers et de faire passer
d’autres protocoles dans un canal chiffré. Il remplace des protocoles
historiques comme Telnet ou rlogin, dont les échanges (mots de passe
compris) circulent en clair. Il écoute par défaut sr le port TCP 22.

## 1.2 Environnement de travail

| Machine | Rôle | Système | Adresse IP | Utilisateur |
|----|----|----|----|----|
| Mac (hôte) | Client SSH n1 | macOs, client OpenSSH intégré | 192.168.1.3 | utilisateur |
| VM « serveur » | Serveur SSH | Debian 13.7.0 ARM64 | 192.168.1.4 | adminrsx |
| VM « client » | Client SSH n2 | Debian 13 RM64 | 192.168.1.5 | adminsys |

Hyperviseur utilisé : VMware. Pour que le Mac et les VM puissent se
joindre, les VM sont configurées en réseau **Pont (Bridged)** ou
**Partagé (Shared)**, et non en NAT isolé.

## 1.3 Étape 1 : Installation du serveur SSH

Les commandes suivantes sont exécutées sur la VM Debian (serveur) :

sudo apt update\
sudo apt install openssh-server\
sudo systemctl enable ssh\
sudo systemctl start ssh

**Rôle des commandes :** apt update rafraîchit la liste des paquets ;
apt install openssh-server installe le serveur OpenSSH (démon sshd) ;
systemctl enable ssh le fait de démarrer automatiquement au boot ;
systemctl start ssh le lance immédiatement.

Sous Debian, le service s’appelle ssh (alias sshd).

### 1.3.1 Vérification de l’installation

apt policy openssh-server

La ligne *installed* doit correspondre à la ligne Candidate (paquet
installé et à jour).

<img src="./images/media/image2.png"
style="width:6.28794in;height:1.59804in" />

### 1.3.2 Vérification du service

systemctl status ssh

<img src="./images/media/image3.png"
style="width:6.26389in;height:2.01944in" />

### 1.3.2 Vérification du port 22

sudo ss -tlnp \| grep -w 22

<img src="./images/media/image4.png"
style="width:6.26389in;height:0.79236in" />

## 1.4 Étape 2 : Connexion SSH depuis le client

### 1.4.1 Relever l’adresse IP du serveur

ip -4 addr show

<img src="./images/media/image5.png"
style="width:6.26389in;height:0.92292in" />

### 1.4.2 Connexion depuis le Mac (client)

On ouvre l’application Terminal du Mac (le client OpenSSH est installé
d’origine sur macOS) :

ssh adminrsx@192.168.1.4

À la première connexion, le client affiche un message indiquant qu’il ne
peut pas établir l’authenticité de l’hôte, avec l’empreinte
(*fingerprint*) de la clé d’hôte ED25519 du serveur.

I lfaut répondre yes : la clé du serveur est alors mémorisé dans
~/.ssh/known_hosts du client, ce qui permet de détecter une usurpation
du serveur lors des connexions suivantes. Le mot de passe de
l’utilisateur est ensuite demandé.

<img src="./images/media/image6.png"
style="width:6.29412in;height:2.09804in" />

### 1.4.3 Vérification de l’empreinte

Pour s’assurer que l’empreinte affichée à la première connexion est bien
celle du serveur, on la compare avec elle calculée sur le serveur :

ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub

<img src="./images/media/image7.png"
style="width:6.26389in;height:0.28264in" />

## 1.5 Étape 3 : Configuration des clés SSH

L’authentification par clés remplace le mot de passe par une paire de
clés : une **clé privée**, qui reste secrète sur la machine qui
connecte, et une **clé publique**, que l’on dépose sur la machine à
laquelle on veut accéder. Dans le sujet, la paire est générée sur le
serveur, puis sa clé publique est envoyée à la machine cliente Linux
(192.168.1.4). Le serveur joue donc ici le rôle de client SSH vers cette
machine, qui doit elle aussi voir openssh-server installé et démarré
(même commandes qu’à l’étape 1).

### 1.5.1 Génération de la paire de clés (sur le serveur)

ssh-keygen -t ed25519

Le sujet propose rsa ou ed25519. Choix retenu : ed25519, algorithme
moderne, rapide et à clés courtes. L’alternance RSA est ssh-keygen -t
rsa -b 4096. On accepte l’emplacement par défaut (~/.ssh/id_ed25519) et
on saisit une passphrase (ou on la laisse vide pour que la connexion
soit totalement sans mot de passe).

<img src="./images/media/image8.png"
style="width:6.26389in;height:1.50139in" />

### 1.5.2 Vérification de la présence des fichiers

ls -a ~\
ls -l ~/.ssh

Le répertoire ~/.ssh contient id_ed25519 (clé privée, droits -rw-------)
et id_ed25519.pub (clé publque).

<img src="./images/media/image9.png"
style="width:6.26389in;height:0.91181in" />

### 1.5.3 Contenu de la clé publique

cat ~/.ssh/id_ed25519.pub

<img src="./images/media/image10.png"
style="width:6.26389in;height:0.23542in" />

### 1.5.4 Envoi de la clé publique vers la machine cliente

Le serveur est à l’adresse 192.168.1.4 et le client Linux à l’adresse
192.168.1.2.

Depuis le serveur :

scp ~/.ssh/id_ed25519.pub adminrsx@192.168.1.4:/home/adminrsx/

scp (secure copy) utilise lui-même SSH : le mot de passe de
l’utilisateur distant est demadé une dernière fois.

### 1.5.5 Installation de la clé sur la machine cliente

Sur la machine cliente, on vérifie d’abord la présence du fichier dans
le répertoire personnel :

ls -l ~/id_ed25519.pub

Le simple dépôt du fichier ne suffit pas : pour SSH l’accepte, la clé
doit être ajoutée au fichier ~/.ssh/authorized_keys du compte, avec des
droits stricts :

mkdir -p ~/.ssh\
chmod 700 ~/.ssh\
cat ~/id_ed25519.pub \>\> ~/.ssh/authorized_keys\
chmod 600 ~/.ssh/authorized_keys

### 1.5.6 Test de connexion sans mot de passe

Depuis le serveur :

ssh adminrsx@192.168.1.4

La connexion s’ouvre sans demander le mot de passe du compte (seule la
passphrase de la clé est demandée si on en a défini une).

## 1.6 Étape 4 : Tunnel SSH en ligne de commande

### 1.6.1 Principe

Un tunnel SSH consiste à encapsuler d’un autre protocole (HTTP, FTP,
MySQL/MariaDB …) dans une connexion SSH chiffrée entre un client et un
serveur. Tout le trafic transite ainsi par le seul port autorisé, le
port 22, et n’est pas lisible sur le réseau. Le tunnel utilisé ici est
une **redirectiion de port locale** :

ssh -L
\<port_local\>:\<hôte_destination\>:\<port_destination\>\<utilisateur\>@\<IP_SERVEUR\>

Toute connexion faite sur le port local du client est chiffré,
transportée par SSH jusqu’au serveur, puis envoyé par le serveur vers
\<hôte_distination\>:\<port_destination\>.

Ici, 127.0.0.1 désigne le serveur lui-même (vu depuis le serveur). Le
port 1024 est le premier port non privilégié : il peut être ouvert sans
droits administrateur.

### 1.6.2 Test avec un serveur web (Apache)

Sur le serveur, on installe d’abord un serveur web :

sudo apt install apache2\
systemctl status apache2\
curl -I http://127.0.0.1

Depuis le Mac, on crée le tunnel (le compte utilisé doit exister sur le
serveur) :

ssh -L 1024:127.0.0.1:80 \<utilisateur\>@\<IP_SERVEUR\>

Tant que cette session reste ouverte, le tunnel existe. On peut le
vérifier dans un second terminal du Mac :

lsof -nP -iTCP:1024 -sTCP:LISTEN

On oubre ensuite un navigateur sur le Mac à l’adresse
<http://127.0.0.1:1024> : la page par défaut d’Apache sur Debian
s’affiche, alors quel serveur web n’a jamais été contacté directement.

### 1.6.3 Test avec une base de données (MariaDB)

Sur ke serveur, installation de MariaDB, puis création d’une base et
d’un utilisateur de test :

sudo apt install mariadb-server\
sudo systemctl status mariadb\
sudo mariadb

CREATE DATABASE tpssh;\
CREATE USER 'tpssh'@'localhost' IDENTIFIED BY 'MotDePasse_TP';\
CREATE USER 'tpssh'@'127.0.0.1' IDENTIFIED BY 'MotDePasse_TP';\
GRANT ALL PRIVILEGES ON tpssh.\
\* TO 'tpssh'@'localhost';\
GRANT ALL PRIVILEGES ON tpssh.\
\* TO 'tpssh'@'127.0.0.1';\
FLUSH PRIVILEGES;\
EXIT;

Les deux comptes (localhost et 127.0.0.1) sont créés car, via le tunnel,
la connexion arrive sur le serveur depuis l’adresse locale.

On vérifie ensuite sur le serveur que MariaDB n’écoute que le boucle
locale :

sudo ss -tlnp \| grep 3306

Puis, depuis le Mac, on crée le tunnel vers le port 3306 (port local
3307 pour éviter tout conflit avec une base locale) :

ssh -L 3307:127.0.0.1:3306 \<utilisateur\>@\<IP_SERVEUR\>

Dans une second terminal, avec un client MariaDB (sur le Mac : brew
install mariadb ; ou sur la VM cliente : sudo apt install
mariadb-client) :

mariadb -h 127.0.0.1 -P 3307 -u tpssh -p

SHOW DATABASES;

Il faut écrire -h 127.0.0.1 et non -h localhost : avec localhost, le
client client MariaDB utilise un socket Unix local au lieu du port TCP,
donc le tunnel serait ignoré.

## 1.7 Conclusion

Ce TP a permis de mettre en place un serveur SSH sur une VM Debian 13
ARM64, de s’y connecter depuis un client macOS, de configurer
l’authentification par clés et de créer des tunnels SSH pour accéder à
un serveur web et à une base de données MariaDB. On retient que SSH
apporte trois garanties : la confidentalité des échanges (chiffrement),
l’authentification du serveur (empreinte mémoirisée dans known_hosts) et
celle de l’utilisateur (mot de passe ou clés). Il permet aussi de
sécuriser des services qui ne le sont pas par eux-mêmes, sans les
exposer directement sur le réseau.

# TP RDP

## 2.1 Introduction

L’accès à distance est aujourd’hui un service. Central de
l’administration des systèmes et des réseaux : il permet de gérer un
serveur, de dépanner un poste ou de travailler à distance sans être
physiquement devant la machine. Parmi les solutions disponibles, le
protocole RDP (Remote Destop Control) de Microsoft est l’une des plus
répendues pour obtenir un bureau à distance.

## 2.2 Environnement et prérequis

| Élément | Exigence |
|----|----|
| Serveur RDP | Machine Windows en édition Pro, Entreprise ou Éducation |
| Client RDP | Machine Windows ou Linux |
| Droits | Accès administrateur sur la machine serveur |
| Réseau | Clients et serveur joignables (réseau local ou VPN) port autorisé 3389 |

##  Partie 1 : activer le Bureau à distance sur le serveur Windows

### 2.3.1 Vérification du bureau à distance

Dans **Paramètres \> Systèmes \> Informations système**, on vérifie
l’édition. Ici, l’édition est Windows 11 Pro : le bureau à distance peut
être activé.

### 2.3.2 Activation du Bureau à distance

Dans **paramètres \> Systèmes \> Bureau à distance**, on bascule
l’interrupteur **Bureau à distance** sur **Activé** et on confirme la
boîte de dialogue éventuelle. Cette page indique aussi le nom du PC,
utilisable pour se connecter à la place de l’adresse IP. On relève
également l’adresse IP du serveur.

### 2.3.3 Configuration de l’accès des utilisateurs

Par défaut, seuls les comptes administrateurs peuvent se connecter en
RDP. Pour autoriser un autre utilisateur :

1.  Ouvrir **Utilisateur du Bureau à distance** (Remote Desktop users).

2.  Cliquer sur **Ajouter** (Add).

3.  Saisr le nom du compte à autoriser, puis valider avec **OK**.

La fenêtre rappelle que les membres du groupe Administrateurs peuvent se
connecter même s’ils ne figurent pas dans la liste.

### 2.3.4 Vérification du pare-feu

Dans le **Pare-feu Windows Defender avec sécurité avancée**, on s’assure
que les règles **Bureau à distance (TCP-In)** et **Bureau à distance
(UDP-In)** sont activées.

##  Partie 2 : connexion depuis un client Windows

1.  **Lancer l’outil** : sur le poste client, ouvrir **Connexion Bureau
    à distance** (recherche « Remote Desktop » ou exécuter la commande
    mstc.

2.  **Saisir les informations** : renseigner l’adresse IP ou le nom du
    serveur dans le champ Ordinateur, cliquer sur **Se connecter**, puis
    entrer le nom d’utilisateur et le mot de passe autorisé.

3.  **Régler les options** (Afficher les options) :

- Affichage : résolution et profondeur de couleur ;

- Ressources locales : partage du son, du presse-papiers et des lecteurs
  locaux (utilise pour transférer des fichiers) ;

- Expérience : qualité de connexion adaptée à la bande passante
  disponible.

4.  **Prendre le contrôle** : une fois connecté, le bureau distant
    s’affiche comme si l’on était devant la machine. On teste alors
    l’interaction avec les applications, les fichiers et les paramètres
    système.

##  Partie 3 : connexion depuis un client Linux

### 2.5.1 Installation de Remmina

Sous Ubuntu ou une distribution basée sur Debian :

sudo apt update\
sudo apt install remmina remmina-plugin-rdp

### 2.5.2 Configuration de la connexion

Dans Remmina, **Nouvelle connexion** puis :

- **Protocole :** RDP – Remote Destop Protocol ;

- **Serveur :** adresse IP ou nom d’hôte de la machine Windows ;

- **Nom d’utilisateur et mot de passe** du compte autorisé ;

- Option d’affichage : taille de fenêtre initiale et profondeur de
  couleur GFX RFX (32 bpp).

On clique ensuite sur **Enregistrer et se connecter.**

### 2.5.3 Test et observations

- Remmina affiche d’abord les **détails du certificat** du serveur
  (sujet et émetteur identiques, de la forme CN=DESKTOP-K8TC8PA) et
  demande de l’accepter. Sujet et émetteur étant identiques, le
  certificat est **auto-signé** : il faut vérifier l’empreinte avant
  d’accepter.

- La connexion aboutit sur l’écran de connexion Windows de
  l’utilisateur, avec un message indiquant qu’un autre utilisateur est
  déjà connecté et qu’il sera déconnecté si l’on poursuit. Cela illustre
  le fonctionnement des éditions Windows « client » : une seule session
  interactive à la fois, la connexion distante prenant le pas sur la
  session locale.

##  Partie 4 : accès RDP à une machine virtuelle sous VirtualBox

VirutalBox peut exposer l’écran d’une machine virtuelle via RDP grâce à
son serveur d’affichage distant. Il n’est donc pas nécessaore
d’installer ou d’activer un serrvice RDP dans le système invité.

### 2.6.1 Configuration

Dans les paramètres de la machine virtuelle securite : **Affichage \>
Affichage distant (Remote Display)**, avec les valeurs suivantes :

| Paramètre                          | Valeur    |
|------------------------------------|-----------|
| Activer le serveur (Enable Server) | Coché     |
| Port du serveur                    | 3389      |
| Méthode d’authentification         | Null      |
| Délai d’authentification           | 5000      |
| Connexion multiples                | Non coché |

On valide, puis on démarre la machine virtuelle.

### 2.6.2 Connexion et test

Pour se connecter, il suffit de connaître l’**adresse IP de la machine
physique** (l’hote), et non celle de la machine virtuelle. La commande
ipconfig donne pour l’hôte l’adresse 192.168.1.4, le masque
255.255.255.0 et la passerelle 192.168.1.1.

Le test s’effectue depuis un poste Windows avec l’outil Connexion Bureau
à distance :

1.  Saisie de 192.168.1.4 dans le champ Ordinateur ;

2.  Avertissement sur l’impossibilité de vérifier l’identité de
    l’ordinateur distant (certificat non approuvé) : on choisit **Oui**
    pour poursuivre ;

3.  Le bureau Ubuntu de la machine virtuelle s’affiche, avec un terminal
    ouvert sous root@securite.

Depuis ce terminal, la commande ip a montre que la machine virtuelle
possède sa propre adresse (192.168.1.30/24 sur l’interface enp0s3),
distincte de celle de l’hôte. Elle est dans le même sous-réseau que
l’hôte, ce qui est cohérent avec une carte réseau en accès par pont.

##  Conclusion

Ce TP a permis de mettre en œuvre RDP dans trois situations :
l’activation et la sécurisation de base d’un serveur Windows, l’accès
depuis des clients Windows et Linux, puis l’exposition d’une machine
virtuelle VirtualBox via son serveur d’affichage distant.

Les manipulations montrent que la mise en place est simple, mais que la
sécurité repose sur des choix explicites : limiter les utilisateurs
autorisés, restreindre les profils de pare-feu, vérifier les
certificats, éviter l’exposition directe sur internet et ne pas utiliser
l’authentification NULL hors laboratoire.

RDP reste un outil efficace pour l’administration à distance, à
condition d’être associé à un VPN, à des mots de passe robustes et à des
mises à jours régulières.

# TP VNC \| noVNC

## 3.1 Introduction

VNC (Virtual Network Computing) permet de contrôler graphiquement une
machine distante grâce au protocole RFB. Ce TP se déroule en deux
volets : la mise en place d’un serveur TigerVNC avec le bureau XFCE,
accessible depuis un client VNC et sécurisé par un tunnel SSH ; puis
l’accès au même bureau depuis un simple navigateur web grâce à noVNC et
websockify.

### 3.1.1 Environnement de travail

| Élément | Énoncé du TP | Ce rapport |
|----|----|----|
| Serveur | Ubuntu 20.04(x86_64) | Debian 13.7.0 (ARM64) |
| Poste client | Windows (PowerShell) | macOS 27.2.1 Golden Gate |
| Hyperviseur | Non précisé | VMware Fusion |
| Compte utilisé | root | Utilisateur standard avec sudo |
| Client VNC | RealVNC Viewer (Windows) | RealVNC Viewer pour macOS |
| Journaux SSH | /var/log/auth.log | Journalctl (Debian n’a pas forcément rsyslog) |
| websockify | pip3 install | Paquet apt (Debian interdit pip en mode système, PEP 668) |
| Adresse du serveur | 192.168.1.168 | \[IP de la VM\] |

### 3.1.2 Architecture et ports

Mac (client) VM Debian (serveur)\
RealVNC Viewer -\> localhost:5901 ==\[tunnel SSH, port 22\]==\>
localhost:5901 :\
TigerVNC (Xtigervnc)\
Navigateur web -\> localhost:6080 ==\[tunnel SSH, port 22\]==\>
localhost:6080 :\
websockify -\> localhost:5901

| Port | Service            | Remarque                               |
|------|--------------------|----------------------------------------|
| 22   | SSH                | Transporte le tunnel chiffré           |
| 5901 | TigerVNC           | 5900 + numéro du display (:1)          |
| 6080 | noVNC / websockify | HTTP et WebSocket, sans TLS par défaut |

### 3.1.3 Préparation de la VM

Une installation Debian minimale ne contient pas toujours sudo ni le
serveur SSH. En tant que root :

su -\
apt update && apt install -y sudo openssh-server\
usermod -aG sudo username \# remplacer username par votre utilisateur\
systemctl enable --now ssh\
exit \# se reconnecter pour activer le groupe\
sudo

Relever l’adresse IP de la VM avec ip -4 addr show, puis tester depuis
le terminal du Mac :

ping -c 32 IP_VM\
ssh username@IP_VM

<img src="./images/media/image11.png"
style="width:6.32353in;height:1.7523in" />

## 3.2 Partie 1 : Installation et configuration du serveur VNC

### 3.2.1 Installation de TigerVNC

sudo apt install -y tigervnc-standalone-server tigervnc-common

### 3.2.2 Installation de l’environnement de bureau XFCE

À faire uniquement si la VM n’a pas déjà de bureau :

sudo apt update\
sudo apt install tigervnc-standalone-server tigervnc-tools xfce4
xfce4-goodies dbus-x11 xterm

### 3.2.3 Configurer le mot de passe VNC

tigervncpasswd

### 3.2.4 Créer le script de démarrage XFCE

mkdir -p ~/.vnc\
nano ~/.vnc/xstartup

Contenu :

<img src="./images/media/image12.png"
style="width:6.26389in;height:1.56597in" />

Rendre le script exécutable :

chmod +x ~/.vnc/xstartup

### 3.2.5 Démarrer TigerVNC

Pour lancer XFCE :

tigervncserver :1 -localhost no -xstartup ~/.vnc/xstartup

### 3.2.6 Relance et vérification

vncserver :1\
vncserver -list\
ss -tlnp \| grep 5901

<img src="./images/media/image13.png"
style="width:6.26389in;height:1.50972in" />

## Partie 2 : Connexion depuis le Mac

### 3.3.1 Installation du client VNC

Options possibles sur macOS : RealVNC Viewer (téléchargement sur le site
de RealVNC, ou brew install –cask vnc-viewer), TigerVNC Viewer ou
l’application native Partage d’écran (Finder, menu Aller, Se connecter
au serveur, vnc://IP_VM :5901). TigerVNC Viewer est utilisé ici.

### Récupérer l’adresse IP du serveur

hostname -I

<img src="./images/media/image14.png"
style="width:6.26389in;height:0.31111in" />

### Connexion au serveur

Dans TigerVNC Viewer, saisir l’adresse IP_VM:1 (ou IP_VM:5901), puis le
mot de passe défini plus tôt.

<img src="./images/media/image15.png"
style="width:6.20833in;height:1.91667in" />

<img src="./images/media/image16.png"
style="width:5.56944in;height:2.26389in" />

<img src="./images/media/image17.png"
style="width:6.26389in;height:2.10486in" />

## 3.4 Partie 3 : Sécurisation avec un tunnel SSH

Le protocole VNC n’est pas chiffré de bout en bout : seul le mot de
passe est protégé, et de façon faible. Le tunnel SSH encapsule tout le
trafic VNC dans une connexion chiffrée.

### Création du tunnel

1.  Installer SSH sur le server :

    sudo apt update\
    sudo apt install openssh-server

2.  Activer le service :

    sudo systemctl enable --now ssh

3.  Vérifier son état :

    sudo systemctl status ssh

    <img src="./images/media/image18.png"
    style="width:6.26389in;height:2.08819in" />

Depuis le terminal du Mac (SSH est inclus dans macOS) :

ssh -N -L 5902:127.0.0.1:5901 adminrsx@192.168.1.4

On utilise 5902 pour éviter une éventuelle collision avec le port VNC
5901.

### 3.4.2 Connexion via le tunnel

Dans TigerVNC Viewer se connecter à IP_VM :5901. Le client affiche alors
l’avertissement « This connexion is not securte ». Il est normal : le
client voit une connexion VNC en clair vers localhost, alors que le
chiffrement est assuré en aval par SSH. On peut cliquer sur continuer.

<img src="./images/media/image19.png"
style="width:6.39295in;height:0.64706in" />

### 3.4.3 Durcissement : écouter uniquement sur localhost

Par défaut, le port 5901 peut rester joignable depuis le réseau. Pour
forcer le passage par le tunnel, relancer la session en n’écoutant que
sur la boucle locale :

vncserver -kill :1\
vncserver -localhost yes :1

Une connexion directe à IP_VM:1 doit alors échouer, tandis que
localhost:5901 via le tunnel fonctionne. Cette vérification confirme que
le tunnel est la seule voie d’accès.

<img src="./images/media/image20.png"
style="width:3.76365in;height:1.18628in" />

### Vérification du chiffrement

Dans la VM, consulter les journaux SSH :

sudo journalctl -u ssh -n 20 --no-pager

<img src="./images/media/image21.png"
style="width:6.26389in;height:2.25208in" />

La ligne «  Accepted password for adminrsx from 192.168.1.4 » prouve que
la session passe par SSH. Pour analyser le trafic.

Pour analyser me traffic :

sudo apt install -y tcpdump\
sudo tcpdump -i lo -n port 5901 -c 5 \# trafic VNC en clair, uniquement\
en boucle locale\
sudo tcpdump -i any -n port 22 -c 5 \# trafic SSH chiffré sur le réseau

<img src="./images/media/image22.png"
style="width:6.26389in;height:0.82847in" />

## 3.5 TP noVNC : accès par navigateur

### 3.5.1 Installation de noVNC et websockify

sudo apt update\
sudo apt install novnc websockify

L’énoncé installe websockify avec sudo pip3 install websockify. Sur
Debian 13, cette commande échoue avec l’erreur
« externally-managed-environment ». Le paquet apt websockify régle le
probème proprement.

### Vérifier que TigerVNC fonctionne

tigervncserver :1 -localhost yes -xstartup ~/.vnc/xstartup

<img src="./images/media/image23.png"
style="width:6.26389in;height:0.75069in" />

### Lancer websockify

websockify --web /usr/share/novnc localhost:6080 localhost:5901

<img src="./images/media/image24.png"
style="width:6.26389in;height:1.25278in" />

### Créer le tunnel SSH depuis le Mac

ssh -N -L 6081:127.0.0.1:6080 adminrsx@192.168.1.4

### Ouvrir noVNC dans le navigateur

<img src="./images/media/image25.png"
style="width:4.51389in;height:3.61111in" />

### Stabilité : démarrage automatique après redémarrage

1.  Configurer TigerVCN au démarrage :

    On vérifie si un service systemd intégré pour TigerVCN existe :

    systemctl list-unit-files \| grep tigervnc

    <img src="./images/media/image26.png"
    style="width:5.82353in;height:0.425in" />

    Puis vérifier que les sessions graphiques disponibles :

    ls /usr/share/xsessions/

    <img src="./images/media/image27.png"
    style="width:5.82292in;height:0.40417in" />

<!-- -->

1.  Associer le display :1 à l’utilisateur :

    sudo nano /etc/tigervnc/vncserver.users

    Ajouter :

    :1=adminrsx

2.  Activer le service :

    Arrêtez d’abord l’ancienne version lancée manuellement :

    tigervncserver -kill :1

    Puis :

    sudo systemctl daemon-reload\
    sudo systemctl enable --now tigervncserver@:1.service

    <img src="./images/media/image28.png"
    style="width:6.26389in;height:0.54931in" />

    Vérifie :

    sudo systemctl status tigervncserver@:1.service

    <img src="./images/media/image29.png"
    style="width:6.26389in;height:2.13542in" />

<!-- -->

2.  Automatiser websockify :

    Nous allons créer notre propre service systemd.

    Créez le fichier :

    sudo nano /etc/systemd/system/novnc.service

    Insérez cette configuration :

    \[Unit\]\
    Description=noVNC WebSocket Proxy\
    After=network.target tigervncserver@:1.service\
    Requires=tigervncserver@:1.service\
    \
    \[Service\]\
    Type=simple\
    User=adminrsx\
    ExecStart=/usr/bin/websockify --web /usr/share/novnc 127.0.0.1:6080
    127.0.0.1:5901\
    Restart=on-failure\
    RestartSec=5\
    \
    \[Install\]\
    WantedBy=multi-user.target

    Enregistrez, puis activez le service :

    sudo systemctl daemon-reload\
    sudo systemctl enable --now novnc.service

    <img src="./images/media/image30.png"
    style="width:6.26389in;height:0.42361in" />

    Vérifiez :

    sudo systemctl status novnc.service

    <img src="./images/media/image31.png"
    style="width:6.26389in;height:2.16111in" />

3.  Vérifier les deux services :

    systemctl is-enabled tigervncserver@:1.service novnc.service

    <img src="./images/media/image32.png"
    style="width:6.26389in;height:0.83125in" />

    Puis :

    ss -tlnp \| grep -E '5901\|6080'

    <img src="./images/media/image33.png"
    style="width:6.26389in;height:0.69583in" />

4.  Aprés un redémarrage :

    systemctl is-enabled tigervncserver@:1.service novnc.service\
    \
    ss -tlnp \| grep -E '5901\|6080'

    <img src="./images/media/image34.png"
    style="width:6.26389in;height:0.91597in" />

## 3.6 Questions de réflexion

### 3.6.1 Quelle est l’utilité de websockify dans l’architecture de noVNC ?

Un navigateur ne peut pas ouvrir de socket TCP brute : JavaScript ne
dispose que de http et de WebScoket. Or un serveur VNC « parle » le
protocole RFB directement sur TCP.

WebSockify est une passerelle qui accepte les connexions WebSocket du
navigateur et les convertit en connexion TCP vers le serveur VNC (et
inversement). Avec novnc_proxy, il sert aussi les fichiers statistiques
statiques de noVNC (vnc.html, scripts JavaScript) en HTTP.

### Quelles sont les différences entre noVNC et les clients VNC standards ?

noVNC est un client écrit en HTML5 et JavaScript qui s’exécute dans le
navigateur ; rien à installer côté client, mais il dépend d’un proxy
websockify côté serveur. Un client standard (RealVNC Viewer, TigerVNC
Viewer) est une application native qui se connecte directement en TCP au
serveur. Il gère généralement mieux les encodages performants, le
presse-papiers, les écrans multiples et, selon le produit, le transfert
de fichiers et ses propres options de chiffrement.

### Quels sont les avantages et inconvénients de noVNC par rapport à une application native ?

|  | noVNC | Client VNC Natif |
|----|----|----|
| Installation côté client | Aucune, un navigateur suffit | Application à installer |
| Multiplateforme | Tout appareil avec un navigateur | Dépend des clients disponibles |
| Performances | Correctes, limitées par JavaScript et la couche WebSocket | Meilleures, surtout pour les gros écrans |
| Fonctionnalités avancées | Réduites (fichiers, multi-écrans limités) | Plus riches |
| Architecture serveur | Composant supplémentaire (websockify) à maintenir | Connexion directe |
| Sécurité | http sans TLS par défaut : tunnel SSH ou HTTPS nécessaire | Tunnel SSH ou chiffrement propre au client |
| Transversée des pare-feu | Simple, un seul port web | Port VNC dédié |

## 3.7 Conclusion

Ce TP à permis de mettre en place une prise de contrôle ) distance
complète : un serveur TigerVCN avec le bureau XFCE sur une VM Debian
ARM64, un accès depuis un client VNC sur Mac, le chiffrement du traffic
par tunnel SSH, puis un accès sans client par navigateur grâce à noVNC
et websockify. Les principales adaptations par rapport à l’énoncé
tiennent à l’environnement : Debian à la place d’Ubuntu (websockify via
apt, journalctl à la place d’auth.log), Terminal macOS à la place de
PowerShell, et l’utilisateur standard à la place de root. La mise en
service par unités systemd rend la solution persistante après
redémarrage, et le mode localhost avec tunnel SSH en fait une solution
réellement sécurisée, multiplateforme et pratique.
