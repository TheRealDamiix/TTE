# TideBound Ecosystem — Vercel Deployment

Static site for the TideBound Ecosystem by Damiix · LSDT.

## Structure

```
/
├── index.html              # Main landing page
├── README-BlackFlag.html   # BlackFlag plugin README
├── README-Leviathan.html   # Leviathan plugin README
├── README-ShipWright.html  # ShipWright plugin README
├── README-Tradewinds.html  # Tradewinds plugin README
├── README-Windfall.html    # Windfall plugin README
├── README-Admiral.html     # Admiral plugin README
├── TTE_Update_1_4.html     # Update 1.4 changelog
└── vercel.json             # Vercel configuration
```

## Deployment

### Option A — Vercel CLI
```bash
npm i -g vercel
vercel
```

### Option B — Vercel Dashboard
1. Push this folder to a GitHub/GitLab/Bitbucket repo
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import the repo — Vercel will auto-detect it as a static site
4. Click **Deploy**

No build step required. Vercel serves the HTML files directly.

## Clean URLs (via vercel.json)

The `vercel.json` adds optional clean URL aliases:

| Clean URL         | File                      |
|-------------------|---------------------------|
| `/blackflag`      | README-BlackFlag.html     |
| `/leviathan`      | README-Leviathan.html     |
| `/shipwright`     | README-ShipWright.html    |
| `/tradewinds`     | README-Tradewinds.html    |
| `/windfall`       | README-Windfall.html      |
| `/admiral`        | README-Admiral.html       |
| `/update-1-4`     | TTE_Update_1_4.html       |
