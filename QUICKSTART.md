# Blissium Quick Start Guide

Get up and running with Blissium in under 5 minutes.

## What is Blissium?

Blissium automatically generates and runs Playwright tests for your webapp dynamically based on your diff and git commit message. No test writing required! 
Optionally, you can export some or all of the test cases to your code base test suite as part of your code changes.


## Installation

```bash
npm install -g blissium
```

## Prerequisites

- Node.js 18+
- A webapp with a dev server
- Git repository with commits
- Anthropic API key ([get one here](https://console.anthropic.com/))

## Quick Start

### 1. Set API Key

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

**Make it permanent** (add to `~/.bashrc` or `~/.zshrc`):
```bash
echo 'export ANTHROPIC_API_KEY=sk-ant-...' >> ~/.zshrc
source ~/.zshrc
```

### 2. Initialize in Your Project

```bash
cd your-webapp
blissium init
```

Follow the prompts:
- Enter your dev server URL (e.g., `http://localhost:3000`)
- Configure authentication if needed (optional)

### 3. Make Changes & Commit

```bash
# Make your changes
# ...

# Commit with a descriptive message
git add .
git commit -m "Add dark mode toggle to navbar"
```

### 4. Start Dev Server

```bash
npm run dev  # or yarn dev, pnpm dev, etc.
```

### 5. Verify Changes

```bash
blissium verify
```

Blissium will:
1. Read your commit message as the intent and the diff of your code changes
2. Generate Playwright tests with AI
3. Run tests against your dev server
4. Show you pass/fail results

That's it! ✅

## Common Workflows

### Rerun Last Test (Save API Costs)
```bash
blissium verify --rerun
```

### See What's Happening (Headed Mode)
```bash
blissium verify --headed
```

### Debug Mode
```bash
blissium verify --debug
```

### Record Video & Screenshots
```bash
blissium verify --video --screenshots
```

### List All Saved Tests
```bash
blissium show-tests
```

### Edit a Test Interactively
```bash
blissium edit-test
```

Natural language editing:
- "Add a test for the delete button"
- "Increase timeouts to 10 seconds"
- "Change to use data-testid selectors"

### Export Test to include in your code base or for Debugging
```bash
blissium export-test
npx playwright test tests/*.spec.js --debug
```

## Authentication Setup

If your app requires login:

```bash
blissium init
```

When prompted:
1. Say "Yes" to authentication
2. Enter login page URL (e.g., `/login`)
3. Blissium auto-detects form fields
4. Confirm or adjust selectors
5. Enter test credentials

Blissium will automatically log in before running tests!

## Typical Workflow Example

```bash
# 1. Make feature changes
vim src/components/UserProfile.tsx

# 2. Commit with clear message
git add .
git commit -m "Add user avatar upload functionality"

# 3. Start dev server (if not already running)
npm run dev

# 4. Verify it works
blissium verify

# 5. If tests fail, check with headed mode
blissium verify --headed

# 6. If needed, edit the test
blissium edit-test
# "Make the file upload selector more specific"

# 7. Rerun with changes
blissium verify --rerun

# 8. All good? Push!
git push
```

## Troubleshooting

### "ANTHROPIC_API_KEY not set"
```bash
export ANTHROPIC_API_KEY=sk-ant-...
# Add to ~/.zshrc to persist
```

### "Dev server not responding"
Make sure your dev server is running:
```bash
npm run dev
```

Verify the URL in `.blissium/config.json` matches your server.

### "No git commits found"
Commit your changes first:
```bash
git add .
git commit -m "Describe your changes"
```

### Tests fail but feature works
Try:
1. Run with `--headed` to see what's happening
2. Run with `--debug` to see full details
3. Use `blissium edit-test` to fix test issues
4. Check commit message is clear and specific

### "Authentication failed"
1. Verify credentials in `.blissium/config.json`
2. Run `blissium verify --headed` to watch login
3. Manually check selectors in browser DevTools
4. Re-run `blissium init` to reconfigure

## Tips for Best Results

✅ **Write clear commit messages**
- Good: "Add dark mode toggle with localStorage persistence"
- Bad: "fix stuff"

✅ **Commit focused changes**
- One feature per commit works better than multiple changes

✅ **Use descriptive selectors**
- `data-testid` attributes make tests more reliable

✅ **Start dev server before verify**
- Blissium needs a running server to test against

✅ **Check `.blissium/` in `.gitignore`**
- Don't commit test files and credentials!

## Configuration

Config is stored in `.blissium/config.json`:

```json
{
  "serverUrl": "http://localhost:3000",
  "auth": {
    "required": true,
    "loginUrl": "/login",
    "usernameSelector": "input[type='email']",
    "passwordSelector": "input[type='password']",
    "submitSelector": "button[type='submit']",
    "testUsername": "test@example.com",
    "testPassword": "password123"
  }
}
```

Edit this file if you need to adjust settings.

## What Gets Installed?

When you install Blissium:
- Blissium CLI (~39KB)
- Dependencies (~10MB): Anthropic SDK, Inquirer, etc.
- Playwright browser (~300-500MB): Chromium for running tests

Total: ~310-510MB (standard for browser automation tools)

## Cost

Blissium is **free**. You only pay for:
- Anthropic API usage: **~$0.01-0.05 per verification**

Use `--rerun` flag to skip API calls and reuse saved tests!

## What's Next?

- Read the [full README](https://github.com/bliss-labs-ai/blissium) for advanced features
- Check out [all commands](https://github.com/bliss-labs-ai/blissium#commands)
- Learn about [video/screenshot artifacts](https://github.com/bliss-labs-ai/blissium#video-and-screenshot-artifacts)
- Explore [interactive test editing](https://github.com/bliss-labs-ai/blissium#blissium-edit-test)

## Getting Help

- **Issues**: [GitHub Issues](https://github.com/bliss-labs-ai/blissium/issues)
- **Questions**: Open a discussion on GitHub
- **Documentation**: Full README at [github.com/bliss-labs-ai/blissium](https://github.com/bliss-labs-ai/blissium)

## Quick Reference

| Command | What it does |
|---------|--------------|
| `blissium init` | Initialize in project |
| `blissium verify` | Verify latest commit |
| `blissium verify --rerun` | Rerun saved test (no API) |
| `blissium verify --headed` | Show browser window |
| `blissium verify --video` | Record test video |
| `blissium verify --screenshots` | Capture failure screenshots |
| `blissium show-tests` | List all saved tests |
| `blissium edit-test` | Edit test with AI |
| `blissium export-test` | Export to Playwright format |

---

**Ready to start?** Run `blissium init` in your project directory!
