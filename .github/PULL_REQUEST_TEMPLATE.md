## Description

<!-- Provide a clear description of your changes -->

## Type of Change

<!-- Check the relevant boxes -->

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code refactoring
- [ ] Test improvements
- [ ] Dependency updates

## Related Issues

<!-- Link to related issues using keywords: Fixes #123, Closes #456, Related to #789 -->

Fixes #

## Changes Made

<!-- List the main changes -->

-
-
-

## Testing

<!-- Describe the tests you ran and provide instructions to reproduce -->

### Test Coverage

- [ ] All tests pass (`make test`)
- [ ] Coverage is maintained or improved
- [ ] New tests added for new functionality

### Manual Testing

<!-- Describe manual testing steps -->

1.
2.
3.

## Screenshots / Demo

<!-- If applicable, add screenshots or demo GIFs -->

## PR shepherding

<!-- Report the evidence and decision for this PR, not a batch approval. -->
- Group PRs by blocker for diagnosis and preparation. Run final CI and merge one PR at a time against the actual target branch; recheck later PRs after each landing.
- Record the repository, PR number, exact action, head SHA, and base SHA for each decision. If any changes, revalidate the evidence and approval before acting. After merging, verify the PR state and landed commit on the target branch.
- Verify approved signatures over the full applicable commit range. Check every required result on the exact head or its GitHub-generated integration commit tied to that head and base. Verify the expected reporting app when configured; list passed, pending, failed, and skipped separately. A skip is not a pass, and an absent essential gate is not evidence of readiness.
- Classify risk from the actual diff, not the title, label, or extension. Only a named, owner-approved, genuinely low-risk docs PR is eligible for native auto-merge, and only if all essential gates are enforced. Command, credential, or permission guidance requires appropriate human review. Behavior changes require independent review and an explicit owner decision; do not use native auto-merge for them.

## Checklist

### Code Quality

- [ ] Code follows the project's style guidelines (`make lint` passes)
- [ ] Code is properly formatted (`make format` run)
- [ ] Type hints added for new functions (`make type-check` passes)
- [ ] Docstrings added/updated (Google style)
- [ ] No new warnings introduced

### Testing

- [ ] Unit tests added/updated
- [ ] Integration tests added (if applicable)
- [ ] All tests pass locally
- [ ] API tests pass (if modified API integration)
- [ ] Coverage ≥ 65% (target: 85%)

### Documentation

- [ ] README.md updated (if needed)
- [ ] CHANGELOG.md updated under "Unreleased"
- [ ] Docstrings updated
- [ ] Examples updated (if applicable)
- [ ] Configuration docs updated (if config changed)

### Security

- [ ] No secrets/API keys in code
- [ ] Input validation added
- [ ] Error messages don't leak sensitive info
- [ ] Dependencies scanned for vulnerabilities

### Backwards Compatibility

- [ ] No breaking changes (or documented in CHANGELOG)
- [ ] Migration guide provided (if breaking changes)
- [ ] Deprecation warnings added (if deprecating features)

## Performance Impact

<!-- Describe any performance implications -->

- [ ] No significant performance impact
- [ ] Performance improved
- [ ] Performance may be affected (details below)

**Details:**

## Additional Notes

<!-- Any additional information for reviewers -->

## Reviewer Checklist

<!-- For reviewers -->

- [ ] Code reviewed
- [ ] Tests reviewed
- [ ] Documentation reviewed
- [ ] Approved for merge
