<p align="center"><img src="assets/tuxcheck-logo-red.png" alt="TuxCheck logo" width="160"></p>
<h1 align="center">TuxCheck</h1>
<p align="center">A lightweight, simple, modern Linux-focused Path of Exile 2 price checker for Wayland.</p>

**Latest version:** v0.1.19 ([changelog](CHANGELOG.md))

## Why does this exist?

Made out of necessity.

I've been having problems with PoE price checkers on Linux for years, especially under Wayland. With the release of PoE 2 1.0, I tried getting several existing price checkers working, and NONE of them worked reliably for me.

After hours of troubleshooting, I finally got fed up. As a last-ditch effort, I vibecoded my own from scratch, and to my surprise, it actually worked. I kept using it personally, bug fixing whenever issues arose naturally in game play, and tweaking the interface and settings to suit my needs.

If you don't have problems with existing price checkers, this probably isn't for you. Hell, I wasn't even going to share this with anyone. This GitHub repository was originally just a convenient way for me to manage my own files and updates.

But if you're like me and struggle to get price checkers working reliably on Linux under Wayland, you might as well give this a shot. It might work for you too.

The goal is to provide the core price-checking functionality you're already accustomed to, while keeping everything as simple, lightweight and easy to maintain as possible.

No Windows support. No X11 support. Just a modern, lightweight, simplistic Wayland price checker.

## Screenshots

<p align="center"><img src="assets/demo.webp" alt="Hover an item, press Ctrl+D, see prices" width="800"></p>

<p align="center"><img src="assets/mageblood-estimate.png" alt="Mageblood price check with estimated price" width="800"></p>

## Requirements

- A Wayland desktop. Tested on Arch Linux with KDE Plasma, where it just works.
- PoE 2 set to **Windowed Fullscreen** (borderless). Exclusive Fullscreen does not work.

Other Wayland desktops are untested. A few parts use KDE features (closing the popup on mouse-away or alt-tab, the hotkey and keyboard prompts), so elsewhere it may run with those missing.

## How to use

1. [Download TuxCheck-x86_64.AppImage](https://github.com/Drelvak/TuxCheck/releases/latest/download/TuxCheck-x86_64.AppImage) (always the latest version).
2. Double-click it.
3. Allow KDE's two prompts on first launch.
4. In game, hover an item and press **Ctrl+D**.

**About KDE's "Remote control" prompt:** that's just KDE's standard wording for apps with hotkeys. TuxCheck only uses it to press Ctrl+C to copy the hovered item. It can't see your screen or use your mouse.

## License

Free to use. Please don't redistribute, rebrand or sell it without permission. See [LICENSE](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).

Not affiliated with Grinding Gear Games.
