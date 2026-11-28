<p align="center">
  <img src="assets/nivo.svg" alt="NIVO" width="76" />
</p>

<h1 align="center">NIVO</h1>

<p align="center">Ask about what’s on your Windows screen, in English or Arabic.<br />
Use the floating island to translate a selection, summarize copied text, or ask a follow-up.</p>

<p align="center"><strong><a href="https://github.com/Ziadtareks/NIVO/releases/latest/download/NIVO.exe">Download NIVO for Windows x64</a></strong> · <a href="https://github.com/Ziadtareks/NIVO/releases/latest">Release notes</a></p>

<p align="center">Windows 10 (version 2004 or newer) and Windows 11 · Single EXE with .NET included<br />
AI features require a supported provider runtime installed on your PC.</p>

![NIVO in Screen mode explaining how to rename a file after Windows shows a File in Use message](docs/images/assistant.png)

*Example conversation in the NIVO interface. A user asks why Windows won’t rename an open file.*

## Ask your first question

1. Download **NIVO.exe**, keep it in a permanent folder, and double-click to open it.
2. Open **Settings → AI & accounts**. Choose an OpenCode model or connect a supported Codex/ChatGPT or Antigravity/Google account and select a model. Save your preferences.
3. Choose **Understand my screen**, review the capture, then send your question. To translate just one area, choose **Crop & translate screen**.

## The desktop island

<img src="docs/images/island.png" alt="Expanded NIVO island with shortcuts for Talk, screen questions, and clipboard actions" width="430" />

Open the island while you work to ask about your screen or use the clipboard. The floating dock keeps apps within reach and hides during fullscreen apps and recognized games.

NIVO can also turn notes into documents, remember details for future chats, and run routines. Choose from seven themes, including OLED black. [Explore features and requirements](docs/FEATURES.md)

## Privacy and controls

- **Screen sharing.** Prompts and shared captures go to your selected provider. New profiles ask for confirmation before sharing an image. You can change this in **Settings → Desktop**.
- **Incognito.** Private chats skip saved memories when asking the provider. Local history and account profiles are stored under <code>%LOCALAPPDATA%\NIVO.Local</code>. Provider retention and quotas depend on your account.
- **Windows actions.** Review proposed commands before they run. Stopping a task leaves completed changes in place.

<details>
<summary>Startup and voice settings</summary>

To launch NIVO at sign-in, enable **Settings → Desktop → Start NIVO with Windows** and save. If you move the EXE, switch the option off, save, then enable it again.

**Talk** uses a connected account. Native voice is experimental and depends on provider access. Press **Talk** again to stop. Antigravity keeps its own voice history and is unavailable in Incognito. [Known limits and verification](docs/VERIFICATION.md)

</details>

## Legal

NIVO is an independent project. It is not affiliated with, endorsed by, or supported by any AI provider or any other desktop companion product.

Provider access and quotas are governed by each provider's own terms.

This product includes software developed by the University of California, Berkeley and its contributors. See [third-party notices](docs/THIRD_PARTY.md) for the applicable component licenses.

## License

NIVO is licensed under the [MIT License](LICENSE).
