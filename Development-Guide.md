# workaround to show following header #
# 開發指南 #
 1. Development Policy (or Spirit)
   * [KISS](http://en.wikipedia.org/wiki/KISS_principle)
 * Obtain Source
   * git clone https://github.com/hime-ime/hime.git
   * [Download tarball](https://github.com/hime-ime/hime/downloads)
 * Developer's Guide (Documents)
   * [Submit pull request for only latest commit](http://stackoverflow.com/questions/5256021/submitting-github-pull-request-for-only-latest-commit)
 * Setup a Development Environment
   * GTK+ 2.x (recommends, you may also use GTK+ 3.x only)
   * libXtst
   * pkg-config
   * GTK+ 3.x (optional), If you want GTK+ 3.x to be default UI toolkit, GTK+ 2.x will be optional.
   * Qt 3.x (optional), note that you *NEED* a immodule patched Qt 3.x.
   * Qt 4.x (optional)
   * anthy (optional)
   * libchewing (optional)
 * How to Test HIME
   * Invoke Second HIME Instance for Testing Purpose
 * Debug
   * [Run hime without installing](https://github.com/hime-ime/hime/blob/master/distro/dev-tools/scripts/test-hime): Just "./configure ; make ; distro/dev-tools/scripts/test-hime"
   * Debug Message
   * Log File
   * Debugging with GDB
 * Recommended Coding Conventions
 * Contribute Patch or Other Materials
   * Fork HIME and Send Pull Request
   * [How to send patch to hime](How-to-send-patch-to-hime)
 * [Working with Git](Working-with-Git)