# Release Document - 19 Dec 2025

**Release Date:** 19 Dec 2025
**Release Manager:** Sharoz Akbar
**Release Type:** Major

---

## Executive Summary

Brief overview of this release, including key features, improvements, and business impact.

---

## Release Information

### Version Details

- **Current Version: ** V3.0.0
- **Previous Version:** V2.0.0
- **Branch/Tag:** [e.g., release/v1]

### Release Timeline

- **Code Freeze:** 17 Dec 2025, 3:00 PM
- **QA Sign-off:**  19 Dec 2025, 12:00 PM
- **Dev Deployment:** 19 Dec 2025, 1:30 PM- 3:00 pm
- **Production Deployment:**

---

## Features & Changes

### New Features

1. **XX**
    - Description:
    - Ticket:
    - Components:
    - Owner:
    - Database Change:
    - Config Change:
    - Impact:
    - Document updated:

1. TanStack Query Caching Strategy Implementation
    - Description: Implemented comprehensive caching strategy using TanStack Query across all modules (Assessment,
      Audit, Compliance, Risk, Governance, Assets, Task, Issue,
      Frameworks, Report BI). Created 26+ cached composables for frequently accessed data with automatic cache
      invalidation on company switch and logout. Refactored API service layer       
      for cleaner code. Fixed authentication token handling and session management. Reduced API calls by ~60-70% with
      improved page load performance.
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1255
    - Components: digrc-user-panel (All Modules)
    - Owner: Amir
    - Config Change: NA
    - Document updated: Yes

2. Idle Auto Logout Implementation
    - Description: Implemented automatic user logout after configurable inactivity period to enhance security and
      session management. Created reusable useIdleLogout composable
      leveraging VueUse's useIdle hook to track user activity (mouse movements, clicks, keyboard input, touch events).
      Timeout duration is fetched from server via user login response       
      (idle_timeout_minutes field) with 15-minute fallback if not provided. Integrated in authenticated app module with
      reactive timeout updates. Features include automatic session
      termination, internationalized toast notification, complete session cleanup (tokens, cache, user data), and
      automatic redirect to login page.
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1536
    - Components: digrc-user-panel / digrc-admin-panel
    - Owner: Amir
    - Config Change: **Backend API Change Required** - Add idle_timeout_minutes field to login/verify responses
    - Document updated: NA

### Enhancements

1. **SearchInput Clear Icon Fix Across Filter Sections**
    - Description: Fixed non-functional clear icon (X) in SearchInput components by implementing missing clearTitle()
      handlers and @clear event bindings. Clear button now properly resets search input and triggers filter updates
      across all affected modules
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1939
    - Components: digrc-user-panel (Risk, Task, Compliance, Audit modules)
    - Owner: Amir
    - Config Change: NA
    - Document updated: NA

2. **Async Component Imports for Performance Optimization**
    - Description: Implemented lazy loading for 14 modal components across Governance and Frameworks modules using
      defineAsyncComponent(). Modals load on-demand, reducing initial      
      JavaScript bundle size and improving first page load performance.
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1805
    - Components: digrc-user-panel (Strategy Planning, Policy & Documents, Company Structure, Frameworks)
    - Owner: Amir
    - Config Change: NA
    - Document updated: NA

3. **Improve workflow dependency in backend**
    - Add a Runner workflow and fix runner class in backend for a run schedule automations 
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1867
    - Modules: automation
    - Owner: Hussein
    - Config Change: NA
    - Document updated: NA

4. **Add a database config for redis**
    - Add a config for a database number in redis
    - Ticket: https://rezilens-gulf.atlassian.net/browse/GRCPRD-1732
    - Modules: Core
    - Owner: Hussein
    - Config Change: 
      - API_SERVICE_REDIS_DATABASE (number 0 - 15)
    - Document updated: NA

---

## Sign-off

### Approvals Required

- [ ] **Infra Lead:**
- [ ] **Dev Lead:**
- [ ] **QA Lead:**
- [ ] **CTO:**

### Release Status

- [ ] **GO** - Ready for production
- [ ] **NO-GO** - Issues must be resolved
- [ ] **DEFERRED** - Postponed to [Date]

---

### Release Notes (User-Facing)

```
Version X.X.X - [Release Date]

New Features:
- Feature 1: Description
- Feature 2: Description

Improvements:
- Improvement 1: Description
- Improvement 2: Description

Bug Fixes:
- Fixed issue where X caused Y
- Resolved problem with Z

Known Issues:
- Issue 1: Description and workaround
```

---

**Document Version:** 1.0
**Last Updated:** [YYYY-MM-DD]
**Next Review:** [YYYY-MM-DD]
