## DOWNLOAD PPSSPP ##
- flatpak install flathub org.ppsspp.PPSSPP

- then run PPSSPP once to create all necessary folders

## CREATE SYMLINK##
- These commands are for PPSSPP Version 2.0 downloaded via flatpak

- ls ~/.var/app/org.ppsspp.PPSSPP/config/ppsspp/  #should see PSP 

- flatpak override --user --filesystem=xdg-pictures:ro --filesystem=xdg-music:ro --filesystem=xdg-videos:ro org.ppsspp.PPSSPP   #makes the pictures,music and video folders of the user read only for ppsspp

# execute the following as a single block

- cd ~/.var/app/org.ppsspp.PPSSPP/config/ppsspp/
- ln -s ~/Pictures PICTURE
- ln -s ~/Music MUSIC
- ln -s ~/Videos VIDEO


## INSTALL APP LAUNCHER##

- unzip -o ~/Downloads/xmb-launcher.zip -d ~
- cd ~/xmb-launcher && python3 gen_apps.py

- note: this puts all apps from the GNOME app drawer inside the XMB and can cause long read times in XMB

- for custom lists, follow the commands listed below after the initial installation.

## LIST APP NAMES##
- grep -H "^Name=" /usr/share/applications/*.desktop /var/lib/snapd/desktop/applications/*.desktop 2>/dev/null | sed 's|.*/||' | sort | less


## MAKE APP LIST##
- python3 gen_apps.py --favorites --only appname1,appname2

-eg: python3 gen_apps.py --favorites --only chromium-browser,org.gnome.Nautilus,audacity.desktop,org.gnome.Ptyxis,org.gnome.Settings,freedownloadmanager,LegacyLauncher,steam,net.lutris.Lutris1,net.nokyan.Resources,gparted,org.vinegarhq.Sober,cc.arduino.IDE2

-note: the part before .desktop is the app name




## START PPSSPP TO LAUNCH APPS##
- cd ~/xmb-launcher
- ./run.sh
