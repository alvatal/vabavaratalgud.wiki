Vaatame, mis graafikakaart on ja millise juhtprogrammiga töötab:  
`lspci -k | grep -A 2 -i "VGA"`  

Kui on Inteli graafikakaart siis [tarkvara leiab siit](https://01.org/linuxgraphics/downloads).  
ATI-AMD, nVidia puhul on Ubuntus [rakendus "Additional drivers"](http://askubuntu.com/questions/47506/how-do-i-install-additional-drivers).

3D-kiirenduse testimiseks paigaldame:  
`sudo apt-get update && sudo apt-get -y install mesa-utils mesa-utils-extra && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

Testimiseks saab terminali kirjutada nii enne kui pärast graafikakaardi tarkvara paigaldamist:
* glxgears - üks põhilisemaid teste
* glxdemo
* glxheads
* glxinfo  

Kes soovivad põhjalikumalt testida siis sobib [Phoronix Test Suite](http://www.phoronix-test-suite.com/)

Lisainfo:
* [nVidia UNIX'i juhtprogrammide leht](http://www.nvidia.com/object/unix.html) | [Ubuntu juhis](https://help.ubuntu.com/community/BinaryDriverHowto/Nvidia)
* [ATI-AMD juhend Ubuntu wiki's](https://help.ubuntu.com/community/BinaryDriverHowto/AMD) | [32-bit Ubuntu](http://support.amd.com/en-us/download/desktop?os=Ubuntu+x86+32) | [64-bit Ubuntu](http://support.amd.com/en-us/download/desktop?os=Ubuntu+x86+64) | [32-bit & 64-bit Linux](http://support.amd.com/en-us/download/desktop?os=Linux+x86) | [ATI-AMD allalaadimisleht](http://support.amd.com/en-us/download)
* [Teiste graafikakaartide juhised Ubuntu wiki's](https://help.ubuntu.com/community/BinaryDriverHowto)