!tested on fedora16

Prerequisite:

    # yum groupinstall "Development Tools"
    # yum install rpm-build rpmdevtools gtk2-devel libXtst-devel
    # (optional) yum install libchewing-devel gtk3-devel qt-devel anthy-devel
    $ rpmdev-setuptree

Build:

    $ git clone git://github.com/caleb-/hime.git
    $ cd hime/
    $ ./distro/fedora/gen-rpm

RPM files located at `~/rpmbuild/{,S}RPMS`

Install:

    $ cd ~/rpmbuild/RPMS
    # rpm -ivh hime-*.rpm
    $ imsettings-switch hime

if /usr/share/hime/table/pin-juyin.xlt conflict

    # rpm --force --replacepkgs -Uvh hime-*.rpm
