### Ülevaade riistvarast graafiliselt  
[i-nex](http://i-nex.linux.pl/install/) Ubuntule ([CPU-Z](http://www.cpuid.com/softwares/cpu-z.html) analoog Linuxile):  
`sudo add-apt-repository -y ppa:i-nex-development-team/stable && sudo add-apt-repository -y ppa:gambas-team/gambas3 && sudo apt-get update && sudo apt-get -y install i-nex && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  
**NB!** Kuna i-nex sõltub uusimast [Gambas](http://gambas.sourceforge.net/en/main.html)'est siis lisatakse ka selle varamu.

lugemist - http://www.webupd8.org/2011/07/how-to-get-hardware-information-in.html

### Terminalis

graafikakaardi kohta:  
`lspci -vnn | grep VGA`

info pastebini kaudu terminalis, näiteks graafikakaardi kohta:  
`lspci -vnn | grep VGA | pastebinit`


**dmidecode**  
http://www.nongnu.org/dmidecode/

Paigaldamine Ubuntus:  
`sudo apt-get update && sudo apt-get install dmidecode && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

Kasutamiseks tipi käsureale:  
`sudo dmidecode`  
`sudo biosdecode`

**Lisaks sellised käsud (kasulik jooksutada sudo abil):**  
`lspci` - PCI-siini ja selle seadmete info  
`lsusb` - USB-seadmete info  
`lshw` - kogu riistvara info  
`lshw-gtk` - graafiline liides lshw-le (ka lshw-gui)  
`lsmod` - muutmällu laaditud kerneli moodulite ehk siis seadmete juhtprogrammide (ingl.k. '_driver_') vaatamine  
`lsof` - avatud failide vaatamine (selle abil saab vaadata, mis programm mingit seadet kasutab)  
`lspcmcia` - PCMCIA seadmete vaatamine  
`lsblk` - info partitsioonide kohta    
`lscpu` - info protsessori kohta  

`lsb_release -a` - info operatsioonisüsteemi kohta

**Nõuanne!** Tipi ls ja vajuta 2x kiirelt TAB'i ning näed, mis käske veel saadaval on.


`cat /proc/cpuinfo` - info protsessori kohta  
`cat /proc/devices` - info seadmete kohta  
`cat /proc/meminfo` - info muutmälu kohta  
`dmesg` - alglaadimise teated (mida riistvarast ära tunti)  
`dmesg | grep VGA` - filtreerime välja read, mis sisaldavad lühendit VGA (info graafikakaardi kohta)  