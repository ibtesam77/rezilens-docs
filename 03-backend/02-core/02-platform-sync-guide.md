# Platform Development & Sync Guide

This guide explains how to set up, develop, and sync a module-based project using Git and GitHub. It handles both public and private modules and keeps the main repository up to date automatically.

---

## Repository Structure

Your project is module-based:

```
main-repo/
├─ module/
│  ├─ Core/
│  ├─ user/
│  ├─ Company/
│  ├─ Media/
│  ├─ Logger/
│  ├─ Notification/
│  ├─ Nexus/
│  ├─ Governance/
│  ├─ Risk/
│  ├─ Compliance/
│  └─ ... other modules
├─ sync-all.sh
└─ other main repo files
```

- **Public modules**: hosted in open-source repos (no token required)  
- **Private modules**: require a GitHub token  

---

## Prerequisites

- Git installed (`git --version`)  
- Bash shell  
- GitHub personal access token for private repositories (with `repo` scope)

---

## Sync Script: `sync-all.sh`

This script:

- Pulls updates from all module repositories  
- Commits and pushes changes in each module  
- Adds new modules if missing  
- Commits and pushes main repository changes  
- Works on the `development` branch by default  
- Prompts for GitHub token if not set  

## Usage

1. Make script executable:

```
chmod +x sync-all.sh
```

2. Set token
```
export GITHUB_TOKEN=your_token_here
```

3. Run the script:

```
./sync-all.sh
```

4. If `GITHUB_TOKEN` is not set, the script will prompt for it.  

---

## Workflow

- **Add a new module**: add URL and path in `PUBLIC_MODULES` or `PRIVATE_MODULES` array, then run the script.  
- **Pull & push changes**: run the script to sync modules and main repo.  
- **Branch management**: default is `development`; to use another branch, change `BRANCH` variable in the script.  

---

## Security

- Never commit your GitHub token.  
- Use the prompt or environment variable to provide it at runtime.  

---

## Summary

- Single script manages **all modules and main repository**.  
- Supports **public and private repos** with token authentication.  
- Automatically pulls, commits, and pushes changes.  
- Ensures the main repo and modules are always up to date.
