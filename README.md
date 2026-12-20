<p align="center">
  <a href="https://tentek.pro/claude-image?utm_source=github&utm_medium=referral&utm_campaign=tentek-image-releases"><img src="assets/marquee.png" alt="Image Generator for Claude — Claude draws images in your ChatGPT" width="100%"></a>
</p>

<h1 align="center">Image Generator for Claude</h1>

<p align="center">
  <b>Generate images in Claude through your ChatGPT or Gemini account.</b><br>
  Icons on transparent backgrounds, hero images, illustrations and Figma assets, straight into your Claude workflow. No API key.
</p>

<p align="center">
  <a href="https://tentek.pro/claude-image?utm_source=github&utm_medium=referral&utm_campaign=tentek-image-releases"><b>Website</b></a> ·
  <a href="https://youtu.be/3xObKMM_1b4"><b>Watch demo</b></a> ·
  <a href="https://chromewebstore.google.com/detail/kliiimeefakginenomhjjcplbnamejel?utm_source=github&utm_medium=referral&utm_campaign=tentek-image-releases"><b>Add to Chrome</b></a> ·
  <a href="https://github.com/kaicex/tentek-image-releases/releases/latest/download/tentek-image.mcpb"><b>Download for Claude Desktop</b></a> ·
  <a href="https://www.npmjs.com/package/tentek-image">npm</a> ·
  <a href="https://t.me/kaicex">Support</a>
</p>

<p align="center">
  <a href="https://github.com/kaicex/tentek-image-releases/releases/latest"><img src="https://img.shields.io/github/v/release/kaicex/tentek-image-releases?label=version&color=3ad04a" alt="Latest version"></a>
  <a href="https://www.npmjs.com/package/tentek-image"><img src="https://img.shields.io/npm/v/tentek-image?label=npm&color=2fae3d" alt="npm"></a>
  <img src="https://img.shields.io/badge/MCP-Claude%20Desktop%20%C2%B7%20Claude%20Code-121216" alt="Claude Desktop and Claude Code">
</p>

---

## Skills for Claude Code & Codex

[Install skills and MCP together / Установить навыки вместе с MCP](https://github.com/kaicex/tentek-plugins/tree/main/plugins/tentek-creative) · Claude Code & Codex. Choose this plugin or the standalone skills below to avoid duplicate setup.

[Подключите расширение и MCP / Set up the extension and MCP](https://tentek.pro/claude-image?utm_source=github&utm_medium=skills&utm_campaign=tentek-image-releases).
Скопируйте папку выбранного навыка целиком в `.claude/skills/` (Claude Code) или `.agents/skills/` (Codex) в корне проекта. Откройте новую сессию в проекте. Навык задаёт порядок действий, данные и инструменты предоставляет MCP.

Copy the selected folder into [Claude Code](https://code.claude.com/docs/en/skills) (`.claude/skills/`) or [Codex](https://developers.openai.com/codex/skills/) (`.agents/skills/`) in your project. Start a new session with the MCP connected.

- [Набор иконок](skills/image-icon-set/SKILL.md) · `/image-icon-set` / `$image-icon-set` — Нарисуй четыре иконки для доставки цветов — букет, курьер, календарь и подарок.
- [Обложка статьи](skills/image-cover/SKILL.md) · `/image-cover` / `$image-cover` — Нарисуй обложку статьи о спросе на цветы. Букет справа, слева место под заголовок.
- [Рекламные креативы](skills/image-ad-variants/SKILL.md) · `/image-ad-variants` / `$image-ad-variants` — Подготовь два варианта баннера для цветочного магазина. Поменяй только фон.
<!-- skills-end -->

## Try it with an icon set

> Draw a parcel, a truck, a pin, a clock, a receipt and a checkmark. Use one consistent line weight. Arrange them in a 3 × 2 grid on a transparent background and split the result into six PNGs.

Ask for a change in the same conversation. For example, “Keep the shapes and make the strokes navy.”

<p align="center">
  <img src="assets/slide-1.png" alt="Ask Claude — get the image" width="49%">
  <img src="assets/slide-3.png" alt="One generation — 6 separate icons" width="49%">
</p>

## What it can do

- **Generate images from Claude** — Claude Desktop and Claude Code, any prompt ChatGPT can draw
- **Transparent backgrounds** — icons and objects without the white box, ready for any layout
- **Split icon sets** — one 3×2 generation becomes six separate PNG files
- **Refine in the same chat** — “make the background darker”, “add a soft shadow”
- **Style from a reference** — attach a Figma screenshot and the image follows its look
- **Batch generation** — several different images in one request (PRO)
- **Cheap previews for Claude** — a small preview is saved next to every image, so Claude spends fewer tokens looking at it

<p align="center">
  <img src="assets/slide-4.png" alt="Straight into your layout and code" width="49%">
  <img src="assets/slide-2.png" alt="No API key — runs on your ChatGPT" width="49%">
</p>

## How the ChatGPT connection works

```
Claude
  │  MCP
  ▼
Image Generator server — on your computer
  │  localhost
  ▼
browser extension — a background ChatGPT tab
  │
  ▼
your ChatGPT account → PNG back to Claude
```

- **The server** runs locally and gives Claude the tools `generate_image`, `generate_batch`, `list_chats`, `status`.
- **The extension** (Chrome and Chromium browsers) opens ChatGPT in a background tab, types the prompt, waits for the image and closes the tab.
- **Optional Gemini support** — select **Connect Gemini** in the extension and sign in to Gemini. Short Veo clips require access through your Gemini account.

## Install

**1. Connect the server to Claude**

- **Claude Desktop** — download [tentek-image.mcpb](https://github.com/kaicex/tentek-image-releases/releases/latest/download/tentek-image.mcpb)
  and double-click it. Claude Desktop installs it for you.
- **Claude Code** — run:

  ```bash
  claude mcp add --scope user tentek-image -- npx -y tentek-image
  ```

  and restart Claude Code.

**2. Install the [“Image Generator for Claude” browser extension](https://chromewebstore.google.com/detail/kliiimeefakginenomhjjcplbnamejel?utm_source=github&utm_medium=referral&utm_campaign=tentek-image-releases)** from the Chrome Web Store and sign in to [chatgpt.com](https://chatgpt.com) in the same browser.
When the extension icon shows a green **ON**, you're connected.

**3. Ask Claude** — for example:
- “Draw 6 matching icons for a Delivery section on a transparent background and split them into files”
- “Make a hero background in the style of this screenshot”
- “Generate an illustration for the empty cart state and place it into my Figma layout”

Images are saved to `Pictures/Claude Images` (configurable).

Tentek includes standard generation and refinement plus five daily actions for transparent backgrounds, splitting or references. Batch generation requires PRO. Your provider’s own limits still apply.

## По-русски

**Генерация изображений в Claude через ChatGPT или Gemini.** Установите расширение и подключите MCP-сервер к Claude Desktop или Claude Code по инструкции выше. Попробуйте запрос «Нарисуй шесть иконок для доставки в одном стиле и сохрани каждую отдельным PNG». Для Gemini включите **Connect Gemini**. [Смотреть демонстрацию](https://youtu.be/UimZmMo6w5w).

## FAQ

**Do I need an OpenAI API key?**
No. Images are made in your ChatGPT account, just as if you did it by hand.

**Does it work on claude.ai in the browser?**
No. It needs Claude Desktop or Claude Code — only they can connect a local MCP server.

**Which ChatGPT plan do I need?**
Any plan that can generate images in chatgpt.com.

**Where do my prompts and images go?**
The extension sends generation requests to the service you select, ChatGPT or Gemini, and returns the files to your computer.

**Why does a ChatGPT tab appear for a minute?**
The extension opens it in the background for the generation and closes it afterwards.

**Is it against OpenAI's terms?**
OpenAI's terms restrict automating the ChatGPT website. Review the provider’s terms before connecting your account.

**Does it work with other MCP clients?**
It's a standard MCP server, so any MCP client that can run a local stdio server should work. Tested with Claude Desktop and Claude Code.

## About this repository

This repository holds the ready-to-install builds (`.mcpb` for Claude Desktop). Version history is in
[Releases](https://github.com/kaicex/tentek-image-releases/releases). Privacy policy:
[kaicex.notion.site/…](https://kaicex.notion.site/423387433623815999acef68920b3f90).

---

<sub>Image Generator for Claude is an independent project by Tentek. It is not affiliated with Anthropic or OpenAI and is not
their official product. Claude and ChatGPT are trademarks of their respective owners. Images are generated through your connected ChatGPT or Gemini account.</sub>

---

[**Tentek**](https://github.com/kaicex/tentek-tools)  ·  [Tentek Poster](https://github.com/kaicex/tentek-poster-releases)  ·  [Tentek Full Shot](https://github.com/kaicex/full-page-screenshot-chrome)
