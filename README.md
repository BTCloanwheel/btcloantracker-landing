# BTCLoanTracker Landing Page

Professional landing page for BTCLoanTracker - Bitcoin Loan & Dividend Wheel Tracker.

## Quick Deploy to Vercel

### Option 1: Vercel CLI (Fastest)

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Deploy:
   ```bash
   cd btcloantracker-landing
   vercel
   ```

3. Follow the prompts:
   - Set up and deploy? **Y**
   - Which scope? **Select your account**
   - Link to existing project? **N**
   - Project name? **btcloantracker** (or your choice)
   - Directory? **./** (current)
   - Override settings? **N**

4. Your site will be live at: `https://btcloantracker.vercel.app` (or similar)

### Option 2: GitHub + Vercel Dashboard

1. Create a GitHub repository:
   ```bash
   cd btcloantracker-landing
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOURUSERNAME/btcloantracker-landing.git
   git push -u origin main
   ```

2. Go to [vercel.com](https://vercel.com)
   - Sign in with GitHub
   - Click "Add New Project"
   - Import your repository
   - Click "Deploy"

3. Done! Vercel will give you a URL.

### Option 3: Drag & Drop

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the `btcloantracker-landing` folder into the browser
3. Vercel will deploy automatically

## Custom Domain

After deploying:

1. Go to your project on Vercel Dashboard
2. Click "Settings" → "Domains"
3. Add your domain: `btcloantracker.com`
4. Update your domain's DNS as instructed

## Files

```
btcloantracker-landing/
├── index.html      # Full landing page
├── vercel.json     # Vercel config
└── README.md       # This file
```

## For Stripe Verification

When Stripe asks for your website URL, provide:
- `https://btcloantracker.vercel.app` (or your custom domain)

This landing page shows:
- What your product does
- Pricing tiers
- That it's a legitimate subscription service
