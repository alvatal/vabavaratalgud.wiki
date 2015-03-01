**NB! Seda teha siis kui juba töötatakse uusima tuuma pealt!** | [Allikas](https://ubuntugenius.wordpress.com/2011/01/08/ubuntu-cleanup-how-to-remove-all-unused-linux-kernel-headers-images-and-modules/)  

Vaatame olemasolevaid tuumi: `ls -l /boot`  
Vaatame, millise tuuma pealt töötame: `uname -r`  
Kui ei tööta uusima tuuma pealt siis käivita: `sudo update-grub && sudo reboot`  

Eemaldame vanad tuumad:  
`dpkg -l 'linux-*' | sed '/^ii/!d;/'"$(uname -r | sed "s/\(.*\)-\([^0-9]\+\)/\1/")"'/d;s/^[^ ]* [^ ]* \([^ ]*\).*/\1/;/[0-9]/!d' | xargs sudo apt-get -y purge`