# LINGO30 — Interactive Language Lessons

Two self-contained HTML apps to help Isabelle practice **European Portuguese** and **Castilian Spanish** at A1–A2 level.

## What's in this folder

- `Lecon_Portugais_Interactive.html` — Portuguese app, 10 themes (introductions, restaurant, directions, shopping, family & friends, food, studies & jobs, travel, birthday, aquarium)
- `Lecon_Espagnol_Interactive.html` — Spanish app, 7 themes (same as Portuguese minus family & friends)
- `README.md` — this file

Each app is a single HTML file that runs entirely in the browser. Features per theme:

- 30-minute lesson across 8 modules (objectives, warm-up, vocabulary, pronunciation, dialogue, exercises, quiz, memo)
- Audio playback (Text-to-Speech) of every phrase
- **Microphone-based pronunciation check** (Web Speech API)
- Interactive dialogue mode where the user plays one role and the app plays the other
- Fill-in-the-blank exercises, 5-question quizzes, flashcard-style memo

## Goal

Deploy these two files to GitHub Pages so Isabelle can open them on her iPhone over HTTPS. **The microphone feature only works over HTTPS** — opening the file directly from local storage on a phone breaks the mic.

The end result is two URLs like:
- `https://YOUR-USERNAME.github.io/lingo30/Lecon_Portugais_Interactive.html`
- `https://YOUR-USERNAME.github.io/lingo30/Lecon_Espagnol_Interactive.html`

She can add them to her iPhone home screen for a one-tap launch.

## Deployment — step by step

Open Terminal on the Mac (`⌘+Space`, type `Terminal`, Enter). Run each block one at a time and wait for each to finish before pasting the next.

### 1. Install Homebrew (if not already installed)

```bash
if ! command -v brew &>/dev/null; then
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
fi
```

After install, Homebrew prints two commands to add itself to your PATH — copy and run them. Then verify:

```bash
brew --version
```

### 2. Install GitHub CLI

```bash
brew install gh
```

### 3. Authenticate with GitHub

```bash
gh auth login
```

This is **interactive** — answer each prompt one by one:

- *Where do you use GitHub?* → Enter (default: GitHub.com)
- *Preferred protocol for Git operations?* → Enter (default: HTTPS)
- *Authenticate Git with your GitHub credentials?* → `Y`, Enter
- *How would you like to authenticate?* → Enter (default: Login with a web browser)
- An 8-character code appears (e.g. `A1B2-C3D4`). Copy it.
- Press Enter to open the browser at `github.com/login/device`
- Paste the code, sign in, click **Authorize**

You should see `✓ Authentication complete.` in the Terminal.

### 4. Set Git identity (one-time)

Replace with your real name and email:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 5. Initialize and push to a new GitHub repository

```bash
cd ~/Documents/CLAUDE/LINGO30
```

```bash
git init -b main
```

```bash
echo ".DS_Store" > .gitignore
```

```bash
git add .
```

```bash
git commit -m "Initial commit: Portuguese and Spanish language apps"
```

```bash
gh repo create lingo30 --public --description "Interactive language lessons" --source=. --push
```

### 6. Enable GitHub Pages

```bash
USERNAME=$(gh api user --jq .login)
gh api -X POST repos/$USERNAME/lingo30/pages \
  -f "source[branch]=main" \
  -f "source[path]=/"
```

### 7. Print the live URLs

```bash
USERNAME=$(gh api user --jq .login)
echo ""
echo "Portuguese: https://$USERNAME.github.io/lingo30/Lecon_Portugais_Interactive.html"
echo "Spanish:    https://$USERNAME.github.io/lingo30/Lecon_Espagnol_Interactive.html"
```

Wait 1–2 minutes after the previous step, then open the URLs. Send them to Isabelle (iMessage / email). She opens them in Safari on the iPhone → Share icon → **Add to Home Screen** for a one-tap launch.

## Updating the apps later

If the HTML files change (new themes, new vocabulary, etc.), push the updates:

```bash
cd ~/Documents/CLAUDE/LINGO30
git add .
git commit -m "Describe the change"
git push
```

The phone URL refreshes with the new version on next reload. Same URL forever.

## Troubleshooting

**`gh: command not found` after restarting Terminal.** PATH not loaded. Run:
```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```
(Use `/usr/local/bin/brew` instead if on Intel Mac.) To make it permanent:
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
```

**`git push` asks for a password.** Run `gh auth setup-git` once. If it still asks, paste a fine-grained Personal Access Token (created at `github.com/settings/personal-access-tokens/new`, scoped to repo `lingo30`, with Contents: Read and write) when prompted for the password.

**Pages activation says "422 Pages is already enabled".** Fine, it was already on. Skip and go to step 7.

**`gh repo create` says "name already exists".** A repo with that name already exists on your account. Either delete it at `github.com/YOUR-USERNAME/lingo30/settings` (Danger Zone), or use a different name in step 5 (e.g. `lingo30-app`) — adjust step 7's URL accordingly.

**Mic doesn't work on iPhone.** Check Safari → site settings → Microphone is allowed. The mic feature requires HTTPS, which GitHub Pages provides by default — so it should work once deployed.

## Browser compatibility

- **Desktop**: Chrome, Edge, Safari (full features including mic)
- **iPhone Safari**: TTS works, mic works on HTTPS
- **Android Chrome**: TTS works, mic works on HTTPS
- **Firefox**: TTS works, **no speech recognition** (mic disabled, app falls back to manual checkboxes)

## Voice quality on Mac

The default Spanish/Portuguese voices on macOS can sound robotic. For better quality:

System Settings → **Accessibility** → **Spoken Content** → next to "System Voice" click **(i)** → **Manage Voices** → tab **Portuguese** and **Spanish** → check the voices marked **(Premium)** or **(Enhanced)** to download (~100–500 MB each).

After install, restart Safari/Chrome and the new voices appear in the app's voice picker (Spanish app has a built-in picker; Portuguese uses the system default — let me know if you want a picker added there too).
