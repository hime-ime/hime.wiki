# workaround to show following header #
# 待辦事項 #
* 新的 TODO 盡量扔 issue 去吧，這裡反正沒人看 XD

* Build & Installation
  * Rewirte configure script <- 已大致解決 Qt auto-detect 問題，也大致相容 autotools 行為了。
  * Fix compilation warning <- 漫漫長路…
  * CI <- 目前至少 Arch / Debian 有簡單的 XD

* Development
  * Coding style <- 已套入clang-format
  * Documentation
  * Replace eggtrayicon with gtk_status_icon. <- 已取代。
  * 讓 hime 直接吃cin
  * 讓 hime 自動抓到 gtab, 不需要修改 gtab.list 就出現在選單裡

* Misc
  * 提供使用手冊
  * Review Tsin database (檢查詞庫是否有 錯字/錯音/錯詞/罕用詞)