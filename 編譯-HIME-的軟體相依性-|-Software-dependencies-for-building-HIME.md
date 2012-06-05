目前這份列表正在GIST上被積極的修改。  
Currently this list is being actively edited on GIST.  
您可以於下列連結觀看：  
You may view it by the following links:

see : tytsim's fork[編譯 HIME 的套件相依性 | Dependencies for building HIME](https://gist.github.com/eea6ad7d5f36d3a52148)  
      Vdragon's fork[編譯 HIME 的套件相依性 | Dependencies for building HIME](https://gist.github.com/352c9cc9ea761e5aff29)

_您可以快速地透過您使用之發行板套件管理系統內建的搜尋功能尋找到適當的軟體套件。_  
_You can quickly find appropriate packages for your distros' package management system using it's built-in search utility._

除了編譯工具外，編譯 HIME 需要以下套件：  
Besides building tools, some dependencies are required as follow:
<table>
<tr><th>軟體套件庫（發行板）分類<br />Software Package Repository (distribution) Categories</th><th>必要軟體套件<br />Compulsory software packages</th><th>QT3/4輸入法模組<sup>（選用，基於Qt的應用程式與K桌面環境(KDE)需要此模組）</sup><br />QT3/4 IM module<sup>(optional, needed for applications based on Qt and K Desktop Environment(KDE))</sup></th><th>日本語入力<sup>（選用）</sup><br />Anthy input method support<sup>(optional)</sup></th><th>新酷音輸入法支援<sup>（選用）</sup><br />Chewing input method support<sup>(optional)</sup></th></tr>
<tr><td>Arch based (Pacman) (Arch Linux, Chakra)
</td><td>libxtst<br />gtk2/gtk3</td><td>qt3/qt</td><td>anthy</td><td>libchewing</td></tr>
<tr><td>Debian based (dpkg) (Debian, Ubuntu<sup>+</sup>, Linux Mint<sup>+</sup>, EasyPeasy)</td><td>libxtst-dev<br />libgtk2.0-dev/libgtk-3-dev</td><td>libqt3-mt-dev /<br />libqt4-dev</td><td>libanthy-dev</td><td>libchewing3-dev</td></tr>
<tr><td>Red Hat based (RPM) (RedHat, Fedora, openSUSE)
</td><td>libXtst-devel<br />gtk2-devel/gtk3-devel</td><td>qt3-devel/qt-devel</td><td>anthy-devel</td><td>libchewing-devel</td></tr>
<tr><td>Gentoo based (Portage) (Gentoo)
</td><td>libXtst<br />gtk+</td><td>(Unknown)</td><td>anthy</td><td>libchewing</td></tr>
</table>


Key:  '<sup>+</sup>': For using AppIndicator (tray currently for Unity Desktop Environment) in Ubuntu based distros, install libappindicator-dev (GTK+2) or libappindicator3-dev (GTK+3) package.

上述軟體套件於build HIME完成後即可安全移除以釋放磁碟空間。<br />
Software packages mentioned above can be safely remove after Building HIME to free disk space.
