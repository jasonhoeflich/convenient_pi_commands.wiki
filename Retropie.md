# Retropie Commands

## Install RetroPie on top of Raspberry Pi OS

```
sudo apt install git lsb-release
```

```
cd
git clone --depth=1 https://github.com/RetroPie/RetroPie-Setup.git
```

```
cd RetroPie-Setup
chmod +x retropie_setup.sh
sudo ./retropie_setup.sh
```

## RetroFlag Safe Shutdown Script

### For RetroPie

```
wget -O - "https://raw.githubusercontent.com/RetroFlag/retroflag-picase/master/install.sh" | sudo bash
```

### For RecalBox

* Make sure internet connected.
* Make sure keyboard connected.
* Press F4 first. And then press ALT-F2 enter terminal.
* User: root Password: recalboxroot
* In the terminal, type the one-line command below(Case sensitive):

```
wget -O - "https://raw.githubusercontent.com/RetroFlag/retroflag-picase/master/recalbox_install.sh" | bash
```

### For Batocera

* Make sure internet connected.
* Make sure keyboard connected.
* Enter terminal. How to enter terminal: https://wiki.batocera.org/access_the_batocera_via_ssh
* User: root Password: linux
* In the terminal, type the one-line command below(Case sensitive):

```
wget -O - "https://raw.githubusercontent.com/RetroFlag/retroflag-picase/master/batocera_install.sh" | bash
```

### Cyberghost’s Safe Shutdown Script (Alternative for Retroflag)

```
wget -O - "https://raw.githubusercontent.com/crcerror/retroflag-picase/master/install.sh" | sudo bash
```







