---
name: workflow-automation-lifehacks
description: Supercharge daily computing, workstation efficiency, and tech workflows with high-leverage power user shortcuts, shell automations, keyboard-first navigation, and scriptable productivity pipelines. Use this skill when seeking tech lifehacks, terminal one-liners, shell aliases, browser productivity hacks, text manipulation with regex/sed/awk, Raycast/Alfred automations, or cross-tool synchronization.
---

# Tech Lifehacks & Workflow Automation Wizard ⚡🧙‍♂️

A specialized skill for power users, developers, and tech professionals who want to eliminate repetitive friction, navigate computers at the speed of thought, and automate mundane computer tasks.

---

## ⌨️ 1. The Keyboard-First OS Philosophy

Moving your hands between keyboard and mouse thousands of times a day costs cognitive focus. Transform your desktop into a keyboard-first command center.

### 1. Global App & Window Management (Raycast / Alfred / PowerToys)
- **Single-Keystroke Window Snapping**: Bind window snapping to `Hyper + Left / Right / Full` (Hyper key = CapsLock mapped to `Ctrl + Shift + Alt + Cmd`).
- **Clipboard History with Fuzzy Search**: Never lose a copied token or link. Keep a searchable 30-day clipboard buffer accessible via `Cmd/Win + Shift + V`.
- **System Snippets / Text Expanders**:
  - `;email` -> Expands to your primary email.
  - `;meet` -> Pastes your personal Google Meet / Zoom link.
  - `;shrug` -> `¯\_(ツ)_/¯`
  - `;zoom` -> Formats current date and meeting notes template.

---

## 💻 2. Command Line & Shell Lifehacks (Bash / Zsh / PowerShell)

### Essential Shell Aliases to Save Hours
Add these high-velocity aliases to your `.zshrc` or `$PROFILE`:

```bash
# Quick navigation
alias ..="cd .."
alias ...="cd ../.."
alias ....="cd ../../.."

# Enhanced listings (using eza / lsd / modern ls)
alias ll="ls -lah --color=auto"

# Fast IP lookup
alias myip="curl -s ifconfig.me && echo"

# Port inspection (find what's hogging port 3000 or 8080)
# macOS / Linux:
alias port="lsof -i :"
# Windows PowerShell:
# function port($p) { Get-Process -Id (Get-NetTCPConnection -LocalPort $p).OwningProcess }

# Quick temporary HTTP server in any directory
alias serve="python3 -m http.server 8000"

# Kill all matching processes safely
alias killp="pkill -f"
```

### The Terminal Power Tools Stack
Replace outdated 1980s UNIX utilities with modern Rust/Go successors:
- `cat` ➔ **`bat`**: Syntax highlighting, line numbers, and Git integration in the terminal.
- `find` ➔ **`fd`**: Intuitive syntax (`fd filename`), ignores `.git` and `node_modules` by default, 10x faster.
- `grep` ➔ **`ripgrep` (`rg`)**: Ultra-fast recursive code search that respects `.gitignore`.
- `cd` ➔ **`zoxide` (`z`)**: Smarter `cd` that learns your frequent directories (`z proj` jumps straight to `/Users/you/work/deep/projects`).
- `ctrl+r` ➔ **`fzf`**: Interactive fuzzy finder for shell history, files, and git commits.

---

## 🌐 3. Browser & Web Productivity Hacks

### 1. Custom URL Search Engines
Configure your browser search bar with custom keywords:
- `gh <repo>` ➔ `https://github.com/search?q=%s`
- `npm <package>` ➔ `https://www.npmjs.com/package/%s`
- `so <question>` ➔ `https://stackoverflow.com/search?q=%s`
- `yt <video>` ➔ `https://www.youtube.com/results?search_query=%s`

### 2. Browser Console One-Liners
- **Make any web page editable**: Open dev tools console and run:
  ```javascript
  document.designMode = 'on';
  ```
  *(Instantly edit text, headings, or test layout changes directly on the page)*
- **Extract all image URLs from a webpage**:
  ```javascript
  copy([...new Set($$('img').map(img => img.src))].join('\n'));
  ```

---

## 📑 4. Quick Data & File Manipulation Lifehacks

### 1. Instant JSON Pretty Printing and Querying
```bash
# Pretty-print API response from terminal
curl -s https://api.github.com/users/octocat | jq .

# Filter specific fields with jq
curl -s https://api.github.com/users/octocat | jq '{login, public_repos, followers}'
```

### 2. Batch Renaming & Media Compression with FFmpeg
```bash
# Convert any heavy video to an optimized web MP4 in one line:
ffmpeg -i input.mov -vcodec libx264 -crf 24 -preset fast output.mp4

# Extract audio from a video file:
ffmpeg -i input.mp4 -vn -c:a copy output.m4a
```

---

## 📋 The Daily Friction Audit

Review your repetitive tasks weekly using the **"Rule of Three"**:
1. If you type the exact same shell command or text snippet 3 times in a week, make it an alias or snippet.
2. If you click 5 times to accomplish a repeated routine, create a keyboard macro or script.
3. Keep all configuration files (dotfiles) in a private GitHub repo managed via symlinks or a bare Git repository.
