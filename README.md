<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <img alt="In an AI chat, someone asks to merge two invoices and remove a blank page; the merge_pdfs and delete_pages tools run, and the new PDFs appear next to the untouched originals" src="./assets/hero-light.svg">
  </picture>
</p>

# @utilitly/mcp

[![Utilitly PDF MCP server](https://mcprush.com/badge/utilitly-pdf-mcp/card.svg)](https://mcprush.com/to/utilitly-pdf-mcp?ref=badge) [![utilitlyPDF/utilitly-mcp MCP server](https://glama.ai/mcp/servers/utilitlyPDF/utilitly-mcp/badges/score.svg)](https://glama.ai/mcp/servers/utilitlyPDF/utilitly-mcp)

A PDF and image MCP server for Claude, the ChatGPT desktop app, Codex, Gemini CLI, Cursor and any other app that can run a local MCP server. Ask your AI to merge, split, rotate, delete, reorder or duplicate pages, or to crop a photo, and it does the work with files on your own computer.

The server runs locally, next to the AI app, and edits files where they sit. It's built on Utilitly's open-source PDF and image engines, which do the same jobs as the free tools on [utilitly.com](https://utilitly.com), and it never replaces a file: every result is a new file beside the original.

Install steps for each app and answers to common questions: [Utilitly MCP server](https://utilitly.com/developers).

## Install

You need Node.js 22 or newer. The first run downloads the server through `npx`.

The folders after the package name are the only places the server may read and write. Change them to wherever your PDFs and photos live.

**Claude Code**

```sh
claude mcp add utilitly -- npx -y @utilitly/mcp ~/Documents ~/Downloads ~/Desktop
```

**Claude Desktop**: open Settings, then Developer, then Edit Config, and add this to `claude_desktop_config.json`. Restart Claude Desktop afterwards.

```json
{
  "mcpServers": {
    "utilitly": {
      "command": "npx",
      "args": ["-y", "@utilitly/mcp", "~/Documents", "~/Downloads", "~/Desktop"]
    }
  }
}
```

**Cursor**: put the same `mcpServers` block in `~/.cursor/mcp.json`.

**ChatGPT desktop app and Codex** share one setup, so adding the server to either one adds it to both. In the ChatGPT app, open Settings, then MCP servers, then Add server. Choose STDIO, enter the command `npx` with the arguments `-y @utilitly/mcp ~/Documents ~/Downloads ~/Desktop`, save, and restart. From the Codex CLI:

```sh
codex mcp add utilitly -- npx -y @utilitly/mcp ~/Documents ~/Downloads ~/Desktop
```

**Gemini CLI**: everything after `--` goes to `npx`, and `-s user` makes the server available in every folder you start Gemini in.

```sh
gemini mcp add -s user utilitly npx -- -y @utilitly/mcp ~/Documents ~/Downloads ~/Desktop
```

**Anything else** that can start a local (stdio) MCP server: the command is `npx` with the arguments `-y @utilitly/mcp`, followed by the folders.

The server is also listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `com.utilitly/mcp`, so apps and directories that read the registry can find it by that name.

### About the folder list

The check happens after symlinks are resolved, so a link inside an allowed folder can't lead somewhere else.

Leave the folders out and the server may use any file you can. It still never overwrites or deletes anything, and it never shows the AI what's inside a PDF or an image. But an AI misled by something it read elsewhere could copy your PDFs and images into any folder, so list folders unless you need it everywhere.

## Try it in 30 seconds

Once it's installed, ask in plain words and use full paths:

- "Merge ~/Downloads/march.pdf and ~/Downloads/april.pdf."
- "Delete the blank page 3 from ~/Desktop/scan.pdf."
- "Split ~/Documents/handbook.pdf into pages 1-12, 13-30 and 31 to the end."
- "Pages 2 to 4 of ~/Desktop/scan.pdf are sideways; turn them the right way up."
- "How many pages does ~/Documents/contract.pdf have, and is it locked?"
- "Crop ~/Desktop/team.jpg to a square for a profile picture."

## Tools

| Tool | What it does | New file it writes |
| --- | --- | --- |
| `pdf_info` | Page count, file size, first page size, and whether the PDF is password-protected. Changes nothing. | none |
| `merge_pdfs` | Combines PDFs in the order given. | `<first>-merged.pdf` |
| `split_pdf` | One file per range, e.g. `"1-2, 3-end"`. | `<name>-part1.pdf`, `-part2.pdf`, … |
| `extract_pages` | The selected pages as one PDF, in page order. | `<name>-pages.pdf` |
| `rotate_pdf` | Turns pages by a multiple of 90 degrees. | `<name>-rotated.pdf` |
| `delete_pages` | Removes pages; at least one has to stay. | `<name>-trimmed.pdf` |
| `reorder_pages` | Puts every page in a new order. | `<name>-reordered.pdf` |
| `duplicate_pages` | Adds copies after each page or at the end. | `<name>-duplicated.pdf` |
| `crop_image` | Crops a JPEG, PNG or WebP to a rectangle in pixels, or to the middle at a shape like `"1:1"` or `"16:9"`. | `<name>-cropped.jpg`, `.png` or `.webp` |

Results land in the same folder as the input. Every writing tool also takes an optional `output_path`, and `split_pdf` an optional `output_folder`. Page selections read like `"2"`, `"1-3, 5"` or `"4-end"`.

Problems come back to the AI as a short code and a sentence it can act on, such as `NO_PAGES: "9" doesn't match any page. The PDF has 4 pages.` or `ENCRYPTED: File 2 is password-protected. Remove the password first, then try again.`

## What it can and can't touch

- It never overwrites. If `report-merged.pdf` already exists, the result becomes `report-merged-2.pdf`, and an `output_path` that already exists is refused.
- Input files are only read, never changed.
- Paths must be absolute or start with `~/`, so the AI can't stumble into the wrong folder through a relative path.
- With folders listed at install, nothing outside them can be read or written.
- Password-protected PDFs are refused rather than altered. `pdf_info` reports when a file is locked.
- One call can add at most 10,000 pages beyond what its input files hold, and one split writes at most 1,000 files (or one per page for longer PDFs). A mistaken request, like a hundred million copies, is refused before anything is built.

## Why nothing is uploaded

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/no-network-dark.svg">
    <img alt="A test blocks every way to reach the network, then runs every tool; each completes and the test passes with no connection opened" src="./assets/no-network-light.svg">
  </picture>
</p>

The PDF and image work happens inside this server, on your machine, with no network code anywhere in it. `test/network.test.ts` proves that on every change: it makes opening a connection, looking up a host name and calling `fetch` all throw, then runs every tool, and they all succeed.

Your AI app still talks to its model as usual. That conversation includes whatever you type, file paths included, and each tool's short reply: the paths it wrote, page counts and file sizes. This server never puts the contents of a PDF or an image into the conversation.

## Good to know

- `merge_pdfs`, `split_pdf`, `extract_pages`, `delete_pages`, `reorder_pages` and `duplicate_pages` build fresh PDFs, so bookmarks, document properties and working form fields aren't carried into the result. `rotate_pdf` keeps the whole document.
- Images and fonts shared between pages stay shared, so results don't balloon in size.
- `crop_image` keeps the input's format unless asked for another, turns a phone photo the right way up first, and leaves out metadata such as the GPS location. JPEG and WebP quality can be set from 40 to 100.
- To check what's running, `npx -y @utilitly/mcp --version` prints the version and `--help` the usage.

## License

MIT. Built on the [@utilitly PDF and image engines](https://www.npmjs.com/org/utilitly) and [pdf-lib](https://github.com/Hopding/pdf-lib) (all MIT), the image codecs from [jSquash](https://github.com/jamsinclair/jSquash) and Google's Squoosh (Apache-2.0), and the official [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) (Apache-2.0).
