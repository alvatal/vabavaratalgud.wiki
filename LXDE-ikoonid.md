Mõned neist sobivad ka teistele töölauakeskkondadele. Siintoodud *.desktop failid on soovitav lisaks töölauale salvestada ka `~/.local/share/applications/` kataloogi. Kui soovitakse neid ka külalise kasutajale ja veel loomata kasutajatele siis `/etc/skel/Töölaud/` ja `/etc/skel/.local/share/applications/` kataloogi tuleks loodud ikoonid veel kopeerida.

Teha kindlaks optilise seadme tähis: `cat /proc/sys/dev/cdrom/info`  
Siin näites on see _/dev/sr0_  

_ava_optiline_seade.desktop_  
`[Desktop Entry]`  
`Name=Ava optiline seade`  
`Comment=Ava optiline seade`  
`Exec=eject /dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=drive-optical`  

_sulge_optiline_seade.desktop_  
`[Desktop Entry]`  
`Name=Sulge optiline seade`  
`Comment=Sulge optiline seade`  
`Exec=eject -t /dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=drive-optical`  

_arvuti.desktop_  
`[Desktop Entry]`  
`Type=Application`  
`Icon=computer`  
`Name=Arvuti`  
`GenericName=Arvuti`  
`Comment=Arvuti`  
`Categories=FileManager;Utility;Core;GTK;`  
`Exec=pcmanfm computer:///`  
`StartupNotify=true`  
`Terminal=false`  
`MimeType=x-directory/normal;inode/directory;`  

_kodu.desktop_  
`[Desktop Entry]`  
`Type=Application`  
`Icon=user-home`  
`Name=Kodu`  
`GenericName=Kodu`  
`Comment=Kodukataloog`
`Categories=FileManager;Utility;Core;GTK;`  
`Exec=pcmanfm %U`  
`StartupNotify=true`  
`Terminal=false`  
`MimeType=x-directory/normal;inode/directory;`   

_praht.desktop_  
`#!/usr/bin/env xdg-open`  
`[Desktop Entry]`  
`Version=1.0`  
`Name=Prügikast`  
`Comment=Prügikast`  
`Exec=pcmanfm trash:///`  
`Terminal=false`  
`X-MultipleArgs=false`  
`Type=Application`  
`Icon=gnome-stock-trash.svg`  
`Categories=Application;Desktop;Filemanager`  
`MimeType=text/html;text/xml;application/xhtml+xml;application/xml;application/vnd.mozilla.xul+xml;application/rss+xml;application/rdf+xml;image/gif;image/jpeg;image/png;`  
`StartupWMClass=Pcmanfm`  
`StartupNotify=true`  

_mangi_audio.desktop_  
`[Desktop Entry]`  
`Name=Mängi heliplaati`  
`Comment=Mängi heliplaati`  
`Exec=vlc cdda:///dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=vlc`  

_mangi_DVD.desktop_  
`[Desktop Entry]`  
`Name=Mängi DVD-filmi`  
`Comment=Mängi DVD-filmi`  
`Exec=vlc dvd:///dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=vlc`  

_mangi_VCD.desktop_  
`[Desktop Entry]`  
`Name=Mängi VideoCD filmi`  
`Comment=Mängi VideoCD filmi`  
`Exec=vlc vcd:///dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=vlc`  

_randomwallpaper.desktop_  
`[Desktop Entry]`  
`Version=1.0`  
`Name=Juhuvalikuga taustapilt`  
`Comment=Vaheta juhuvalikuga taustapilti kaustast ~/Pildid/taustapildid - neid võib sinna ise lisada ja sealt eemaldada!`  
`Exec=bash -c 'pcmanfm -w "$(find ~/Pildid/taustapildid -type f | shuf -n1)"'`  
`Terminal=false`  
`Type=Application`  
`Categories=Utility;`  
`Icon=wallpaper`  

_sulge-arvuti.desktop_  
`[Desktop Entry]`  
`Type=Application`  
`Icon=/usr/share/icons/Humanity/actions/48/stock_exit.svg`  
`Name=Sulge arvuti`  
`GenericName=Arvuti`  
`Comment=Sulge arvuti`  
`Categories=FileManager;Utility;Core;GTK;`  
`Exec=/usr/bin/dbus-send --system --print-reply --dest="org.freedesktop.ConsoleKit" /org/freedesktop/ConsoleKit/Manager org.freedesktop.ConsoleKit.Manager.Stop`  
`StartupNotify=true`  
`Terminal=false`  
`MimeType=x-directory/normal;inode/directory;`