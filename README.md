# Nectar Blocks MCP: Perxel MCP for Nectar Blocks

Perxel MCP for Nectar Blocks is a WordPress plugin that connects a Nectar Blocks website to Claude, ChatGPT or any AI app that supports MCP (the Model Context Protocol). You tell the AI what you want, and it builds and edits pages with the site's own Nectar blocks, the way you would in the block editor.

It is built and tested for Nectar Blocks. Other blocks a site has (WordPress core, the theme's own, other plugins') work through the same tools, without the same testing.

This repository holds this README only. The plugin itself is private.

## What you can ask

- **Build a section:** "Add a section under the hero, image on the left, fading in on scroll." The AI builds it from real Nectar blocks, with their spacing, animation and settings.
- **Change one thing:** "Change the second stat to 300 projects." Only that value changes; the rest of the page stays as it is.
- **Rearrange a page:** "Move the testimonials above the process." The whole section moves with its content and look.
- **Update SEO:** "Rewrite this page's SEO title and description." Written into Yoast SEO, Rank Math or SEOPress, whichever the site uses.

It also works on posts and custom post types, media, menus and site settings, and on WPML translations (a draft in the other language with the same blocks, translated by your own AI app).

## Safe by design

- **A revision before every change,** with drafts, previews, undo and a change log.
- **Your WordPress role, no more.** The AI can do what your account can do in wp-admin. An Editor edits pages and posts; menus and settings need the role that may change them.
- **The core stays untouched.** It never installs, updates or deletes plugins, themes or files, never deletes users and never sets a password.

## Watch it work

[Connect Claude to your WordPress site and build a page](https://youtu.be/wEzFXRFCvco) (guide video).

## What it needs

- WordPress 6.9 or later, and PHP 7.4 or later.
- The [MCP Adapter](https://wordpress.org/plugins/mcp-adapter/) plugin from WordPress.org, active. It gives the site its MCP address, and WordPress asks for it when you activate Perxel MCP for Nectar Blocks.
- Nectar Blocks, the blocks it is built and tested for.

## How to get it

Perxel MCP for Nectar Blocks comes with Perxel's Site Care AI plan: we install it, switch it on for your site and show your team how to connect Claude or ChatGPT. See [perxel.com/en/products/perxel-mcp-for-nectar-blocks](https://perxel.com/en/products/perxel-mcp-for-nectar-blocks).

## About

Made by [Perxel](https://perxel.com/en), a web tech studio building WordPress websites with Nectar Blocks.

Nectar Blocks is a product of ThemeNectar. This plugin is independent and not affiliated with or endorsed by ThemeNectar.
