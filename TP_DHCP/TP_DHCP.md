<img src="media/image1.png" style="width:6.5in;height:2.35in" />

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><strong>RAPPORT DE
LABORATOIRE</strong></p>
<p>Systèmes Réseaux Avancés</p>
<p><strong>TP DHCP</strong></p></th>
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
<p><strong>10 décembre 2026</strong></p></th>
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
<ul>
<li><p>Installer kea-dhcp4-server et configurer un sous-réseau avec un
pool d’adresses et une réservation par adresse MAC.</p></li>
<li><p>Valider la syntaxe avec kea-dhcp4 -t, puis recharger le
service.</p></li>
<li><p>Provoquer une demande d’adresse depuis un client et observer le
cycle DORA avec Wireshark (filtre bootp).</p></li>
<li><p>Vérifier que le poste dont la MAC est réservée reçoit toujours la
même adresse.</p></li>
<li><p>Basculer le backend vers MySQL et interroger les baux actifs via
l’API REST.</p></li>
</ul></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

#  Introduction

Le protocole DHCP (Dynamic Host Configuration Protocol) fournit
automatiquement aux machines d’un réseau leur adresse IP, leur masque,
leur passerelle et leurs serveurs DNS. Il fonctionne en UDP, sur le port
67 côté serveur et le port 68 côté client, selon la RFC 2131.

isc-dhcp-server n’est plus développé activement : l’ISC recommande Kea,
son successeur, Kea se configure en JSON, repose sur plusieurs processus
indépendants, accepte un backend de base de données et expose une API
REST.

#  Environnement et architecture

Le TP met en jeu des conteneurs Debian 13 ARM64 lancés avec Docker
Desktop sur macOS : un serveur (dhcp), un client avec réservation
(client1) et un client sans réservation (client5), reliés par le réseau
Docker labglsi.

| Machine | Système | Adresse IP | Rôle |
|----|----|----|----|
| Serveur (dhcp) | Debian 13 ARM64 | 192.168.10.2 (fixe) | Serveur DHCP Kea, MariaDB, kea-ctrl-agent |
| Client réservé (client1) | Debian 13 ARM64 | 192.168.10.51 (réservée) | Client DHCP, MAC : 08:00:27:aa:bb:01 |
| Client non réservé (client5) | Debian 13 ARM64 | .100 à .200 (pool) | Client DHCP de comparaison |
| Poste d’observation | macOS (hôte Docker) | — | Capture du trafic DORA avec Wireshark |

Paramètres du sous-réseau : réseau 192.168.10.0/24, pool 192.168.10.100
– 192.168.10.200, passerelle 192.168.10.1, DNS 1.1.1.1 et 8.8.8.8,
domaine lab.local, bail de 3600s.

Réseau virtuel : les conteneurs partagent un réseau Docker de type
bridge. Au démarrage, chaque client DHCP retire l’adresse attribuée par
Docker et en redemande une à Kea, seul serveur DHCP du réseau.

Kea se compose de processus distincts :

| Composant      | Rôle                                               |
|----------------|----------------------------------------------------|
| kea-dhcp4      | Serveur DHCP IPv4 (DORA)                           |
| kea-dhcp6      | Serveur DHCP IPv6                                  |
| kea-dhcp-ddns  | Mise à jour dynamique du DNS                       |
| kea-ctrl-agent | API REST/HTTP de pilotage (port 8000)              |
| kea-admin      | Initialisation et maintenance des bases de données |

#  Installation de Kea

Le paquet kea-dhcp4-server vient des dépôts Debian 13. Il est installé à
la construction de l’image Docker, avec kea-admin, kea-ctrl-agent et
MariaDB. On vérifie la version, les processus et l’interface réseau.

\# Sur le Mac : démarrer le lab et entrer dans le serveur

cd ~/Desktop/lab-glsi

docker compose up -d

docker compose exec dhcp bash

\# Terminal dhcp

kea-dhcp4 -V

pgrep -a kea

ip -br a

<img src="media/image2.png" style="width:3.36886in;height:1.37963in" />

<img src="media/image3.png" style="width:5.9838in;height:0.91667in" />

La commande ip -br a sert à relever le nom de l’interface à écouter :
eth0.

#  Configuration du serveur

La configuration d’origine est sauvegardée. Dans le lab,
/etc/kea/kea-dhcp4.conf est généré au démarrage à partir du fichier
lab-glsi/kea/kea-dhcp4.conf du Mac. Les réservations par adresse MAC
sont intégrées directement dans le bloc du sous-réseau.

\# Terminal dhcp

cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak

ls /etc/kea/

cat /etc/kea/kea-dhcp4.conf

<img src="media/image4.png" style="width:6.28704in;height:2.96364in" />

<img src="media/image5.png" style="width:6.28902in;height:0.68518in" />

Contenu de la configuration :

{

"Dhcp4": {

"interfaces-config": {

"interfaces": \[ "eth0" \]

},

"lease-database": {

"type": "memfile",

"persist": true,

"name": "/var/lib/kea/kea-leases4.csv"

},

"control-socket": {

"socket-type": "unix",

"socket-name": "/run/kea/kea4-ctrl-socket"

},

"hooks-libraries": \[

{ "library":
"/usr/lib/aarch64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }

\],

"valid-lifetime": 3600,

"renew-timer": 900,

"rebind-timer": 1800,

"authoritative": true,

"subnet4": \[

{

"id": 1,

"subnet": "192.168.10.0/24",

"pools": \[

{ "pool": "192.168.10.100 - 192.168.10.200" }

\],

"option-data": \[

{ "name": "routers", "data": "192.168.10.1" },

{ "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },

{ "name": "domain-name", "data": "lab.local" }

\],

"reservations": \[

{

"hw-address": "08:00:27:aa:bb:01",

"ip-address": "192.168.10.51",

"hostname": "client1"

},

{

"hw-address": "08:00:27:aa:bb:02",

"ip-address": "192.168.10.52",

"hostname": "client2"

}

\]

}

\]

}

}

| Directive | Valeur | Signification |
|----|----|----|
| Interfaces | eth0 | Interface sur laquelle Kea écoute |
| valid-lifetime | 3600s | Durée du bail |
| renew-timer / rebind-timer | 900s / 1800s | Moments où le client renouvelle (T1) et rediffuse (T2) |
| pool | .100 à .200 | Plage distribuée dynamiquement |
| Reservations | MAC → 192.168.10.51 et .52 | Adresse fixe attribuée par le serveur |

#  Validation de la syntaxe et démarrage

L’adresse du serveur est fixée dans compose.yaml (ipv4_address:
192.168.10.2), ce qui remplace /etc/network/interfaces. On la vérifie :

\# Terminal dhcp

ip -br a

<img src="media/image6.png" style="width:4.27409in;height:1.71296in" />

La syntaxe JSON est testée avant tout rechargement, pour éviter un échec
silencieux du service. kea-appliquer valide à nouveau le fichier puis
recharge Kea ; il remplace systemctl restart, absent d’un conteneur.

\# Terminal dhcp

kea-dhcp4 -t /etc/kea/kea-dhcp4.conf && echo "Syntaxe OK"

kea-appliquer

<img src="media/image7.png" style="width:6.28704in;height:3.58361in" />

#  Observation du cycle DORA avec Wireshark

La capture se fait avec tcpdump dans le conteneur dhcp. Le dossier
/captures du conteneur est le dossier lab-glsi/captures du Mac : le
fichier .pcap s’ouvre ensuite dans Wireshark avec le filtre dhcp (ou
bootp). tcpdump doit tourner avant la demande du client.

\# 1. Terminal dhcp : lancer la capture et la laisser tourner

tcpdump -i eth0 -Z root -U -w /captures/dora.pcap port 67 or port 68

\# 2. Terminal client1 : forcer une nouvelle demande

dora

\# 3. Terminal dhcp : Ctrl+C, puis vérifier que le fichier existe

ls -l /captures

<img src="media/image8.png" style="width:6.29789in;height:2.43518in" />

<img src="media/image9.png" style="width:6.26389in;height:2.72847in" />

#  Vérification de la réservation par adresse MAC

Le poste dont l’adresse MAC est réservée doit recevoir 192.168.10.51 à
chaque demande, alors qu’un second poste non réservé (client5) reçoit
une adresse du pool.

\# Terminal client1 : la MAC, puis une nouvelle demande

ip -br link show eth0

dora

\# Nouvelle fenêtre de Terminal sur le Mac (Cmd + N)

cd ~/Desktop/lab-glsi

docker compose exec client5 dora

docker compose logs dhcp \| grep LEASE_ALLOC \| tail -n 5

<img src="media/image10.png" style="width:6.27821in;height:2.43518in" />

<img src="media/image11.png" style="width:6.30596in;height:2.21296in" />

<img src="media/image12.png" style="width:6.3146in;height:1.27778in" />

Le fichier de baux du backend memfile confirme l’attribution. Cette
étape se fait avant la section 8 : après la bascule, les nouveaux baux
vont dans MySQL. Les lignes avec une durée de 0 correspondent aux
Release.

\# Terminal dhcp

cat /var/lib/kea/kea-leases4.csv

<img src="media/image13.png" style="width:6.26389in;height:3.16597in" />

#  Bascule vers MySQL et pilotage de l’API REST

Les baux sont dans un fichier CSV, ils vont être déplacés dans une base
MySQL. Sur Debian 13, le paquet mysql-server n’existe pas : c’est
MariaDB 11.8 qui joue ce rôle, et Kea la pilote avec le type mysql.
Cette étape prouve que le backend a basculé et prépare la haute
disponibilité.

###  Installation et création de la base

\# Terminal dhcp (les paquets sont déjà installés)

dpkg -l kea-admin kea-dhcp4-server mariadb-server \| grep ii

mariadb

CREATE DATABASE kea;

CREATE USER 'kea'@'localhost' IDENTIFIED BY 'Passer123';

GRANT ALL PRIVILEGES ON kea.\* TO 'kea'@'localhost';

SET GLOBAL log_bin_trust_function_creators = 1;

EXIT;

L’option log_bin_trust_function_creators autorise la création des
fonctions stockées du schéma Kea lorsque le journal binaire MySQL est
actif.

###  Installation du schéma

kea-admin db-init mysql -u kea -p Passer123 -n kea

La commande exécute le script dhcpdb_create.mysql et doit se terminer
par mysql returned status code 0 et la version du schéma.

<img src="media/image14.png" style="width:6.26898in;height:1.09259in" />

###  Reconfiguration de kea-dhcp4

Le bloc lease-database de type memfile est remplacé dans
/etc/kea/kea-dhcp4.conf par :

"lease-database": {

"type": "mysql",

"name": "kea",

"user": "kea",

"password": "Passer123",

"host": "localhost",

"port": 3306

}

Dans le lab, une commande fait ce remplacement, valide le fichier et
recharge Kea :

\# Terminal dhcp

touch /var/lib/kea/.mysql && kea-appliquer

grep -A 7 '"lease-database"' /etc/kea/kea-dhcp4.conf

<img src="media/image15.png" style="width:6.30342in;height:1.66667in" />

Pour que kea-ctrl-agent puisse joindre kea-dhcp4, le bloc Dhcp4 contient
aussi un socket de contrôle et la bibliothèque de commandes sur les baux
(déjà présents dans la configuration de la section 4) :

"control-socket": {

"socket-type": "unix",

"socket-name": "/run/kea/kea4-ctrl-socket"

},

"hooks-libraries": \[

{

"library": "/usr/lib/aarch64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so"

}

\]

\# Terminal dhcp

kea-dhcp4 -t /etc/kea/kea-dhcp4.conf && echo "Syntaxe OK"

###  API REST avec kea-ctrl-agent

\# 1. Terminal dhcp : l'agent tourne déjà

pgrep -a kea-ctrl-agent

\# 2. Terminal client1 : créer un bail dans MySQL

dora

\# 3. Terminal dhcp : interroger l'API

curl -s -X POST -H "Content-Type: application/json" \\

-d '{ "command": "lease4-get-all", "service": \["dhcp4"\] }' \\

http://127.0.0.1:8000 \| jq

Dans ce lab, l’agent écoute sur 127.0.0.1:8000 sans authentification. jq
met la réponse JSON en forme.

<img src="media/image16.png" style="width:6.34259in;height:5.18158in" />

Après la nouvelle demande de client1, la réponse JSON doit contenir un
bail pour 192.168.10.51 avec l’adresse MAC 08:00:27:aa:bb:01. Le même
bail est vérifiable directement dans la base :

\# Terminal dhcp

mariadb -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac,
hostname FROM kea.lease4;"

<img src="media/image17.png" style="width:6.25273in;height:0.75926in" />

#  Conclusion

Le TP a permis de déployer un serveur DHCP Kea fonctionnel :
sous-réseau, pool, réservation par MAC et options réseau. Le client
réservé a reçu la même adresse à chaque renouvellement et lease4-get-all
a renvoyé son bail depuis MySQL.

L’observation du cycle DORA a confirmé que le protocole reste celui de
la RFC 2131 (UDP 67 et 68). Ce qui change avec Kea, c’est la
configuration en JSON, le backend base de données et l’API REST, qui
permettent de piloter le service à chaud, sans redémarrage, et
d’envisager une automatisation par scripts ou infrastructure as Code.
