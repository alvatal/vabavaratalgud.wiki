### Kirjeldus sellest millal non-PAEd vaja on
https://help.ubuntu.com/community/PAE  
http://askubuntu.com/questions/tagged/non-pae

### Non-pae paigalduse õpetus?
http://askubuntu.com/questions/450400/install-lubuntu-14-04-lts-on-a-non-pae-processor  
https://help.ubuntu.com/community/Lubuntu-fake-PAE  
https://wiki.ubuntu.com/Lubuntu/AdvancedMethods#Pentium_M_and_Celeron_M  
_Lubuntu 14.04 LTS 'Trusty' can use the boot option forcepae and can be installed using the standard installers._
_After selecting language you arrive at the main menu of the installer. Click on F6_
_At the boot menu screen the options are_
_Try Lubuntu without installing (in the desktop installer but not in the alternate installer]_
_Install_
...  
_With the Install choice high-lighted press F6. (This option needs less RAM than installing from 'Try Lubuntu')_
_A menu with a number of options appears. The option '**forcepae**' is not there, so press Escape to close the list._
_Now a string of options is visible, often with 'quiet' or 'quiet splash --' at the end. Add 'forcepae' to the string after the two dashes._
_... quiet splash -- forcepae_
_Press return, and the installation begins. _