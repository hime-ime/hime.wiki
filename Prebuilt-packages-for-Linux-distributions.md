# 各個 GNU/Linux 散佈版預先建構好的軟體包來源 #
 * Gentoo, ebuild, thanks to [scsi](https://github.com/scsi) and [paar](https://github.com/paar)
  * https://github.com/microcai/gentoo-zh/tree/master/app-i18n/hime
  * Manual: http://code.google.com/p/gentoo-taiwan/wiki/GentooZhOverlay
 * Debian/Ubuntu apt, thanks to [Tetralet](https://github.com/Tetralet)
  * deb http://debian.luna.com.tw/debian ./
  * deb http://debian.luna.com.tw/ubuntu ./
 * Exherbo [Unofficial] (http://git.exherbo.org/summer/packages/inputmethods/hime/index.html)
  * cave resolve -x hime
 * Ubuntu [daily build ppa] (https://code.launchpad.net/~hime-team/+archive/hime), thanks to [Rex Tsai](https://launchpad.net/~chihchun) （目前(2012/11/05)暫時無法正常運作 by Vdragon）(版本過舊，請使用 ubuntu 內建版本，或是 http://debian.luna.com.tw/ 版本。)
  * apt-add-repository ppa:hime-team/hime
  * deb http://ppa.launchpad.net/hime-team/hime/ubuntu precise main
  * deb http://ppa.launchpad.net/hime-team/hime/ubuntu oneiric main
  * deb http://ppa.launchpad.net/hime-team/hime/ubuntu natty main
 * openSuSE [11.4/12.1/Factory/Tumbleweed] repository, thanks to [MargueriteSu](http://zh.opensuse.org/User:MargueriteSu)
  * sudo zypper ar -f http://download.opensuse.org/repositories/home:/opensuse_zh/openSUSE_12.1/ opensuse_zh
  * sudo zypper ref
  * sudo zypper in hime hime-qt4-immodule hime-gtk3-immodule hime-anthy hime-chewing hime-icon-themes hime-tables
  * Change openSUSE_12.1 to openSUSE_11.4/openSUSE_Factory/openSUSE_Tumbleweed.
  * Same hierarchy as Luna instead of Debian. no qt3-immodule, since SuSE do not need it. 
 * Fedora prebuild binary
  * （現在應該無法使用 by Vdragon 2012.07.27）[fc16.0.9-20111229git27f986c0 i686 x86_64](http://koji.fedoraproject.org/koji/taskinfo?taskID=3610161)
 * Archlinux
   * please install `hime-git` in [AUR](https://aur.archlinux.org/packages/hime-git/), thanks to [@xatier](https://github.com/xatier)
   * `yaourt hime-git`
 * Mageia official  
  * （查無此頁 by Vdragon 2012.12.27）http://sophie.zarb.org/rpms/e8823a9dd33b2a2e21e5221922df10ba
  * 根據不同的硬體到官方mirror mageia 5 x64 在此（2016/7/28 by Shelandy）
http://sophie.zarb.org/search?search=hime&type=fuzzyname&deptype=P&distribution=Mageia&release=5&arch=x86_64
 * Slackware
   * Please install [libchewing](http://slackbuilds.org/repository/14.1/libraries/libchewing/?search=libchewing) first, thanks to Guan-Zhong Huang.
   * Download [hime.tar.gz](http://slackbuilds.org/repository/14.1/system/hime/?search=hime) and install, thanks to [YuLin Wu](https://github.com/drm343)