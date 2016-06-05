**Projet d'administration réseau :**
* Serveur DNS
* Serveur web statique
* Serveur web dynamique
* Serveur VOiP
* Service SAMBA
* Serveur Mail

![](https://github.com/loicpez/Admin_reseau/blob/master/IMG-WIKI/SCHEMA-FINAL.png?raw=true)

# Site WEB
Pour ce qui est de la configuration d'un site web dynamique, il y a 3 services qui ont du être installés : 
- un serveur Nginx pour faire tourner le site.
- un service php afin de permettre à Nginx de communiquer avec la base de donnée.
- un service wordpress installé directement sur le serveur.

Voici le lien d'un github comprenant toute les informations pour la configuration basique d'un serveur dynamique, disposant d'un Dockerfile étant notre futur image et d'un fichier start.sh ou l'on pourra insérer nos propres paramètres de DB (nom de la DB, password, user):

https://github.com/eugeneware/docker-wordpress-nginx

quand tous les bons paramètres ont été insérés, il a fallu le build : 

     docker build -t="webserver1" .

ensuite on a exécuté le run : 

    docker run -p 8080:80 -v /var/www/html:/usr/share/nginx/www --name webserver1 -d webserver1

dans cette commande run, nous montons un volume partagé avec le container et son hôte. Le dossier /var/www/html du vps contiendra alors le fichier index.php qui sera chargé par défaut.
Pour finir il a fallu insérer des données dans la base de donnée via la commande mysql :  

    mysql -u wordpress -h 172.17.0.3 -p wordpress < madb.sql 

-u reprend le nom d'utilisateur, -h l'hote sur lequel on exporte les données (ici l'ip de notre container docker en l'occurence) et -p représente le nom de la base de donnée. A la suite de cette commande il faudra insérer son mot de passe.
Il ne reste plus qu'à insérer dans le répertoire /var/www/html des scripts HTML et PHP pour l'affichage des données.

Ce container n'ayant pas été créé avec  /bin/bash, il faudra utiliser un docker exec afin d'ouvrir une nouvelle invite de commande dans le container en cours d'exécution.

    sudo docker exec -i -t "nom container" /bin/bash

# VOIP

#### doc ubuntu

https://doc.ubuntu-fr.org/asterisk

#### commande run

    docker run --name deb_asterisk3 -p 5060:5060/tcp -p 5060:5060/udp -tdi asterisk/last


#### users.conf 
Fichier comprenant l'ensemble des utilisateurs 
Le template permettra de déterminer toutes les options communes entre les utilisateurs, le contexte sera repris dans le fichier extensions.conf dont on parlera par la suite, le chiffre (pas nécessairement un nombre mais c'est conseillé) entre crochet sera le numéro de l'utilisateur en question.
    
    [template](!)
    type=friend
    dtmfmode=rfc2833
    disallow=all
    allow=ulaw

    [6001](template)
    host= dynamic
    fullname = ouvrier
    username = ouvrier
    secret=secret
    context = work

    [8000](template)
    host=dynamic
    fullname = secretaire
    username = secretaire
    secret=secret
    context = secretary

#### extensions.conf 
C'est le fichier de configuration principal d'asterisk, il déterminera que faire lors d'un appel d'un utilisateur. 
Dans l'exemple ci-dessous,lorsqu'un utilisateur héritant du contexte work va taper le numéro 6xxx (que se soit 6001,6002...) il appellera => Dial() le numéro SIP correspondant => SI/{EXTEN} et si après 20 secondes personne ne décroche , il passera à l'étape 2 ou il tombera sur la boite mail de l'utilisateur en question => VoiceMail(${EXTEN}@work) ayant comme contexte work dans ce cas précis.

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
Serveur permettant le partage de fichiers entre plusieurs entités, permet entre autre le partage de fichiers entre machines Windows et Linux. Voici la commande run pour docker:

    docker run --name cont_samba -tdi -p 139:139/tcp -p 445:445/tcp -p 137:137/udp -p 138:138/tcp ubuntu

Le fichier de config principal sera /etc/samba/smb.conf, en voila un aperçu : 

     [global]
     workgroup = wt15_samba
     server string = srv_samba_wt15
     map to guest = Bad User
     obey pam restrictions = Yes
     invalid users = root
     security = User
     os level = 65
     domain master = no
     local master = yes
     [employe]
     comment = Dossier employé
     path = /shared_files/employe
     guest ok = yes
     valid users = employe_test,directeur_test
     browseable = yes
     read only = yes
     write list = directeur_test
 
La structure de SAMBA se fait via des contextes, il existe un contexte "mère" nommé global énoncant les options de base du serveur (nom du workgroup,utilisateur indésirable...). 
Tous les autres contextes disposeront d'un répertoire partagé déterminé par le path. Ces contextes pourront spécifier quels utilisateurs pourront accéder au dossier de partage, ils disposeront aussi de plusieurs options définissant les droits d'accès des utilisateurs. Dans l'exemple ci-dessus le contexte employe autorisera les utilisateurs employe_test et directeur_test à s'y connecter (valid users), aucun des utilisateurs ne pourra écrire dans le dossier (read only = yes) mise à part directeur_test (write list).  
Maintenant qu'on a nos contextes, il est primordial de disposer d'utilisateurs et de groupe Linux qui pourront être associés à des utilisateurs SAMBA. 
Les groupes devront disposer de droits sur le dossier du contexte qu'on souhaite associer à celui-ci, libre à vous de choisir ce que l'ensemble du groupe pourra faire ou non sur ce dossier. Dans l'exemple ci-dessous le groupe employe aura tous les droits sur le répertoire shared_files/employe.

    chown root:employe /shared_files/employe 

Il faut ensuite déterminer les droits nécessaire sur le fichier employe pour écrire/lire

    chmod 755 /shared_files/employe 

Maintenant que l'on dispose d'une zone de partage, on va pouvoir ajouter des utilisateurs dans Samba (attention dans cette exemple employer_1 est un utilisateur linux associé au groupe employe)

    smbpasswd -a employer_1

Et maintenant on se connecte au serveur SAMBA ayant comme IP 51.255.42.254 sur le répertoire partagée employe via l'utilisateur employer_1, il faudra par après insérer le mot de passe de l'utilisateur.

    smbclient //51.255.42.254/employe -U employe_1

monter un dossier partagée ( /shared_values représente le répertoire ou va etre installé le répertoire distant)

    mount.cifs //51.255.42.254/employe /shared_values -o username=directeur_test


envoyer un fichier sur le serveur de partage 

    put 'chemin¥nom_fichier' 

récupérer un fichier sur le serveur de partage

    get 'chemin ¥nom_fichier'

et tester si la syntaxe du fichier smb.conf est correcte

    testparm /etc/samba/smb.conf 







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
Tout d'abord on va déclarer le nom de domaine $ORIGIN wt15.ephec-ti.be. (ne pas oublier le "." à la fin, il est très important).
Le serveur SOA dans notre cas ici sera server-dns (qui sera suivi du nom de domaine).  
On va ensuite s'attaquer au Ressource-Record, toujours commencer par la déclaration du NS (=> @ IN NS server-dns.wt15.ephec-ti.be) pour ensuite lui attacher un glue record (=> server-dns IN  A 51.255.42.240 )
Après on s'attaquera aux machines héritant du nom de domaine, www B2B et intra étant des serveurs web, on va d'abord rediriger les requêtes vers le reverse proxy étant sur le même VPS que le DNS d'où l'utilisation d'un CNAME (www     IN CNAME server-dns équivaudra à www IN  A 51.255.42.240)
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

###named.conf.options 
Le plus important à retenir est que notre serveur DNS primaire va aussi jouer le rôle de serveur récursif, la commande allow-recursion indique l'ip pour laquelle le serveur accepte de faire la récursion.

    options {
            directory "/var/cache/bind";
            dnssec-validation auto;
            auth-nxdomain no;    # conform to RFC1035
            listen-on-v6 { any; };
            listen-on { any;};
            allow-recursion{51.255.40.21;};
    };

###commandes de vérification 
doit renvoyer l'adresse ip du résolveur avec comme serveur-dns l'ip de celui qu'on a configuré 

    dig -x www.wt15.ephec-ti.be 

vérifie la syntaxe fichier de conf

    named-checkconf /etc/bind/named.conf

vérifie la syntaxe du fichier de zone avec en premier paramètre le nom du domaine et en deuxième l'emplacement du fichier de zone 

    named-checkzone wt15.ephec-ti.be /etc/bind/zones.wt15.ephec-ti.be 



#Reverse-Proxy
Il aura un rôle de gare de triage, les clients vont lui envoyer des requêtes pour obtenir une page web à partir d'un nom de domaine bien précis, et celui-ci va transmettre les requêtes sur l'IP/port correspondant. Attention la syntaxe utilisée ici est réservé pour Nginx, un service apache aura une syntaxe différente par exemple.
Il est nécessaire d'indiquer dans le fichier /etc/nginx/nginx.conf le désir de faire de Nginx un reverse proxy et pour cela il faudra ajouter deux includes dans la section HTTP:
http{
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
} 
La syntaxe des fichiers dans conf.d étant assez lourde, je ne me pencherai pas d'avantage dessus. Passons plutôt aux fichiers se trouvant dans le répertoire sites/enabled (pour ma part j'ai juste modifié le fichier default).
Dans le cas ou le client cherche la page du site b2b.wt15.ephec-ti.be, le Reverse Proxy va transmettre la requête au serveur ayant l'ip 51.255.40.21 sur le port 8080.L'option Listen 80 déterminera sur quel port le Reverse doit écouter.
Dans le cas d'intra.wt15.ephec-ti.be seul le terminal ayant l'ip 193.190.65.65 pourra s'y connecter les autres n'y auront pas accès.

    server {
            listen   80;
            server_name  www.wt15.ephec-ti.be;

            location / {
                    proxy_pass         http://51.255.40.21/;
            }
    }

    server {
            listen   80;
            server_name  b2b.wt15.ephec-ti.be;
            location / {
                proxy_pass         http://51.255.40.21:8080/;
        }
    }
    server {
            listen   80;
            server_name  intra.wt15.ephec-ti.be;
            location / {
                allow 193.190.65.65;
                deny all;
                proxy_pass         http://51.255.42.254/;
            }
    }

###Firewall
Il est vivement conseillé d'ajouter un firewall couplé au VPS, pour ma part je conseille fail2ban pour sa popularité. Si l'on veut juste le service par défaut de fail2ban aucune configuration n'est nécessaire. Cependant quelque services qu'il nous offre mérite le détour, comme celui montré si dessous : 

     [DEFAULT]
     ignoreip = 127.0.0.1 8.8.8.8
     findtime = 3600
     bantime = 86400 

ignoreip détermine les terminaux pour lesquels fail2ban ne doit pas effectuer de contrôle (utile d’insérer sa propre ip lorsqu'on configure un serveur disposant de fail2ban), la valeur de findtime définit la fréquence à laquelle les fichiers de log sont analysés, et le bantime simplement le temps de ban des vilains / poissons rouges. Il est conseillé de toujours avoir un bantime plus grand qu'un findtime pour des raisons de performances.
      
#MAIL

##PEPS
###Fonctionnement
![](https://github.com/loicpez/Admin_reseau/blob/master/IMG-WIKI/tumblr_nrfph5vV9w1uac0qwo1_1280.png)
###Installation guide
The deployment of a single PEPS server is made easy with Docker. You should have your server up and running in 30 minutes. PEPS uses technologies that can scale up, but this will require some more work or you can contact our company.

####Docker containers

First install Docker on your server. If you are new to Docker, you can use Docker-ready linux instances at DigitalOcean or similar services. You must have at least 2 Gb RAM for your PEPS instance.

To build the Docker containers and run on a Docker instance, just type:

#### Just in case, install make
    apt-get install make
#### Clone the repository
    git clone https://github.com/MLstate/PEPS
    cd PEPS

#### Configure your domain name
    echo YOUR_DOMAIN_NAME > domain

#### Build the containers
    make build
    make certificate # or install existing certificates server.key and server.crt
#### Run the containers
    make run
To later stop, start and remove containers, you can use:

    make stop
    make start
    make rm

####System Configuration

PEPS runs by default using HTTPS. The only major pre-requisites are that you should have installed server.crt and server.key in the $(PEPS_ETC) directory (by default /etc/peps) which is shared by several containers. If you want to start quickly with a self-signed certificate, type:

make certificate
before running make run.

Note that the same certificates are used for the HTTPS server and the SMTPS services.

####Sources

Info sur PEPS : http://in-peps.tumblr.com/
Github : https://github.com/wallix/PEPS