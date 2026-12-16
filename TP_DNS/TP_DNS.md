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
<p><strong>TP DNS</strong></p></th>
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
<p><strong>16 décembre 2026</strong></p></th>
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
<li><p>Installer bind9 et vérifier qu’il écoute sur le port 53.</p></li>
<li><p>Déclarer une zone directe glsi.local (nom → IP) et sa zone
inverse (IP → nom).</p></li>
<li><p>Valider la configuration avec named-checkconf et
named-checkzone.</p></li>
<li><p>Tester la résolution avec dig depuis un client et avec nslookup
depuis le Mac.</p></li>
<li><p>Comparer un client enregistré et un client non enregistré, puis
enregistrer ce dernier à chaud.</p></li>
</ul></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

#  Introduction

Le protocole DNS (Domain Name System) traduit un nom en adresse IP, et
inversement. Il utilise le port 53, en UDP pour la plupart des requêtes
et en TCP pour les réponses volumineuses et les transferts de zone.

Un serveur DNS peut jouer deux rôles. Le serveur faisant autorité
détient les enregistrements d’une zone et répond avec le drapeau aa
(authoritative answer). Le résolveur cherche la réponse ailleurs pour le
compte du client, ici via des redirecteurs, et la garde en cache pendant
la durée du TTL.

BIND9, développé par l’ISC, assure ces deux rôles dans ce TP. Les
principaux types d’enregistrements utilisés sont :

| Type | Rôle | Exemple |
|----|----|----|
| SOA | Identité de la zone : primaire, contact, numéro de série | ns1.glsi.local. |
| NS | Serveur qui fait autorité | ns1.glsi.local. |
| A | Nom vers adresse IPv4 | client3 → 192.168.10.61 |
| CNAME | Alias vers un autre nom | web → www |
| MX | Serveur de messagerie, avec sa priorité | 10 mail.glsi.local. |
| PTR | Adresse IP vers nom (zone inverse) | 61 → client3.glsi.local. |

#  Environnement et architecture

Le TP met en jeu des conteneurs Debian 13 ARM64 lancés avec Docker
Desktop sur macOS : un serveur DNS (dns), deux clients enregistrés dans
le DNS (client3, client4) et un client neutre, absent du DNS (client6),
reliés par le réseau Docker labglsi.

| Machine | Système | Adresse IP | Rôle |
|----|----|----|----|
| Serveur (dns) | Debian 13 ARM64 | 192.168.10.3 (fixe) | Serveur BIND9, ns1.glsi.local |
| Client enregistré (client3) | Debian 13 ARM64 | 192.168.10.61 (fixe) | Enregistrements A et PTR |
| Client enregistré (client4) | Debian 13 ARM64 | 192.168.10.62 (fixe) | Enregistrements A et PTR |
| Client neutre (client6) | Debian 13 ARM64 | 192.168.10.66 (fixe) | Poste de test, non enregistré au départ |
| Poste d’observation | macOS (hôte Docker) | 127.0.0.1:5354 | Tests externes avec nslookup |

Paramètres : réseau 192.168.10.0/24, zone directe glsi.local, zone
inverse 10.168.192.in-addr.arpa, redirecteurs 8.8.8.8 et 1.1.1.1.

Le TP se fait avec trois fenêtres de Terminal (Cmd + N pour en ouvrir
une nouvelle) : une dans le serveur, une dans client6 et une sur le Mac.

\# Fenêtre 1 : le serveur

cd ~/Desktop/lab-glsi

docker compose up -d

docker compose exec dns bash

\# Fenêtre 2 : le client de test

cd ~/Desktop/lab-glsi

docker compose exec client6 bash

\# Fenêtre 3 : reste sur le Mac

cd ~/Desktop/lab-glsi

#  Installation de BIND9

Les paquets bind9, bind9-utils et bind9-dnsutils viennent des dépôts
Debian 13. Ils sont installés à la construction de l’image Docker,
l’équivalent sur une VM de sudo apt install bind9 bind9-utils
bind9-dnsutils. On vérifie la version et le processus named.

\# Terminal dns

named -v

pgrep -a named

<img src="media/image2.png" style="width:6.2963in;height:0.47222in" />

On vérifie ensuite que named écoute sur le port 53. Le port 953, limité
à la boucle locale, sert à le piloter avec rndc.

\# Terminal dns

ss -tuln

<img src="media/image3.png" style="width:6.26389in;height:2.20972in" />

#  Configuration du serveur

###  Options du serveur

Les fichiers de configuration sont dans le dossier lab-glsi/bind du Mac.
Ce dossier est monté dans le conteneur, et /etc/bind contient des liens
vers ces fichiers.

\# Terminal dns

ls -l /etc/bind/

cat /etc/bind/named.conf.options

options {

directory "/var/cache/bind";

listen-on { any; };

listen-on-v6 { none; };

allow-query { any; };

recursion yes;

allow-recursion { localhost; 192.168.10.0/24; };

forwarders { 8.8.8.8; 1.1.1.1; };

dnssec-validation auto;

};

<img src="media/image4.png" style="width:6.28704in;height:3.09516in" />

| Directive | Valeur | Signification |
|----|----|----|
| listen-on | any | Adresses IPv4 sur lesquelles BIND écoute |
| listen-on-v6 | none | IPv6 désactivé, le lab est en IPv4 |
| allow-query | any | Qui peut interroger le serveur |
| allow-recursion | 192.168.10.0/24 | Qui peut s’en servir comme résolveur : le serveur et le réseau du lab |
| forwarders | 8.8.8.8, 1.1.1.1 | Serveurs interrogés pour les noms extérieurs |
| dnssec-validation | auto | Vérification des signatures DNSSEC |

###  Déclaration des zones

Les deux zones sont déclarées dans /etc/bind/named.conf.local :

zone "glsi.local" {

type master;

file "/etc/bind/db.glsi";

};

zone "10.168.192.in-addr.arpa" {

type master;

file "/etc/bind/db.192";

};

type master indique que ce serveur est le primaire de la zone et file
donne le fichier des enregistrements. Le nom de la zone inverse reprend
les trois premiers octets du réseau à l’envers (192.168.10 →
10.168.192), suivis de in-addr.arpa. named-checkconf vérifie la syntaxe.

\# Terminal dns

cat /etc/bind/named.conf.local

named-checkconf && echo "Configuration OK"

<img src="media/image5.png" style="width:6.26834in;height:2.55556in" />

#  Zone directe

La zone directe associe chaque nom à une adresse IP. Contenu de
/etc/bind/db.glsi :

\$TTL 86400

@ IN SOA ns1.glsi.local. admin.glsi.local. (

1 ; Serial

604800 ; Refresh

86400 ; Retry

2419200 ; Expire

300 ) ; Negative Cache TTL

@ IN NS ns1.glsi.local.

@ IN MX 10 mail.glsi.local.

ns1 IN A 192.168.10.3

mail IN A 192.168.10.3

dhcp IN A 192.168.10.2

ssh IN A 192.168.10.10

rdp IN A 192.168.10.11

vnc IN A 192.168.10.12

www IN A 192.168.10.10

web IN CNAME www

novnc IN CNAME vnc

client3 IN A 192.168.10.61

client4 IN A 192.168.10.62

Un nom complet se termine toujours par un point (ns1.glsi.local.), sinon
BIND ajoute le nom de la zone derrière. Le fichier est validé avec
named-checkzone.

\# Terminal dns

cat /etc/bind/db.glsi

named-checkzone glsi.local /etc/bind/db.glsi

<img src="media/image6.png" style="width:6.27645in;height:0.67593in" />

###  Enregistrement A

On interroge le serveur depuis client6. L’avertissement de dig sur
.local (domaine réservé au mDNS) est sans conséquence ici.

\# Terminal client6

dig @192.168.10.3 www.glsi.local

<img src="media/image7.png" style="width:6.27639in;height:3.89698in" />

###  Alias (CNAME)

\# Terminal client6

dig @192.168.10.3 web.glsi.local

<img src="media/image8.png" style="width:6.30195in;height:4.15741in" />

###  Serveur de messagerie (MX)

\# Terminal client6

dig @192.168.10.3 glsi.local MX

<img src="media/image9.png" style="width:6.26942in;height:4.41667in" />

#  Zone inverse

La zone inverse fait le chemin opposé avec des enregistrements PTR.
Contenu de /etc/bind/db.192 :

\$TTL 86400

@ IN SOA ns1.glsi.local. admin.glsi.local. (

1 ; Serial

604800 ; Refresh

86400 ; Retry

2419200 ; Expire

300 ) ; Negative Cache TTL

@ IN NS ns1.glsi.local.

2 IN PTR dhcp.glsi.local.

3 IN PTR ns1.glsi.local.

10 IN PTR ssh.glsi.local.

11 IN PTR rdp.glsi.local.

12 IN PTR vnc.glsi.local.

61 IN PTR client3.glsi.local.

62 IN PTR client4.glsi.local.

Seul le dernier octet est écrit à gauche : 61 signifie 192.168.10.61,
puisque le reste de l’adresse est déjà dans le nom de la zone.

\# Terminal dns

named-checkzone 10.168.192.in-addr.arpa /etc/bind/db.192

<img src="media/image10.png" style="width:6.31448in;height:0.52778in" />

\# Terminal client6

dig @192.168.10.3 -x 192.168.10.61

<img src="media/image11.png" style="width:6.27499in;height:3.39815in" />

#  Tests de résolution

###  Depuis un client du réseau

Les deux clients enregistrés sont résolus, et ils deviennent joignables
par leur nom. Les clients utilisent 192.168.10.3 comme serveur DNS
(option dns de compose.yaml).

\# Terminal client6

dig +short @192.168.10.3 client3.glsi.local

dig +short @192.168.10.3 client4.glsi.local

ping -n -c 2 client4.glsi.local

<img src="media/image12.png" style="width:6.30064in;height:1.86111in" />

###  Depuis une machine extérieure

Le port 53 du serveur est publié sur le port 5354 du Mac. Le Mac joue le
rôle du poste client extérieur (le client Windows dans l’énoncé) et
interroge le serveur avec nslookup, dans les deux sens.

\# Terminal du Mac

nslookup -port=5354 www.glsi.local 127.0.0.1

nslookup -port=5354 192.168.10.61 127.0.0.1

<img src="media/image13.png" style="width:6.27193in;height:1.83333in" />

###  Rôle de résolveur et de cache

Pour un nom hors de glsi.local, BIND interroge ses redirecteurs puis
garde la réponse en cache. La même requête lancée deux fois le montre :
la seconde est servie depuis le cache. Ce test demande une connexion
Internet.

\# Terminal client6

dig @192.168.10.3 debian.org

dig @192.168.10.3 debian.org

<img src="media/image14.png" style="width:6.2648in;height:7.53704in" />

#  Client neutre et enregistrement à chaud

###  Avant l’enregistrement

client6 est allumé et possède une adresse IP, mais aucun enregistrement
ne porte son nom.

\# Terminal client6

dig @192.168.10.3 client6.glsi.local

<img src="media/image15.png" style="width:6.2724in;height:2.91667in" />

###  Modification des deux zones

Les fichiers se modifient sur le Mac, après une sauvegarde. Dans chaque
fichier, on passe le Serial de 1 à 2 et on ajoute une ligne à la fin.
Dans nano : Ctrl + O puis Entrée pour enregistrer, Ctrl + X pour
quitter.

\# Terminal du Mac

cp -R bind bind.old

nano bind/db.glsi

nano bind/db.192

Ligne à ajouter à la fin de bind/db.glsi :

client6 IN A 192.168.10.66

Ligne à ajouter à la fin de bind/db.192 :

66 IN PTR client6.glsi.local.

\# Terminal du Mac

grep -E "Serial\|^client6\|^66" bind/db.glsi bind/db.192

<img src="media/image16.png" style="width:6.23932in;height:0.44444in" />

###  Validation et rechargement

Les deux zones sont validées, puis BIND est rechargé sans être
redémarré. Grâce aux &&, le rechargement ne part que si les deux
validations réussissent.

\# Terminal dns

named-checkzone glsi.local /etc/bind/db.glsi && named-checkzone
10.168.192.in-addr.arpa /etc/bind/db.192 && rndc reload

<img src="media/image17.png" style="width:6.26389in;height:0.79583in" />

###  Après l’enregistrement

\# Terminal client6

dig +short @192.168.10.3 client6.glsi.local

dig +short @192.168.10.3 -x 192.168.10.66

<img src="media/image18.png" style="width:6.28019in;height:0.96296in" />

Bilan des tests :

| Requête            | Résultat            | Conclusion                         |
|--------------------|---------------------|------------------------------------|
| client3.glsi.local | 192.168.10.61       | Zone directe fonctionnelle         |
| -x 192.168.10.61   | client3.glsi.local. | Zone inverse fonctionnelle         |
| web.glsi.local     | www → 192.168.10.10 | Alias suivi                        |
| glsi.local MX      | 10 mail.glsi.local. | Enregistrement MX publié           |
| client6.glsi.local | NXDOMAIN            | Nom non déclaré                    |
| client6.glsi.local | 192.168.10.66       | Résolu après ajout et rechargement |

#  Conclusion

BIND9 fait autorité pour la zone glsi.local et pour la zone inverse de
192.168.10.0/24. Il répond aux clients du réseau et à une machine
extérieure, et sert de résolveur avec cache pour les autres noms.

La comparaison entre client3 et client6 montre qu’une machine n’est
résolue par son nom que si un enregistrement existe : l’ajout des
enregistrements A et PTR suivi d’un rndc reload a suffi à rendre client6
résolvable, sans redémarrer le service.

Trois points demandent de l’attention : le point final des noms complets
dans les fichiers de zone, le Serial à augmenter à chaque modification,
et la validation avec named-checkzone avant tout rechargement.
