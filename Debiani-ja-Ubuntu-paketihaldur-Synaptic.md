Vajadusel paigalda Synaptic:  
`sudo apt-get update && sudo apt-get -y install synaptic && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean` ja seadista:  
* Üldist->Näita pakettide omadusi põhiaknas
* Seaded->Eelistused->Failid->Kustuta allalaaditud paketid peale paigaldamist
* Seaded->Eelistused->Failid->Ajalugu->Kustuta ajaloo failid, mis on vanemad kui 30 päeva