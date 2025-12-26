# Developer Environment Setup & Workflow

This document outlines the developer environment setup and workflow to ensure consistency and quality in development.

**Overview:**

* This guide helps new developers quickly understand our branching, repository, and CI/CD structure.
* All examples are **customizable** based on the repository you are working on.
* We have **main repositories** for both frontend and backend, and each main repository may contain multiple **module repositories**.
* Customize paths, module names, and commands according to your assigned repository.
* This document includes an example Pull Request (PR) template to guide new developers in submitting changes.

---

## Branching Strategy for System Development

The branching structure for the system is organized as follows:

```
main (production)
├── staging
├── develop
├── draft
└── feature branches
    ├── feature/user-authentication
    ├── feature/order-management
    ├── hotfix/critical-bug-fix
    └── release/v1.2.0
```

### Draft Branch

* A dedicated branch named **`draft`** exists.
* All sub-branches are cloned from this branch.
* After implementation, changes are merged back quickly into **`draft`**.
* Developers use this branch for **draft testing** and **presentations**.
* Once stable, a **merge request** is created to **`develop`**.

### Draft & Develop Branches

* Both **`draft`** and **`develop`** are managed by the technical team.
* Changes (even if unstable) are pushed into **`draft`**.
* Stable features are merged from **`draft`** into **`develop`**, serving as a **release candidate** for **`staging`**.

### Working Branches (Temporary)

#### Feature Branches

* **Pattern**: `feature/[ticket-id]-[brief-description]`
* **Purpose**: Individual feature development
* **Lifespan**: Created from `develop`, merged back to `develop`, then deleted
* **Examples**:

    * `feature/APP-123-user-authentication`
    * `feature/APP-456-order-management-ui`
    * `feature/INFRA-789-monitoring-dashboard`

#### Hotfix Branches

* **Pattern**: `hotfix/[ticket-id]-[brief-description]`
* **Purpose**: Critical production fixes
* **Lifespan**: Created from `main`, merged to both `main` and `develop`
* **Examples**:

    * `hotfix/APP-999-security-vulnerability`
    * `hotfix/INFRA-888-memory-leak-fix`

#### Release Branches

* **Pattern**: `release/v[major].[minor].[patch]`
* **Purpose**: Prepare releases, final testing, and bug fixes
* **Lifespan**: Created from `develop`, merged to both `main` and `develop`
* **Examples**:

    * `release/v1.2.0`
    * `release/v2.0.0-beta`

#### Branching Workflow

```
main ←─── release/v1.2.0 ←─── develop ←─── draft ←─── feature/AUTH-123-oauth-integration
  ↑                              ↑
hotfix/CRITICAL-001        bugfix/BUG-456-login-fix
```

### CI/CD Process

* **Draft** and **Develop** branches are deployed by the development team and infrastructure officer to dedicated development servers.
* Deployments use **Docker images** based on the latest commits.

---
## 1. GitHub SSH Access Guide (if not exist)

### 1. Create SSH Key

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

If not supported:

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

### 2. Add Key to SSH Agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### 3. Copy Public Key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the full output.

### 4. Add Key to GitHub

* GitHub → Settings → **SSH and GPG keys**
* Click **New SSH Key**
* Paste the key
* Save

### 5. Test Connection

```bash
ssh -T git@github.com
```

### 6. Clone Using SSH

```bash
git clone git@github.com:username/repo.git
```

## 2. Working with the Repository

### Clone the Repository (draft Base)

```
git clone --branch draft <repository-url>
cd <repository>
```

### Create a Sub Feature Branch

```
git checkout -b feature/<ticket-id>-<short-description>
# Example: feature/APP-123-user-authentication
```

### Make Changes

* Edit files in your local repository (customize examples based on your repo and module):

```
nano README.md
```

### Add, Commit, Push Changes

```
git add .
git commit -m "Your descriptive commit message"
git push origin feature/<ticket-id>-<short-description>
```

### Merge Back into Draft

* Merge changes from feature branch into **`draft`** for testing and presentation.
* When stable, merge **`draft`** → **`develop`**.

---

## 3. Branching Workflow

1. **Feature Sub-Branches:** for new features, cloned from `draft` or `develop`.
2. **Draft Branch:** aggregates all feature sub-branches.
3. **Develop Branch:** release candidate for staging.
4. **Staging Branch:** pre-release testing.
5. **Main Branch:** production-ready code.

---

## 4. Commit Message Guidelines

We follow **Conventional Commits** specification for automated changelog generation and semantic versioning.

### Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

* `feat:` - New feature
* `fix:` - Bug fix
* `docs:` - Documentation changes
* `style:` - Code style changes (formatting, etc.)
* `refactor:` - Code refactoring
* `test:` - Adding or modifying tests
* `chore:` - Maintenance tasks
* `security:` - Security-related changes
* `perf:` - Performance improvements

### Examples

```
feat(auth): implement OAuth 2.0 integration

Add support for Google and Microsoft OAuth providers
- Configure OAuth client credentials
- Implement token validation middleware
- Add user profile synchronization

Closes: AUTH-123
```

---

## 5. Pull Request (PR) Policies

### Required PR Criteria

* **Minimum 2 approvers** (1 senior developer + 1 peer)
* **Automated checks pass** (CI pipeline, security scans, tests)
* **Branch protection** enabled on `main`, `develop`, `staging`
* **Linear history** enforced through squash merging
* **Linked work items** (Jira ticket reference required)

### PR Review Process

1. **Automated Analysis** - CI pipeline runs all checks
2. **Security Review** - SAST/DAST scans complete successfully
3. **Peer Review** - Manual code inspection by qualified reviewer
4. **Architecture Review** - Senior developer approval for significant changes
5. **Documentation Update** - README, API docs, changelog updates verified

### Example Pull Request Template

```
# GD-XXXX – <Title>

## Summary
Brief description of what changed and why.

## Scope
- **Affected:**
- **Out of scope:**

## How to Test
1. Steps for verifying changes
2. Expected results

## User-Visible Changes
- [ ] UI changes (add screenshots/GIFs if applicable)
- [ ] No user-facing changes

## API / Contracts
- Endpoints / payload changes:
- ENV vars (add/remove/rename):

## Data / Migrations
- Migrations:
- Rollback:

## Dependencies
- New libraries/packages added:
- Removed/updated dependencies:

## Performance & Risks
- Performance impact:
- Known risks & rollback plan:

## References
- Jira:
- Branch:
- Author:
- Date:

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code refactoring
- [ ] UI change

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] E2E tests pass
- [ ] Manual testing completed

## Checklist
- [ ] My code follows the project's style guidelines
- [ ] I have updated relevant configuration files
- [ ] I have performed a self-review of my code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix or feature works
- [ ] New and existing unit tests pass locally
- [ ] Any dependent changes have been merged and published

## Related Issues
Closes #[issue number]
```

---

## 6. Release Flow

1. `draft` → `develop` → `staging` → `main`.
2. Tags created for production releases from `main`.
3. Hotfixes created from `main` and merged back into `develop` and `staging`.

---

## 7. Branch Naming Conventions

* **feature/**, **bugfix/**, **hotfix/**, **release/**

Examples:

```
feature/APP-123-user-authentication
bugfix/BUG-456-login-error
hotfix/APP-999-critical-payment-bug
release/v1.2.0
```

---

## 8. Tag Naming

Format: `v<major>.<minor>.<patch>-<environment>`

Examples:

* `v1.1.6-draft`
* `v1.1.6-develop`
* `v1.1.6-staging`
* `v1.1.6-stable`

---

## 9. GitHub Workflow Integration

* Triggered by tag pushes.
* Builds Docker images and pushes to DockerHub or GCR.
* Secrets include GCP_PROJECT_ID, GCP_SA_KEY, DOCKER_USERNAME, DOCKER_PASSWORD.
* Workflow examples are included for **DockerHub**, **GCR**, and **self-hosted runners**.

---

## 10. Access Management

### Repository Access Levels

* **Read:** All team members, stakeholders
* **Write:** Developers, QA engineers (branch restrictions apply)
* **Admin:** Dev lead, Infra. engineer
* **Owner:** CTO

---

## 11. Summary for New Developers

* Always branch from `draft`.
* Do not commit directly to `develop` or `main`.
* Use sub-feature branches.
* Merge **sub-feature → draft → develop → staging → main**.
* Follow commit and branch naming conventions.
* Customize all examples for your specific repository and modules.
* Frontend and backend each have main repositories with multiple module repositories; follow this structure when working on your assigned modules.

| Branch  | Tag Example    | Purpose                 | Docker Image Type |
| ------- | -------------- | ----------------------- | ----------------- |
| draft   | v1.1.6-draft   | Integration builds      | Draft image       |
| develop | v1.1.6-develop | Development builds      | Develop image     |
| staging | v1.1.6-staging | Pre-release builds      | Staging image     |
| main    | v1.1.6-stable  | Production-ready builds | Stable image      |

**Recommendation:** Always use `-stable` for production tags to avoid confusion.
