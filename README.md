# nghiien28 Claude Boards

A small personal tool that lets an AI assistant (Claude Desktop) read the owner's own Pinterest boards and pins, so they can be used as design inspiration.

## What it does

- Lists the boards of the account that owns the access token.
- Lists pins on a given board, with title, description, link and image URL.

## What it does not do

- It does not post, edit or delete pins or boards.
- It does not download images or store Pinterest data.
- It does not access other users' accounts or data.

## How it works

The tool is a local MCP server written in Python with no third-party dependencies. It runs on the owner's own computer, is launched by Claude Desktop, and calls the Pinterest API v5 with the owner's access token. The token is read from the `PINTEREST_ACCESS_TOKEN` environment variable in the local Claude Desktop configuration and is never committed to this repository.

## Setup

1. Create a Pinterest developer app at developers.pinterest.com and generate an access token for your own account.
2. Save `server.py` to a folder on your computer.
3. Add a `pinterest` entry under `mcpServers` in `claude_desktop_config.json`, with `PINTEREST_ACCESS_TOKEN` set to your token.
4. Restart Claude Desktop.

## Privacy

The tool runs locally. Data returned by the Pinterest API is shown only to the owner, inside their own Claude Desktop session.

## Contact

Owner: nghiien28# claude-boards
