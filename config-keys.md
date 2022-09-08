The following keys can be manually added to your `config.txt`. These are generally features that change how the script functions, more similar to user-specific settings rather than the command line arguments which may get changed each time the script is run.

If you'd like to request support for a feature that can be enabled/disabled with an optional key, please create a [GitHub issue](https://github.com/frozenpandaman/splatnet2statink/issues/new).

### Supported keys

* `ignore_private`: Ignores all private battle results and does not upload them to stat.ink. To enable, set to `true`.
* `app_user_agent`: Overrides the default user agent used in SplatNet requests. Should specify a mobile web browser.
* `app_timezone_offset`: Overrides the `x-timezone-offset` header used in SplatNet requests.
  * This value should equal your UTC time offset × -60, e.g. Japan is UTC+9: `9 * -60 = -540`; Hawaiʻi is UTC-10: `-10 * -60 = 600`.
  * Appears in SplatNet result images that are uploaded to stat.ink. The default value is calculated using the system timezone.
