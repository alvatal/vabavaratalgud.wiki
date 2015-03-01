Seda siis mõistlik vaid lauaarvutile sättida.  
`sudo apt-get update && sudo apt-get -y install numlockx && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

_sudo nano /etc/rc.local_  
`/usr/bin/numlockx on`  
`exit 0`  
nano kiirklahvid: F3 salvestab, F2 väljub.