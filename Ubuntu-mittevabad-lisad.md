Otsida kas siis Tarkvarakeskuse või ka Synaptic'u vahendusel sõna _restricted_ ja paigaldada üks neist pakettidest. [Lisalugemist leiab siit](https://help.ubuntu.com/community/RestrictedFormats).  
* **Kubuntu:** `sudo apt-get update && sudo apt-get -y install kubuntu-restricted-extras kubuntu-restricted-addons && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`
* **Lubuntu:** `sudo apt-get update && sudo apt-get -y install lubuntu-restricted-extras lubuntu-restricted-addons && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`
* **Ubuntu:** `sudo apt-get update && sudo apt-get -y install ubuntu-restricted-extras ubuntu-restricted-addons && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`
* **Xubuntu:** `sudo apt-get update && sudo apt-get -y install xubuntu-restricted-extras xubuntu-restricted-addons && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

Vajadusel paigalda [Synaptic](https://github.com/alvatal/vabavaratalgud/wiki/Debiani-ja-Ubuntu-paketihaldur-Synaptic).