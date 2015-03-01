Kui mingil põhjusel vaja arvuti sulgeda toitenupule vajutades.  
Vajadusel luua eelnevalt kataloog: `sudo mkdir /etc/acpi/`  

Loome/avame faili: `sudo nano /etc/acpi/powerbtn.sh`

faili sisuks kirjutada:
`/sbin/shutdown -P now "Power button pressed"`