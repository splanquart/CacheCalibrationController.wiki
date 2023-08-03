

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
1. selectioner le port com associer au microcontrôleur
1. selectioner le firmware
1. cliquer sur "Flash ESP"

# Configuration
