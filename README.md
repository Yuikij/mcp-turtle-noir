# mcp-turtle-noir

MCP server for Turtle Soup (lateral thinking puzzles).

This package provides a thin MCP layer over Turtle Noir backend APIs (`stdio` transport), alongside the hosted Remote Streamable HTTP endpoint at `https://turtlenoir.com/mcp`.

[Homepage](https://turtlenoir.com/) | [50 Lateral Thinking Puzzles Guide](https://turtlenoir.com/blog/lateral-thinking-puzzles-with-answers) | [中文文档](./README.zh-CN.md) | [日本語](./README.ja-JP.md)

## Features

- `start_session`: start a new puzzle session
- `ask_question`: ask one question and receive a structured result
- `give_up_and_reveal`: reveal the solution (subject to backend reveal policy)
- Multilingual MCP output (`zh-CN`, `en-US`, `ja-JP`) via `language`
- Keeps puzzle solutions on the backend during normal gameplay

## Transport

- **Remote Streamable HTTP (recommended, no install required)**: `https://turtlenoir.com/mcp`
- **Local `stdio` (npm package)**: `npx -y mcp-turtle-noir`

## Requirements

- Remote Streamable HTTP: Any MCP client supporting Streamable HTTP (Claude Connectors, Cursor, etc.) — no local Node.js required
- Local `stdio`: Node.js 18+

## Install and Run

### Option A: Remote Streamable HTTP (No Install Required)

```json
{
  "mcpServers": {
    "turtle-noir": {
      "url": "https://turtlenoir.com/mcp"
    }
  }
}
```

### Option B: Local `stdio` via `npx`

```bash
npx -y mcp-turtle-noir
```

## MCP Client Config (Local `stdio`)

```json
{
  "mcpServers": {
    "turtle-noir": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-turtle-noir"
      ]
    }
  }
}
```

With environment variables:

```json
{
  "mcpServers": {
    "turtle-noir": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-turtle-noir"
      ],
      "env": {
        "TURTLE_NOIR_API_BASE_URL": "https://turtlenoir.com/api/mcp",
        "TURTLE_NOIR_API_TIMEOUT_MS": "10000",
        "TURTLE_NOIR_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

## Tools

### 1) `start_session`

Input (all optional):

```json
{
  "region": "US",
  "keyword": "island",
  "language": "en-US"
}
```

Output:

```json
{
  "session_id": "...",
  "puzzle_id": "...",
  "title": "...",
  "content": "...",
  "language": "en-US",
  "instruction": "...",
  "translation_instruction": "..."
}
```

### 2) `ask_question`

Input:

```json
{
  "session_id": "...",
  "question": "...",
  "language": "en-US"
}
```

Output:

```json
{
  "session_id": "...",
  "language": "en-US",
  "answer_key": "irrelevant",
  "answer": "Irrelevant",
  "answer_original": "...",
  "short_reason": "...",
  "solved": false,
  "progress": 35,
  "translation_instruction": "..."
}
```

### 3) `give_up_and_reveal`

Input:

```json
{
  "session_id": "...",
  "language": "en-US"
}
```

Output:

```json
{
  "session_id": "...",
  "language": "en-US",
  "title": "...",
  "solution": "...",
  "cta_url": "https://turtlenoir.com",
  "cta_text": "...",
  "translation_instruction": "..."
}
```

Note: backend may reject reveal if progress is below a threshold (for example `progress < 60`).

## Environment Variables

- `TURTLE_NOIR_API_BASE_URL` (default: `https://turtlenoir.com/api/mcp`)
- `TURTLE_NOIR_API_TIMEOUT_MS` (default: `10000`)
- `TURTLE_NOIR_API_KEY` (optional Bearer token)

## Development

```bash
npm install
npm run build
node dist/index.js
```

## Quick Start

See `QUICKSTART.md`.

## Chinese Docs

See `README.zh-CN.md`.

## License

MIT. See `LICENSE`.

## Acknowledgements

- Official Website: [Turtle Noir](https://turtlenoir.com/)
- Puzzle Guide: [50 Lateral Thinking Puzzles with Answers & Hints](https://turtlenoir.com/blog/lateral-thinking-puzzles-with-answers)
- Chinese Mirror: [出前一汤](https://haiguitang.net/)
