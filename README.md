# Image Background Remover

AI-powered background removal tool built with Next.js and Remove.bg API.

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- Cloudflare account
- Remove.bg API Key (free 50 calls/month)

### Local Development

```bash
npm install
export REMOVE_BG_API_KEY="your-api-key"
npm run dev
```

### Deployment to Cloudflare Pages

```bash
npm run deploy
```

Then in Cloudflare dashboard → Settings → Environment Variables:
- Name: `REMOVE_BG_API_KEY`
- Value: your Remove.bg API key

## 📁 Project Structure

```
├── src/app/
│   ├── api/remove-bg/route.ts   # API endpoint
│   ├── page.tsx                 # Main UI
│   ├── layout.tsx               # Root layout
│   └── globals.css              # Styles
├── next.config.ts
└── package.json
```

## 🛠️ Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Styling**: Tailwind CSS v4
- **Runtime**: Cloudflare Pages
- **AI**: Remove.bg API