 * issues:
  * filename 不能寫 .gtab, 會跳 dialog 抱怨，只能寫 gtab2cin cj 之類的，不能寫 gtab2cin cj.gtab
  * 尚不支援 %dupsel
  * 建議檔尾加上 %chardef end <- hime / gcin 不需要，但 OV / oxim 好像要。總之多這一行可能可增加一點點點相容性

 * caleb- 無知的疑問:
  * gtab 沒有儲存 %ename ? <- gtab 的 spec?
  * gtab 有分 %cname / %prompt 存嗎？轉出來一律是 %prompt <- gtab 的 spec?
