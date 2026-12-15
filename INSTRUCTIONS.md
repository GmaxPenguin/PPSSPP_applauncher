# Installation

Tested on Ubuntu 26.04 (GNOME) with the Flatpak version of PPSSPP 2.0.

## 1. Install the dependencies

```
sudo apt install libgtk-3-bin python3-pil
```

- `libgtk-3-bin` provides `gtk-launch`, which is what actually opens your apps.
- `python3-pil` is used to make the app icons. Without it everything still works, but the apps get blank icons.

## 2. Install PPSSPP (2.0 or newer)
```
flatpak install flathub org.ppsspp.PPSSPP
```

Run PPSSPP once so it creates its folders, then close it.

Check the version with `flatpak info org.ppsspp.PPSSPP`. The XMB needs PPSSPP 2.0 or newer.

## 3. Install the PSP firmware

The XMB is the real PSP firmware's menu, so PPSSPP needs a firmware installed before it can show it. PPSSPP 2.0 has a firmware install screen and a **Launch XMB** button. Follow PPSSPP's own on-screen instructions to install the official PSP firmware update.

The firmware belongs to Sony and is not included in this repo. Check that **Launch XMB** works before moving on.

## 4. Link your Music, Photos and Videos (optional)

This makes the XMB's Music, Photo and Video columns show your own folders.

```
ls ~/.var/app/org.ppsspp.PPSSPP/config/ppsspp/              
```
you should see PSP


Let PPSSPP read your folders (read-only):

```
flatpak override --user --filesystem=xdg-pictures:ro --filesystem=xdg-music:ro --filesystem=xdg-videos:ro org.ppsspp.PPSSPP
```

Create the links:

```
cd ~/.var/app/org.ppsspp.PPSSPP/config/ppsspp/
```
```
ln -s ~/Pictures PICTURE
```
```
ln -s ~/Music MUSIC
```
```
ln -s ~/Videos VIDEO
```

If `PICTURE`, `MUSIC` or `VIDEO` already exist as real folders, remove them first with `rmdir` (they must be empty), otherwise `ln -s` puts the link inside the folder instead.

What to expect:
- **Photos:** JPEG works well.
- **Music:** MP3 and AAC work. FLAC, Opus and Ogg don't, because the PSP firmware can't play them.
- **Video:** only PSP-style MP4 (H.264, small resolution) plays. Most videos from a PC won't.
- Files open in the XMB's own viewers and players, not in your desktop apps.

## 5. Install the app launcher

```
unzip -o ~/Downloads/xmb-launcher.zip -d ~
```
```
cd ~/xmb-launcher
```
```
python3 gen_apps.py
```

This adds every app from your GNOME app drawer to the XMB's Games list. **With over 100 apps the Games list can take a long time to open**, so you will probably want a shorter list (next section).

## 6. Choose which apps appear (recommended)

List the available app names (the part before `.desktop` is the ID):


```
ls /usr/share/applications /var/lib/snapd/desktop/applications /var/lib/flatpak/exports/share/applications ~/.local/share/flatpak/exports/share/applications 2>/dev/null | grep .desktop | sort | less
```

Build a custom list:

```
python3 gen_apps.py --only appid1,appid2,appid3
```

- Add `--favorites` to also include the apps pinned in your GNOME dock:

Eg: 
```
python3 gen_apps.py --favorites --only chromium-browser,org.gnome.Nautilus,audacity,org.gnome.Ptyxis,org.gnome.Settings,steam,net.lutris.Lutris,org.vinegarhq.Sober,cc.arduino.IDE2
```

- Separate IDs with commas and no spaces. Keep the capital letters exactly as they appear.
- Each run rebuilds the list from scratch. Apps keep the same folder number between runs.
- Run `gen_apps.py` again after installing or removing apps, then **restart PPSSPP** so the XMB loads the new list.

## 7. Start PPSSPP with the launcher

```
cd ~/xmb-launcher
```
```
./run.sh
```

Always start PPSSPP with `./run.sh`. It starts a small watcher and turns on the logging that the launcher uses. If you open PPSSPP from the app menu instead, picking an app in the XMB won't open anything.

Then choose **Launch XMB**, go to **Games → Memory Stick**, and pick an app. The XMB reloads, and your app opens on the desktop.

## How it works

Each app gets a tiny stub "game" in the XMB's memory stick folder, with the app's name and icon. When you select it, the stub prints a line to PPSSPP's log and exits back to the XMB. `watcher.py` reads that log, finds which app it was, and runs `gtk-launch` for it.

## Troubleshooting

- **Nothing opens when I pick an app.** Make sure you started PPSSPP with `./run.sh`, not from the app menu. Check the log with `grep XMBLAUNCH ~/.var/app/org.ppsspp.PPSSPP/config/ppsspp/xmb.log`. Every pick should add a line.
- **An app is missing.** Run `gen_apps.py` again (without `--only` to include everything) and restart PPSSPP. Apps hidden from the GNOME app drawer are skipped.
- **The Games list is slow to open.** Use a shorter list (step 6). The XMB reads every entry's title and icon.
- **No icons.** Install `python3-pil` and run `gen_apps.py` again.
