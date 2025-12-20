# CallVault Documentation

Documentation for [CallVault](https://app.callvaultai.com) - Every Call Becomes a Conversion Asset.

Built with [Mintlify](https://mintlify.com).

## Structure

```
mintlify-docs/
├── docs.json                     # Mintlify configuration
├── index.mdx                     # Home page
├── quickstart.mdx                # Getting started
├── connecting-fathom.mdx         # Fathom integration guide
├── features/
│   ├── transcript-library.mdx    # Main library feature
│   ├── fathom-sync.mdx           # Sync feature
│   ├── ai-chat.mdx               # Chat feature
│   └── folders-tags.mdx          # Organization feature
├── guides/
│   ├── syncing-calls.mdx         # How to sync calls
│   ├── organizing-calls.mdx      # How to organize
│   ├── using-chat.mdx            # How to use chat
│   └── settings.mdx              # Settings guide
└── logo/
    ├── light.svg                 # Logo for light mode
    └── dark.png                  # Logo for dark mode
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

This repo is connected to Mintlify. Push to main to deploy.

## Updating Documentation

1. Edit `.mdx` files for content changes
2. Edit `docs.json` for navigation/config changes
3. Commit and push to deploy

## URLs

- **Production App**: https://app.callvaultai.com
- **Documentation**: (your Mintlify URL)
