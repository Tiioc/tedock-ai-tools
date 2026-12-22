# tedock AI tools

Four small, pay-per-use tools that turn documents, audio, websites and job boards into clean data for AI agents and automations. They run on [Apify](https://apify.com/tedock). This page shows how to connect them to an AI assistant (Claude, Cursor, VS Code, and any client that supports MCP) through Apify's hosted MCP server, so the assistant can call them as tools.

This repository holds documentation and example settings only. The tools themselves run on Apify.

## The tools

| Tool | What it does | Apify page |
|---|---|---|
| Documents to Markdown | PDF, Word and PowerPoint files (and images, with OCR) to clean Markdown, split into chunks that follow headings, with page numbers | https://apify.com/tedock/doc-to-markdown |
| Audio & Video Transcriber | Audio or video links and podcast feeds to text with timestamps, plus SRT and VTT subtitle files (open-source Whisper) | https://apify.com/tedock/transcribe-audio |
| Company Jobs Feed | Open jobs from Greenhouse, Lever, Ashby and Workable for companies you name, or from a built-in list of about 6,000 Greenhouse, Lever and Workable companies, in one format | https://apify.com/tedock/company-jobs-feed |
| Website Tech Stack Detector | The CMS, shop platform, analytics and hosting of each website in a list | https://apify.com/tedock/tech-stack-detector |

Pricing is pay per result on Apify, and Apify's free monthly credit lets you try each one. Current prices are on each tool's page.

## Connect them to an AI assistant (MCP)

Apify hosts an MCP server at `https://mcp.apify.com`. The `tools` setting in the address picks which Actors the assistant sees. Each one becomes a tool named like `tedock--doc-to-markdown`.

Sign in with OAuth when your client asks (no token in the file):

```json
{
  "mcpServers": {
    "tedock-tools": {
      "url": "https://mcp.apify.com?tools=tedock/doc-to-markdown,tedock/transcribe-audio,tedock/company-jobs-feed,tedock/tech-stack-detector"
    }
  }
}
```

Or, for a setup with no browser sign-in, use your Apify API token:

```json
{
  "mcpServers": {
    "tedock-tools": {
      "url": "https://mcp.apify.com?tools=tedock/doc-to-markdown,tedock/transcribe-audio,tedock/company-jobs-feed,tedock/tech-stack-detector",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

Keep your token private. Apify's own guide for each client is at https://docs.apify.com/mcp.

## Things to ask your assistant

- "Convert this PDF to Markdown and keep the tables: https://example.com/report.pdf"
- "Transcribe the newest episode of this podcast feed and give me the SRT file."
- "List data engineer jobs posted in the last 14 days at companies from the built-in list."
- "Which CMS does each of these ten websites use?"

## Honest limits

- Scanned or very complex pages can come out imperfect. Check anything important against the original.
- The transcriber works on direct audio, video and feed links, not on YouTube or Spotify pages, and does not label speakers.
- The jobs feed covers four hiring systems only, and pay is shown only when the employer publishes it.
- These tools read only public pages and files. Use them on content you have the right to use.

## Questions and problems

Open an issue on the tool's Apify page (Issues tab). Replies usually come within a day.

*Updated December 22, 2026: jobs feed coverage changed.*

*Made by tedock. The README was drafted with AI help.*
