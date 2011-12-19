* 唔，這幾天大家都習慣把 TODO 扔到 issue 去了。issue 是比較方便點。

* Build & Installation
  * rewirte configure script <- 目前解決 Qt moc detect 問題了，常用 autotools 參數相容性問題也解決了。
  * fix compilation warning <- 漫漫長路…

* Development
  * coding style
  * documentation
  * replace eggtrayicon with gtk_status_icon.

* Misc
  * Merge README and README.html
  * Review Tsin database (檢查詞庫是否有 錯字/錯音/錯詞/罕用詞) <- 目前為止沒人想做 XD

* 整理 tarball release 檢查事項
 * [相關討論](https://github.com/caleb-/hime/issues/25)
 * 不知為啥 caleb- 和其馬甲都無法 upload file to github, 慘。幸好其它有權限的人可以 upload 。

* Review
  * check http://calno.com/gcin2hime.diff and make sure we did not break anything
  * 沒有認真看完，不過當初差不多全是 sed 幹的，所以我蠻有信心應該是沒啥問題。過陣子把這條 TODO 幹掉。