# Wikidown

A Chrome extension that converts [DeepWiki](https://deepwiki.com) and [Devin Wiki](https://app.devin.ai) pages to Markdown and downloads them — single page or the whole wiki as a ZIP.

## Credits

This project is a fork of the original [`deepwiki-md-chrome-extension`](https://github.com/zxmfke/deepwiki-md-chrome-extension) by [@zxmfke](https://github.com/zxmfke). All credit for the DeepWiki conversion logic, the Mermaid diagram extractors, and the original UI goes there. Wikidown adds support for Devin Wiki's SPA layout and renames the project so it's clearer that it works with both wikis.

## Features

- Convert a single DeepWiki or Devin Wiki page to Markdown
- Batch-download every page in the sidebar, packaged as a ZIP
- Mermaid diagrams (flowcharts, sequence diagrams, class diagrams) are preserved as Mermaid code blocks
- Live progress display during batch downloads ("Converting X of N: page name")

## Install

Wikidown is not on the Chrome Web Store. To install:

1. Clone or download this repo.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select this directory.

## How to use

Open any page on [`deepwiki.com`](https://deepwiki.com) or [`app.devin.ai/.../wiki/...`](https://app.devin.ai), click the Wikidown toolbar icon, then:

- **Convert & Download Current Page** — saves a single `.md` file.
- **Batch Convert & Download All Pages** — walks every entry in the left sidebar and packages everything into a ZIP. **Keep the popup open while it runs** (batch downloads can take 1–2 minutes for large wikis).

## How it works

DeepWiki and Devin Wiki have different DOMs:

- **DeepWiki** is server-rendered; sidebar entries are `<a>` links to separate URLs. The batch flow navigates each URL in turn and converts in place.
- **Devin Wiki** is a React SPA where every "page" is rendered into the same article container. Sidebar entries are `<button>` elements with `aria-label`. The batch flow clicks each button, waits for the article to swap in, and converts it.

`content.js` detects the host at runtime and picks the right strategy.

## Roadmap (from the original project)

- Automatic translation before conversion
- Cloud integrations (Google Drive, Notion, OneDrive, Lark/Feishu, …)

PRs welcome.

## License

MIT — same as the upstream project. See `LICENSE`.
