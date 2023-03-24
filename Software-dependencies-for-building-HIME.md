# 建構 HIME 需要用到的軟體 #
除了基本的軟體建構工具外，建構 HIME 需要以下軟體：  
Besides fundamental building tools, some software dependencies are required to build HIME as following:
<table>
  <tr>
    <th>GNU/Linux 散佈版（軟體包管理系統）分類<br />
        GNU/Linux distribution(software package management system) Categories
    </th>
    <th>必要軟體套件<br />
        Compulsory software packages
    </th>
    <th>QT5 輸入法模組<sup>（選用，基於 Qt 的應用程式與 K 桌面環境(KDE)需要此模組）</sup><br />
        QT5 IM module<sup>(optional, needed for applications based on Qt and K Desktop Environment(KDE))</sup>
    </th>
    <th>日本語（anthy 輸入法）輸入支援<sup>（選用）</sup><br />
        Japanese(Anthy input method) support<sup>(optional)</sup>
    </th>
    <th>新酷音輸入法支援<sup>（選用）</sup><br />
        Chewing input method support<sup>(optional)</sup>
    </th>
  </tr>
  <tr>
    <td>
      Arch based (Pacman)<br>
      Example:<br>
      Arch Linux, Chakra
    </td>
    <td>
      libxtst<br>
      gtk2<br>
      gtk3
    </td>
    <td>qt5-base</td>
    <td>anthy</td>
    <td>libchewing</td>
  </tr>
  <tr>
    <td>
      Debian based (dpkg)<br>
      Example:<br>
      Debian, Ubuntu<sup>+</sup>, Linux Mint<sup>+</sup>, EasyPeasy
    </td>
    <td>
      libxtst-dev<br>
      libgtk2.0-dev<br>
      libgtk-3-dev
    </td>
    <td>qtbase5-private-dev</td>
    <td>libanthy-dev</td>
    <td>libchewing3-dev</td>
  </tr>
  <tr>
    <td>
      Red Hat based (RPM)<br>
      Example:<br>
      RedHat, Fedora, openSUSE
    </td>
    <td>
      libXtst-devel<br>
      gtk2-devel<br>
      gtk3-devel
    </td>
    <td>qt3-devel/qt-devel</td>
    <td>anthy-devel</td>
    <td>libchewing-devel</td>
  </tr>
  <tr>
    <td>
      Gentoo based (Portage)<br>
      Example:<br>
      Gentoo</td>
    <td>
      libXtst<br>
      gtk+
    </td>
    <td>(Unknown)</td>
    <td>anthy</td>
    <td>libchewing</td>
  </tr>
</table>

Key:  '<sup>+</sup>': For using AppIndicator (tray implementation currently for Unity Desktop Environment) in Ubuntu based distros, install libappindicator-dev (GTK+2) or libappindicator3-dev (GTK+3) package; **HIME USE GTK+2 VERSION BY DEFAULT IF libgtk2.0-dev PACKAGE IS INSTALLED, REFER TO ISSUE [#475](https://github.com/hime-ime/hime/issues/475)**.

上述軟體包於建構 HIME 完成後即可安全移除以釋放磁碟空間（被其他軟體套件依賴例外）。  
Software packages mentioned above can be safely remove after building HIME to free disk space(exception:depended by other software packages).
