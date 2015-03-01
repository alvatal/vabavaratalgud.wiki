Paigaldame Google Hangout'i pistikprogrammi (_plugin_) veebilehitsejate jaoks.  
Vaata, mis süsteem on: `uname -a` - kui näed muuhulgas x86_64 siis on 64-bit, vastasel juhul 32-bit.  
Laadi alla: https://www.google.com/tools/dlpage/hangoutplugin/download.html  
Paigalda:
* 32-bit: `sudo dpkg -i google-talkplugin_current_i386.deb && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`
* 64-bit: `sudo dpkg -i google-talkplugin_current_amd64.deb && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

Automaatkäivituse lubamine Google Hangout'i jaoks:  
* ava _Seaded_ ning _Süsteem_ all märgi linnuke valiku _Jätka taustarakenduste käitamist pärast Chromiumi sulgemist_ ees
* kui on töölauakeskkonnal vastav lahendus olemas (vt [Ubuntu puhul](http://askubuntu.com/questions/48321/how-do-i-start-applications-automatically-on-login)) siis lisa selle kaudu `chromium-browser --no-startup-window`
* kõikide teiste puhul ava lemmik tekstiredaktor ja kirjuta sinna sisse:  
`[Desktop Entry]`  
`Version=1.0`  
`Name=Chromium autostart`  
`GenericName=Web Browser`  
`Comment=Access the Internet`  
`Exec=chromium-browser --no-startup-window`  
`Terminal=false`  
`X-MultipleArgs=false`  
`Type=Application`  
`Icon=chromium-browser`  
`Categories=Network;WebBrowser;`  
`MimeType=text/html;text/xml;application/xhtml_xml;x-scheme-handler/http;x-scheme-handler/https;`  
`StartupWMClass=Chromium-browser`  
`StartupNotify=true`  

Salvesta see `~/.config/autostart/chromium-autostart.desktop` nimega. Seejärel ava Chromiumi seaded ja logi soovitud kasutajaga sisse.