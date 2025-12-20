# CallVault Documentation

Documentation site for CallVault - Every Call Becomes a Conversion Asset.

Built with [Mintlify](https://mintlify.com).

## Documentation Structure

```
mintlify-docs/
├── docs.json                    # Main configuration
├── index.mdx                    # Landing page
├── quickstart.mdx               # Getting started guide
├── connecting-fathom.mdx        # Fathom integration setup
├── features/
│   ├── meeting-intelligence.mdx # AI analysis feature
│   ├── profits-framework.mdx    # PROFITS insight categories
│   ├── content-generation.mdx   # Content creation feature
│   └── workspaces.mdx           # Organization feature
├── guides/
│   ├── analyzing-calls.mdx      # How to analyze calls
│   ├── generating-content.mdx   # How to generate content
│   ├── organizing-transcripts.mdx # Organization strategies
│   └── search-and-filters.mdx   # Search functionality
└── logo/
    ├── light.svg                # Light mode logo
    └── dark.svg                 # Dark mode logo
```

## Local Development

### Prerequisites

- Node.js 19 or higher
- npm

### Setup

1. Install the Mintlify CLI:
   ```bash
   npm i -g mint
   ```

2. Run the development server:
   ```bash
   mint dev
   ```

3. View at `http://localhost:3000`

### Making Changes

1. Edit `.mdx` files to update content
2. Edit `docs.json` to change navigation or settings
3. Changes auto-reload in the browser

## Deployment

### Option 1: Mintlify Dashboard (Recommended)

1. Go to [dashboard.mintlify.com](https://dashboard.mintlify.com)
2. Sign in or create an account (free Hobby plan available)
3. Click "New Project"
4. Connect your GitHub repository
5. Select this repository and branch
6. Configure your custom domain (optional)
7. Click "Deploy"

Changes pushed to the main branch will auto-deploy.

### Option 2: GitHub App

1. Install the [Mintlify GitHub App](https://dashboard.mintlify.com/settings/organization/github-app)
2. Authorize access to this repository
3. Push changes to the default branch
4. Deployment happens automatically

## Configuration

### docs.json

Main settings file controlling:
- **name**: Site name ("CallVault")
- **colors**: Brand colors (orange theme)
- **navigation**: Page structure and tabs
- **logo**: Light/dark mode logos
- **navbar**: Top navigation links
- **footer**: Social links

### Adding New Pages

1. Create a new `.mdx` file
2. Add frontmatter (title, description, icon)
3. Add the page path to `docs.json` navigation
4. Restart dev server if needed

### Updating Navigation

Edit the `navigation` section in `docs.json`:

```json
{
  "navigation": {
    "tabs": [
      {
        "tab": "Documentation",
        "groups": [
          {
            "group": "Getting Started",
            "pages": ["index", "quickstart", "new-page"]
          }
        ]
      }
    ]
  }
}
```

## Free Plan Limits

The Mintlify Hobby (free) plan includes:
- 1 editor seat
- Custom domain support
- Full documentation platform
- Web editor for quick changes
- Basic analytics

Note: AI features (Assistant, Writing agent) require the Pro plan.

## Troubleshooting

### Dev server not starting
```bash
mint update
```

### Page showing 404
- Verify the page is listed in `docs.json` navigation
- Check file path matches navigation path

### Styling issues
- Clear browser cache
- Restart dev server: `Ctrl+C` then `mint dev`

## Resources

- [Mintlify Documentation](https://mintlify.com/docs)
- [MDX Components](https://mintlify.com/docs/components)
- [Configuration Reference](https://mintlify.com/docs/settings)
