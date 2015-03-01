Toetatud on nii 32-bit kui 64-bit - https://installer.id.ee/?lang=est&os=linux  
`wget https://installer.id.ee/media/install-scripts/install-esteid-ubuntu.sh && sudo sh install-esteid-ubuntu.sh && rm install-esteid-ubuntu.sh`  

Vajadusel muuta ära distro nimi. Laadi skript alla: [kas otse](https://installer.id.ee/media/install-scripts/install-esteid-ubuntu.sh) või terminalis - `wget https://installer.id.ee/media/install-scripts/install-esteid-ubuntu.sh` ja ava lemmik tekstiredaktoriga.

Skripti alguses siis vaja muuta (rida 5):  
_on kirjutatud_ `OPSYS=$(cat /etc/lsb-release | grep CODENAME= | sed -e 's/DISTRIB_CODENAME=//')`  
_kirjutada_ `OPSYS=trusty`  

Siin "trusty" vastab Ubuntu 14.04 LTS ja selle baasil tehtud distro nimele. ID-kaardi baastarkvara 3.91 on toetatud veel ka Ubuntu 13.10 (saucy) kuid see Ubuntu versioon ei ole enam ametlikult toetatud ja on soovitav vahetada välja Ubuntu 14.04 LTS vastu. Võib testida ka teiste Debiani-põhiste distrotega - võib minna õnneks. Uurida välja, mille baasil see teine distro on tehtud (Ubuntu 14.04 või Ubuntu 13.10) ja vastavat nime siis kasutada. Siit omakorda võib uurida, et millise Debiani baasil  [Vt ka kuidas koodnime leida](http://askubuntu.com/questions/450298/how-to-get-ubuntu-distributions-full-code-name)
* [Ubuntu põlvnemine on kirjas failis /etc/debian_version](http://askubuntu.com/questions/445487/which-ubuntu-version-is-equivalent-to-debian-squeeze) | [Debiani versioonid](https://www.debian.org/releases/)
* Linux Mint'i põlvnemine: [Wikipedia](http://en.wikipedia.org/wiki/List_of_Linux_Mint_releases#Release_history) | [Linux Mint'i koduleht](http://www.linuxmint.com/oldreleases.php)
* [Elementary OS](http://en.wikipedia.org/wiki/Elementary_OS#Versions) põlvneb vaid Ubuntu LTS-versioonidel
