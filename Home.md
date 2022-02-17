📍📎  —  TIPS — 📎📍

1️⃣ Enable _double_space_click_first_suggestion_, double tap on keyboard spacebar and tui will simulate a click on the current first suggestion

2️⃣ run `cal` to view the calendar for current month.
You can use "cal 2021" or "cal 01 1998" to view specific calendars

3️⃣ Even though there is a TUI-Expert + Termux Exported available for this, if you have installed **TEL:api** (for first), **TEL** (and you have completed the installation with `tel-setup` from TEL) and you are **rooted** then export Termux user bin folder into the PATH from T-UI:<br>
`export PATH=$PATH:/data/data/com.termux/files/usr/bin/`

Type in `su` to get sudo access;
now you can use all commands of Termux bin folder from T-UI!

This needs to be done for every session like if TUI app re-launchs or the phone is rebooted etc.. so you can just add an **alias** called init as failsafe: <br>
`alias --add init export PATH=$PATH:/data/data/com.termux/files/usr/bin/:/data/data/com.termux/files/usr/bin/applets`

🔍 even if you do not have root privileges, you can still execute some TERMUX commands, following guide at this link (remove the white space after the first dot): github. com/v1nc/T-UI-Expert/wiki/Termux-integration 
At point 4 you have to install TEL: api  (u have to install it before TEL!) and TEL instead, the rest of the guide is correct.
Compared to the guide described above (using the su command), in this case - at least on my device - I need to have TEL running in the background in order to use termux commands, using the following syntax:
termux COMMAND
