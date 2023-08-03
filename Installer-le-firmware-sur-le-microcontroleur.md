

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

Lors du premier démarrage de votre microcontrôleur, le wifi n'est pas configuré. Il propose donc un hotspot wifi nommé `Cache_Calibration`. Vous pouvez donc vous connecter au wifi nommé `Cache_Calibration` et ensuite aller sur un navigateur à l'adresse : http://192.168.4.1/.
Configurer alors votre réseaux wifi habituel afin que le microcontrôleur se connecter sur ce réseaux wifi. Une fois configuré, le microcontrôleur redémarre automatiquement et se connecte à votre réseaux wifi. Vous devez alors re-connecter votre ordinateur/smartphone à votre réseaux wifi.


