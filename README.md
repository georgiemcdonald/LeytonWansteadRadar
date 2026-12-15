# Leyton and Wanstead local radar

Internal briefing page for the office of Calvin Bailey MP. It lists local stories from Waltham Forest and Redbridge, each with a risk score, a reward score (both from Labour's point of view) and comms advice.

- Filter by borough, period (last week to last 12 months) and highest risk or highest reward.
- **Refresh** (claude.ai version only) searches local news for the selected period.
- **Add a post** (claude.ai version only): paste a post from a Facebook group, Nextdoor or WhatsApp to have it rated. Pasted posts are saved in that browser only. Remove residents' names first.

Opened outside claude.ai, the page shows the stories saved in the file, which a scheduled task refreshes each weekday morning.

Not an official Labour Party publication. Keep party-political work off parliamentary resources.

## Live version on Vercel

`api/radar.js` is a small Vercel function that runs Refresh and post rating using the Anthropic API, behind an office password.

1. Import this repo at vercel.com/new (no build settings needed).
2. In the Vercel project, go to Settings → Environment Variables and add:
   - `ANTHROPIC_API_KEY`: a key from console.anthropic.com (billed per use, separately from a Claude subscription)
   - `RADAR_PASSWORD`: a password to share with the office
3. Redeploy. On the Vercel address, Refresh and the post box appear and ask for the password once per browser.
