# Supabase Keep-Alive GitHub Actions

A GitHub Actions workflow to automatically keep your Supabase free tier projects active and prevent automatic pause due to inactivity.

## Problem

Supabase free tier projects are automatically paused after **7 consecutive days of inactivity**. This can be frustrating for development projects or side projects that are not accessed frequently.

## Solution

This repository contains a GitHub Actions workflow that automatically sends periodic requests to your Supabase project to keep it active.

## How It Works

- **Schedule**: The workflow runs every 6 hours (`0 */6 * * *`)
- **Action**: Sends a simple HTTP request to your Supabase API endpoint
- **Result**: Keeps your project marked as "active", preventing automatic pause

## Setup Instructions

### Step 1: Customize Your Supabase Project URL

1. Go to `.github/workflows/main.yml`
2. Replace `vgtemfrbcsjifktomilc` with your actual Supabase project reference ID
   - You can find this in your Supabase dashboard URL: `https://supabase.com/dashboard/project/<YOUR_PROJECT_ID>`

### Step 2: Optional - Add Your API Key

If you want to make authenticated requests:

1. Go to Supabase Settings > API Keys
2. Copy your "anon" (publishable) key
3. Add it to `.github/workflows/main.yml` by replacing `REPLACE_WITH_YOUR_ANON_KEY`

### Step 3: Enable GitHub Actions

Make sure GitHub Actions is enabled for your repository:
1. Go to Settings > Actions > General
2. Ensure "Allow all actions and reusable workflows" is selected

## Testing

You can manually trigger the workflow:

1. Go to the Actions tab
2. Select "Keep Supabase Alive" workflow
3. Click "Run workflow"

## Customization

### Change Schedule

Edit the `cron` expression in `.github/workflows/main.yml`:

- Every 6 hours (default): `0 */6 * * *`
- Every 3 hours: `0 */3 * * *`
- Every 12 hours: `0 */12 * * *`
- Every day at noon UTC: `0 12 * * *`

Learn more about cron syntax: https://crontab.guru

## Important Notes

- This workflow is designed for **free tier projects only**
- Paid plans don't have automatic pause, so this is not needed
- The workflow respects GitHub Actions free tier limits (2000 minutes/month)
- No sensitive data is exposed in the workflow (uses public endpoints)

## License

MIT
