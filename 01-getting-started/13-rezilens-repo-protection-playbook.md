# Repository Branch Protection Playbook


This playbook establishes a branch protection strategy that balances developer autonomy with production safety across Rezilens's repositories.

## Branch Strategy & Access Control

### Branch Hierarchy

```
draft → dev → staging → main (prod)
  ↓       ↓       ↓        ↓
 Open   Owner   Owner   Owner
```

### Protection Levels

**Draft Branch**

- Purpose: Experimental features, initial development work
- Merge Access: All repository members
- Protection: Minimal (optional PR reviews)

**Dev Branch**

- Purpose: Integration environment for active development
- Merge Access: Repository Owner(s) only
- Protection: High

**Staging Branch**

- Purpose: Pre-production testing and validation
- Merge Access: Repository Owner(s) only
- Protection: High

**Main Branch (Production)**

- Purpose: Production-ready code
- Merge Access: Repository Owner(s) only
- Protection: Maximum

## Implementation Guide


1. Designate 1-2 primary owners (recommend having a backup)

2. Navigate to: `Repository → Settings → Branches`
    
3. Add classic branch protection rule
    
    **Main Branch:**
    
    - Branch name pattern: `main`
    - ☑ Require a pull request before merging
        - ☑ Require approvals: 1
        - ☑ Dismiss stale pull request approvals when new commits are pushed
    - ☑ Require status checks to pass before merging
        - ☑ Require branches to be up to date before merging
    - ☑ Require conversation resolution before merging
    - ☑ Require signed commits (optional but recommended)
    - - ☑ Do not allow bypassing the above settings
    - ☑ Restrict who can push to matching branches
        - Add: `@owners-team`
    
    
    **Staging & Dev:** Same as Main
    
    **Draft:**
    
    - Branch name pattern: `draft`
    - ☑ Require a pull request before merging (optional)
    - ☑ Require status checks to pass before merging (basic CI only)
    - Leave push restrictions empty
4. **Create Teams:**
    
    - Organization Settings → Teams
    - Create `repo-name-owners` team
    - Add designated owners
    - Grant "Maintain" or "Admin" role to repo



**Standard Development Flow:**

1. **Feature Development**
    
    ```
    Developer creates feature branch from draft
    → Opens PR to draft
    → Any team member merges to draft
    → Testing in draft environment
    ```
    
2. **Promotion to Dev**
    
    ```
    Developer opens PR: draft → dev
    → Owner reviews and approves
    → Owner merges to dev
    → Automated tests run in dev environment
    ```
    
3. **Promotion to Staging**
    
    ```
    Owner opens PR: dev → staging
    → Owner reviews changes
    → Owner merges to staging
    → QA/UAT testing in staging environment
    ```
    
4. **Production Release**
    
    ```
    Owner opens PR: staging → main
    → Final review and approval
    → Owner merges to main
    → Automated deployment to production
    ```
