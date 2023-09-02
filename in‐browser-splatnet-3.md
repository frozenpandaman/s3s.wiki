This is a guide for enabling the use of SplatNet 3 in your browser. Due to an update in August 2023, a [userscript](https://en.wikipedia.org/wiki/Userscript) is now required to load the homepage.

### Steps

1. Install a userscript manager, such as:
   - [Tampermonkey](https://www.tampermonkey.net/) (for Chrome, Firefox, Safari, Edge, and Opera)
   - [Violentmonkey](https://violentmonkey.github.io/get-it/) (for Chrome, Firefox, and Edge)
   - [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/) (for Firefox only)

2. Run s3s (see the [readme](https://github.com/frozenpandaman/s3s#usage-) for usage) to generate an up-to-date `config.txt`. If you only want to access SplatNet and don't have a stat.ink API key, enter "skip" for this step during setup.

3. Open your `config.txt` and copy the value listed for `gtoken` (you can also [use mitmproxy](https://github.com/frozenpandaman/s3s/wiki/mitmproxy-instructions) to obtain your token manually).

4. Go to https://gist.github.com/frozenpandaman/8cd8e66757d3478f3aa3839a38ddaa1e and click the "Raw" button. Click "Install" on the page that pops up to install the "s3s Use SplatNet 3 in-browser" userscript.

3. Navigate to [https://api.lp1.av5ja.srv.nintendo.net/](https://api.lp1.av5ja.srv.nintendo.net/). When the alert box pops up, paste in your token. You'll have to do this every time you refresh the tab on the homepage of the web app. Since `gtoken`s expire every few hours, you may need to re-run s3s, reload the page, and paste in a new value every so often, in the case that the homepage displays an error.

### Changing the language

If you wish to use SplatNet 3 in a language other than English, go to `https://api.lp1.av5ja.srv.nintendo.net/?lang=xx-XX` where `xx-XX` is one of the available [language codes](https://github.com/frozenpandaman/s3s/wiki/languages).

---

Thanks to samuelthomas2774 for helping me [figure out](https://github.com/frozenpandaman/s3s/issues/140) how to fix this problem when it was introduced.