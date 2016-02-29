Seda enam edasi ei arendata - seega on turvarisk. Samas esineb PDF-faile, mida kuidagi muud moodi avatud ei saa.  

Paigaldamiseks:  
`wget ftp://ftp.adobe.com/pub/adobe/reader/unix/9.x/9.5.5/enu/AdbeRdr9.5.5-1_i386linux_enu.deb`  

seejärel sõltuvuste parandamiseks ja süsteemi korrastamiseks:  
`sudo apt-get install -f && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

64-bit puhul paigalda **eelnevalt** lisaks:  
`sudo apt-get update && sudo apt-get -y install libgtk2.0-0:i386 libnss3-1d:i386 libnspr4-0d:i386 lib32nss-mdns libxml2:i386 libxslt1.1:i386 libstdc++6:i386 && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

vaikimisi failitüübi seose määramine: `mimeopen -d *.pdf`

Teistele distrotele: ftp://ftp.adobe.com/pub/adobe/reader/unix/9.x/9.5.5/enu/
http://linuxg.net/how-to-install-adobe-reader-9-5-5-on-ubuntu-debian-fedora-opensuse-and-derivates/