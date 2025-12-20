# Gemini Agent Instructions - CallVault Documentation

This file provides context for Gemini AI agents working on the CallVault documentation repository.

## Project Overview

**CallVault** is an AI-powered conversation vault that captures, organizes, and makes searchable all important business calls. It integrates with Fathom to automatically import meeting transcripts and enables natural language querying via AI Chat.

**Tagline**: Every call captured. Every insight findable.

## URLs & Resources

| Resource | URL |
|----------|-----|
| **Live Documentation** | https://docs.callvaultai.com |
| **Production App** | https://app.callvaultai.com |
| **App Repository (brain)** | https://github.com/Vibe-Marketer/brain |
| **Docs Repository** | https://github.com/Vibe-Marketer/mintlify-docs |

## Repository Locations

When working locally, the repositories are located at:

- **Main App (brain)**: `/Users/Naegele/dev/brain`
- **Documentation**: `/Users/Naegele/dev/mintlify-docs`

## This Repository

This is the **documentation repository** built with [Mintlify](https://mintlify.com). It contains:

- `.mdx` files for documentation pages
- `docs.json` for Mintlify configuration and navigation
- Logo and favicon assets
- AI agent instruction files (this file)

## Tech Stack (Documentation)

- **Platform**: Mintlify
- **Format**: MDX (Markdown with JSX components)
- **Deployment**: Automatic on push to `main`
- **Custom Domain**: docs.callvaultai.com

## Tech Stack (Main App - brain repo)

- **Frontend**: React 18, TypeScript, Vite
- **UI**: Tailwind CSS, Radix UI, shadcn/ui
- **Backend**: Supabase (Auth, Database, Edge Functions)
- **AI**: OpenAI, Anthropic APIs
- **Integration**: Fathom (call recording/transcription)

## Key Features to Document

1. **Transcript Library** - Central hub with 3 tabs: Transcripts, Sync, Analytics
2. **Fathom Sync** - Automatic and manual sync from Fathom
3. **AI Chat** - Natural language querying with citations
4. **Folders & Tags** - Organization system
5. **Analytics** - Sentiment analysis, speaker metrics, call statistics
6. **Export** - PDF, DOCX, ZIP download options
7. **Transcript Editing** - Inline editing, speaker fixes, trimming

## Brand Guidelines

- **Primary Color**: #FF8800 (Vibe Orange)
- **Light Accent**: #FFAA33
- **Dark Accent**: #E67700
- **Target Audience**: Founder-led coaches, consultants, agencies, service businesses
- **Tone**: Professional, clear, action-oriented

## Documentation Structure

```
Getting Started/
├── index.mdx              # Home/landing page
├── why-callvault.mdx      # Value proposition
├── quickstart.mdx         # Quick setup guide
├── connecting-fathom.mdx  # Fathom integration
└── coming-soon.mdx        # Roadmap

Features/
├── transcript-library.mdx # Main library
├── analytics.mdx          # Analytics tab
├── fathom-sync.mdx        # Sync feature
├── ai-chat.mdx            # AI Chat feature
└── folders-tags.mdx       # Organization

How-To Guides/
├── syncing-calls.mdx      # Sync walkthrough
├── organizing-calls.mdx   # Organization guide
├── editing-transcripts.mdx # Editing guide
├── exporting.mdx          # Export guide
├── using-chat.mdx         # Chat walkthrough
└── settings.mdx           # Settings guide

Help/
├── faq.mdx                # FAQ
└── troubleshooting.mdx    # Troubleshooting
```

## Working on Documentation

### Adding a New Page

1. Create a new `.mdx` file in the appropriate directory
2. Add frontmatter with title, description, and icon
3. Add the page path to `docs.json` navigation
4. Commit and push to deploy

### Frontmatter Template

```mdx
---
title: Page Title
description: Brief description for SEO and previews
icon: icon-name
---

# Page Title

Content here...
```

### Common Mintlify Components

```mdx
<Note>Important information</Note>
<Tip>Helpful tip</Tip>
<Warning>Caution message</Warning>
<Info>Informational note</Info>

<Card title="Card Title" icon="icon-name" href="/path">
  Card description
</Card>

<CardGroup cols={2}>
  <Card>...</Card>
  <Card>...</Card>
</CardGroup>

<Steps>
  <Step title="Step 1">Content</Step>
  <Step title="Step 2">Content</Step>
</Steps>

<Accordion title="Question?">Answer</Accordion>

<AccordionGroup>
  <Accordion>...</Accordion>
</AccordionGroup>
```

### Local Development

```bash
cd /Users/Naegele/dev/mintlify-docs
npm i -g mint  # if not installed
mint dev       # starts at http://localhost:3000
```

### Deployment

Push to `main` branch. Mintlify auto-deploys within 2-5 minutes.

## When Updating Documentation

1. **Always verify against the actual app** - Read the brain repo code to confirm features work as documented
2. **Keep content accurate** - Don't document features that don't exist
3. **Use consistent terminology** - Match the UI labels in the app
4. **Test locally first** - Run `mint dev` to preview changes
5. **Update navigation** - Add new pages to `docs.json`

## Common Tasks

### Document a New Feature

1. Explore the feature in the brain repo (`/Users/Naegele/dev/brain`)
2. Understand how it works from the code
3. Create or update the relevant `.mdx` file
4. Add screenshots if helpful (place in `/images/`)
5. Update FAQ if needed
6. Push to main

### Fix Inaccurate Documentation

1. Read the actual app code in brain repo
2. Compare against current documentation
3. Update the `.mdx` files to match reality
4. Verify with `mint dev`
5. Push to main

### Update Brand/Messaging

1. Check `/Users/Naegele/Downloads/callvault-brand/` for brand documents
2. Update relevant pages with new messaging
3. Ensure consistency across all pages
4. Push to main

## Important Reminders for Gemini

- **The main app is called "brain"** but the product is **CallVault**
- **Always check the actual code** before documenting features
- **The docs deploy automatically** - just push to main
- **Brand color is orange (#FF8800)** - not blue or other colors
- **Target users are founders/consultants** - not enterprise or developers

## Files to Ignore

- `node_modules/` - Dependencies
- `.mintlify/` - Mintlify cache

## Getting Help

- Mintlify docs: https://mintlify.com/docs
- CallVault app code: `/Users/Naegele/dev/brain`
- Brand materials: `/Users/Naegele/Downloads/callvault-brand/`
