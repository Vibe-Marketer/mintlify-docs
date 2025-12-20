# CallVault Documentation

Documentation for [CallVault](https://app.callvaultai.com) - **Every call captured. Every insight findable.**

Built with [Mintlify](https://mintlify.com).

## URLs

| Resource | URL |
|----------|-----|
| **Documentation (Live)** | https://docs.callvaultai.com |
| **Production App** | https://app.callvaultai.com |
| **App Repository** | https://github.com/Vibe-Marketer/brain |
| **Docs Repository** | https://github.com/Vibe-Marketer/mintlify-docs |

## Related Repositories

- **brain** (`/Users/Naegele/dev/brain`) - The main CallVault application (React, TypeScript, Supabase)
- **mintlify-docs** (`/Users/Naegele/dev/mintlify-docs`) - This documentation repository

## Structure

```
mintlify-docs/
├── docs.json                        # Mintlify configuration
├── index.mdx                        # Home page
├── why-callvault.mdx                # Value proposition
├── quickstart.mdx                   # Getting started
├── connecting-fathom.mdx            # Fathom integration guide
├── coming-soon.mdx                  # Roadmap
├── faq.mdx                          # Frequently asked questions
├── troubleshooting.mdx              # Troubleshooting guide
├── features/
│   ├── transcript-library.mdx       # Main library feature
│   ├── analytics.mdx                # Analytics tab
│   ├── fathom-sync.mdx              # Sync feature
│   ├── ai-chat.mdx                  # Chat feature
│   └── folders-tags.mdx             # Organization feature
├── guides/
│   ├── syncing-calls.mdx            # How to sync calls
│   ├── organizing-calls.mdx         # How to organize
│   ├── editing-transcripts.mdx      # How to edit transcripts
│   ├── exporting.mdx                # How to export
│   ├── using-chat.mdx               # How to use chat
│   └── settings.mdx                 # Settings guide
├── logo/
│   ├── light.svg                    # Logo for light mode
│   └── dark.png                     # Logo for dark mode
├── claude.md                        # Instructions for Claude AI agents
└── gemini.md                        # Instructions for Gemini AI agents
```

## Local Development

```bash
# Install Mintlify CLI
npm i -g mint

# Run dev server
mint dev

# View at http://localhost:3000
```

## Deployment

This repo is connected to Mintlify with a custom domain. Push to `main` to deploy automatically.

- **Custom Domain**: docs.callvaultai.com
- **Deployment**: Automatic on push to main

## Updating Documentation

1. Edit `.mdx` files for content changes
2. Edit `docs.json` for navigation/config changes
3. Commit and push to deploy
4. Changes typically go live within 2-5 minutes

## For AI Agents

If you're an AI agent working on this codebase:

- **Claude**: See [claude.md](./claude.md) for context and instructions
- **Gemini**: See [gemini.md](./gemini.md) for context and instructions

## Brand

- **Tagline**: Every call captured. Every insight findable.
- **Primary Color**: #FF8800 (Vibe Orange)
- **Target Audience**: Founder-led coaches, consultants, agencies, service businesses
