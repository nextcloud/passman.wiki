## Chrome

- Go to [chrome://flags](chrome://flags)
- Enable "Password import and export"
- Disable "Enable Material Design settings" (With material design, import / export buttons do not show up in the settings)
- Go to [chrome://settings/passwords](chrome://settings/passwords)
- Hit the Export button to get passwords as CSV files

## Firefox

Use https://addons.mozilla.org/en/firefox/addon/password-exporter/ for Firefox 56 and before.

In Firefox 57 addons do not have access to passwords anymore ([feature request tracked in this issue](https://bugzilla.mozilla.org/show_bug.cgi?id=1359182)), so they also cannot export them. Nor does Firefox provide a built-in option to export them.  ([feature request tracked in this issue](https://bugzilla.mozilla.org/show_bug.cgi?id=249801)) \*

Currently there are the following workarounds:
* Import your passwords into another browser (via their importer) and export them there.
* Temporarily [downgrade/install Firefox ESR](https://support.mozilla.org/de/questions/1190506), where you can install the add-on mentioned above.
  Tip: The passwords are saved in `logins.json` and `key3.db`. So if you do not want to mess with your main profile, you can create a new profile (just start the ESR version with `firefox -p`) and copy the files there.
* Use third-party tools, such as [this one](https://www.nirsoft.net/utils/web_browser_password.html). Of course, you have to unselect "Use master password" in the settings for this, so they are saved unencrypted and other tools can read them.

\* Note: You can vote for these issues on Bugzilla, if you want to express your support.