# ClearLedger AI - Vercel Deployment

This Vite app is now ready for Vercel deployment.

## Deploy From GitHub

1. Push this project to GitHub.
2. Open Vercel and choose **Add New Project**.
3. Import the repository.
4. Vercel should detect Vite automatically.
5. Use these settings:

| Setting | Value |
| --- | --- |
| Framework Preset | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

## Environment Variables

Add these in Vercel only if you connect the real backend and AI services:

```env
VITE_API_URL=https://your-api-domain.com/api
VITE_AI_API_URL=https://your-ai-engine-domain.com
```

The current frontend still runs demo data without these variables.

## Create A Zip For Upload

From the project root, run:

```bash
zip -r clearledger-ai-vercel.zip . \
  -x "node_modules/*" \
  -x "dist/*" \
  -x ".git/*" \
  -x "*.env" \
  -x "server/node_modules/*" \
  -x "ai-engine/__pycache__/*"
```

Upload `clearledger-ai-vercel.zip` to Vercel or any host that supports Vite projects.