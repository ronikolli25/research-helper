# Research Helper

A small study app that turns an article into an APA citation and a short annotation, for a mentorship annotated bibliography. It works on a phone or a computer, and it can be added to your home screen like a regular app.

**Open the app:** https://ronikolli25.github.io/research-helper/ (this link works once GitHub Pages is turned on, see below)

## How to use it

1. Open the link above.
2. Paste an article's text (or a link, if you added an API key in Settings).
3. The app writes the APA citation and annotation for you. Your entries are saved on your device.

There are three ways it can talk to Claude:

- **Free mode (no setup):** the app writes a prompt for you to paste into the Claude app, then you paste Claude's reply back.
- **API key:** add your own Anthropic API key in Settings, and the app does everything itself, including opening links.
- **Inside claude.ai:** when opened as a Claude artifact, it uses your claude.ai account directly.

## Put it on your phone's home screen

- **iPhone (Safari):** tap the Share button, then **Add to Home Screen**.
- **Android (Chrome):** tap the ⋮ menu, then **Add to Home screen** or **Install app**.

## What's in this folder

| File | What it does |
| --- | --- |
| `index.html` | The whole app: the page, its look, and how it works. |
| `manifest.webmanifest` | Tells phones the app's name, colors and icon when you add it to the home screen. |
| `sw.js` | Lets the app open even without internet (saving new entries still needs internet). |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | The app's icons. |

## Turning on the live website (GitHub Pages)

You only need to do this once.

1. On this repository's page on GitHub, click **Settings** (top row of tabs).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to **main** and the folder to **/ (root)**, then click **Save**.
5. Wait a minute or two. The address https://ronikolli25.github.io/research-helper/ will start working.

## Making changes later

Any change saved to the `main` branch shows up on the live site within a minute or two. The easiest way to edit is to ask Claude to make the change and open a pull request, then merge it on GitHub.
