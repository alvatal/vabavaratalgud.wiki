`wget http://pingviin.org/talgud/sis-graafika.txt -O sis-graafika.sh && sudo bash sis-graafika.sh`  

või:  

`sed -i "s/splash/splash xforcevesa/g" /etc/default/grub && sudo update-grub && sudo mkdir /etc/X11/xorg.conf.d && sudo echo 'Section "Device"' > /etc/X11/xorg.conf.d/20-vesa.conf && sudo echo 'Identifier "My GPU"' >> /etc/X11/xorg.conf.d/20-vesa.conf && sudo echo 'Driver "vesa"' >> /etc/X11/xorg.conf.d/20-vesa.conf && sudo echo 'EndSection' >> /etc/X11/xorg.conf.d/20-vesa.conf`