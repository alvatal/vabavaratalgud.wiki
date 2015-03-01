Esmalt luba partnerite varamu:  
`sudo nano /etc/apt/sources.list`  

kui veel ei ole siis eemalda trellid järgmiste ridade eest:  
`deb http://archive.canonical.com/ubuntu trusty partner`  
`deb http://extras.ubuntu.com/ubuntu trusty main`  

Salvesta, sulge ja käivita uuendamine:  
`sudo apt-get update && sudo apt-get -y dist-upgrade && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean && sudo update-grub && sudo reboot`  

Arvutile tehakse taaskäivitus kuna muuhulgas uuendati ära ka [tuum](http://et.wikipedia.org/wiki/Linux_%28tuum%29).