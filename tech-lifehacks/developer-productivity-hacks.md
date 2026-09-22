---
name: developer-productivity-hacks
description: Accelerate developer velocity and daily coding workflows with advanced Git rescue techniques, Docker build caching, rapid local dev environments, cURL/HTTPie API debugging, and dotfile automation. Use this skill when dealing with messy git history, setting up disposable environments, debugging network traffic, optimizing build times, or establishing lightning-fast terminal-based dev workflows.
---

# Developer Productivity Hacks & Git Rescue 🛠️⚡

A targeted toolkit of high-leverage developer tricks, emergency Git rescue recipes, container shortcuts, and environment setup hacks that save hours during intense development and debugging cycles.

---

## 🛟 1. The Emergency Git Rescue Toolkit

Mistakes happen in Git. Here is how to reverse disaster without panic.

### 1. The "I Lost My Work" Lifesaver (`git reflog`)
Git almost never deletes commits immediately, even after `git reset --hard` or deleting a branch.
```bash
# View the chronological history of HEAD movement:
git reflog

# Output example:
# e4f82a1 HEAD@{0}: reset: moving to HEAD~2
# 7b2c910 HEAD@{1}: commit: Important unpushed feature work

# Recover the lost commit instantly:
git branch recovery-branch 7b2c910
```

### 2. Git Worktrees (Zero-Switching Branch Isolation)
Instead of stashing or cloning the entire repository again to review a PR or hotfix production while midway through a huge feature:
```bash
# Create a new working folder for the hotfix branch without touching your current directory:
git worktree add ../project-hotfix hotfix-branch

# Switch into that folder, fix the bug, commit, and push:
cd ../project-hotfix

# Remove the worktree when done:
git worktree remove ../project-hotfix
```

### 3. Binary Search for Bugs (`git bisect`)
Pinpoint the exact commit that introduced a regression across 500 commits in seconds:
```bash
git bisect start
git bisect bad                 # Current commit is broken
git bisect good v1.4.0         # v1.4.0 was known to be working

# Git will checkout the midpoint commit. Run your test:
npm test                       # or pytest / cargo test

# Tell git the result:
git bisect good                # or git bisect bad

# Repeat until Git names the exact culprit commit!
git bisect reset
```

---

## 🐳 2. High-Speed Docker & Container Hacks

### 1. BuildKit & Layer Cache Optimization
Speed up slow Docker builds by 5x–10x:
```bash
# Enable modern BuildKit engine
export DOCKER_BUILDKIT=1
```
In your `Dockerfile`, copy package manifests BEFORE source code so dependency downloads are cached:
```dockerfile
# GOOD: Cached layer
COPY package.json package-lock.json ./
RUN npm ci

# Source changes only bust this later layer:
COPY . .
```

### 2. Reclaim Terabytes of Disk Space
```bash
# Remove dangling images, stopped containers, build cache, and unused networks:
docker system prune -a --volumes
```

---

## ⚡ 3. Lightning-Fast API Testing in Terminal

Skip launching heavy GUI tools when testing endpoints:

```bash
# Measure precise DNS, TLS, and response time with cURL:
curl -w "\nDNS: %{time_namelookup}s | Connect: %{time_connect}s | TTFB: %{time_starttransfer}s | Total: %{time_total}s\n" \
  -o /dev/null -s https://api.example.com/v1/health

# Send JSON payload with HTTPie:
http POST https://api.example.com/v1/auth/login email=dev@example.com password=secret
```

---

## 🎛️ 4. Essential Git Aliases for Velocity

Add these to your `~/.gitconfig`:

```ini
[alias]
  # Beautiful graph log
  lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
  
  # Undo last commit but keep changes staged:
  uncommit = reset --soft HEAD~1
  
  # Discard all unstaged changes cleanly:
  nuke = reset --hard HEAD
  
  # Interactive rebase of last 5 commits:
  tidy = rebase -i HEAD~5
  
  # Quick amend without opening editor:
  oops = commit --amend --no-edit
```

---

## 📋 Daily Productivity Protocol

- [ ] Regularly run `git reflog` checks before destructive operations.
- [ ] Use `git worktree` when context-switching across branches.
- [ ] Cache dependency installation steps at top of Dockerfiles.
- [ ] Measure TTFB and API latency directly via cURL timing strings.
- [ ] Store developer dotfiles in version control for rapid new machine onboarding.
