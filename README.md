# OpenClaw Auto-Updater

A skill for OpenClaw that automatically updates your agent every night.

## What It Does

This skill sets up a nightly cron job that:
1. Stops the OpenClaw gateway
2. Runs `openclaw update.run` to fetch and install updates
3. Restarts the gateway
4. Reports the results

## Installation

### Option 1: Install from ClawHub (recommended)

```bash
clawhub install auto-updater
```

### Option 2: Manual Installation

1. Copy the `auto-updater` folder to your skills directory:
   ```bash
   cp -r auto-updater ~/.openclaw/skills/
   ```

2. Restart your OpenClaw gateway:
   ```bash
   openclaw gateway restart
   ```

## Usage

Once installed, simply tell your agent:

- **"Set up auto-updater"** - Creates the nightly update cron job
- **"Update yourself now"** - Runs an update immediately  
- **"Change update time to [time]"** - Changes when updates run

### Default Schedule

Updates run daily at **4 AM** (local time). You can change this by asking to change the time.

## Configuration

### Change Update Time

Tell your agent: "Change update time to 2 AM" or any time you prefer.

The cron uses standard cron syntax:
- `0 4 * * *` = 4 AM daily
- `0 2 * * *` = 2 AM daily
- `0 6 * * *` = 6 AM daily

### View Current Schedule

```bash
openclaw cron list
```

### Disable Auto-Updates

```bash
openclaw cron disable <job-id>
```

## How It Works

The skill creates an isolated cron job that:

1. **Stops** the gateway: `openclaw gateway stop`
2. **Updates** OpenClaw: `openclaw update.run`
3. **Restarts** the gateway: `openclaw gateway`
4. **Reports** success/failure to your chat

## Troubleshooting

### Update Failed

Check the error:
```bash
openclaw status
```

Try running manually:
```bash
openclaw update.run
```

### Cron Not Running

Check cron status:
```bash
openclaw cron list
```

Re-enable if needed:
```bash
openclaw cron enable <job-id>
```

## Requirements

- OpenClaw v2026.02+ 
- Gateway running in local mode
- Internet connection for updates

## License

MIT

## Author

Built for the OpenClaw community.
