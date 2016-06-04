**Projet d'administration réseau, première mission:**
* Serveur DNS
* Serveur web statique
* Serveur web dynamique

![architecture](http://img15.hostingpics.net/pics/256402domaineWT15schmas1.png)


# VOIP

## doc ubuntu

https://doc.ubuntu-fr.org/asterisk

##commande pour runner l'image asterisk/last

docker run --name deb_asterisk3 -p 5060:5060/tcp -p 5060:5060/udp -tdi asterisk/last


##users.conf // fichier comprenant l'ensemble des utilisateurs 
//le template permettra de déterminer tout les options communes entre les utilisateurs, le contexte sera repris dans le fichier extensions.conf qu'on parlera par la suite, le chiffre (pas nécesseraiment un nombre mais c'est conseillé) entre crochet sera le numéro de l'utilsateur en question.
[template](!)
type=friend
dtmfmode=rfc2833
disallow=all
allow=ulaw

[6001](template)
host= dynamic
fullname = ouvrier-test
username = ouvrier-test
secret=secret
context = work

[8000](template)
host=dynamic
fullname = secretaire-test
username = secretaire-test
secret=secret
context = secretary

## extensions.conf // surement le fichier principal, ce sera le fichier qui détermina que faire lors d'un appel d'un utilisateur 
// dans l'exemple si dessous,lorsqu'un utilisateur héritant du contexte work va taper le numéro 6xxx (que se soit 6001,6002...) il appellera => Dial() le numéro SIP correspondant => SI/{EXTEN} et si après 20 seconde personne ne décroche , il passera à l'étape 2 ou il tombera sur la boite mail de l'utilisateur en question => VoiceMail(${EXTEN}@work) ayant comme contexte work dans ce cas précis.
[work]
include => comptable

exten => _6XXX,1,Dial(SIP/${EXTEN},20)
exten => _6XXX,2,VoiceMail(${EXTEN}@work)

exten => _8000,1,Dial(SIP/${EXTEN},10,tT)
exten => _8000,3,VoiceMail(${EXTEN}@secretary)

// la composition du numéro 600 va se retrouver sur la boite mail de l'utilisateur établissant l'appel.

exten => 600,1,VoiceMailMain(${CALLERID(num)}@work,s)

// dans ce cas de figure la composition du numéro 7000 va appeller le numéro 6201 et 6202

exten => _7000,1,Dial(SIP/6201&SIP/6202,20)
exten => _7000,2,VoiceMail(${EXTEN}@work)

##demarrage du service
/etc/init.d/asterisk start

##mode debug
asterisk -cvvvvvvvvvvr



#SAMBA

tester si la syntaxte du fichier smb.conf est correct: testparm /etc/samba/smb.conf 

Il faut disposer d'utilisateurs et de groupes existant pour la suite des commandes. dans notre cas il y aura trois utilisateurs employe_test, comptable_test, directeur_test ainsi que deux groupes employe et comptable ou directeur sera dans les deux groupes.

chown root:employe /shared_files/employe = le groupe employe aura tout les droits sur le fichier employe

chmod 755 /shared_files/employe = droit necessaire sur le fichier employe pour écrire/lire

smbpasswd -a comptable = integre l'utilisateur courant comptable comme utilisateur samba.

smbclient //51.255.42.254/comptable -U comptable_test = on se connectera au répertoire comptable via l'user comptable_test

put 'chemin¥nom_fichier' = envoyer un fichier

get 'chemin ¥nom_fichier'= récupérer un fichier

#DNS

commande docker run
docker run -tdi --name srv_dns -p 54:54 /udp -p 80:80 /tcp ubuntu

#named.conf.local
// ici on déterminera sur quel fichier de zone le serveur DNS SOA aura autorité, dans ce cas le fichier sera zone.wt15.ephec-ti.be

zone "wt15.ephec-ti.be" IN {
type master;
file "/etc/bind/zone.wt15.ephec-ti.be";
};

#zone.wt15.ephec-ti.be
// Tout d'abord on va déclarer le nom de domaine $ORIGIN wt15.ephec-ti.be. (ne pas oublié le . a la fin, tres important)
 le serveur SOA dans notre cas ici sera server-dns (qui sera suivi du nom de domaine),  
On va ensuite s'attaquer au Ressource-Record, toujours commencer par la déclaration du NS (=> @ IN NS server-dns.wt15.ephec-ti.be) pour ensuite lui attacher un glue record (=> server-dns IN  A 51.255.42.240 )
Après on s'attaquera aux machines héritant du nom de domaine, www B2B et intra étant des serveurs web, on va d'abord rediriger les requêtes vers le reverse proxy étant sur le même serveur que le DNS d'ou l'utilisation d'un CNAME (www     IN CNAME server-dns équivaudra à www IN  A 51.255.42.240)
Et pour finir on déclarera le mail, on commence par faire un Ressource-Record de type A pour déterminer l'IP du mail pour ensuite mettre un RR de type MX pour le définir comme étant un mail.
 
$ORIGIN wt15.ephec-ti.be.
@      IN     SOA   server-dns.wt15.ephec-ti.be. aymericb27.hotmail.com. (
            2016030915
            21600
            3600
            604800
            3600 )
@     IN     NS    server-dns.wt15.ephec-ti.be.
server-dns IN  A     51.255.42.240
www     IN     CNAME  server-dns
b2b     IN     CNAME  server-dns
intra   IN     CNAME  server-dns
mail.wt15.ephec-ti.be.     IN   A   51.255.42.254
wt15.ephec-ti.be.     IN   MX  10 mail.wt15.ephec-ti.be.

#Reverse-Proxy
