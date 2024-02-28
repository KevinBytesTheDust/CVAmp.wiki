- save settings for future startups
- site support for chzzk.naver.com for kofi supporter (lower quality select and status boxes support)
- low-cpu mode breaks the chat functionality?
- Restart timer range selection in GUI, increase interval in between -> less cpu, but more ram leak is ok
- screenshot with low cpu option: reenable video player for screenshot and then disable again (to see e.g. error message or buffering)
- Check if network error #2000 "click here to reload player" is on-screen. Try 3 times and then back off.
- shutdown detected instances, checkbox
- test with edge to see what breaks
- raid fix
- auto follow
- Fix the Linux version for ko-fi supporter. Pyinstaller is the culprit.
- Status refresh on different timer in options tab, with tooltip "resource saver". 
- dark mode gui

- taskbar icon

- persistent config and config tab

- use prime sub

- restart problematic instances with new proxy

- simulate fluctuation in viewer numbers by stopping and starting some instances

- Pyinstaller --windowed option to build macOS doubleclick executable

- clicking destroy one instance multiple e.g. 3 times, sends all commands to the latest and not e.g. last 3

- manually set refresh timer to save resources, have commands on a different timer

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

- Do not rebuild GUI with https://github.com/TomSchimansky/CustomTkinter/wiki/CTkTabview, because pyinstaller -onefile not supported