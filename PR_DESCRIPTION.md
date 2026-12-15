# PR: Add payment input validation

> **Draft status:** `feature/add-payment-validation` currently points to the same commit as `main` (`a106b6f`). There are no branch commits and `main...HEAD` has an empty diff. The source files described below are untracked in the working tree, so they are not yet part of a PR. Include them in a commit before opening a PR.

## Summary and context

The working tree contains a proposed payment-validation module. It defines validation for payment amount type, positivity, and payment type. No further business context is present in the repository.

## Detailed changes

- `src/payment_rules.py` defines `SUPPORTED_TYPES` (`domestic` and `international`) and `validate_payment(amount, payment_type)`.
- The function raises `TypeError` when `amount` is not a `Decimal`, and `ValueError` for a non-positive amount or unsupported payment type.
- `src/__init__.py` is empty.

These are working-tree files only; the current branch diff does not contain them.

## API and configuration impact

- The proposed module exposes `src.payment_rules.validate_payment`.
- No existing call sites or application integration are present in the inspected files.
- No configuration changes are in the branch diff. The tracked `.gitignore` on `main` excludes `.venv/`, `__pycache__/`, `.pytest_cache/`, `site/`, `.env`, and `*.pyc`.
- No dependency or runtime configuration files are present.

## Tests

Not run. No test files or test-runner configuration were found in the repository. No test result is claimed.

## Security and privacy

The proposed code validates values supplied to the function and contains no credentials or external data handling. No security testing was performed.

## Compatibility and breaking changes

No branch changes are currently committed, so no compatibility impact can be established from the branch diff. The proposed module adds a callable but has no existing callers in the inspected working tree.

## Deployment and migration

No deployment configuration, database schema, or migration files are present in the repository. No deployment steps can be determined from the available evidence.

## Known limitations

- The proposed source is untracked and absent from the branch diff.
- No tests, documentation beyond the minimal README, or integration call sites are present.
- Payment type support is limited to the two values listed in `SUPPORTED_TYPES`.

## Reviewer focus

- Confirm the accepted payment types and whether validation should be integrated into an application call path.
- Review amount edge cases and the expected exception behavior.
- Add focused tests for invalid types, zero/negative amounts, and unsupported payment types before relying on this validation.
