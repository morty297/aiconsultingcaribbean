# Venice + Claude Code Router - Local Setup Guide

## What This Does

Normally, Claude Code talks directly to Anthropic (the company that makes Claude).
The "router" is a small program that sits in between and redirects those
conversations to Venice.ai instead — so you pay only for what you use (no subscription).

---

## Step 1: Install Node.js

Node.js is the engine that runs the router. You only need to do this once.

1. Go to https://nodejs.org
2. Click the big green **LTS** button to download
3. Open the downloaded file and follow the installer (just click "Next" through everything)
4. To check it worked, open **Terminal** (Mac) or **Command Prompt** (Windows) and type:

```
node --version
```

You should see something like `v22.x.x`. Any version `v18` or higher is fine.

---

## Step 2: Install Claude Code and the Router

In the same Terminal window, type these two commands one at a time (press Enter after each):

```
npm install -g @anthropic-ai/claude-code
```

```
npm install -g @musistudio/claude-code-router
```

"npm" is like an app store for developer tools — it came with Node.js.

---

## Step 3: Create the Router Config Folder

```
mkdir -p ~/.claude-code-router
```

The `~` means "my home folder" (like /Users/yourname on Mac).

---

## Step 4: Create the Config File

### On Mac/Linux:

Copy and paste this entire block into Terminal and press Enter:

```bash
cat > ~/.claude-code-router/config.json << 'CONFIGEND'
{
  "APIKEY": "",
  "LOG": true,
  "LOG_LEVEL": "info",
  "API_TIMEOUT_MS": 600000,
  "HOST": "127.0.0.1",
  "Providers": [
    {
      "name": "venice",
      "api_base_url": "https://api.venice.ai/api/v1/chat/completions",
      "api_key": "YOUR_VENICE_API_KEY_HERE",
      "models": [
        "claude-opus-45",
        "claude-sonnet-45",
        "claude-opus-4-6"
      ],
      "transformer": {
        "use": ["anthropic"]
      }
    }
  ],
  "Router": {
    "default": "venice,claude-opus-45",
    "think": "venice,claude-opus-45",
    "background": "venice,claude-opus-45",
    "longContext": "venice,claude-opus-45",
    "longContextThreshold": 100000
  }
}
CONFIGEND
```

### Then replace the placeholder with your real API key:

**Mac/Linux:**
```bash
sed -i '' 's/YOUR_VENICE_API_KEY_HERE/VENICE-INFERENCE-KEY-Y1GQKdDBVgXrWmE8_3enSAART7Ov4P7BgFNudSHoVz/' ~/.claude-code-router/config.json
```

**Linux only (if the above doesn't work):**
```bash
sed -i 's/YOUR_VENICE_API_KEY_HERE/VENICE-INFERENCE-KEY-Y1GQKdDBVgXrWmE8_3enSAART7Ov4P7BgFNudSHoVz/' ~/.claude-code-router/config.json
```

### On Windows (Command Prompt):

1. Open Notepad:
```
notepad %USERPROFILE%\.claude-code-router\config.json
```
2. Paste the JSON config from above
3. Replace `YOUR_VENICE_API_KEY_HERE` with your actual key
4. Save and close

---

## Step 5: Start It Up

Every time you want to use Claude Code through Venice:

```
ccr start
ccr code
```

That's it! You're now using Claude through Venice (pay-per-token).

---

## Handy Commands

| What you want to do         | Command       |
|-----------------------------|---------------|
| Start the router            | `ccr start`   |
| Open Claude Code via Venice | `ccr code`    |
| Stop the router             | `ccr stop`    |
| Check if it's running       | `ccr status`  |
| Restart after config change | `ccr restart` |

---

## Troubleshooting

**"command not found: ccr"**
Node.js might not be installed, or npm's global folder isn't in your PATH.
Try closing and reopening Terminal, then retry.

**"command not found: node"**
You need to install Node.js first (Step 1).

**Router starts but Claude Code doesn't connect**
Check that your API key is correct in `~/.claude-code-router/config.json`.
You can verify your key works by going to https://venice.ai/settings/api.
