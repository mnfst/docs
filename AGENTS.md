> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

<!-- Add product-specific terms and preferred usage -->
<!-- Example: Use "workspace" not "project", "member" not "user" -->

- Say "key" for what the dashboard lists under **Keys**. The REST API, the CLI and the MCP tools call it `agent`.
- Say "secret" for the `mnfst_...` string of a key.
- Say "tag" for a `name: value` pair on a key. Requests carry their key's tags; there is no tag request header. The name of a provider connection is its "connection".
- Say "platform" for the agent or app a key serves (OpenClaw, Claude Code, and others). It is a field of the key, shown as **Platform**, not a tag.

## Style preferences

<!-- Add any project-specific style rules below -->

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

<!-- Define what should and shouldn't be documented -->
<!-- Example: Don't document internal admin features -->
