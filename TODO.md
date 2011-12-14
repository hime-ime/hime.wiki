* Build & Installation
  * rewirte configure script
  * fix compilation warning

* Development
  * coding style
  * documentation
  * replace eggtrayicon with gtk_status_icon.

* Misc
  * Rename all fake *.cpp files to *.c
  * Move all code to /src or other suitable directory
  * Merge README and README.html
  * Review Tsin database (檢查詞庫是否有 錯字/錯音/錯詞/罕用詞)
  * 整理 tarball release 檢查事項
   * 不知為啥 caleb- 和其馬甲都無法 upload file to github, 慘。幸好其它有權限的人可以 upload 。
   * 除了 v0.9 為了押時間沒 sign, 以後的 release tag 都應該 sign 比較好？
   * 凡有權限的人都可以 sign / tag release
   * official tarball 的所有檔案 owner/group 都應該是 root/root

* Review
  * check http://calno.com/gcin2hime.diff and make sure we did not break anything
