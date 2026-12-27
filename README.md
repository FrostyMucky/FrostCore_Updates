# FrostCore

A desktop shell for Windows. This is where FrostCore looks for its updates.

**[Download FrostCore 0.18.0](https://github.com/FrostyMucky/FrostCore_Updates/raw/main/FrostCore_0.18.0_x64-setup.exe)**

Already have it? Open the FrostCore window, go to Updates and press **Check for updates**.

## What’s new

**0.18.0** (2026-12-27)
- The bar is three pieces of glass now, and the middle one is the notch. Point at it and it pours open
- In the notch: music, messages, clipboard, the volume of each app, reminders and your widgets
- Reminders: type something like “bins out 19:30” or “call Sam tomorrow 9am”. It’s the only thing that opens the notch by itself
- New messages are only a dot on the notch until you look. Windows asks you first, under Privacy, Notifications
- Fixed: the Windows key could still open Start when you hadn’t clicked on anything yet
- You can turn the notch off under Bar and dock in Settings, and make tabs of your own as plugins

**0.17.2** (2026-12-27)
- Uses a lot less memory: FrostCore’s windows share one process, and menus give back what they drew with once they’re closed

**0.17.1** (2026-12-27)
- Fixed: the Windows key could open Windows’ Start menu, or the wrong FrostCore menu, after locking your PC, leaving a game or using another app’s shortcut
- The Windows key works from keyboards shared by Mouse without Borders, Parsec and remote desktops
- Updating puts FrostCore back in the Start menu if its shortcut has gone missing
- The FrostCore window is called Settings now

**0.17.0** (2026-12-26)
- Widgets on your desktop, in frosted glass and your wallpaper’s colours: clock and weather, this PC, to do, and music
- Right-click one to arrange them. They snap to the edges, the middle and each other
- Turn them on and off under Widgets in this window
- FrostCore hides the Windows taskbar by itself now, on every screen, so you don’t need Windhawk. It comes back when FrostCore closes
- Widgets are plugins too, so you can make your own: use "surface": "widgets"

**0.16.3** (2026-12-23)
- Choosing a wallpaper folds the carousel away to your desktop, then sweeps the new one in from the right once it has loaded
- No more stretched, blurry picture between wallpapers
- If a wallpaper is slow to load, it says so, and any key or click skips the wait
