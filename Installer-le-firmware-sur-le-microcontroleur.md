

# Installation du firmware

Pour installer le driver sur un microcontrôleur il faut : 
- un programmateur
- le firmware
- un logiciel pour flasher le microcontrôleur

## Le programmateur
Un programmateur est un circuit qui permet de connecter le microcontrôleur sur un ordinateur (ou un smartphone) souvent via un port USB.
Si vous n'en avez pas, vous pouvez en acheter un pour quelques euros, par exemple un "ESP Link" (https://www.amazon.fr/Jeanoko-Semi-conducteur-Adaptateur-Accessoire-t%C3%A9l%C3%A9chargement/dp/B08TB5QYDF) 

## le firmware
Prendre la derniere release disponible dans https://github.com/splanquart/CacheCalibrationController/releases.
Le firmware est le fichier `firmware.bin`.

## le logiciel pour flasher le microcontroler
Vous pouvez utiliser par exemple : 
- ESPhome Flasher : https://github.com/esphome/esphome-flasher
- la version web : https://web.esphome.io/

[[/images/esphome-02.png]]

Par exemple pour la release v0.4.0 : https://github.com/splanquart/CacheCalibrationController/releases/download/v0.4.0/firmware.bin

## Comment télécharger le firmware

La procédure est relativement simple.
1. insérer le microcontrôleur sur le programmateur
1. enfoncer le bouton reset du microcontrôleur et rester appuyer
1. connecter le microcontrôleur à l'ordinateur
1. ouvrir le logiciel type ESPHOME Flasher
1. sélectionner le port com associer au microcontrôleur
1. sélectionner le firmware
1. cliquer sur "Flash ESP"

# Configuration

## Configuration Wifi

Lors du premier démarrage de votre microcontrôleur, le wifi n'est pas configuré. Il propose donc un hotspot wifi nommé `Cache_Calibration`. Vous pouvez donc vous connecter au wifi nommé `Cache_Calibration` et ensuite aller sur un navigateur à l'adresse : http://192.168.4.1/.
Configurer alors votre réseaux wifi habituel afin que le microcontrôleur se connecter sur ce réseaux wifi. Une fois configuré, le microcontrôleur redémarre automatiquement et se connecte à votre réseaux wifi. Vous devez alors re-connecter votre ordinateur/smartphone à votre réseaux wifi.
Votre microcontrôleur est alors accessible à l'adresse IP que votre réseaux lui à attribué. Par exemple http://192.168.1.32/ chez moi. Si vous ne savez pas trouver cette adresse, ce n'est pas bien grave, ASCOM la trouvera pour vous dans tous les cas si la configuration s'est bien passer.

Un manière de s'assurer que la configuration Wifi est correct, c'est de constaté que le réseaux `Cache_Calibration` n'est plus disponible. C'est signe que le microcontrôleur est connecter sur votre wifi.

## Connexion à ASCOM

Pour l'utilisation de ce firmware pour le Cache Calibration du projet UVEX, je vous conseil d'installer les deux driver (switch et cache calibration) C'est notamment utile si vous voulez utiliser plus d'une lampe de calibration. Il s'agit d'une limite du protocole ASCOM ne prévois qu'une seule lampe de calibration dans un cover calibrater. Les autres lampe son alors disponible via les switch. 

### Connexion en mode SWITCH (intérupteur en français)

Connection du driver à la plateforme ASCOM
1. Ouvrir l'applicaiton `ASCOM Diagnostics`
1. Lancer `Choose Device` > `Choose and Connect to Device`
1. Dans `Select Device Type`, mettre `Switch`
1. Cliquer sur `Choose`
1. Ensuite dans cliquer sur `Alpaca` > `Enable Discovery`

Après quelques secondes, la discovery est terminé, il y a une liste de `device`.
1. Sélectionner `*KNOWN ALPACA DEVICE Cache Calibration Controler`
1. Cliquer sur `OK`
1. Là est finalement créer un nouveau `device` appeler "Cache Calibration Controlleur" qui devrait déjà être sélectionner.
1. Cliquer sur OK, ce qui ferme la fenêtre.

### Connexion en mode Cache Calibrater

Il s'agit de la même procédure que pour le `Switch` mais en selectionnant `Cache Calibrater` dans `Select Device Type` à l'étape 3.

### Note sur le configuration du firmware

Le firmware mis en téléchargement dans les releases (la v0.4.0 au moment où j'écrit ces lignes) prevoit la configuration matériele suivante : 
- un module avec 4 relais
- le relais 4 contrôle le moteur (via un unique relai). 
- le relais 3 contrôle la lampe de calibration disponible via le device `Cover Calibrater`

_Il y a des moyen de faire évoluer cela en fonction de vos besoins mais il faut avoir quelques compétence en développement et recompiler le firmware à partir des sources avec Arduino IDE._

## Configuration

Il y a une interface de configuration disponible directement depuis votre navigateur : 
- soit en utilisant l'adresse IP de votre contrôleur
- ou en allant dans le configuration du switch ou du cover calibrater
- directement dans l'outils ASCOM Diagnostics