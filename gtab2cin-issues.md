 * issues:
  * filename 不能寫 .gtab, 會跳 dialog 抱怨，只能寫 gtab2cin cj 之類的，不能寫 gtab2cin cj.gtab

  > 預計使用短參數來做指定檔名的動作(-i, -o 之類的)。原本的做法只是為了要跟 cin2gtab 的風格接近。

  * 尚不支援 %dupsel

  > 這個我不確定我寫的有沒有問題。[gtab2cin.c L140](https://github.com/hime-ime/hime/blob/master/src/gtab2cin.c#L140)

  * 建議檔尾加上 %chardef end <- hime / gcin 不需要，但 OV / oxim 好像要。總之多這一行可能可增加一點點點相容性

  > 原本已經有加了。[gtab2cin.c L294](https://github.com/hime-ime/hime/blob/master/src/gtab2cin.c#L294)


 * caleb- 無知的疑問:
  * gtab 沒有儲存 %ename ? <- gtab 的 spec?

  > [cin2gtab.c L241](https://github.com/hime-ime/hime/blob/master/src/cin2gtab.c#L241) 可以看到被拿掉了。

  * gtab 有分 %cname / %prompt 存嗎？轉出來一律是 %prompt <- gtab 的 spec?

  > [cin2gtab.c L244](https://github.com/hime-ime/hime/blob/master/src/cin2gtab.c#L244) 因為都存到 cname 所以一開始只有回存 cname。或許兩個都填 canme 欄位？

