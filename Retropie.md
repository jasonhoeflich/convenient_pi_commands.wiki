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

## RetroFlag Sade Shutdown Script

### For RetroPie

```
wget -O - "https://raw.githubusercontent.com/RetroFlag/retroflag-picase/master/install_gpi.sh" | sudo bash
```

### For RecalBox

```
wget -O - "https://raw.githubusercontent.com/RetroFlag/retroflag-picase/master/recalbox_install_gpi.sh" | bash
```





