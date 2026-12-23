# SupportDesk AI

A small customer-support website demonstrating how TensorPass AI Connect can be embedded into a support experience.

## What this project demonstrates

- A simple support landing page with sample Microsoft 365 support topics.
- The TensorPass AI Connect Web Component (`<aiconnect-chat>`) for an AI-powered support conversation.
- A clearly documented setup point for your own TensorPass site key.

**Important:** This starter demonstrates the AI Connect website integration. The sample FAQ cards are static page content; they are not automatically searchable by the AI assistant. To let the assistant retrieve answers from your own support knowledge base, connect a supported MCP server or implement the documented tools interface for your site.

## Requirements

- A modern browser
- A TensorPass AI Connect site key
- A local web server (for example, VS Code Live Server or `python -m http.server`)

## Configure your site key

1. Sign in to TensorPass and create a site key for your local development domain or deployed domain.
2. Open `index.html`.
3. Replace `YOUR_TENSORPASS_SITE_KEY` in the AI Connect script tag with your actual key.
4. Do not commit a private credential. The site key is intended to be public in the website, but avoid publishing account passwords or other secrets.

The README for the upstream integration is available at:
https://github.com/tensorpass/aiconnect

## Run locally

From this folder, run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000 in your browser.

If TensorPass requires a key registered specifically for your local hostname, generate/register the appropriate localhost site key in your TensorPass account.

## Support topics shown

- Microsoft 365 sign-in and password issues
- Outlook and Exchange Online
- Microsoft Teams audio and meeting issues
- SharePoint and OneDrive access
- Multi-factor authentication

These topics are sample content, not an authoritative Microsoft support knowledge base.

## Next improvement

Add an MCP server or documented site tools that expose approved support articles and troubleshooting actions. Keep any administrative actions behind authentication and confirmation.

## Author

Daniel Ogunyemi
