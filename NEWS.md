<p align="center"><b>English</b> · <a href="NOVEDADES.md">Español</a></p>

# What's new in Sillar

What changes in each version and why, with the newest first. The first public version is on its way: until then, these are the versions that led to it.

**How to read the numbers.** In 1.10.2, the 10 grows when there are new features and the 2 when there are only fixes. New features are gathered and arrive together. A fix for something that stops you from playing does not wait.

## 1.16 · December 25, 2026

### New

- **Bring your modpack.** Export it from CurseForge or Prism Launcher, choose the zip in **Import a server or modpack** and Sillar builds the server with the right version of Minecraft, loader and mods. It turns off the mods that only work in the game and does not touch your original modpack. With a zip from CurseForge, the mods have to be installed on that same PC, because the zip brings the list and not the files. If one is missing, it tells you before creating anything.
- **A guide for your first server.** It points at where to click, from creating it to checking that your friends can join. Skip it whenever you want and find it at the end of **Help**.
- **Summary of the session.** When you stop the server you see who played, for how long, how many times they died and what advancements they earned.
- **The real face of each player.** It comes from their skin. To show it, Sillar asks Mojang about the name of the player. [What is asked and what is kept](https://sillar.sillar-cloud.workers.dev/privacy.html).
- **Turns with friends shows the address of whoever has the server.** Before, you had to ask for it. Now it is there, ready to copy, and it travels encrypted.
- **Restart from the panel**, next to **Stop**.

### Changed

- Each server without its own picture has a banner embroidered with its initials. Before, several looked too much alike.
- The background of the servers follows the color of the theme.

### Fixed

- **Sillar Pro flickered.** When the text changed, the page moved and the drawing was created again. Now everything has its fixed place.
- **Fix and start did not recognize some mods on Forge 1.20.1.** They are mods that only work in the game and that Forge reports in another way. Now it finds them and turns them off.

## 1.15 · December 24, 2026

### New

- **Friends.** Sign in with your Discord account, add your friends by their username and see who is online, which server they have on and what address to join with. Sillar tells you when a request arrives.
- **You choose what is seen.** At first none of your servers are shared. You pick the ones you want and only the friends you accepted see them. You can also appear offline, block someone and delete your account with everything that was kept.

The account is optional and everything else works without it. It uses Discord so that no passwords or emails are kept: only your name and picture arrive. [What is kept about you](https://sillar.sillar-cloud.workers.dev/privacy.html).

## 1.14 · December 24, 2026

### New

- **The server can turn itself off when nobody is there.** Choose after how many minutes and what comes next: it starts again when somebody joins, as it already did, or it stays off until you start it.
- **Your friends know when it is off.** If you turn on **Tell your friends when it is off**, it shows as offline in their list and, if they try to join, Minecraft explains what is going on. Before, they saw a connection error and could not tell whether the address was wrong. If you share the server in turns, the message says who has it.

Both are in **Settings**, under **When nobody is playing**, and need Sillar to stay open. A mistyped address still shows the usual error of Minecraft, because that connection never reaches your computer.

## 1.13 · December 24, 2026

### New

- **Check whether your friends can join, from the internet.** An outside service, mcstatus.io, tries to reach your server the way a friend would, and Sillar tells you whether it did. It only gets your address when you choose **Check from the internet**.
- **Connection shows the whole way**, from your friend to the server, and marks where it stops.
- **Help.** It has answers to what is most common and a place to report a problem with the details needed to solve it. Before sending them you can see what they say, or leave them out.

### Changed

- Players have a face, always the same one for each name. It is not their skin.
- **Backups** and **Tasks** of each server also show the wall and the sky of the next 24 hours.
- Empty pages say what goes there, and folders and files have their own icons.
- The diagnostics are downloaded from **Help**.

### Fixed

- **A notice made the port look closed.** When the router did not answer over UPnP, Sillar said that it could not tell whether the port was open, and left it there. Many routers do not answer and still let people in, for example if you opened the port by hand. Now it explains this, and you can check.

## 1.12.1 · December 24, 2026

### Changed

- **Each server has its banner.** It is its icon in the menu and in the lists, and it waves while the server is online. The places made of blocks were everywhere and got in the way: now they are only on the main screen and while a server is being created.
- **The light over the stone is back.** Version 1.12 had taken it away. It follows the mouse next to the **Start** button, and one stone lights up for each player.
- **Tasks shows the sky of the next 24 hours**, with the banner of each server at the time of its task.
- **Backups shows a wall** where each stone is a backup, in the color of its server and wider the more it weighs.
- **Animations have their own switch** in Preferences. Before, Sillar only did what Windows said.

### Fixed

- **The chimney of the cabin floated.** It started one block above the roof. Now it comes out of it and gives off smoke, and an automatic test checks that nothing is left in the air in any place.
- Players no longer stand on the water.

## 1.12 · December 24, 2026

### New

- **Sillar has a new face.** Each server is a place made of blocks: a cabin, a lighthouse, a mine. Its windows light up with it, the players stand on it and, if something fails, it lies in ruins. While it is created, you see it being built. Every page changed to go with it.
- **So does the web page.** Write a name and see which place it gets, or try how the relay between two friends will work.

### Fixed

- **Some names kept the server from opening.** Sillar used the name of the server for its folder. Paper and Purpur do not run in a folder with `!` or `+`, nor Forge in one with `;`, `[` or `]`, so "Survival+" or "[SMP] Home" failed without saying why. Now the folder is made without those signs, and the name that you see does not change.
- **No server opened for people who use another alphabet.** Java cannot run in a folder with letters that the language of Windows does not have. If your user name has them, Sillar keeps the servers in `C:\Sillar`. Whoever already had servers keeps them where they were.
- **Sillar blamed the internet for problems of Windows.** A file blocked by the antivirus showed up as a lost connection. Now each message says the cause, and an unexpected one shows the exact reason.
- **An antivirus that inspects secure connections** can keep Java from downloading. Sillar recognizes it and says what to change.
- **Creating a server could fail because of a moment.** If the antivirus was looking at the new files, Sillar gave up. Now it waits a few seconds.
- **If Sillar could not open, nothing showed up.** Now there is a notice with the reason.

## 1.11.3 · December 24, 2026

### Fixed

- **No server could be created on a new computer.** Every server needs Java, and Sillar downloaded it from Adoptium. On December 24, Adoptium closed that service while it looks into a security incident, and creating a server stopped at the first step. Now Sillar downloads it from Azul, another company that publishes Java for free, and checks that each download arrives whole and unchanged. The Java that you already had is not touched.
- **A server that could not be created seemed impossible to remove.** The button was hidden in its page. Now the list has **Remove from the list** and says what failed.
- **The message blamed your internet.** When the site that Sillar downloads from fails, now it says so.
- **A server could ignore the order to stop.** It happened if you gave it right as the server opened. Now Sillar repeats it.

### New

- The **Sillar Pro** page shows what it will have. It is not on sale yet.

## 1.11.2 · December 24, 2026

### Fixed

- **Someone with a banned IP address could join a server that slept.** When waking it, Sillar checked the banned names but not the addresses, and the server could not notice because that person reaches it from your own computer. Now Sillar checks both lists before starting it, and no longer counts bans that have ended.
- **A server could say "Asleep" when nobody could join.** It happened if another program had its port. Now it shows as off, with a notice and the button to use another port, and it goes back to sleep by itself once the port is free.
- **A port of the router could stay half open.** Phones need two permissions in the router. If the second one failed, the first one stayed open. Now Sillar closes it, and tries again if the router does not answer.

### Good to know

- To ban someone use their name, with **Ban** or `/ban`. With `/ban-ip`, whoever joined while the server slept shows up with the address of your computer, and you would ban everyone who joins that way.

## 1.11.1 · December 24, 2026

- **The main screen makes use of wide windows.** Its content had a maximum width and stayed on the left, with the other half empty. Now the servers take the free space, and the news are on the right. The lists of tasks and backups use the whole width too.
- **Support** opens the page with the ways to help Sillar in the browser.

## 1.11 · December 24, 2026

### New

- **The server sleeps when nobody plays.** After the time that you choose without players it goes off, and your computer rests. It stays on your friends' list: when one of them joins, Sillar starts it, and that person waits connected, without Minecraft dropping them.
- **Friends on a phone or tablet.** One button installs Geyser and Floodgate, and they can join with Minecraft Bedrock. Each server gets a port of its own for it.
- **Pass the server to a friend.** If you will be away, Sillar saves the whole server to a file and your friend goes on in theirs. Meanwhile it cannot be started here, so that there are not two different worlds. When it comes back, Sillar tells you if the file is older than what you have, and makes a backup before replacing anything.
- **A live map of the world.** The world in 3D, with where each player is, inside Sillar or in the browser. It uses BlueMap.
- **Notices on a Discord channel** when the server starts, stops or falls asleep, and when someone joins or leaves.
- **News of Sillar** on the main screen.

### Good to know

- To sleep and wake up, Sillar has to stay open, even if only next to the clock. People on phones cannot wake the server.
- Phones take the address and the port in separate fields. From another network, that port has to be open on the router.
- Xbox, PlayStation and Switch do not let you write the address of a server.
- The map uses the processor while it is drawn for the first time. Backups leave it out, because it can be drawn again.

## 1.10 · December 24, 2026

### New

- **The wall lights up when a server opens.** The light runs over the stones from left to right, so you notice it without reading the console. The pointer lights them too, like a torch.
- **Themes spread over the window** from the one that you choose, and servers fall into place when you open the list.
- Sillar looks for new versions on this page.

### Good to know

- Nothing keeps moving once an animation ends, so that Sillar does not take power from your game.
- If animations are off in Windows, they are off in Sillar too.

## 1.9 · December 24, 2026

### New

- **Six colour themes:** Stone, Copper, Cherry, Amethyst, Lapis and Graphite, each in light and dark and with a preview.
- **Updates from the window of Sillar,** or by itself if you let it. The servers that are online stay on. Each update is signed, and Sillar refuses one that is not ours or that arrived damaged.
- The installer has a new look, in stone and gold.

### Fixed

- **Choosing light or dark did nothing if Windows was set to the other one.** The tool that prepares the styles replaced the colours with a version for old browsers, which only listens to Windows. Sillar now keeps the original ones, and a test checks the four combinations.

## 1.8 · December 24, 2026

### New

- Your Discord profile also shows when a server starts or stops, and what you are doing in Sillar while its window is open.

## 1.7 · December 24, 2026

### New

- **Sillar on your Discord profile:** the server that is online, how many people are playing and since when. The address is never shown, and you can turn it off in Preferences.

## 1.5 · December 20, 2026

### New

- **A menu for each server,** to copy it, change its icon, open its folder or put a shortcut on the desktop.

### Fixed

- **Sillar closed when you chose a picture for the icon.** There were two causes. The window took a timer of the Windows file dialog for its own, the one that closes it. And when the dialog gave the focus back, a refusal of the browser inside the window ended the program. Sillar now tells its own timer apart, and that refusal no longer closes anything.
- A right click, or a link opened with Ctrl, could open a browser window with an address bar. Every page now stays in the window of Sillar.

## 1.4 · December 20, 2026

### New

- **Its own window.** Sillar no longer borrows one from the browser. A menu at the left leads to every server, and to the tasks, the backups and the search of all of them.

## 1.3 · December 20, 2026

### New

- `server.properties` can be edited with controls that explain each setting, or as text.
- The main page shows what needs attention, the next tasks and the memory and disk that are left.

## 1.1 · December 20, 2026

### New

- **Servers that repair themselves.** If a server does not start, Sillar reads why and fixes it, as many times as it takes: mods that are missing or do not belong, Java or memory. If a mod has to be downloaded by hand, it gives you the link.

## 1.0 · December 19, 2026

### The beginning

- Create and import servers of six types, with their console, players, files and settings.
- Mods, plugins and modpacks, backups that are checked, scheduled tasks and other devices at home.
