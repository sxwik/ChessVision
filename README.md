# ChessVision ♟️

**A browser-based chess engine integration powered by Stockfish, with configurable analysis and board visualization.**

ChessVision is an experimental browser extension project that brings engine analysis, move visualization, and configurable automation controls into supported browser-based chess environments.

> [!WARNING]
> **Read this before downloading or using ChessVision.**
>
> - **Download only from this original repository and its Releases:** https://github.com/sxwik/ChessVision. Unofficial mirrors, repackaged downloads, and similarly named clones may contain altered code or malware.
> - ChessVision provides engine assistance and automated move functionality. Using engine assistance or automation during live online games—especially rated games or tournaments—may violate a platform's fair-play rules and can result in account restrictions or bans.
> - Use ChessVision only where it is expressly permitted. The creator is not responsible for bans, suspensions, rating adjustments, or other consequences arising from use of the tool. This statement does not exclude responsibilities that cannot legally be excluded.
> - Review the source code and extension permissions before installing.

## Download and install

<ol>
<li>Open the <a href="https://github.com/sxwik/ChessVision/releases/latest">official ChessVision Releases page</a>.</li>
<li>Download <strong>chessvision.zip</strong> from the release assets. For the initial release, use <a href="https://github.com/sxwik/ChessVision/releases/download/v1.0.0/chessvision.zip">chessvision.zip — v1.0.0</a>.</li>
<li>Extract the ZIP archive to a folder on your computer. Do not load the ZIP file directly.</li>
<li>In Google Chrome, open <code>chrome://extensions</code>. In Microsoft Edge, open <code>edge://extensions</code>.</li>
<li>Enable <strong>Developer mode</strong>.</li>
<li>Click <strong>Load unpacked</strong> and select the extracted extension directory containing <code>manifest.json</code>.</li>
<li>Once loaded, the ChessVision extension should appear in your browser's extensions list. Pin it from the extensions menu for convenient access.</li>
</ol>

If the extracted archive contains an additional enclosing folder, open it and select the actual extension directory—the one containing `manifest.json`.

## Features

- **Stockfish integration** — Local chess-engine computation.
- **Adjustable playing strength** — Configurable engine-strength presets.
- **Search depth** — Control the engine's analysis depth.
- **Move visualization** — Display suggested moves on the board using arrows.
- **Automation controls** — Experimental automated move interaction.
- **Move delay** — Configure the delay between automated actions.
- **Cross-site design** — Intended for supported browser-based chess environments; compatibility can vary by website and browser.

## Settings

| Setting | Description |
| --- | --- |
| Playing strength | Selects the engine-strength preset. |
| Move delay | Sets the timing between automated actions. |
| Search depth | Controls the engine's search depth. |
| Move arrows | Toggles suggested-move arrows. |
| Auto-play | Toggles automated move interaction. |

Available settings and behavior may change between versions.

## Fair play and responsible use

ChessVision is an experimental technical project, not a tool for bypassing chess-platform fair-play systems.

Do not use engine assistance or automated move submission in rated games, tournaments, or any other setting where it is prohibited. Check the rules of the relevant platform and obtain permission before using ChessVision in an online environment. A disclaimer cannot guarantee that a platform will permit its use or prevent account penalties.

## Security and downloads

For your safety:

- Use only this repository and its official GitHub Releases.
- Be cautious of third-party websites, forks, shortened links, and modified ZIP files.
- Inspect the source and permissions before loading the extension.
- Do not install a build if its contents or origin cannot be verified.

If you find an unofficial copy or a suspicious modification, please report it through the repository's Issues page.

## Engine and acknowledgements

ChessVision integrates Stockfish for chess analysis.

- **Stockfish:** https://stockfishchess.org/
- Stockfish is a separate open-source project distributed under GPL-3.0. Its copyright and license notices must be retained when applicable.

## Compatibility

ChessVision is designed for Chromium-based browsers such as Google Chrome and Microsoft Edge. Actual compatibility depends on the browser version, extension APIs, and the chess website's board implementation. Support for a particular website is not guaranteed.

## Contributing

Bug reports, suggestions, and contributions are welcome.

1. Fork this repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request with a clear explanation of the changes.

Please do not submit code that is intended to evade a platform's fair-play detection or enforcement.

## License

ChessVision is distributed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for the full license text.

## Disclaimer

ChessVision is an independent community project. It is not affiliated with, endorsed by, or officially associated with Chess.com, Lichess, or any other chess platform.

All product names and trademarks belong to their respective owners. Use of ChessVision is at the user's own risk and remains subject to applicable laws and the terms of the services where it is used.
