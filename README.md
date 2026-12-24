# Windows, Android and Mac apps on one free Linux desktop

This is how I built the desktop from my video. Every part is free. You need about one hour and 20 GB of free disk space.

**Please don't start on the computer you need for work tomorrow.** Use an old laptop, a second disk or a virtual machine first, and back up your files.

**Please know:** I ran the install steps on my own test machine. The full list, and the part that removes everything, has not been tested from start to finish on a second computer yet. If a step fails, open an issue here or write a comment under the video, and I will fix it.

## What you get

| Apps for | Free project | How good is it? |
|---|---|---|
| Windows | [Wine](https://www.winehq.org) | Good for many small apps. Big apps and games depend on the app. |
| Android | [Waydroid](https://waydro.id) | Good. No Google Play Store in this setup. |
| Mac | [Darling](https://www.darlinghq.org) | Very early. Some apps open, many don't. |

## What I tested

Ubuntu 26.04 LTS, 64-bit Intel or AMD, 32 GB of memory, **no graphics card**, in a virtual machine.

| App | Result |
|---|---|
| 7-Zip, Notepad++, VLC for Windows | work |
| FL Studio 2026 trial for Windows | opens with Wine 11.21, the file browser panel stays black |
| Paint.NET for Windows | does not start, asks for a newer Windows |
| Wikipedia and Telegram for Android | open, no login tested |
| VLC for Android | plays video |
| VLC for Mac | plays video |
| Steam for Mac | reaches the login page, not tested further |
| Transmission for Mac | opens, not tested further |
| Chess for Mac | opens, but the board was black |

Not tested: games, sound, Photoshop, Microsoft Office, banking apps, a real laptop.

## Which Linux can I use?

| Linux | Windows apps | Android apps | Mac apps |
|---|---|---|---|
| **Ubuntu 26.04** (this guide) | tested | tested | tested, Darling is built for this one |
| Debian testing, Fedora 45, Arch | should work, not tested by me | should work, not tested by me | Darling lists them, but says some parts are missing |
| Linux Mint, Zorin, Pop!_OS and others | should work, not tested by me | should work, not tested by me | maybe not, it needs newer system files (glibc 2.36 or newer) |

Not on Ubuntu 26.04? Do steps 2 and 3 with your own package manager, and read the [Darling install page](https://docs.darlinghq.org/build-instructions.html) before step 4.

## Step 1. The desktop (optional)

You can keep the desktop you already have. If you want the one from the video:

```bash
sudo apt update
sudo apt install kde-plasma-desktop
```

Log out, click the small session menu on the login screen, choose **Plasma**, and log in again.

## Step 2. Windows apps

```bash
sudo apt install wine
wine --version
```

Open a Windows installer you downloaded from the **official** website:

```bash
cd ~/Downloads
wine 7z2606-x64.exe
```

(Change the file name to yours.) Check [appdb.winehq.org](https://appdb.winehq.org) first to see if other people got your app to work.

If Wine asks to install something called **Mono**, you can press Cancel for 7-Zip. Some other apps need it.

### Big app example: FL Studio

FL Studio needed a newer Wine than the one in Ubuntu. This keeps it in its own folder, so your normal Wine stays as it is.

1. Download **wine-11.21-amd64-wow64.tar.xz** from [Kron4ek Wine-Builds 11.21](https://github.com/Kron4ek/Wine-Builds/releases/tag/11.21). These builds are made by one developer, not by the Wine team.
2. Download the Windows trial from [image-line.com](https://www.image-line.com/fl-studio-download) and save it as `flstudio.exe` in Downloads.

```bash
cd ~/Downloads
echo "33f3c5b56b1deb8f6725539ea006f27b5d781b3b4ae6a8a1f492d8af4fb9dc83  wine-11.21-amd64-wow64.tar.xz" | sha256sum -c
mkdir -p ~/opt
tar -xJf wine-11.21-amd64-wow64.tar.xz -C ~/opt
~/opt/wine-11.21-amd64-wow64/bin/wine --version
```

The second line must say **OK**. If it doesn't, delete the file and stop. Then start the installer:

```bash
WINEPREFIX=~/.wine-fl ~/opt/wine-11.21-amd64-wow64/bin/wine ~/Downloads/flstudio.exe
```

I only opened a demo project. I didn't test sound or logging in.

## Step 3. Android apps

Waydroid needs a **Wayland** session. Check yours:

```bash
echo $XDG_SESSION_TYPE
```

If it says `wayland`, go on:

```bash
sudo apt install waydroid
sudo waydroid init -s VANILLA
waydroid session start &
waydroid show-full-ui
```

The second command downloads about 1 GB. The first start can take a few minutes. Wait until you see the Android home screen. Then open a second terminal and install an app from a file:

```bash
waydroid app install ~/Downloads/your-app.apk     # change this to your file
waydroid app list
```

Get apps from [F-Droid](https://f-droid.org) or the app's own website, and pick the **x86_64** file if there is a choice.

**Black screen, or no graphics card?** Open `/var/lib/waydroid/waydroid.cfg` as admin, add these two lines under `[properties]` (if there is no such line, add `[properties]` at the end first), then run `sudo waydroid upgrade -o`:

```
ro.hardware.gralloc=default
ro.hardware.egl=swiftshader
```

## Step 4. Mac apps

Install what Darling needs (Ubuntu 26.04):

```bash
sudo apt install xz-utils libegl1 libgl1 libopengl0 libgles1 libgles2 libglu1-mesa \
  ocl-icd-libopencl1 libvulkan1 libgbm1 libx11-6 libxcursor1 libxext6 libxi6 libxrandr2 \
  libxkbfile1 libxkbcommon0 libwayland-client0 libwayland-cursor0 libwayland-egl1 \
  libcairo2 libfontconfig1 libfreetype6 libpng16-16t64 libjpeg-turbo8 libgif7 libtiff6 \
  libdbus-1-3 libpulse0 libfuse2t64 libllvm21 libavcodec62 libavformat62 libavutil60 \
  libswresample6 libswscale9
```

Open <https://downloads.darlinghq.org/#/nightly/>, pick the newest day, and download **three files from the same day**: `...-macho.tar.xz`, `...-host-x86_64.tar.xz` and `...-SHA256SUMS`. Then:

```bash
cd ~/Downloads
BUILD=darling-20261221-a187a99405     # change this to the name you downloaded

sha256sum -c --ignore-missing $BUILD-SHA256SUMS     # both files must say OK

sudo tar -xJf $BUILD-macho.tar.xz -C /
sudo tar -xJf $BUILD-host-x86_64.tar.xz -C /

echo 'export PATH="/opt/darling/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
darling shell uname
```

If the last line says **Darwin**, it works. These builds come out almost every day and can be broken. If yours doesn't start, try the day before.

Install VLC for Mac. Download the **Intel** version from [videolan.org](https://www.videolan.org), then:

```bash
darling shell
hdiutil attach /Volumes/SystemRoot/home/$USER/Downloads/vlc-3.0.24-intel64.dmg
cp -R /Volumes/VLC*/VLC.app /Applications/
exit
darling shell /Applications/VLC.app/Contents/MacOS/VLC
```

## Step 5. Keep your files safe

I put a fake secret in my home folder and tried to read it from each side:

| From | Can it read my home folder? |
|---|---|
| Windows app (Wine) | **Yes** |
| Mac app (Darling) | **Yes** |
| Android (Waydroid) | No, it found nothing |

So treat Windows and Mac apps like any program with full access to your documents. You can run Windows apps as a second user instead:

```bash
sudo useradd -m -s /bin/bash apps
chmod 750 ~
```

Test it with a fake file:

```bash
echo "my fake secret" > ~/secret.txt
wine cmd /c type "Z:\\home\\$USER\\secret.txt"
sudo -iu apps wine cmd /c type "Z:\\home\\$USER\\secret.txt"
```

The first Wine command shows the text. The second one must say **Access denied**.

This keeps your folder closed, but it is not a perfect wall. Programs with a window need one more permission before the second user can show them on your screen, and I have not tested that part yet.

## Step 6. Remove everything again

Each block removes one part. **These commands also delete the apps you installed inside and their files, and there is no undo.** Copy them exactly.

Windows apps:

```bash
wine wineboot --kill
rm -rf ~/.wine
sudo apt remove --autoremove wine
```

FL Studio and the newer Wine:

```bash
rm -rf ~/.wine-fl ~/opt/wine-11.21-amd64-wow64
```

Android:

```bash
waydroid session stop
sudo waydroid container stop
sudo apt remove --autoremove waydroid
sudo rm -rf /var/lib/waydroid ~/.local/share/waydroid ~/.local/share/applications/waydroid*
```

Mac apps:

```bash
darling shutdown
sudo rm -rf /opt/darling ~/.darling ~/.darling.workdir
sed -i '\#/opt/darling/bin#d' ~/.bashrc
```

The second user from step 5:

```bash
sudo userdel -r apps
rm -f ~/secret.txt
```

The KDE desktop: log in to your old desktop first, then:

```bash
sudo apt remove --autoremove kde-plasma-desktop
```

`apt` shows a list of what it will remove before it starts. Read it before you press Y.

## Rules I'd follow

1. Download apps only from their official website.
2. Don't run cracked apps. A bad Windows app can still do damage inside Linux.
3. No banking or passwords in these apps.
4. If there is a normal Linux version of the app, use that one.

Made by the YouTube channel Overprivileged. Not connected to FlowOS, Wine, Waydroid, Darling, Apple, Microsoft or Google.
