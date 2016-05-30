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


##users.conf


[general]
hasvoicemail = yes
hassip = yes
hasiax = yes
callwaiting = yes
threewaycalling = yes
callwaitingcallerid = yes
transfer = yes
canpark = yes
cancallforward = yes
callreturn = yes
callgroup = 1
pickupgroup = 1
nat = yes

[template](!)
type=friend
host=dynamic
dtmfmode=rfc2833
disallow=all
allow=ulaw
context = work

[6001](template)
fullname = *****
username = *****
secret=****

[6002](template)
fullname = *****
username = *****
secret=****

[6003](template)
fullname = *****
username = *****
secret=****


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