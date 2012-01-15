## Preparation :
### Install dependencies ( require superuser privilege )

    $ apt-get install build-essential debhelper libxtst-dev

Build with Gtk 2 :

    $ apt-get install libgtk2.0-dev

OR Build with Gtk 3 :

    $ apt-get install libgtk-3-dev

Build with modules (optional) :

    $ apt-get install libqt4-dev libqt3-mt-dev libanthy-dev libchewing3-dev

> Note:  
> libqt4-dev for QT4 IM module  
> libqt3-mt-dev for QT3 IM module  
> libanthy-dev for 日本語入力システム Anthy  
> libchewing3-dev for 新酷音輸入法

## Build :

gen-deb **MUST** be executed under hime directory.

    $ sh distro/debian/gen-deb

DEB package now locates at the parent directory.

## Install : ( require superuser privilege )

    $ dpkg -i ../hime-*.deb