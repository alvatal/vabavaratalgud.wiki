Esmalt vaja luua 2 kasutajat, millest üks peab olema tavakasutaja õigustes - seda kasutajat saabki siis piirama hakata. Saab piirata arvuti kasutusaega: ajavahemik sisselogimiseks (nt kl 7-21) ja kestvus kasutamiseks (nt 2 tundi) valitud ajavahemikus. Saab ka eraldi nädalapäevade kaupa määrata.

[Varamu info](https://launchpad.net/~mjasnik/+archive/ubuntu/ppa) | [Õpetus](http://www.omgubuntu.co.uk/2014/05/timekpr-restrict-computer-access-ubuntu)

`sudo add-apt-repository -y ppa:mjasnik/ppa && sudo apt-get update && sudo apt-get install -y timekpr && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`