---
name: auto-updater
description: |
  Automatically update OpenClaw every night. Use when the user wants their agent to stay up-to-date 
  with the latest OpenClaw version. Runs a cron job that stops the gateway, runs the update, and restarts.
  Triggered when user mentions: "update yourself", "auto update", "nightly update", "keep updated", 
  "self update", or any variation of updating the agent.
---

# Auto-Updater Skill

This skill keeps OpenClaw updated by running a nightly cron job that:
1. Stops the OpenClaw gateway
2. Runs the update
3. Restarts the gateway
4. Reports success/failure

## Quick Setup

To enable auto-updates, say "set up auto-updater" or "enable nightly updates" and I'll create the cron job for you.

## How It Works

The update process:
1. `openclaw gateway stop` - Gracefully stops the gateway
2. `openclaw update.run` - Downloads and installs updates
3. `openclaw gateway` - Restarts the gateway

The cron runs daily at 4 AM by default.

## Change Update Time

To change the time, tell me "change update time to [time]" and I'll update the cron schedule.

Example: "Change to 2 AM" → schedule becomes `0 2 * * *`

## Manual Update

To update manually now, say "update yourself" or "run update now".

## Troubleshooting

If the update fails:
- Check logs with `openclaw status`
- Try running manually: `openclaw update.run`
- Verify internet connectivity

## Use Cases

- Keep agent running latest version automatically
- Scheduled maintenance during low-usage hours (early morning)
- Hands-free updates - no manual intervention needed
