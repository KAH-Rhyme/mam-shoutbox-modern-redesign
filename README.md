# 💬 MaM Shoutbox Modern Redesign

![Version](https://img.shields.io/badge/version-1.9.2-4475e9) ![Licence: MIT](https://img.shields.io/badge/licence-MIT-green)

A clean, modern chat view for the MaM shoutbox, in dark or light.

**[Install userscript](https://raw.githubusercontent.com/KAH-Rhyme/mam-shoutbox-modern-redesign/main/mam-shoutbox-modern-redesign.user.js)** · [Report a problem](https://github.com/KAH-Rhyme/mam-shoutbox-modern-redesign/issues)

This userscript restyles the shoutbox into a modern chat layout: neat columns for time, name and message, replies shown above the shout they answer, and readable name colours. It only changes how the shoutbox looks and behaves in your own browser. Shouts are still sent by MaM's own controls, and the script makes no network requests of its own.

It also adds click-to-jump replies, highlights for your name, and a touch-friendly full-screen mode for phones. Everything can be switched on or off from a Settings button in the shoutbox.

Screenshots are in the script's thread on the MaM forums.

## Installation

1. Install a userscript manager such as [Tampermonkey](https://www.tampermonkey.net/).
2. Click **[Install userscript](https://raw.githubusercontent.com/KAH-Rhyme/mam-shoutbox-modern-redesign/main/mam-shoutbox-modern-redesign.user.js)** and confirm in your userscript manager.

No special permissions are needed (`@grant none`). Updates install automatically through your userscript manager.

Works on current Chrome, Edge, Firefox and Safari. Mobile view has been tested on Android; iPhone feedback is very welcome.

> [!WARNING]
> **Custom CSS isn't supported.** If you use custom CSS on your MaM account (Preferences → Style), especially CSS that changes the shoutbox, it may clash with this script and make things look wrong, particularly in Mobile view. If something looks broken, try removing your custom CSS before reporting a problem.

## ✨ Features

- **Modern layout:** time, name and message sit in tidy columns, and the name column widens to fit the longest name. The @ / quote / ✉ buttons stay hidden until you hover over a shout, and they never cover the text. ✉ sends the member a PM (in a new tab). On your own shouts they're quote / ✎, and ✎ edits the shout for as long as MaM lets you. Prefer MaM's ⋮ menu? Switch it back on in Settings (staff always have it).
- **Dark or light:** the shoutbox matches your MaM theme automatically, or you can choose Dark or Light in Settings.
- **Edited shouts** are marked "(edited)". Hover over it to see when (tap it on a phone).
- **Clickable replies:** quotes are shown as a reply line above the shout. Click it to jump to the original shout, which briefly lights up.
- **Highlights:** shouts that mention your username (or any words you choose) get a red tint, including replies to you.
- **Formatting:** an **Aa** button in the message box opens buttons for MaM's BBCode: bold, italic, underline, strikethrough, superscript, subscript, rainbow, colours (8 swatches or any hex code), sizes 1–6, links and images. Select text and pick a style to wrap it in the tag; pick it again to take it off, even from part of the text. Buttons for the formatting your selection already has are lit, and Ctrl/⌘+Z undoes any change. A preview just above the box shows how your shout will look whenever it has formatting or is too long to see in the box (× hides it until you send). From 1,100 characters, a counter shows how close you are to MaM's 1,500 limit.
- **Emoji picker:** a ☺ button next to **Shout** opens a searchable list of emoji, with skin tones. Search by name or keyword ("happy", "thumbs"), use the arrow keys and Enter, and Shift-click or Shift+Enter to add several. It only lists emoji your device can show, and everything it needs is built into the script, so it loads nothing.
- **Smilies picker:** a **SMILIES** button next to the emoji button opens a searchable grid of MaM's smilies, in place of the Smilies tab. Search any part of a code ("love" finds `:love073:`), use the arrow keys and Enter, and Shift-click or Shift+Enter to add several. The spaces MaM needs around a smilie are added for you. It shows MaM's own smilie images, the same ones the Smilies tab uses. Turn it off in Settings to get the Smilies tab back.
- **Tidy suggestions:** typing `@name` or `:smilie` shows MaM's suggestions in a compact list just above the message box (or edit box), kept inside the shoutbox. Smilies are shown at a readable size next to their code, and names are in their class colour when they have a shout on screen.
- **Readable names:**
  - Name colours that are hard to read on the shoutbox's background (dark or light) are adjusted only as much as needed, so they stay close to the original.
  - Hover over a name to see it in full with the member's rank.
  - Your own name is shown at the start of the message box, in your class colour.
- **Easier reading:**
  - Optional shading on every other shout (adjustable strength) and an outline on the shout under the mouse.
  - A green bar down the left edge of your own shouts, so they're easy to find.
  - Dates shown as "Today" / "Yesterday", and times without seconds (the full time is in the tooltip).
  - On desktop, the shoutbox grows to fit your browser window, or to a height you choose.
- **Keeps your place:** *Load Older* no longer throws you to the top. You stay on the shout you were reading, with a line marking where the older shouts begin. Leaving full screen puts you back where you were on the page. Whenever the newest shout is out of sight, because you've scrolled the shoutbox or the page, a **Latest** button in the corner nearest it brings it back into view, along with the message box. When you reach a shout's buttons (or tap a shout on a phone), the list holds still for a few seconds, so a new shout can't move it out from under you.
- **Full screen:** press <kbd>Esc</kbd> to leave MaM's full-screen shoutbox.
- **Mobile view (phones and tablets):**
  - A *📱 Mobile view* button opens the shoutbox full screen with a touch-friendly layout: larger text, name and time above each message, and a message box that stays above the on-screen keyboard.
  - Tap a shout to show its buttons and the member's rank and title, and tap a time to see it in full.
  - If you pinch-zoom in by mistake, a *Reset zoom* button brings you back.
  - The Aa, SMILIES and emoji buttons fold into one **+** button, leaving room to type.
  - The normal page is fitted to your screen when it loads.
- **Works with your MaM settings:** supports newest-at-top or newest-at-bottom order, country flags on or off, and the message box at the top or bottom.

## ⚙️ Settings

Click **⚙ Settings** at the right of the shoutbox tab bar. Settings are saved in your browser and apply straight away.

| Section | Options |
| --- | --- |
| **Shouts** | Theme: Auto (matches your MaM theme), Dark or Light, shoutbox height: fit to window, MaM default, or custom (desktop only), shade every other shout (a slider from Off to 6%), outline the shout under the mouse, mark your own shouts, divider after Load Older, MaM's ⋮ menu in place of the ✉ / ✎ buttons (staff always have it). |
| **Names & Times** | Country flags (also needs flags on in your MaM preferences), rank & donor icons, fix hard-to-read name colours, coloured name backgrounds, name column width (fits the longest name, or set your own), hide seconds, "Today" / "Yesterday" dates. |
| **Message Box** | Your name in the box (Auto hides it in mobile view), the buttons in the box (Aa, Smilies, Emoji: switch each on or off; Smilies replaces the Smilies tab), formatting preview. |
| **Full Screen** | Esc leaves full screen, Mobile view (on touch screens / always / never). |
| **Highlights** | Words that highlight a shout. Your username is added for you, and you can remove it. |

## Reporting problems

[Open an issue](https://github.com/KAH-Rhyme/mam-shoutbox-modern-redesign/issues) or post in the script's thread on the MaM forums.

For layout problems, use **Settings → Copy diagnostics**. It collects details about how the page is styling the shoutbox. Paste that into your report along with a description or screenshot.

If anything gets stuck repeating, the script pauses that feature and shows a notice instead of freezing the page.

## Development

The emoji list in the script is generated from [emojibase-data](https://emojibase.dev). To rebuild it (for example after a new Unicode emoji release, by changing the version in `package.json`):

```sh
npm install
npm run build:emoji
```

This only rewrites the block between the `BEGIN EMOJI DATA` / `END EMOJI DATA` markers. Nothing in `package.json` or `tools/` ships with the userscript.

## Credits

- The dark theme's colours and the general UI feel are based on thchat (MIT, © tetrahydroc and contributors).
- Emoji names and search words come from [emojibase](https://emojibase.dev) (MIT, © Miles Johnson), based on [Unicode CLDR](https://cldr.unicode.org) data (© Unicode, Inc., Unicode License v3). The full notices are in the script, above the emoji list.

> [!NOTE]
> **AI disclaimer:** AI was used significantly during development.

## Licence

[MIT](LICENCE)
