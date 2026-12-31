## Summary

- What changed?
- Why did it change?

## Risk

- User-facing risk:
- Operational/security risk:
- Rollback plan:

## Validation

Use [RUNBOOK](../docs/RUNBOOK.md#validation) for required checks. Report results
and explain any omitted checks.

- [ ] Documentation, instructions or scripts changed: diff check, docs validation and native preflight pass
- [ ] iOS executable changed: Swift build, tests and unsigned simulator build pass
- [ ] Backend or scripts changed: relevant checks in RUNBOOK pass
- [ ] Relevant integration/device checks run when behavior changed
- [ ] For UI changes: simulator/device screenshots reviewed and evidence attached
- [ ] Durable contracts and procedures updated where needed
- [ ] Commit trailers reviewed (`Co-authored-by` present only when intentional and explicitly approved)

## Release Notes

- [ ] Label applied for release categorization (`feature`, `fix`, `breaking`, `security`, `chore`, `ci`, `dependencies`)
- [ ] Breaking changes are explicitly called out in PR body if applicable
