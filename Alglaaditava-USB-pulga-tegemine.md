## ISO fail pulgale
sudo dd if=estobuntu-14.04-LXDE-DVD-i686.iso of=/dev/sdb

### Graafilised rakendused
* mkusb - https://help.ubuntu.com/community/mkusb
* usb-creator-gtk - https://launchpad.net/ubuntu/+source/usb-creator
* unetbootin - http://unetbootin.sourceforge.net/
* liveusb - http://live.learnfree.eu/ (vt ka [artikkel](http://www.omgubuntu.co.uk/2011/11/liveusb-install-not-just-another-live-usb-creator-for-linux))
* multiboot - http://www.pendrivelinux.com/multiboot-create-a-multiboot-usb-from-linux/

### Viited
* https://help.ubuntu.com/community/Installation/FromUSBStick
* http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-ubuntu

## Plaadile

`$ sudo apt-get install wodim`  
`$ wodim -v -eject -tao speed=4 dev=/dev/sr0 estobuntu-14.04-LXDE-DVD-i686.iso`

Muidugi võib kasutada kõikvõimalike graafilisi plaadikirjutamise rakendusi.