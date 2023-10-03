ToDos:
- Kick detected as base site and not kick?!
Done.

- command queue, to prevent command overrides.
Done.

- Viewport smaller to see screen even if cookie banner not disappearing
Zoomback works, but too much of the site shown (small viewport could trigger bot detection)

- With token spawn big for chat, without spawn small
Done. Was already implemented.

- double browser tab for webshare and the GitHub tutorial#
Done.

- Pyinstaller --windowed option to build macOS doubleclick executable

- increase timeout (kofi supporter request)
Done. Doubled on retry.

- build auth_token + proxy pairs -> https://github.com/jlplenio/crude-twitch-viewer-bot/discussions/152#discussioncomment-6526221
Done.

- clicking destroy one instance multiple e.g. 3 times, sends all commands to the latest and not e.g. last 3

- manually set refresh timer to save resources

- specify ads are not to be talked about
This project was established to contribute to open-source collaboration and showcase the educational value of reverse engineering. Although its primary purpose is for learning and understanding, users must be aware that altering viewer metrics on platforms such as Twitch violates their Terms of Service and could lead to legal repercussions. We urge users to engage with this tool responsibly. Misuse is solely at your discretion and risk. Discussions promoting illegal activities will be promptly removed.


- FAQ with e.g. raids explanation and tunnel error -> try with empty proxy_list txt



- check for phone verification banner, when trying to chat -> info in submenu (kofi supporter request)

- light-weight instances spawning
- give option for random auth_token selection on instance spawn

- do not use websocket irc, use python irc with auth_token. for reading chat, feedback if message sent and login confirmation.
- check established websocket via readyState == 1

- https://googlechromecast.com/enable-google-chromes-high-efficiency-mode-and-battery-saver-mode/
- Unmute and tabbing

- Add Login and "Get Proxies" tab

- User/pass Login via requests or via form https://playwright.dev/python/docs/release-notes#locators
- New Relic usage logging
- Build after lint/black/pytest pass
- dev_release_branch

- Rebuild GUI with https://github.com/TomSchimansky/CustomTkinter/wiki/CTkTabview