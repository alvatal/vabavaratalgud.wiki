[Allikas](https://help.ubuntu.com/community/SwapFaq).

Optimeerime saaleala kasutust efektiivsemaks:
* `sudo nano /etc/sysctl.conf`
* lõppu lisa: `vm.swappiness=10`
* salvestamiseks F3 ja väljumiseks F2  

Peale arvuti taaskäivitamist jõustub seadistus.