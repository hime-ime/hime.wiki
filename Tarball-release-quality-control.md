 * 修改 ChangeLog 第一行，改成想要的版本號，比如 9.5.2.7 注意尾端不要留 space 或 tab
 * 執行 distro/dev-tools/scripts/make-tarball
  * 目前會自動同步 VERSION.hime 及 src/hime-version.h 並顯示出來，請肉眼檢查一下是否有誤。
  * 當你檢查完時，tarball 應該也生好了，在當前目錄下的 ../
 * 檢查沒問題的話就可以
  * git add ChangeLog VERSION.hime src/hime-version.h
  * git commit -m ' * Release 9.5.2.7'
  * git tag v9.5.2.7
  * push to github (記得要加 --tags 參數，例如 git push --tags)
   * 如果忘記加 --tags 沒關係，再 push 一次加上 --tags 參數即可。
   * v0.9 和 v0.9.9 release 時都是第一次 push 沒加 --tags XD
  * 會在 https://github.com/caleb-/hime/tags 出現 tag, 可在後方下載到 TAR.GZ
  * 此 tarball 除了多個 .gitignore 還有 dirname 不同之外，應該要和剛剛 make-tarball 生成的 tarball 100% match
  * 可以把 github 的 tarball 和 make-tarball 的 tarball 解開後 diff -Nur 檢查看看。
 * 沒問題的話就可以把 make-tarball 生成的兩個 tarball 上傳到 https://github.com/caleb-/hime/downloads
 * 感謝大家，release 正式完成。
