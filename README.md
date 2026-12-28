# ChessVision ♟️

**A browser-based chess engine integration powered by Stockfish, with configurable analysis and board visualization.**

ChessVision is an experimental browser extension project that brings engine analysis, move visualization, and configurable automation controls into supported browser-based chess environments.

> [!WARNING]
> **Read this before downloading or using ChessVision.**
>
> - Download ChessVision only from this original repository: **https://github.com/sxwik/ChessVision**. Avoid unofficial mirrors, repackaged downloads, and clones claiming to be official. They may contain altered code or malware.
> - ChessVision can provide engine assistance and automated moves. Using engine assistance or automation during live games—especially rated games, tournaments, or games on third-party chess services—may violate those services' fair-play rules and can lead to account restrictions or bans.
> - Only use ChessVision where you have permission. The creator does not endorse cheating or accept responsibility for account penalties resulting from use that violates a platform's rules. This notice does not override any rights or responsibilities that cannot legally be excluded.
> - Review the source code before installing or running any browser extension.

## Download and install

The repository's source archive can be downloaded directly from GitHub:

**[Download the latest source ZIP](https://github.com/sxwik/ChessVision/archive/refs/heads/main.zip)**

1. Open the official repository: https://github.com/sxwik/ChessVision.
2. Select **Code → Download ZIP**, or use the download link above.
3. Extract the ZIP file to a folder on your computer. Do not try to load the ZIP itself as an extension.
4. In Chrome, open `chrome://extensions`. In Microsoft Edge, open `edge://extensions`.
5. Turn on **Developer mode**.
6. Select **Load unpacked** and choose the extracted ChessVision extension folder—the folder containing `manifest.json`.
7. If the extension loads successfully, its icon should appear in the browser's extensions area. Pin it if you want quicker access.

**Important:** The repository currently needs a complete extension package containing `manifest.json` and its required source/assets before these installation steps can work. If GitHub does not show a downloadable, ready-to-load extension folder, wait for a packaged release rather than installing an incomplete checkout.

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
