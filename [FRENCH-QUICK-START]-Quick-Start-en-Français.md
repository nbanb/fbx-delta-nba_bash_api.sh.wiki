# Configuration et utilisation de la library BASH fbx-delta-nba_bash_api.sh


## CAS GÉNÉRAL :




--------------------------------------------
### 1) installation des prérequis.
Sous Debian:
```bash
$ sudo apt install  curl openssl coreutils files jq tigervnc-viewer screen dtach
$ sudo curl -L https://github.com/vi/websocat/releases/download/v1.13.0/websocat.$(uname -m)-unknown-linux-musl -o /usr/local/bin/websocat
$ sudo chmod +x /usr/local/bin/websocat
```


--------------------------------------------
### 2) téléchargement du fichier fbx-delta-nba_bash_api.sh
```bash
$ mkdir ~/freebox-api 
$ cd ~/freebox-api
$ curl -L https://raw.githubusercontent.com/nbanb/fbx-delta-nba_bash_api.sh/refs/heads/nbanb-freebox-api/fbx-delta-nba_bash_api.sh -o fbx-delta-nba_bash_api.sh
```


--------------------------------------------
### 3) paramétrage de la library :

#### a) modifiez la valeur _APP_PASSWORD=""
```bash
$ cd ~/freebox-api
$ sed -i 's/^_APP_PASSWORD=""/_APP_PASSWORD="MySTRONGpassword"/' ./fbx-delta-nba_bash_api.sh 
```

---
#### 3.b) utilisez vous un nom de domaine que vous avez configuré dans FreeboxOS ? 

##### 3.b1) si non, plus rien à faire au point 3, passez au point 4)

---

##### 3.b2) si oui, 2 cas:

##### 3.b2.1) vous avez configuré un nom de domaine privé (sans avoir acheté le nom de domaine) dans votre freebox et vous avez associé un certificat TLS signé par une authorité de certification (CA) privée:

###### 3.b2.1.1) renseignez la valeur du nom de domaine privé dans la variable FREEBOX_LAN_URL 

Exemple avec mon domaine privé `fbx.lan` sur lequel ma freebox à pour adresse `fbx.fbx.lan` (ce qui signifie que j'ai précédemment configuré ce domaine et l'IP de la freebox sur ce domaine sur un serveur DNS du réseau)
 
Je remplace
```bash
FREEBOX_LAN_URL=""
```
par
```bash
FREEBOX_LAN_URL="https://fbx.fbx.lan"
```
Ou directement:
```bash
$ cd ~/freebox-api 
$ sed -i 's|^FREEBOX_LAN_URL=""|FREEBOX_LAN_URL="https://fbx.fbx.lan"|' ./fbx-delta-nba_bash_api.sh
```

###### 3.b2.1.2) renseignez le chemin vers le fichier contenant la chaîne de certification du certificat TLS associé au nom de domaine privé que vous avez configurés dans FreeboxOS dans la variable FREEBOX_LAN_CACERT:

Lors de la configuration du nom de domaine privé dans FreeboxOS on vous demande d'installer le certificat TLS associé au domaine. Le formulaire à remplir contient 3 parties: 
- clé publique
- clé privée
- **certificat intermédiaire** = chaîne de certification

Pour chacun des champ du formulaire d'ajout de certificat dans FreeboxOS vous copiez collé dans FreeboxOS le contenu de 3 fichiers distincts: 
- le fichier appelé certificat (clé publique) dans le champ clé publique, 
- le fichier appelé privatekey (clé privée) dans le champ clé privée
- le fichier appelé certificat intermédiaire (chaîne de certification) dans le champ certificat intermédiaire


Vous devez renseigner dans la variable FREEBOX_LAN_CACERT **le chemin vers le fichier contenant la chaine de certification du certificat que vous avez déployé dans FreeboxOS**

Chez moi j'ai stocké ce fichier ici: 
```bash
/usr/share/ca-certificates/nba/14rv-rootCA-2024-4096.pem
```

Je remplace donc dans la library:
```bash
FREEBOX_LAN_CACERT=""
```
par
```bash
FREEBOX_LAN_CACERT="/usr/share/ca-certificates/nba/14rv-rootCA-2024-4096.pem"
```

Ou directement:
```bash
$ cd ~/freebox-api 
$ sed -i 's|^FREEBOX_LAN_CACERT=""|FREEBOX_LAN_CACERT="/usr/share/ca-certificates/nba/14rv-rootCA-2024-4096.pem"|' ./fbx-delta-nba_bash_api.sh
```

----

###### 3.b2.2) vous avez configuré un nom de domaine public (que vous avez acheté) dans votre freebox et vous avez associé un certificat TLS signé par une authorité de certification (CA) publique:

###### 3.b2.2.1) renseignez la valeur du nom de domaine public dans la variable FREEBOX_WAN_URL 
Par exemple chez moi: `fbx.my-public-domain.net`

Ma freebox écoute donc **sur cette URL mais sur le port `4011` qui n'est pas le port HTTPS par défaut (443)**

Je remplace donc la valeur
```bash
FREEBOX_WAN_URL=""
```
par
```bash 
FREEBOX_WAN_URL="https://fbx.my-public-domain.net:4011"
```
Ou directement:
```bash
$ cd ~/freebox-api 
$ sed -i 's|^FREEBOX_WAN_URL=""|FREEBOX_WAN_URL="https://fbx.my-public-domain.net:4011"|' ./fbx-delta-nba_bash_api.sh
```


###### 3.b2.2.2) renseignez le chemin vers le fichier contenant la chaîne de certification du certificat TLS associé au nom de domaine public que vous avez configurés dans FreeboxOS dans la variable FREEBOX_WAN_CACERT:
Généralement pour un domaine public on utilise une authorité de certification publique (souvent payante) qui signe le certificat TLS.
Lorsque cette authorité ce certification publique (CA) délivre le certificat elle vous transmet les 3 fichiers:
 
- le fichier appelé certificat (clé publique) à copier dans le champ clé publique, 
- le fichier appelé privatekey (clé privée) à copier dans le champ clé privée
- le fichier appelé certificat intermédiaire (chaîne de certification) à copier dans le champ certificat intermédiaire de FreeboxOS 


Vous devez renseigner dans la variable FREEBOX_WAN_CACERT **le chemin vers le fichier contenant la chaine de certification (certificat intermédiaire) du certificat que vous avez déployé dans FreeboxOS pour ce nom de domaine public**

Chez moi le certificat est un certificat public DONC cette chaîne de certification existe déjà dans le magasin de certificat de la machine.
Je passe donc le chemin vers le fichier du magasin de certificat contenant la chaîne de certification **soit pour un certificat LentsEncrypt :**
```
/usr/share/ca-certificates/mozilla/ISRG_Root_X1.crt
```

#### NB: si vous faites signer le certificat chez une CA publique gratuite ou payante, ils vous fournissent le fichier de chaîne de certification à renseigner dans la variable FREEBOX_WAN_CACERT 


Je remplace donc dans la library:
```bash
FREEBOX_WAN_CACERT=""
```
par
```bash
FREEBOX_WAN_CACERT="/usr/share/ca-certificates/mozilla/ISRG_Root_X1.crt"
```

Ou directement:
```bash
$ cd ~/freebox-api 
$ sed -i 's|^FREEBOX_WAN_CACERT=""|FREEBOX_WAN_CACERT="/usr/share/ca-certificates/mozilla/ISRG_Root_X1.crt"|' ./fbx-delta-nba_bash_api.sh
```

----


#### Tout est documenté et détaillé en image ici: 

###### Get a public URL

https://github.com/nbanb/fbx-delta-nba_bash_api.sh?tab=readme-ov-file#RAXXURL

###### Get a TLS certificate	

https://github.com/nbanb/fbx-delta-nba_bash_api.sh?tab=readme-ov-file#TLSCERT

###### Configure remote access to your box

https://github.com/nbanb/fbx-delta-nba_bash_api.sh?tab=readme-ov-file#RAXX

###### Configure public URL and TLS certificate on your box

https://github.com/nbanb/fbx-delta-nba_bash_api.sh?tab=readme-ov-file#CFGURLTLS

###### Ask ISP for a 'full-stack' IPv4 address	FULL-STACK IPV4

https://github.com/nbanb/fbx-delta-nba_bash_api.sh?tab=readme-ov-file#FULLSTK

----

#### NB : Si vous utilisez comme nom de domaine pour l'accès public le nom de domaine de base type `******.fbxos.fr`, renseignez les valeurs de  FREEBOX_WAN_URL et FREEBOX_WAN_CACERT comme suit (n'oubliez pas de rajouter `:port` dans l'URL, par ex: `:4011`):

```bash
FREEBOX_WAN_URL="******.fbxos.fr:4011"
FREEBOX_WAN_CACERT=""
```

##### On laisse FREEBOX_WAN_CACERT vide car le WAN CACERT est déjà hardcoded dans la library comme pour l'utilisation des URL: 
- mafreebox.freebox.fr 
- myiliadbox.iliadbox.it 


--------------------------------------------

### 4) créer une application et l'utiliser: 
###### Ici un copié collé des commandes fonctionne

Après je vous recommande de changer les valeurs pour identifier vos différentes applications :
Par exemple remplacer `MyWonderfull.app` par un nom plus parlant pour vous, idem pour la version `1.0.0` ou encore  `GNU Linux` (on peut mettre ce que l'on veut)


```bash
$ cd ~/freebox-api 
$ source ./fbx-delta-nba_bash_api.sh
$ authorize_application  'MyWonderfull.app'  'My Wonderfull App'  '1.0.0'  'GNU Linux'
Please grant/deny access to the application on the Freebox LCD...
Authorization granted

APP_ID="MyWonderfull.app"
APP_TOKEN="4uZTLMMwSyiPB42tSCWLpSSZbXIYi+d+F32tVMx2j1p8oSUUk4Awr/OMZne4RRlY"
```

###### Tout est détaillé en image ici: 

https://github.com/nbanb/fbx-delta-nba_bash_api.sh?tab=readme-ov-file#login-functions

###### Pour donner des droits à l'application, aussi la doc en image:

https://github.com/nbanb/fbx-delta-nba_bash_api.sh?tab=readme-ov-file#GRANTAXX


--------------------------------------------

### 5) créer un fichier de connexion: 

Créez le fichier "logintomybox" à sourcer (bien sure remplacez les valeurs de: MY_APP_ID et MY_APP_TOKEN par les valeurs obtenues par la fonction authorize_application

###### faire un copié collé des commandes (sans le $ au début des 2 premières lignes)

```bash
$ cd ~/freebox-api
$ cat <<EOF>logintomyfreebox
#!/bin/bash

MY_APP_ID="MyWonderfull.app"
MY_APP_TOKEN="4uZTLMMwSyiPB42tSCWLpSSZbXIYi+d+F32tVMx2j1p8oSUUk4Awr/OMZne4RRlY"

# source the fbx-delta-nba_bash_api.sh
source ./fbx-delta-nba_bash_api.sh

# login
login_freebox "\$MY_APP_ID" "\$MY_APP_TOKEN"
EOF
```


--------------------------------------------

### 6) utilisez le fichier de connexion: 

On source le fichier de connexion
```bash
$ . logintomyfreebox
```

Ça y est, vous êtes connectés à l'API => vous pouvez utiliser les fonctions comme des commandes dans le terminal

###### exemple:

```bash
$ list_fbx_access 
---------------------------------
  ACCESS PRIVILEGE: fbxvm
---------------------------------
|control parental:     false    |
|control downloader:   true     |
|control explorer:     true     |
|control tv:           false    |
|control wdo:          false    |
|control player:       false    |
|control profile:      false    |
|control camera:       false    |
|control settings:     false    |
|control calls:        true     |
|control home:         false    |
|control pvr:          false    |
|control vm:           true     |
|control contacts:     true     |
---------------------------------

$ domain_list
			DOMAIN ID, TYPE, OWNER, CERTIFICAT DAYS LEFT 
--------------------------------------------------------------------------------------------------------------
DOMAIN-0:	owner: user	type: custom	rsa: none 	ecdsa: 1007	domain id : fbx.my-public-domain.net 
DOMAIN-1:	owner: user	type: custom	rsa: none 	ecdsa: 963	id default: fbx.fbx.lan 
DOMAIN-2:	owner: user	type: custom	rsa: 1007 	ecdsa: none	domain id : 14rv-fbx.fbx.lan 
DOMAIN-3:	owner: freebox	type: auto	        rsa: 42 	ecdsa: 42	        domain id : *****.fbxos.fr 

$ storage_list 
------------------------------------------------------------------------------------------------------------------------------
		DISK ID, TYPE, TABLE, STATE, SIZE (GB), SERIAL, MODEL, ONLINE / OFFLINE
------------------------------------------------------------------------------------------------------------------------------
DISK-0 id: 1000  type: usb	table: msdos	 	size: 1000 G  	serial: UNKNOWN SERIAL  model: UNKNOWN MODEL 
DISK-1 id: 2000  type: sata	table: raid	 	size: 8000 G  	serial: S5SSNF0T203885P model: Samsung SSD 870 QVO 8TB
DISK-2 id: 3000  type: sata	table: raid	 	size: 8000 G  	serial: S5SSNF0T203815L model: Samsung SSD 870 QVO 8TB
DISK-3 id: 4000  type: sata	table: raid	 	size: 8000 G  	serial: S5SSNF0T203878Y model: Samsung SSD 870 QVO 8TB
DISK-4 id: 5000  type: sata	table: raid	 	size: 8000 G  	serial: S5SSNF0T203864V model: Samsung SSD 870 QVO 8TB
DISK-5 id: 6000  type: raid	table: superfloppy 	size: 24000 G  	serial: UNKNOWN SERIAL  model: UNKNOWN MODEL 

$ ...
```


## FIN DU CAS GÉNÉRAL 

<br />
<br />
<br />

----------------------
----------------------




## CAS MAFREEBOX.FFEEBOX.FR

----------------------

### UTILISATION DU DOMAINE PRIVÉ mafreebox.freebox.fr SUR LE RÉSEAU LOCAL :


#### Pour ceux qui utilisent le nom de domaine mafreebox.freebox.fr, les étapes d'installations et de configurations se résument à: 


### 1) installation des prérequis.
Sous Debian:
```bash
$ sudo apt install  curl openssl coreutils files jq tigervnc-viewer screen dtach
$ sudo curl -L https://github.com/vi/websocat/releases/download/v1.13.0/websocat.$(uname -m)-unknown-linux-musl -o /usr/local/bin/websocat
$ sudo chmod +x /usr/local/bin/websocat
```


--------------------------------------------
### 2) téléchargement du fichier fbx-delta-nba_bash_api.sh
```bash
$ mkdir ~/freebox-api 
$ cd ~/freebox-api
$ curl -L https://raw.githubusercontent.com/nbanb/fbx-delta-nba_bash_api.sh/refs/heads/nbanb-freebox-api/fbx-delta-nba_bash_api.sh -o fbx-delta-nba_bash_api.sh
```


--------------------------------------------
### 3) paramétrage de la library :
modifiez la valeur `_APP_PASSWORD=""`
```bash
$ cd ~/freebox-api
$ sed -i 's/^_APP_PASSWORD=""/_APP_PASSWORD="MySTRONGpassword"/' ./fbx-delta-nba_bash_api.sh 
```


--------------------------------------------
### 4) créer une application et l'utiliser: 

###### Ici je recommande de changer les valeurs pour identifier vos différentes applications, par exemple remplacer `MyWonderfull.app` par un nom plus parlant, idem pour la version `1.0.0` ou encore  `GNU Linux` (on peut mettre ce que l'on veut)


```bash
$ cd ~/freebox-api 
$ source ./fbx-delta-nba_bash_api.sh
$ authorize_application  'MyWonderfull.app'  'My Wonderfull App'  '1.0.0'  'GNU Linux'
Please grant/deny access to the application on the Freebox LCD...
Authorization granted

APP_ID="MyWonderfull.app"
APP_TOKEN="4uZTLMXXXYYPB42tSCWLpSSZbXIYi+d+F32tVMx2j1p8oSUUk4Awr/OMZne4RRlY"
```

###### Voir détail en image: 

https://github.com/nbanb/fbx-delta-nba_bash_api.sh?tab=readme-ov-file#login-functions

###### Pour donner des droits à l'application, aussi la doc en image:

https://github.com/nbanb/fbx-delta-nba_bash_api.sh?tab=readme-ov-file#GRANTAXX


--------------------------------------------
### 5) créer un fichier de connexion: 

Créez le fichier "logintomybox" à sourcer (bien sure remplacez les valeurs de: MY_APP_ID et MY_APP_TOKEN par les valeurs obtenues par la fonction authorize_application

###### faire un copié collé des commandes (sans le $ au début des 2 premières lignes)
```bash
$ cd ~/freebox-api 
$ cat <<EOF>logintomyfreebox
#!/bin/bash

MY_APP_ID="MyWonderfull.app"
MY_APP_TOKEN="4uZTLMXXXYYPB42tSCWLpSSZbXIYi+d+F32tVMx2j1p8oSUUk4Awr/OMZne4RRlY"

# source the fbx-delta-nba_bash_api.sh
source ./fbx-delta-nba_bash_api.sh

# login
login_freebox "\$MY_APP_ID" "\$MY_APP_TOKEN"
EOF
```


--------------------------------------------
### 6) utilisez le fichier de connexion: 

On source le fichier de connexion
```bash
$ . logintomyfreebox
```

Ça y est, vous êtes connectés à l'API => vous pouvez utiliser les fonctions comme des commandes dans le terminal
###### exemple:
```bash
$ list_fbx_access 
---------------------------------
  ACCESS PRIVILEGE: fbxvm
---------------------------------
|control parental:     false    |
|control downloader:   true     |
|control explorer:     true     |
|control tv:           false    |
|control wdo:          false    |
|control player:       false    |
|control profile:      false    |
|control camera:       false    |
|control settings:     false    |
|control calls:        true     |
|control home:         false    |
|control pvr:          false    |
|control vm:           true     |
|control contacts:     true     |
---------------------------------
```


## FIN DU CAS MAFREEBOX.FFEEBOX.FR

<br />
<br />
<br />

---------------------------------



## RÉSUMÉ DES CONFIGURATIONS DE LA LIBRARY EN FONCTION DES DIFFÉRENTS CAS:



### A) Pour ceux qui utilisent le nom de domaine privé mafreebox.freebox.fr sur leur réseau local:


Réaliser les étapes du  **CAS MAFREEBOX.FFEEBOX.FR** de 1) à 6)

- 1 seul paramètre à configurer au point 3 (vérifier que ITALY=no): 
```bash
ITALY=no
_APP_PASSWORD="MySTRONGpassword"
```

##### Remarque: 
Ici on peut omettre les valeurs de FREEBOX_LAN_URL="" et FREEBOX_LAN_CACERT="" car l'URL mafreebox.freebox.fr et le root certificate de l'authorité de certification Freebox sont déjà présent codé en dure dans la library


--------------------------------------------
### B) Pour ceux qui utilisent un nom de domaine privé custom (ex: fbx.fbx.lan) sur leur réseau local:


Réaliser les étapes du **CAS GÉNÉRAL** précédent de 1) à 6)

- 3 paramètres à configurer au point 3 (vérifier que ITALY=no): 
```bash
ITALY=no
_APP_PASSWORD="MySTRONGpassword"
FREEBOX_LAN_URL="https://fbx.fbx.lan"
FREEBOX_LAN_CACERT="/path/to/privateCA/root/CA/certificate"
```

##### Remarque: 
Si vous avez installé dans le magasin de certificat de la machine le root certificate de l'authorité de certification qui à signé le certificat que vous avez installé dans FreeboxOS, alors on peut omettre la valeur de FREEBOX_LAN_CACERT


--------------------------------------------
### C) Pour ceux qui utilisent un nom de domaine public fourni par Free du type ghk7vxj.fbxos.fr pour accès à la freebox depuis internet:


Réaliser les étapes du **CAS GÉNÉRAL** précédent de 1) à 6)

- 2 paramètres à configurer au point 3 (vérifier que ITALY=no et que FREEBOX_WAN_CACERT="" ** + rajoutez le port d'écoute de la freebox dans l'URL (par ex: ':4011')**): 
```bash
ITALY=no
_APP_PASSWORD="MySTRONGpassword"
FREEBOX_WAN_URL="https://ghk7vxj.fbxos.fr:4011"
FREEBOX_WAN_CACERT=""
```

##### Remarque: 
Ici on peut omettre la valeur de FREEBOX_WAN_CACERT car le root certificate de l'authorité de certification FreeboxOS est déjà présent codé en dure dans la library


--------------------------------------------
### D) Pour ceux qui utilisent un nom de domaine public acheté du type my-public-domain.net pour accès à la freebox depuis internet:


Réaliser les étapes du **CAS GÉNÉRAL** précédent de 1) à 6)

- 3 paramètres à configurer au point 3 (vérifier que ITALY=no  ** + rajoutez le port d'écoute de la freebox dans l'URL (par ex: ':4011')**): 
```bash
ITALY=no
_APP_PASSWORD="MySTRONGpassword"
FREEBOX_WAN_URL="https://my-public-domain.net:4011"
FREEBOX_WAN_CACERT="/path/to/publicCA/root/CA/certificate"
```

##### Remarque: 
Si vous avez installé dans le magasin de certificat de la machine le root certificate de l'authorité de certification qui à signé le certificat que vous avez installé dans FreeboxOS, alors on peut omettre la valeur de FREEBOX_WAN_CACERT


--------------------------------------------
### E) Pour ceux qui utilisent un nom de domaine public acheté du type my-public-domain.net pour accès à la freebox depuis internet avec un certificat PAYANT dont l'authorité de certification (CA) est déjà installée dans le magasin de certificat de la machine (par ex Mozilla / NSS database ou un paquet comme ca-certificates) :


Réaliser les étapes du **CAS GÉNÉRAL** précédent de 1) à 6)

- 2 paramètres à configurer au point 3 (vérifier que ITALY=no et que FREEBOX_WAN_CACERT=""  ** + rajoutez le port d'écoute de la freebox dans l'URL (par ex: ':4011')**): 
```bash
ITALY=no
_APP_PASSWORD="MySTRONGpassword"
FREEBOX_WAN_URL="https://my-public-domain.net:4011"
FREEBOX_WAN_CACERT=""
```

##### Remarque: 
Ici on peut omettre la valeur de FREEBOX_WAN_CACERT car le root certificate de l'authorité de certification est déjà présent dans le magasin de certificat de la machine


<br />

## FIN DU RÉSUMÉ DES CONFIGURATIONS DE LA LIBRARY EN FONCTION DES DIFFÉRENTS CAS

<br />
<br />
<br />

-------------------------

## ANNEXE:
#### La partie configurable de la library est bien commentée, (en anglais) :

```bash
###########################################################################################
## 
##  Library USER configuration - URL - Certificate Authority - Country - External Tools
## 
###########################################################################################


#---------------------------- USER CONFIGURABLE OPTIONS ----------------------------#


# Uncomment next line to check required external tools:
# source $BASH_SOURCE && for tool in curl openssl websocat vncviewer; do check_tool $tool; done 

# Support of Italian ILIADBOX
# Set value to "yes" if you are in Italy and you want to use this library with your ILIADBOX
# If you set ITALY="yes", you must fullfill ILIADBOX_*_URL and ILIADBOX_*_CACERT variables
#ITALY="yes"
ITALY="no"

# Support of auto relogin (necessary for long monitoring tasks)
# here you need to put a strong password used to protect your "app-token" in the session
# As an example here is the password I'm using to protect my token in the session
_APP_PASSWORD="NM==wWow9M+xtrCJMZ5kTRv"

# Freebox local URL (optional, used if set and if $FREEBOX_WAN_URL not set)
# This option require you add a local domain name and a private certificate
# in your freebox / iliadbox in FreeboxOS> parameters > domain names
# NB: This option MUST be null: "" or commented if you do not use it
# NB: Working the same way for ILIADBOX_LAN_URL
# As an example to access my box API from my internal LAN domain I set :
FREEBOX_LAN_URL="https://fbx.fbx.lan"
#FREEBOX_LAN_URL=""
ILIADBOX_LAN_URL=""

# Freebox WAN URL (optional, will be used if set)
# This option require you add a local domain name and a private certificate 
# in your freebox / iliadbox in FreeboxOS> parameters > domain names
# NB: This option MUST be null: "" or commented if you do not use it 
# NB: Working the same way for ILIADBOX_WAN_URL
# As an example to access my box API from WAN I set :
FREEBOX_WAN_URL="https://fbx.my-public-domain.net:4011"
#FREEBOX_WAN_URL=""
ILIADBOX_WAN_URL=""


# API SECURE ACCESS: PKI SUPPORT & ROOT CA CERTIFICATE 
# This PKI support let us add support for different private CA like Freebox Private CA 
# and let us create a Certificate CA Bundle with all declared private rootCA
# and public CA certificate chain or to fallback to insecure TLS mode (curl -k) 

# WARNING : curl 8 TLS backends (OpenSSL or GNUTLS)
# curl8 + GNUTLS backend read the bundle of CA certificate by the end where
# OPENSSL backend read the bundle of certificate by the starting of CA cert file

# WARNING : PKI limitation:
# You must not use 2 DIFFERENTS CA certificate (LAN + WAN) but with the same CN:
# in state, it will work with curl8 + openssl backend (the CA certificate
# of the target URL is positioned first in the cacert bundle) but as curl8 + gnutls
# read the cacert bundle by the end, in this case you need to change the order of the LAN 
# and WAN CA certificate in the bundle (dirty but simple: switch LAN and WAN CA certificate 
# files in the followiing configuration)

# Local & private CA certificate used for local domain defined in $FREEBOX_LAN_URL:
# NB: Only need this option if your local domain use a certificate from a pivate CA
# NB: Working the same way for ILIADBOX_LAN_CACERT
# Here my $FREEBOX_LAN_URL certificate had been signed by my private RSA4096 CA, so  
# for example to access my box API from my LAN domain using my LAN private PKI I set:
FREEBOX_LAN_CACERT="/usr/share/ca-certificates/user/my-private-domain-rootCA.pem"
#FREEBOX_LAN_CACERT=""
ILIADBOX_LAN_CACERT=""

# Public or private CA certificate used for public domain defined in $FREEBOX_WAN_URL:
# NB: Needed when using a public domain certificate from a pivate CA or with a "CA chain"
# NB: Working the same way for ILIADBOX_LAN_CACERT
# Here my $FREEBOX_WAN_URL certificate had been signed by my private RSA8192 CA, so
# for example to access my box API from my WAN domain and my WAN private PKI I set:
FREEBOX_WAN_CACERT="/usr/share/ca-certificates/user/my-public-domain-rootCA.pem"
#FREEBOX_WAN_CACERT=""
ILIADBOX_WAN_CACERT=""

# Config file:
# You can provide a configuration file overriding 4 configured values of this library 
# NB: FREEBOX_URL will override FREEBOX_LAN_URL and FREEBOX_WAN_URL 
# NB: FREEBOX_CACERT will override FREEBOX_LAN_CACERT and FREEBOX_WAN_CACERT
# NB: FREEBOX_URL should be used with FREEBOX_CACERT
# NB: config file must only contains values you want to override
##------ overridable values ------#
# _ITALY=               # value: yes (iliadbox) or no (freebox)
# _PASSWORD=            # value: define a strong password
# _FREEBOX_URL=         # value: define an alternative URL to use
# _FREEBOX_CACERT=      # value: define an alternative CA certificate file to use
##------ overridable values ------#

#_CONFIG_FILE=./nbacfg
_CONFIG_FILE=



#-------------------------END OF USER CONFIGURABLE OPTIONS -------------------------#
```