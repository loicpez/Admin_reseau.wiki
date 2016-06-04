**Projet d'administration réseau, première mission:**
* Serveur DNS
* Serveur web statique
* Serveur web dynamique

![architecture](http://img15.hostingpics.net/pics/256402domaineWT15schmas1.png)


# VOIP

#### doc ubuntu

https://doc.ubuntu-fr.org/asterisk

#### commande run

docker run --name deb_asterisk3 -p 5060:5060/tcp -p 5060:5060/udp -tdi asterisk/last


#### users.conf 
Fichier comprenant l'ensemble des utilisateurs 
Le template permettra de déterminer tout les options communes entre les utilisateurs, le contexte sera repris dans le fichier extensions.conf qu'on parlera par la suite, le chiffre (pas nécesseraiment un nombre mais c'est conseillé) entre crochet sera le numéro de l'utilsateur en question.
    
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

#### extensions.conf 
C'est le fichier de configuration principal d'asterisk, il détermina que faire lors d'un appel d'un utilisateur. 
Dans l'exemple si dessous,lorsqu'un utilisateur héritant du contexte work va taper le numéro 6xxx (que se soit 6001,6002...) il appellera => Dial() le numéro SIP correspondant => SI/{EXTEN} et si après 20 seconde personne ne décroche , il passera à l'étape 2 ou il tombera sur la boite mail de l'utilisateur en question => VoiceMail(${EXTEN}@work) ayant comme contexte work dans ce cas précis.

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






#SAMBA
Serveur permettant le partage de fichier entre plusieurs entités, permet le partage de fichier entre machines Windows et Linux.
tester si la syntaxte du fichier smb.conf est correct: testparm /etc/samba/smb.conf 

Il faut disposer d'utilisateurs et de groupes existant pour la suite des commandes. dans notre cas il y aura trois utilisateurs employe_test, comptable_test, directeur_test ainsi que deux groupes employe et comptable ou directeur sera dans les deux groupes.

chown root:employe /shared_files/employe = le groupe employe aura tout les droits sur le fichier employe

chmod 755 /shared_files/employe = droit necessaire sur le fichier employe pour écrire/lire

smbpasswd -a comptable = integre l'utilisateur courant comptable comme utilisateur samba.

smbclient //51.255.42.254/comptable -U comptable_test = on se connectera au répertoire comptable via l'user comptable_test

put 'chemin¥nom_fichier' = envoyer un fichier

get 'chemin ¥nom_fichier'= récupérer un fichier






#DNS

#### Doc Ubuntu

Pour notre serveur DNS, nous avons choisi d'utiliser bind9. 
https://doc.ubuntu-fr.org/bind9

####commande docker run

    docker run -tdi --name srv_dns -p 54:54 /udp -p 80:80 /tcp ubuntu

####named.conf.local
Ici, on déterminera sur quel fichier de zone le serveur DNS SOA aura autorité. Dans ce cas-ci, le fichier sera zone.wt15.ephec-ti.be

    zone "wt15.ephec-ti.be" IN {
    type master;
    file "/etc/bind/zone.wt15.ephec-ti.be";
    };

####zone.wt15.ephec-ti.be
Tout d'abord on va déclarer le nom de domaine $ORIGIN wt15.ephec-ti.be. (ne pas oublié le . a la fin, tres important)
le serveur SOA dans notre cas ici sera server-dns (qui sera suivi du nom de domaine),  
On va ensuite s'attaquer au Ressource-Record, toujours commencer par la déclaration du NS (=> @ IN NS server-dns.wt15.ephec-ti.be) pour ensuite lui attacher un glue record (=> server-dns IN  A 51.255.42.240 )
Après on s'attaquera aux machines héritant du nom de domaine, www B2B et intra étant des serveurs web, on va d'abord rediriger les requêtes vers le reverse proxy étant sur le même serveur que le DNS d'ou l'utilisation d'un CNAME (www     IN CNAME server-dns équivaudra à www IN  A 51.255.42.240)
Et pour finir on déclarera le mail, on commence par faire un Ressource-Record de type A pour déterminer l'IP du mail pour ensuite mettre un RR de type MX pour le définir comme étant un mail.
 
![dns](https://github.com/loicpez/Admin_reseau/blob/master/IMG-WIKI/img-wiki-DNS.png)

###commandes de vérification 
    dig -x www.wt15.ephec-ti.be -> doit renvoyer l'adresse ip du résolveur avec comme serveur-dns l'ip de celui qu'on a configuré 
    named-checkconf /etc/bind/named.conf -> vérifie la syntaxe fichier de conf
    named-checkzone wt15.ephec-ti.be /etc/bind/zones.wt15.ephec-ti.be -> vérifie la syntaxe du fichier de zone avec en premier paramètre le nom du domaine et en deuxième l'emplacement du fichier de zone 



#Reverse-Proxy
il aura un rôle de gare de triage, les clients vont lui envoyer des requêtes pour obtenir une page web à partir d'un nom de domaine bien précis, et celui-ci va transmettre les requètes sur l'IP/port correspondant.Attention la syntaxe utilisé ici est réservé pour nginx, un service apache aura une syntaxe différente par exemple.
Il est nécessaire d'indiquer dans le fichier /etc/nginx/nginx.conf le désir de faire de nginx un reverse proxy pour cela il faudra ajouter deux includes dans la section HTTP:
http{
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
} 
la syntaxe des fichiers dans conf.d étant assez lourde, je n'expliquerai pas d'avantage. Passons plutôt aux fichiers se trouvant dans le répertoire sites/enabled (pour ma part j'ai juste modifié le fichier default).
Dans le cas ou le client cherche la page du site b2b.wt15.ephec-ti.be, le reverse proxy va transmettre la requête au serveur ayant l'ip 51.255.40.21 sur le port 8080.L'option Listen 80 déterminera sur quel port le reverse doit écouter.
Dans le cas d'intra.wt15.ephec-ti.be seul le terminal ayant l'ip 193.190.65.65 pourra s'y connecter les autres n'y auront pas accès.
![](https://github.com/loicpez/Admin_reseau/blob/master/IMG-WIKI/img-wiki-reverse.png)






#MAIL

##PEPS

###Installation guide
The deployment of a single PEPS server is made easy with Docker. You should have your server up and running in 30 minutes. PEPS uses technologies that can scale up, but this will require some more work or you can contact our company.

####Docker containers

First install Docker on your server. If you are new to Docker, you can use Docker-ready linux instances at DigitalOcean or similar services. You must have at least 2 Gb RAM for your PEPS instance.

To build the Docker containers and run on a Docker instance, just type:

### Just in case, install make
    apt-get install make
### Clone the repository
    git clone https://github.com/MLstate/PEPS
    cd PEPS

### Configure your domain name
    echo YOUR_DOMAIN_NAME > domain

### Build the containers
    make build
make certificate # or install existing certificates server.key and server.crt
### Run the containers
    make run
To later stop, start and remove containers, you can use:

    make stop
    make start
    make rm

###System Configuration

PEPS runs by default using HTTPS. The only major pre-requisites are that you should have installed server.crt and server.key in the $(PEPS_ETC) directory (by default /etc/peps) which is shared by several containers. If you want to start quickly with a self-signed certificate, type:

make certificate
before running make run.

Note that the same certificates are used for the HTTPS server and the SMTPS services.

##Sources

Info sur PEPS : http://in-peps.tumblr.com/
Github : https://github.com/wallix/PEPS
