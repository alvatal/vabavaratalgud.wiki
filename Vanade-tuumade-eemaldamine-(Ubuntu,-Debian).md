**NB! Seda teha siis kui juba töötatakse uusima tuuma pealt!** | [Allikas](https://ubuntugenius.wordpress.com/2011/01/08/ubuntu-cleanup-how-to-remove-all-unused-linux-kernel-headers-images-and-modules/)  

Vaatame olemasolevaid tuumi: `ls -l /boot`  
Vaatame, millise tuuma pealt töötame: `uname -r`  
Kui ei tööta uusima tuuma pealt siis käivita: `sudo update-grub && sudo reboot`  

Eemaldame vanad tuumad:  
`dpkg -l 'linux-*' | sed '/^ii/!d;/'"$(uname -r | sed "s/\(.*\)-\([^0-9]\+\)/\1/")"'/d;s/^[^ ]* [^ ]* \([^ ]*\).*/\1/;/[0-9]/!d' | xargs sudo apt-get -y purge`

Siin võib tekitada ka näiteks skriptid ja öelda kasutajale, et kui selle käivitab siis eemaldatakse vanad tuumad ehk siis tehakse ruumi juurde. Ehk siis esmalt käivitab skripti, mis tagab selle, et uusima kerneli pealt töötatakse ja teisena käivitab skripti, mis eemaldab vanad tuumad.   

**~/.skriptid/veendu-uue-kerneli-kasutuses.sh**  
`#!/bin/sh`  
`sudo update-grub && sudo reboot`  

**~/.skriptid/eemalda-vanad-kernelid.sh**  
`#!/bin/sh`  
`dpkg -l 'linux-*' | sed '/^ii/!d;/'"$(uname -r | sed "s/\(.*\)-\([^0-9]\+\)/\1/")"'/d;s/^[^ ]* [^ ]* \([^ ]*\).*/\1/;/[0-9]/!d' | xargs sudo apt-get -y purge`

Siis võib luua kausta _~/.local/share/applications/_ järgmised tekstifailid:  

**1samm.desktop**  
`[Desktop Entry]`  
`Encoding=UTF-8`  
`Name=1.samm (vaba ruum)`  
`Categories=Utility;`  
`Exec=x-terminal-emulator -T "1.samm (vaba ruum)" -e sh ~/.skriptid/veendu-uue-kerneli-kasutuses.sh`  
`Icon=engrampa`  
`StartupNotify=false`  
`Terminal=false`  
`Type=Application`  
`Comment=1.samm vaba ruumi tekitamisel veendumaks, et töötatakse uusima tuuma pealt`  

**2samm.desktop**  
`[Desktop Entry]`  
`Encoding=UTF-8`  
`Name=2.samm (vaba ruum)`  
`Categories=Utility;`  
`Exec=x-terminal-emulator -T "2.samm (vaba ruum)" -e sh ~/.skriptid/eemalda-vanad-kernelid.sh`  
`Icon=browse-webcam-effects`  
`StartupNotify=false`  
`Terminal=false`  
`Type=Application`  
`Comment=2.samm vaba ruumi tekitamisel veendumaks, et töötatakse uusima tuuma pealt`  

Mõni töölauakeskkond soovib, et peale -e tuleks see käsk kas siis ülakomade või jutumärkide vahel.