## 前期準備<br />Preparation
### 移除以任何其他方式安裝的 HIME 輸入法
為了避免發生 HIME 開發者也無法預期的問題，請先將先前無以此方式安裝的 HIME 輸入法移除。

### 取得 HIME 的原始程式碼<br />Acquire HIME's sourcecode
請至 HIME 的 GitHub 網站下載 HIME 的原始程式碼封存檔，將其解壓縮後留待後續步驟使用  
Please download HIME sourcecode archive from Github site, extract it and made it accessible on further steps.

### 安裝建構 HIME 所需的東西（需要以 root 身份執行）<br />Install dependencies ( require superuser privilege )
注意：所有以 $ 或 # 開頭的內容皆需在終端機(terminal)中執行，如需協助請上網搜尋相關資訊！  
Note: All content prepended with '$' or '#' needed to be executed in a terminal, please search on net for related information for help!

    # apt-get install build-essential debhelper libxtst-dev

使用 Gtk2 函式庫來建構 HIME 的話：  
Build with Gtk 2 : 

    # apt-get install libgtk2.0-dev

**或是** 使用 Gtk3 函式庫（**注意**：如果有安裝 libgtk2.0-dev 軟體包的話 HIME 預設會使用 Gtk2）：  
**or** Build with Gtk 3(**NOTE**:if libgtk2.0-dev is installed HIME will use Gtk2 by default) :

    # apt-get install libgtk-3-dev

某些模組需要（可選用）：  
Build with modules (optional) :

    # apt-get install libqt4-dev libqt3-mt-dev libanthy-dev libchewing3-dev libappindicator-dev libappindicator3-dev

* 注意：  
  Note:  
   * libqt4-dev for QT4 IM module  
   * libqt3-mt-dev for QT3 IM module  
   * libanthy-dev for 日本語入力システム Anthy  
   * libchewing3-dev for 新酷音輸入法
   * libappindicator-dev for Unity tray support for Gtk2
   * libappindicator3-dev for Unity tray support for Gtk3
      * NOTE: If you installed this package but HIME's configure phase still prints Appindicator not activated means you've installed Gtk2 development package and you should install libappindicator-dev package by default.(see issue #475 for more information)

## 建構 HIME（注意：此步驟**不建議**以 root 身份執行）<br />Build HIME(Note: It is NOT recommended to use superuser privilege for this step)

gen-deb 這個程式**必須**在 hime 原始碼根目錄下被執行。  
gen-deb **MUST** be executed under hime directory.

    $ sh distro/debian/gen-deb

由程式產生的 DEB 軟體包現在應該會出現在 hime 原始碼根目錄的上一層目錄。  
The generated DEB package should now locates at the parent directory of hime.

## 安裝 HIME（需要以 root 身份執行）<br />Install HIME( require superuser privilege )

    # dpkg -i ../hime-*.deb