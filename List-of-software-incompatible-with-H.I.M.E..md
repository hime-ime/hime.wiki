# 跟 H.I.M.E. 有不相容問題的軟體清單 #
通常這些問題都是對方軟體沒有處理好鍵盤事件所導致的軟體缺陷(bug)，敬請協助建檔(file)軟體缺陷報告(bug report)至對方軟體上游的軟體缺陷追蹤系統(bug tracker)  
至於對方會不會修…就不是我們能干涉的囉 :D  

* Code::Blocks (吃掉Ctrl-Space、Enter)  
 * Code::Blocks不能輸入中文哭哭 [issue #100](https://github.com/hime-ime/hime/issues/100)
 * http://developer.berlios.de/bugs/?func=detailbug&bug_id=10115&group_id=5358
* aMule (吃掉enter)  
 * https://github.com/hime-ime/hime/issues/248
 * 尚未於upstream的bug tracker建檔程式缺陷報告
* Gnome 3 (search bar 不讓輸入區出現、跟輸入法一起吃掉Enter)
 * https://github.com/hime-ime/hime/issues/244
 * https://bugzilla.gnome.org/show_bug.cgi?id=669080  
* <del>totem 3.0.1 （吃掉(Ctrl-)Space）</del>
 * <del>https://github.com/hime-ime/hime/issues/323 </del>
 * <del>https://bugzilla.gnome.org/show_bug.cgi?id=672774 </del>
 * Fixed in totem 3.4.0 : Don't handle Ctrl+Space (which is used for IM switching)
* Nautilus 3 （輸入區的位置會擋到編輯檔案名稱的text box）
 * https://github.com/hime-ime/hime/issues/222
 * 尚未於upstream的bug tracker建檔程式缺陷報告
* Pidgin（吃掉Page Up/Down）
 * https://github.com/hime-ime/hime/issues/91
 * 尚未於upstream的bug tracker建檔程式缺陷報告
* Adobe Flash（無法啟動輸入法）
 * https://github.com/hime-ime/hime/issues/324
 * 尚未於upstream的bug tracker建檔程式缺陷報告
* Empathy 0.9.9-1 (Ubuntu 12.04 amd64)
 * 尚未於H.I.M.E.的bug tracker建檔程式缺陷報告
 * 尚未於upstream的bug tracker建檔程式缺陷報告
* Git GUI（有一定機率無法使用輸入法）
 * https://github.com/hime-ime/hime/issues/330
 * 尚未於upstream的bug tracker建檔程式缺陷報告
* xchat-gnome （會吃掉上、下方向鍵）
 * https://github.com/hime-ime/hime/issues/332
 * 尚未於upstream的bug tracker建檔程式缺陷報告
* Ubuntu 12.04 Unity 3D 搜索列 （H.I.M.E.無法獲得key event）
 * https://github.com/hime-ime/hime/issues/336
 * https://bugs.launchpad.net/ubuntu/+source/unity/+bug/973808
* <del>Telegram Desktop v4.8.0-v4.8.2 (應用程式無法啟動)</del> [issue 770](https://github.com/hime-ime/hime/issues/770) 感謝 mingtsay 的回報 (fixed in v4.8.3)