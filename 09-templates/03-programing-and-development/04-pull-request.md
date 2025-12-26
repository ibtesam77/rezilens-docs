# Pull Request (PR) Process

1. Push your sub-feature branch to GitHub.
2. Merge it back into the `draft` branch.
3. When the `draft` branch is stable, open a Pull Request targeting `develop`.
4. Use the **Pull Request Template** provided in the repository and ensure it is fully completed.
5. PR should include (following the template):
    - Description of the feature or fix.
    - Related issue/task ID.
    - Screenshots (if UI-related).
6. Reviewers will:
    - Verify code quality.
    - Run tests.
    - Provide feedback.
7. Once approved, the PR is merged into `develop`.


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

---

## Type of Change

- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update (only for module-level docs)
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
- [ ] I have made corresponding changes to the documentation (if module-level change)
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Any dependent changes have been merged and published

## Related Issues

Closes #[issue number]

```