# AIChats

**Use multiple AI chat websites in the Chrome side panel** — switch between sites instantly, send messages or right-click any selected text to ask AI, with smart quick prompts to speed up your workflow.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Users](https://img.shields.io/chrome-web-store/users/bflhgadnamnmpcpjhgcimnioelhbacpd?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/bflhgadnamnmpcpjhgcimnioelhbacpd)
[![Version](https://img.shields.io/chrome-web-store/v/bflhgadnamnmpcpjhgcimnioelhbacpd?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/bflhgadnamnmpcpjhgcimnioelhbacpd)
[![GitHub stars](https://img.shields.io/github/stars/syeplz/AIChats?style=social)](https://github.com/syeplz/AIChats)
[![GitHub last commit](https://img.shields.io/github/last-commit/syeplz/AIChats)](https://github.com/syeplz/AIChats/commits)

> **Other languages:** [简体中文](docs/readme/README.zh_CN.md)

---

## Features

### Side Panel
Open AI chats in Chrome's side panel with a dropdown to instantly switch between sites. Includes a button to open the current site in a new browser tab and a GitHub button to visit the project repo. No need to juggle tabs.

**Keep-alive sessions** — switching chats never reloads the page. Each site you visit stays alive in the background, so your drafts and conversations survive switches, and going back is instant.

### Favorite Conversations
Save any AI conversation you want to return to, across all chat sites. While viewing a conversation, click the star button next to **New Chat** (it is disabled on home/new-chat/login pages, which are not real conversations). The star fills in when the current conversation is already saved; click it again to remove it.

Click the bookmark button to open the **Favorite conversations** modal: search saved entries, rename titles inline (the default title comes from the page title, so you can give ambiguous auto-generated titles a clearer name), open an entry in a new tab without closing the modal, delete one, or clear all. Clicking a favorite row closes the modal and opens that exact conversation in the side panel on its original chat site — the same mechanism as the New Chat button, but with the saved link. Favorites are stored locally in `chrome.storage.local` (URL, title, site metadata, timestamps) and survive browser restarts. If a saved site was removed, the extension tries to match another configured site on the same origin and otherwise opens the link in a new tab.

### Right-click to Ask
Select text on any page, right-click, and pick from the **Ask AI with selected text** menu: a quick prompt, **Send selected text**, or **Translate selected text**. The side panel opens on your current chat and the selection is sent immediately (quick prompts auto-send only when that setting is on).

### Quick Prompts
Pre-built template prompts that auto-fill with your current page context. Supports `{url}`, `{title}`, `{clipboard}` and `{html}` variables — click a chip to copy the expanded prompt to your clipboard. When a chat site has the inject script enabled, the prompt is also automatically filled into the chat input box, and optionally auto-submitted. The extension restores your original clipboard content after the prompt is filled into the input, so a `{clipboard}` prompt always reads your own copied content — never a previously generated prompt (a snapshot is kept in session memory only and cleared when the browser restarts).

### Manual Prompts
A draggable floating button (drag it anywhere in the panel — its position is remembered) opens a compose modal for one-off prompts. Write or paste anything and send it straight to the current chat; the `{url}`, `{title}`, `{clipboard}` and `{html}` pills insert a variable at the cursor. Press **Ctrl/Cmd + Enter** (or the send button) to fill the chat and auto-submit. The modal also keeps a searchable history of your recent prompts (up to 30): click an entry to load it back into the composer, hover a row to delete it, or clear the entire list from an action at the end of the history. Closing the modal without sending keeps your draft; a successful send clears the composer.

### Customizable
- Add any AI chat website you like, or pick from **10 pre-configured templates** for popular AI chat sites
- Rearrange and toggle sites on/off
- Per-site settings: toggle script injection and Enter-to-submit behavior
- Create your own quick prompt templates
- Per-prompt settings: toggle input filling and auto-submit behavior
- Custom favicon auto-detection

### Built-in Prompts
7 ready-to-use prompt templates (4 in English, 7 in Chinese):

| Prompt | Description |
|---|---|
| Analyze Page | Comprehensive webpage analysis with structured output |
| Analyze Clipboard | Adaptive clipboard analysis for short or regular content |
| Translate Clipboard | Translate clipboard content to your target language |
| Diagnose | Structured technical problem diagnosis |
| Polish & Translate | Polish Chinese text and generate an English version *(Chinese only)* |
| Reply | Draft a reply to clipboard content *(Chinese only)* |
| Reply Plus | Enhanced reply assistant with configuration support *(Chinese only)* |

### Themes
Dark (default), Light, or follow your system preference.

### i18n
English and Simplified Chinese with a runtime language switcher.

---

## Installation

### From Chrome Web Store
[Install from Chrome Web Store](https://chromewebstore.google.com/detail/bflhgadnamnmpcpjhgcimnioelhbacpd)

### Manual (Developer Mode)
1. Download or clone this repository:
   ```bash
   git clone https://github.com/syeplz/AIChats.git
   ```
2. Open Chrome and go to `chrome://extensions`
3. Enable **Developer mode** (toggle in top-right)
4. Click **Load unpacked**
5. Select the `AIChats` folder

---

## Usage

1. Click the AIChats icon in the Chrome toolbar to open the side panel
2. Use the dropdown to switch between AI chat sites — conversations are kept alive when you switch
3. Use the **Quick Prompts** chips to copy pre-built prompts to your clipboard (and auto-fill them into the chat when supported)
4. Click the floating pencil button to write a one-off prompt, then press **Ctrl/Cmd + Enter** to send it to the current chat
5. Right-click any selected text and choose **Ask AI with selected text** to send it to your current chat
6. Click the ★ button to favorite the current conversation (or unfavorite it); click the bookmark button to open your favorites, rename titles, or jump back to a saved conversation
7. Click the ↗ button to move the current site to a full-width browser tab
8. Right-click the icon and select **Options** to customize sites, prompts, and theme

---

## Troubleshooting

### A chat site won't display in the side panel

Some sites only render inside the panel once you are signed in, and their sign-in flow jumps to a domain the extension is not allowed to embed. When that happens the panel shows a notice bar above the page:

> This site may need you to sign in from a browser tab first — **Open in tab** · **Reload**

Work through it in this order:

1. **Click "Open in tab"** and sign in there. If the site works normally in the tab, the panel was only missing your session.
2. **Return to the panel and click "Reload"**. Your previous conversation is restored, not discarded.
3. **If the site also fails in the tab**, the problem is the network or the site itself, not this extension.
4. **If you were already signed in and the panel still says you are not**, the site stores its session in a partitioned (`Partitioned`) cookie. Chrome keys that cookie to the top-level site, so an embedded copy cannot read it — this extension cannot share that session.

If the notice never appears but the page is still blank, open the site in a tab to check whether it is reachable at all.

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history.

---

## Screenshots

| Side Panel |
|---|
| ![Side Panel](assets/en/sidebar.png) |

---

## Privacy

AIChats does **not** collect, store, or transmit any personal data. All data is stored locally via `chrome.storage.local`. See [PRIVACY.md](PRIVACY.md) for details.

---

## License

[MIT](LICENSE)

---

## Contributing

Contributions are welcome! Please open an [issue](https://github.com/syeplz/AIChats/issues) or submit a pull request.
