Palume paigaldada Linux järgmiselt:
* swap = RAM (võiks olla ⩾4GB)
* / umbes 10 GB (kui ruumi on ja soov lisatarkvara paigaldada siis ka rohkem) - uuendamiste käigus hakkavad kernelid kogunema - seetõttu võiks ka rohkem ruumi anda -> vt [võimalikku lahendust sellele](https://github.com/alvatal/vabavaratalgud/wiki/Vanade-tuumade-eemaldamine-%28Ubuntu,-Debian%29)
* /home ülejäänud kettaosa  

Oluline on `/home` eraldi kettaosale paigaldada, et pärast lihtsam oleks.  

Kui ei taha paigaldus käivituda siis vaata alglaadimise parameetreid:  
 * https://help.ubuntu.com/community/BootOptions
 * https://wiki.ubuntu.com/Kernel/KernelBootParameters