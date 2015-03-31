### Ülevaade raudvarast graafiliselt  
i-nex  (CPU-Z analoog Linuxile):  
`sudo add-apt-repository -y ppa:i-nex-development-team/stable && sudo apt-get update && sudo apt-get -y install i-nex && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

### Terminalis

graafikakaardi kohta:  
`lspci -vnn | grep VGA`

info pastebini kaudu terminalis, näiteks graafikakaardi kohta:  
`lspci -vnn | grep VGA | pastebinit`