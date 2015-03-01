`wget http://pingviin.org/talgud/lisa_swap.txt -O lisa_swap.sh && sudo bash lisa_swap.sh`  

või:  

Tekitada skript (ava tekstiredaktor: leafpad, gedit, kate vms):  
`#!/bin/bash`  
`read -p "Sisesta swapi suurus (MB) [2048]: " size`  
`if [ -z "$size" ]; then`  
	`size=2048`  
`fi`  

`if echo $size | grep "^[0-9]*$" > /dev/null; then`  
	`dd if=/dev/zero of=/swp_file bs=1M count=$size`  
	`mkswap /swp_file`  
	`chown root: /swp_file`  
	`chmod 0600 /swp_file`  
	`swapon -p10 /swp_file`  
	`sed -i 's/ sw / sw,pri=100 /g' /etc/fstab`  
	`echo -e "/swp_file\tswap\tswap\tdefaults,pri=10\t0\t0" >> /etc/fstab`  
	`free -m`  
`else`  
	`echo "Sisesta ainult number"`  
	`exit 1`  
`fi`  

Salvesta see saaleala.sh nimega ning käivita terminalis: `sudo sh saaleala.sh` 