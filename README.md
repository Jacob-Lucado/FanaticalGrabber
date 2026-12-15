<div align="center">

# FanaticalGrabber

**Reveal, export and redeem your Fanatical keys without all the clicking.**

![Version](https://img.shields.io/badge/version-2.14.0-ff9800)
![Manifest](https://img.shields.io/badge/manifest-v3-107c41)
![Browsers](https://img.shields.io/badge/browsers-Chromium-66c0f4)
![Status](https://img.shields.io/badge/steam%20redeem-beta-orange)

[Website](https://jacob-lucado.github.io/FanaticalGrabber/) •
[Privacy Policy](https://jacob-lucado.github.io/FanaticalGrabber/privacy.html) •
[Install](#installation) •
[FAQ](#faq)

</div>

---

## About

FanaticalGrabber is a Chromium extension that adds a small panel to your Fanatical orders page. I built it because I got tired of clicking "Reveal Key" on every single game in a bundle.

- Reveal every key in one click
- Export keys in seven different ways
- Redeem them on Steam (beta)
- Reveals, exports and redeems run in your browser
- Linked with the free Steam Value Checker bot, it also compares prices and shows what you own

> **Note:** This is an independent project. It is not affiliated with, endorsed by, or sponsored by Fanatical or Valve. Steam is a trademark of Valve Corporation.

---

## Features

### Reveal All
Clicks every "Reveal Key" button on the page for you. Clicks are spaced out slightly so the site isn't flooded with requests, and the extension waits for the keys to appear before continuing.

### Export menu
A single **Export ▾** button opens a menu of formats. Any unrevealed keys are revealed first, so exports are always complete.

Tick **Only keys I haven't exported** in that menu and a second export contains just what is new. The extension remembers exported keys in your browser only; **Forget what I've exported** clears the list.

| Format | Extension | Notes |
| --- | --- | --- |
| Text | `.txt` | Readable report with title, date and totals |
| CSV | `.csv` | UTF-8 with BOM so Excel shows special characters correctly |
| JSON | `.json` | Includes export timestamp and key count |
| Markdown | `.md` | Table format, good for notes apps |
| HTML | `.html` | Standalone, printable page with a table |
| Excel | `.xlsx` | Written by a small built-in writer, no library needed |
| Clipboard | n/a | Copies `Game \| Key` lines, no file downloaded |

### New in 2.13
On a Steam store page, the Steam Value Checker card now also tells you:
- **Buy or wait:** "Buy now", "Leaning wait" and so on, with the main reason (how far it is above its 12-month low, and how it did in past Steam sales).
- **The next big Steam sale:** when it starts, or how long the current one has left.
- **Can I run it?** Save your PC once on the bot's dashboard (or with `/canirun`) and the card says whether your PC meets the game's minimum or recommended specs.

### New in 2.12
- **Choose games:** tick the games you want under **Choose games** and the export holds only those.
- **Every order in one export:** each order page you open and reveal is remembered in your browser. Tick **Include every order I've opened** in the Export menu and a file or clipboard export covers all of them. Clear the list on the options page.
- **Options page** (the Options link in the panel, or the extension's Details page): the export file name (`{date}`, `{time}`, `{order}`, `{count}`), the clipboard line (`{title}`, `{key}`, `{order}`, `{platform}`), order columns in exports (order number, order date, platform), and the pauses between reveals and between redeems.
- **Other languages:** Reveal All knows the button in the languages Fanatical offers. If yours isn't matched, type the button's text on the options page.
- **Humble keys (beta):** on Humble's keys page and download pages a purple panel exports the keys that are showing, and can reveal the rest after asking, since a revealed Humble key can no longer be gifted.
- **Smaller and tidier:** the 880 KB spreadsheet library is gone (the extension is about a quarter of its old size), and the panel now lives in its own shadow tree so Fanatical's styles and the panel's can't affect each other.
- **Safer batch redeem:** the dashboard page can only list or redeem your saved keys right after you click, and the extension asks you itself the first time.
- **Firefox build:** `npm run build` makes a Firefox copy in `dist/firefox`. It has not been through Mozilla's review yet.

### Steam batch redeem panel (new in 2.4)
On Steam itself the extension becomes a batch redeem tool with its own panel. On **store.steampowered.com/account/registerkey** it sits right under the form, and on every other Steam store page it is a pulsing **Batch Redeem** bar (click it to open). Both panels can be dragged anywhere by their bar or header, and remember where you put them.
- Paste keys (any text, they are picked out for you) or open a `.txt` file, check the login banner, and press **Redeem all**
- **Queue for the Steam batch redeem** in the Fanatical export menu hands your revealed keys to this panel through the extension's own storage, so keys never go to any server
- Optional **Skip games I already own**, matched by exact title for keys that came from Fanatical
- Live progress, a per-key result list and a CSV report; stops on a Steam login problem or rate limit
- **Price overlay** on Steam game pages: paste your Steam Value Checker link code in the panel and a card shows your best price, the all-time low and whether you own or wishlisted the game. Only the app number is sent.

### New in 2.5
- **Bundle check:** on a Steam bundle or package page it shows how many of the games you already own, the price per new game, and (with your link code) whether buying separately is cheaper.
- **Checkout guard:** on the Steam cart it warns about games you already own and points out ones that are clearly cheaper at another store.
- **Key vault:** every Steam-format key you reveal on Fanatical is remembered locally until it is redeemed. The dashboard's Batch redeem page lists them, prices them by title and loads them into the box. The Steam panel's Load button includes them too. Keys never leave your browser.

### Fanatical bundle and cart check (2.6)
On a Fanatical bundle page or your cart, a small card at the bottom right compares what you would pay with Steam's own prices for the games you do not own yet. It says whether the deal is worth it, and ends with "You're seeing the best deals available" when you are well under Steam. If it cannot read the cart, find the games or get prices, the card says which step failed instead of staying blank. Works when you open the cart from inside Fanatical without reloading. Needs your link code for the price comparison; only game titles are sent.

### Update reminder (2.8)
When a newer version is out, the Fanatical and Steam panels show a small notice with a **Get the update** button (or **Restart to update** once Chrome has downloaded it). **Later** hides it for three days. The extension only asks the Steam Value Checker site for the newest version number about every six hours; no sign-in, nothing about you is sent. Web Store installs also update by themselves.

### New in 2.9: the Steam Value Checker bot, built into Steam
**These features all need the extension to be linked with the Steam Value Checker Discord bot.** Without the link the extension only reveals and redeems keys. To link: sign in with Discord at [steamvaluechecker.com](https://steamvaluechecker.com/), have the bot in one of your servers, open **Library** and press **Connect the extension**. The extension tells you this itself: the toolbar icon shows a **!** until you link, and Steam store pages show a card with a **Link now** button.

- **Price check on other stores:** on a Humble, GOG, Epic or Green Man Gaming game page, a card shows the cheapest price in every store we track, the all-time low, whether you own it, and (on request) the price in other regions for comparing. Only the game title and your link code are sent.
- **Bundle check on Humble:** on a Humble bundle page, the games are priced at their cheapest in any store, minus what you own, with a plain "worth it / fair / skip" call and the price per new game.
- **Toolbar popup tools** (each runs only when you press it): add the Steam games that are free to keep right now to your account, see wishlist games on sale, sync your Steam library to the bot without an API key (works with a private profile), find spare keys for games you already own, and a spare-copy board for your server. Keys never leave your browser; the board only holds game names.
- **Region check on Fanatical:** on a Fanatical game or bundle page, a Check all regions button shows every country the key does and does not activate in, with a box to look up one country. It reads the same region list Fanatical's own box uses. **Make giveaway link** turns the result into a public page on steamvaluechecker.com that shows who can enter (it lasts 72 hours), handy for giveaway posts.
- **Automatic claiming (optional, off by default):** adds new free-to-keep Steam games to your account every half hour while you're signed in to Steam.
- **Playtest and demo badge:** on a Steam game page a green badge links to a playtest, beta or demo that is open right now.
- **Your server's games:** the card shows how many members of your server who share their library own the game, and how many are playing it right now. Only counts, only people who opted in with `/alerts share`.
- **Add to wishlist:** one click from the store page. If you turned on your public wishlist page, it shows there too (and in your stream's gift-me card).
- **Spotlight on stream:** puts the game and its price on your Steam Value Checker stream overlay for ten minutes. Make your overlay link first on the dashboard's Streamer hub.
- **Game club:** the card says when the game is this month's server pick.
- **Toolbar badge and popup:** a count of new free games, new playtests and unread bot alerts, checked every half hour. Open the popup to see them. It adds the `alarms` permission, which Chrome does not warn about.

### One-click connect (2.7)
Sign in on the [Steam Value Checker](https://steamvaluechecker.com/) dashboard (with Steam or Discord), open **Library** and press **Connect the extension**. The dashboard hands the extension its link code directly, so there is nothing to copy or paste. The code stays in the extension's own storage and is only sent to that dashboard.

### Batch redeem from the Steam Value Checker dashboard
With the extension installed (2.3+), the dashboard's **Batch redeem** page (Games menu) can redeem pasted or uploaded Steam keys using your signed-in Steam session. Log into store.steampowered.com first. Keys go page -> extension -> Steam and never reach the dashboard's server.

### Fill in what you paid (Steam purchase history)
Open [your Steam purchase history](https://store.steampowered.com/account/history) and press **Send what I paid**. The extension loads your history, reads each single-game purchase and its price, and fills in the price on games already in your Steam Value Checker library (a Steam sync's games are matched, never duplicated), then lists any it could not match and any synced games still without a price (same link code). Game and gift purchases are read; market, in-game, wallet and refunded items are ignored; cart and bundle purchases are skipped because Steam shows one total for several games.

### Retail prices for key activations (Steam licenses)
Open [your Steam licenses](https://store.steampowered.com/account/licenses/) and press **Record retail prices for my keys and gifts**. Gifted games are recorded at retail, marked Gifted (a tooltip in the Paid column) and left out of your spend and savings. Key activations have no price on Steam, so the bot records each game's retail price instead (only for games already in your library, and never over a price you already have). Only titles are sent.

### Send to Steam Value Checker
One click sends your game titles (**never your keys**) to your library in the [Steam Value Checker](https://steamvaluechecker.com/) Discord bot, with what you paid for the order. Get a link code once with `/library grabber` in Discord and paste it into the panel. The order total is split evenly across the games on the page, since Fanatical shows one total per order.

### Redeem on Steam (Beta)
Redeems your **already revealed** keys on the Steam account you're logged into.

- Only redeems keys that are already revealed. It never reveals keys on its own
- Skips keys that aren't in Steam's `XXXXX-XXXXX-XXXXX` format
- Remembers keys that were redeemed, already owned, already used, or invalid, and skips them on later runs
- Waits 3 seconds between keys
- **Stop** button to cancel a run
- Stops automatically if you're logged out or Steam rate-limits you
- Downloads a CSV report with the result for every key

> **Beta:** this feature calls Steam's own redeem endpoint, which is not an official API. It can stop working if Steam changes it. Try one or two keys first.

### Other details
- Live status panel that shows progress and the reason when something fails
- Game titles are read from more than one place on the page
- The panel collapses to a single bar
- No analytics or advertising

---

## Installation

FanaticalGrabber works on Chromium-based browsers: **Chrome, Edge, Brave, Opera, Vivaldi, Arc**. Firefox and Safari are not supported.

### Chrome Web Store
**[Add FanaticalGrabber from the Chrome Web Store](https://chromewebstore.google.com/detail/fanaticalgrabber/kmbpdeglijkfbkifilcckkeljagcdbnb)**. It updates by itself. Brave, Opera and Vivaldi can install from the Web Store too; Edge asks you to allow extensions from other stores first.

### Updating
The Web Store keeps FanaticalGrabber up to date by itself, and the panel shows a reminder when a newer version is out.

The panel footer shows the installed version. 

---

## Usage

1. Log into **fanatical.com** and open the page that lists your keys.
2. Click the orange **FanaticalGrabber** bar to expand the panel.
3. Choose an action:

| Button | What it does |
| --- | --- |
| **Export ▾** | Reveals all keys, then exports in the format you pick |
| **Reveal All** | Reveals every key on the page |
| **Redeem on Steam (Beta)** | Redeems the keys that are currently revealed |
| **Stop** | Appears during a redeem run and cancels it after the current key |

### Redeeming on Steam
1. Log into [store.steampowered.com](https://store.steampowered.com) **in the same browser profile**. The Steam desktop app does not count.
2. On Fanatical, use **Reveal All** (or reveal individual keys).
3. Click **Redeem on Steam (Beta)** and confirm the dialog, which shows how many keys will be redeemed.
4. When the run finishes, a CSV report downloads with the status and message for each key.

Possible statuses in the report:

| Status | Meaning |
| --- | --- |
| `redeemed` | Added to your Steam library |
| `owned` | You already own the product |
| `used` | The key was already redeemed |
| `invalid` | Steam doesn't recognize the key |
| `region` | The key is locked to another region |
| `needs_base` | Requires a base game you don't own |
| `rate_limited` | Steam is throttling you, wait before retrying |
| `not_logged_in` | No valid Steam session found |
| `error` | Something unexpected, see the message column |

`redeemed`, `owned`, `used` and `invalid` are remembered and not retried. Everything else is retried on the next run.

---

## Permissions & privacy

| Permission | Why it's needed |
| --- | --- |
| `clipboardWrite` | Copy keys when you choose "Copy to clipboard" |
| `storage` | Remember revealed, redeemed and exported keys, your options and your link code (all in your browser) |
| `cookies` | Read your Steam `sessionid` to redeem keys on your account |
| `alarms` | The half-hourly check for the toolbar number, and automatic claiming if you switch it on |
| `https://store.steampowered.com/*` | Send redeem requests to Steam, show the batch redeem panel and read which games your account owns |
| `https://steamvaluechecker.com/*` | Everything the linked bot does: prices, your library, the toolbar number, the update check, and giveaway region links |
| Fanatical, Humble, GOG, Epic and Green Man Gaming pages | Show the panels and price cards on the pages you open there |

**Privacy summary**
- Keys are read from the page you have open and used only for the actions you trigger. They are sent to Steam **only** when you click Redeem, and never to the developer.
- Revealed, redeemed and exported keys are remembered in your browser's local extension storage, and you can clear them.
- Without a link to the Steam Value Checker bot, the only thing the extension asks the developer's site is which version is newest, plus the game and its country list when you press **Make giveaway link** (no account details; the page is deleted after 72 hours).
- Once you link the bot, game titles, Steam game numbers and your link code are sent to steamvaluechecker.com for prices, your library and the toolbar number. The privacy policy lists each case.
- No analytics, no ads, nothing sold.

Full details: **[Privacy Policy](https://jacob-lucado.github.io/FanaticalGrabber/privacy.html)**

---

## FAQ

<details>
<summary><b>Does it send my keys anywhere?</b></summary>

No. Reading, exporting and copying all happen in your browser. Keys go to Steam only when you click Redeem.
</details>

<details>
<summary><b>Does Redeem work for non-Steam keys?</b></summary>

No. It only handles keys in Steam's format and skips everything else. Exports include every key.
</details>

<details>
<summary><b>Redeem says I'm not logged in, but I am.</b></summary>

Log into `store.steampowered.com` in the same browser profile as the extension, then try again. If it still fails, open `chrome://extensions`, click the **service worker** link on the extension card, and check the console for the `[FanaticalGrabber] Steam response` line.
</details>

<details>
<summary><b>What happens if Steam rate-limits me?</b></summary>

The extension stops immediately. Wait about an hour before trying again, and redeem in smaller batches.
</details>

<details>
<summary><b>The Redeem button or a new feature is missing after updating.</b></summary>

You're probably running an older `content.js`. Overwrite all files, click **Reload** on the extensions page, and hard-refresh the Fanatical tab. The footer version only reflects `manifest.json`, so it can look right while `content.js` is outdated.
</details>

<details>
<summary><b>The panel doesn't show up.</b></summary>

It only appears on pages that contain "Reveal Key" buttons or already-revealed key fields. Reload the extension and refresh the page. If the extension card shows errors, click **Errors** and check that every file listed below is present.
</details>

<details>
<summary><b>Reveal All finds nothing, but I can see the buttons.</b></summary>

Your Fanatical is probably in a language the extension doesn't know yet. Open **Options** in the panel and type the button's text into **Reveal button text**, exactly as the page shows it.
</details>

---

## Project structure

```
FanaticalGrabber/
├─ manifest.json        Extension manifest (MV3)
├─ lib.js               Shared helpers: export builders, the Excel writer, file names, options
├─ content.js           Fanatical order pages: panel, reveal, export and redeem
├─ deals.js             Fanatical bundle and cart check
├─ regions.js           Region check on Fanatical and the other stores
├─ humble.js            Humble keys page: export and reveal (beta)
├─ stores.js, theme.js  Price cards on Humble, GOG, Epic and Green Man Gaming, in each store's colors
├─ steam.js             Steam: batch redeem panel, price overlay, bundle and cart checks
├─ history.js           Steam purchase history: Send what I paid
├─ licenses.js          Steam licenses: Record retail prices
├─ bridge.js            Talks to the Steam Value Checker dashboard page (link code, batch redeem)
├─ background.js        Service worker: Steam requests, the linked bot, toolbar number
├─ popup.html/js/css    Toolbar popup
├─ options.html/js      Options page
├─ update.js, stack.js  Update reminder, and where the small cards stack
├─ tests/               node:test suites (run with `npm test`); nothing here ships
├─ scripts/             build.mjs makes dist/chrome and dist/firefox
└─ docs/                Project website (GitHub Pages)
```

### How it works
- **`content.js`** is injected into Fanatical pages. It builds the panel, clicks the reveal buttons, collects keys from the page, and creates exports.
- **`background.js`** is a Manifest V3 service worker. The content script messages it with a key, and it sends the request to Steam using your session so the cookies are included.
- **`chrome.storage.local`** holds the redeemed-key history so finished keys aren't submitted twice.

---

## Development

No build step is required to run it. For the tests and the packaged copies:

```bash
npm install     # jsdom, for the tests only
npm test        # the panels and the dashboard bridge run against a fake page
npm run build   # dist/chrome and dist/firefox, without tests or docs
```

The Fanatical and Humble test pages in `tests/` are cut-down copies of what the extension reads, not the live sites, so a change on either site still has to be caught by hand.

1. Clone the repository.
2. Load the folder as an unpacked extension (see [Installation](#installation)).
3. After editing a file, click **Reload** on the extension card and refresh the Fanatical tab.
4. To debug the Steam requests, open the extension's **service worker** console from the extensions page.

The selectors that read the Fanatical page (`input[aria-label="reveal-key"]`, `article`, and the Reveal Key button text, matched by `isRevealLabel` in `lib.js`) depend on Fanatical's markup. If the site changes, these are the first things to update, and they are defined at the top of `content.js`.

---

## Ideas & roadmap

- [x] Reveal button detection in other languages
- [x] Platform and order columns in exports
- [x] Selective export (choose specific games)
- [x] Options page (clipboard format, delays, file name)
- [x] Shadow DOM for the panel to isolate styles
- [x] Chrome Web Store release
- [ ] Firefox add-on listing (the build exists)
- [ ] Read the whole Fanatical order list in one go, without opening each order

Have an idea? Open an [issue](../../issues) or message [@twit_user69](https://x.com/twit_user69).

---

## Reporting problems

Please include:
- Your browser and version
- The extension version shown in the panel footer
- The status message from the panel, or the redeem CSV report
- Any errors from the extension card or the service worker console

Please **don't post real game keys** in public issues.

---

## Disclaimer

This tool automates actions on your own account for keys you have purchased. You are responsible for following the terms of service of Fanatical and Steam. Redeeming many keys quickly can trigger Steam's rate limits. The Steam redeem feature uses an undocumented endpoint and may break at any time. Use at your own risk.

---

## License

See the [LICENSE](LICENSE) file.

---

<div align="center">

Made by **[Jacob Lucado](https://x.com/twit_user69)**

</div>
