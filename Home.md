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