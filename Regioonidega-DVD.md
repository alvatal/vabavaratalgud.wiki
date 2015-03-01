Krüpteeritud (regioonidega) DVD-de mängimiseks (Debian, Ubuntu):  
`wget -qO - http://download.videolan.org/pub/debian/videolan-apt.asc | sudo apt-key add - && sudo sh -c 'echo "deb http://download.videolan.org/pub/debian/stable/ /" > /etc/apt/sources.list.d/libdvdcss.list && sudo apt-get update && sudo apt-get -y install libdvdcss2 && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

Lisainfo - http://www.videolan.org/developers/libdvdcss.html