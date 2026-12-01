# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Before cross-repo work, read CLAUDE.md and architecture.md in the taliup-agents repo, which is cloned next to taliuphq-modules (../taliup-agents from the main checkout, ~/Sites/Taliup/taliup/taliup-agents on this machine).

## About this project

This is a [Mintlify](https://mintlify.com) documentation site, currently at the unmodified starter-kit stage (placeholder content in `index.mdx` and `quickstart.mdx`). Pages are MDX files with YAML frontmatter; site configuration (theme, navigation, nav bar, footer) lives in `docs.json`.

## Commands

- `npm i -g mint` — install the Mintlify CLI (one-time)
- `mint dev` — run the local preview server from the directory containing `docs.json`; view at `http://localhost:3000`
- `mint update` — update the CLI if the dev environment isn't starting
- A page loading as a 404 in dev usually means the command wasn't run from the folder containing `docs.json`

There is no build, lint, or test suite in this repo. Publishing happens automatically: pushing to the default branch deploys through the Mintlify GitHub app.

## Architecture

- `docs.json` is the single source of truth for site structure: it defines the nav tree (`navigation.pages`, grouped by section), global anchors, logo, colors, and footer/navbar links. Adding a page requires both creating the `.mdx` file and referencing its path in `docs.json`'s navigation — an MDX file not listed there won't appear in the nav.
- Each `.mdx` page requires `title` and `description` in its frontmatter.
- `.mintignore` excludes files from the deployed site in addition to Mintlify's always-ignored set (`.git`, `.github`, `.claude`, `.agents`, `.idea`, `node_modules`, `README.md`, `LICENSE.md`, `CHANGELOG.md`, `CONTRIBUTING.md`).
- Editing and site-settings operations can go through the Mintlify MCP server (`https://mcp.mintlify.com`); questions about how to use Mintlify itself (components, configuration, writing standards) can go through the Mintlify docs MCP server (`https://www.mintlify.com/docs/mcp`), per [AGENTS.md](AGENTS.md).
