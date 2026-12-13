# TuxCheck

A simple Path of Exile 2 price checker for Linux on KDE Plasma Wayland. Hover an item in game, press **Ctrl+D**, and a popup shows what it sells for on the official PoE 2 trade site.

## Why does this exist?

Made out of necessity.

I've been having problems with PoE price checkers on Linux for years, especially under Wayland. With the release of PoE 2 1.0, I tried getting several existing price checkers working, and NONE of them worked reliably for me.

After hours of troubleshooting, I finally got fed up. As a last-ditch effort, I vibecoded my own from scratch, and to my surprise, it actually worked.

If you don't have problems with existing price checkers, this probably isn't for you. Hell, I wasn't even going to share this with anyone. This GitHub repository was originally just a convenient way for me to manage my own files and updates.

But if you're like me and struggle to get price checkers working reliably on Linux under Wayland, you might as well give this a shot. It might work for you too.

The goal is to provide the core price-checking functionality you're already accustomed to, while keeping everything as simple, lightweight and easy to maintain as possible.

No Windows support. No X11 support. Just a modern, lightweight, simplistic Wayland price checker.

## Requirements

- KDE Plasma 6 on **Wayland** (Plasma 5.27 may work). Other desktops and X11 are not supported.
- Path of Exile 2 in **borderless windowed** or **fullscreen** mode, with the English game client.
- x86_64 Linux. Nothing else to install: everything is inside the AppImage.

For reference, I use Arch Linux with KDE Plasma on Wayland, and it just works.

## How to run

1. Download `TuxCheck-x86_64.AppImage` from the [latest release](https://github.com/Drelvak/TuxCheck-releases/releases/latest).
2. Make it executable: `chmod +x TuxCheck-x86_64.AppImage` (or right-click > Properties > Permissions > "Is executable").
3. Double-click it, or run it from a terminal to see logs.
4. First launch only, KDE shows two prompts. Accept both:
   - **Global shortcuts**: confirm Ctrl+D (price check) and F5 (go to hideout). You can pick other keys there.
   - **Remote control / input**: allow **keyboard** (see the note below).
5. In game, hover an item and press **Ctrl+D**. Nothing appears on screen until you do.

### About the "Remote control" prompt

Don't let the name worry you. "Remote control" is just KDE's standard wording whenever an app wants to press keys for you, which is what any hotkey tool like this needs. TuxCheck only asks for the keyboard. It uses it to press Ctrl+C once to copy the item you're hovering (and, if you use F5, to type `/hideout` in chat). It can't see your screen and it can't move or click your mouse. KDE remembers your choice, so you only see the prompt once.

The tray icon (penguin) has **Select League**, **Change Hotkeys** and **Quit** on its right-click menu.

TuxCheck only sends Ctrl+C to the game and reads the item text from the clipboard. It does no memory reading, packet inspection or automation, and it obeys the trade API's rate limits.

## License

TuxCheck is free to use, but it is not open source: redistribution, modification, rebranding and selling need written permission. See [`LICENSE`](LICENSE). Please link to this page rather than re-hosting the AppImage.

Third-party components keep their own licenses. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) and the [`licenses/`](licenses) folder. The search rules and bundled stat data come from [Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2), MIT License, Copyright (c) 2020 Alexander Drozdov.

TuxCheck is not affiliated with or endorsed by Grinding Gear Games.
