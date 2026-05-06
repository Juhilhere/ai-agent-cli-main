# AI Agent CLI

## Overview

AI Agent CLI is a terminal-based conversational agent that accepts natural language instructions, performs step-by-step reasoning, invokes tools, and generates real output files.

The repository fulfills the assignment requirement to build a Cursor/Windsurf-style CLI agent that can clone the Scaler Academy website into a webpage that opens in a browser.

## Assignment Requirements

Implement a conversational CLI agent that allows the user to chat directly in the terminal.

The agent must interpret a user instruction and clone the Scaler Academy website by producing a working webpage with HTML, CSS, and JavaScript. The output must include:

- Header
- Hero section
- Footer
- A final `.html` file that opens in a browser
- Visual resemblance to the Scaler website
- A looping agent workflow rather than a single one-shot response

## Functional Summary

The system performs the following tasks:

- Launches an interactive terminal chat via `npm start chat`
- Sends the user's instruction to a Groq-powered agent
- Enforces structured JSON actions from the model
- Executes tools such as scraping, writing files, generating HTML/CSS/JS, and listing files
- Returns tool observations back to the model
- Continues the loop until completion
- Stores the final output in `output/index.html`

For Scaler cloning, the preferred path is the `scrape` tool. It renders the live Scaler site with Puppeteer, captures the rendered DOM, removes runtime scripts that break local preview, rewrites assets to absolute URLs, and saves a static clone that is safe to open locally.

## Agent Loop Illustration

User input:

```text
Copy https://www.scaler.com exactly
```

Model response (JSON action):

```json
{
  "thought": "I need to inspect and render the target website first.",
  "action": "scrape",
  "args": {
    "url": "https://www.scaler.com",
    "saveClone": true
  }
}
```

After the CLI runs the tool, it returns an observation to the model, which may select the next action or finish.

Process flow:

```text
User prompt
-> LLM plans a JSON action
-> CLI executes a registered tool
-> Tool returns an observation
-> Observation goes back to the LLM
-> Agent continues until finish
```

The loop implementation lives in:

```text
src/agent/loop.ts
```

## Setup And Commands

Install dependencies:

```bash
npm install
```

Create the environment file:

```bash
cp .env.example .env
```

Add the Groq API key in `.env`:

```env
GROQ_API_KEY=your_key_here
```

Build the project:

```bash
npm run build
```

Start the conversational CLI:

```bash
npm start chat
```

Clone Scaler directly:

```bash
npm start -- clone https://www.scaler.com
```

Final output location:

```text
output/index.html
```

Scrape artifacts location:

```text
output/.artifacts/
```

## Sample Prompts

```text
Build a landing page for a coding education platform
Copy https://www.scaler.com exactly
Clone the Scaler Academy website
List the files in the output directory
Create a dark-themed portfolio page
```

## Tool Catalog

| Tool           | Purpose                                                                                                              |
| -------------- | -------------------------------------------------------------------------------------------------------------------- |
| `scrape`       | Renders a public URL with Puppeteer, extracts page data, screenshots, DOM, style tokens, and can save a static clone |
| `generateHTML` | Generates a semantic HTML page                                                                                       |
| `generateCSS`  | Generates responsive CSS                                                                                             |
| `generateJS`   | Generates JavaScript behavior                                                                                        |
| `writeFile`    | Writes content to disk                                                                                               |
| `readFile`     | Reads files from disk                                                                                                |
| `editFile`     | Edits existing files                                                                                                 |
| `listFiles`    | Lists files in a directory                                                                                           |
| `runCommand`   | Runs shell commands                                                                                                  |

## Scaler Clone Mechanics

When cloning `https://www.scaler.com`, the scraper performs these steps:

1. Opens the site in Chromium using Puppeteer.
2. Waits for the page to load.
3. Scrolls the page so lazy-loaded sections and images render.
4. Captures screenshots and DOM artifacts.
5. Saves a static clone to `output/index.html`.
6. Removes source-site JavaScript so the Next.js router cannot crash local preview.
7. Rewrites image, font, CSS, and link assets to absolute URLs.

This is why the output opens locally without redirecting back to Scaler or showing a Next.js error screen.

## Output Layout

Typical output:

```text
output/
  index.html
  script.js
  styles.css
  .artifacts/
    scrape-<timestamp>/
      full-page.png
      viewport.png
      dom.html
      style-tokens.json
      section-map.json
```

In exact URL clone mode, `output/index.html` remains the main final deliverable.

## Repository Layout

```text
src/
  index.ts              CLI entry point
  cli/
    chat.ts             Interactive terminal chat
  agent/
    loop.ts             Main agent loop
    memory.ts           Conversation memory
    planner.ts          Legacy planner parser
  services/
    groq.ts             Groq API client
  tools/
    registry.ts         Tool registration and execution
    scrape.ts           Puppeteer scrape/static clone tool
    generateHTML.ts     HTML generator
    generateCSS.ts      CSS generator
    generateJS.ts       JS generator
    writeFile.ts        File writer
    readFile.ts         File reader
    editFile.ts         File editor
    listFiles.ts        Directory listing
    runCommand.ts       Shell command tool
  utils/
    imageProcessor.ts   Screenshot/image analysis helpers
    logger.ts           CLI logging
    parser.ts           Parsing utilities
```

## Configuration

```env
GROQ_API_KEY=your_key_here
GROQ_BASE_URL=https://api.groq.com/openai/v1
GROQ_MODEL=llama-3.3-70b-versatile
AGENT_MAX_ITERATIONS=10
AGENT_TEMPERATURE=0.7
OUTPUT_DIR=./output
LOG_LEVEL=info
```

## Development Tasks

Run from TypeScript source:

```bash
npm run dev
```

Type-check:

```bash
npm run typecheck
```

Build:

```bash
npm run build
```

Clean build output:

```bash
npm run clean
```

## Notes

- Chat mode demonstrates the required looping agent behavior.
- Direct clone mode is provided for reliable Scaler cloning without spending an LLM call.
- The static clone prioritizes visual accuracy and local browser stability.
- Some interactive behavior from the original site is intentionally disabled because source-site runtime scripts can break when served locally.
