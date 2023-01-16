Welcome to the convenient_pi_commands wiki!


## Keep that Pi Updated

```
sudo apt update & sudo apt upgrade
```

## Install Pi Apps

```
wget -qO- https://raw.githubusercontent.com/Botspot/pi-apps/master/install | bash
```

## Install 32-bit version of Chromium to allow for video playback (Netflix, Disney+, Amazon Prime Video, Hulu etc.)

```
sudo apt install chromium-browser:armhf libwidevinecdm0
```

## Return to the 64 Bit Version

```
sudo apt install chromium-browser:arm64 libwidevinecdm0-
```