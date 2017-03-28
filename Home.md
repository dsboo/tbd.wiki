#개인 스터디 주제
1. 언어 결정 : Elixir, rust, golang
2. 위 언어로 프로젝트 결정 : ex, 고성능 TCP 서버 등
3. 

#TODO
1. 영어공부
2. 매일 프로젝트 코딩(업무 외)
3. 영문자판 연습

#manjaro linux 

1. partition

gpt esp boot fat32 128m

/ root ext4 max

/var ext4 256

HiDPI - 165

sudo pacman -S plank

yaourt xfce4-windowck-plugin

yaourt numix

numix-circle-icon-theme-git

numix-icon-theme-git

plank-theme-numix

https://kozikow.com/2016/06/03/installing-and-configuring-arch-linux-on-thinkpad-x1-carbon/#Hardware-specification-of-the-laptop

sudo pacman -Sy fcitx-hangul fcitx-configtool fcitx libhangul fcitx-gtk2 fcitx-gtk3 fcitx-qt5

sudo pacman -Sy vim

````

vim ~/.xprofile

아래 내용을 입력

#input hangul
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx

````

plank 설치 후 모니터에 이상한 라인이 생기는 경우

https://bbs.archlinux.org/viewtopic.php?id=194770

[settings] - [Window Manager tweak] - [Compositor] - [Show shadow under doxk window] release checkbox


thinkpad 13 burn bios

yaourt -Sy geteltorito

geteltorito.pl -o bios.img ./r0cur09w.iso

sudo dd if=./bios.img of=/dev/sdb

thinkpad 13 power / fan controller 

yaourt -Sy thinkfan

sudo pacman -Sy tlp

sudo tlp stat

sudo pacman -Sy noto-fonts
sudo pacman -Sy noto-fonts-cjk

파이어폭스 테마 적용 안될 시 기본 테마 제거
rm -rf ~/.mozilla/firefox/manjaro.default/chrome

터치패드 제스쳐
yaourt libinput-gestures
sudo gpasswd -a $USER input
vim /etc/libinput-gestures.conf 
libinput-gestures-setup autostart
sudo vi /etc/libinput-gestures.conf

리눅스용 expose
yaourt xfdashboard

http://kwonnam.pe.kr/wiki/linux/xfce

````
wget -O- http://oph.mdrjr.net/meveric/meveric.asc | apt-key add -

apt-get update && apt-get upgrade
apt install kodi-addons-odroid
apt-get install fonts-noto
apt-get install fonts-noto-cjk

vi /root/.Xresources
Xft.dpi: 165
Xft.autohint: 0
Xft.lcdfilter: lcddefault
Xft.hintstyle: hintfull
Xft.hinting: 1
Xft.antialias: 1
Xft.rgba: rgb

apt-get install bluez

bluetoothctl
[bluetooth]# agent on
[bluetooth]# default-agent
[bluetooth]# scan on
[bluetooth]# pair 2A:0C:00:0B:0E:F1
[bluetooth]# trust 2A:0C:00:0B:0E:F1
[bluetooth]# input PIN
[bluetooth]# connect 2A:0C:00:0B:0E:F1

sudo apt-get install build-essential linux-headers-`uname -r` dkms
````

2. 매일 프로젝트 코딩(업무 외)
3. 영문자판 연습