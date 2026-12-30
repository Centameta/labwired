# Contributing to LabWired Core

First off, thank you for considering contributing to LabWired! It's people like you that make LabWired such a great tool.

## How Can I Contribute?

### Reporting Bugs
- Use the **Bug Report** template.
- Describe the exact steps to reproduce the issue.
- Include your `system.yaml` and the firmware version if applicable.

### Suggesting Enhancements
- Use the **Feature Request** template.
- Explain why this enhancement would be useful to most LabWired users.

### Adding New Architectures or Peripherals
- We love new hardware support!
- Check out our [Peripheral Modeling Guide](docs/peripherals.md).
- Ensure you include unit tests for new peripherals.
- Use the **New Peripheral** PR template.

## Style Guide
- Run `cargo fmt` before committing.
- Ensure `cargo clippy` passes without warnings.
- Write clear, concise commit messages.

## Local Pre-Hooks (Required)

Install the local pre-commit hooks so CI failures (format/lint) are caught before push:

```bash
./scripts/install-hooks.sh
```

Installed hooks (from `.pre-commit-config.yaml`, run on commit and push):

- `cargo fmt --all -- --check`
- `cargo clippy --all-targets --locked -- -D warnings`

Extended manual gates that pre-commit does not run:

- `scripts/pre-commit.sh`: host-scope `cargo check` and validation-status drift
- `scripts/pre-push.sh`: targeted core test suites (`LABWIRED_PREPUSH_FULL=1` adds the workspace)
- `scripts/ci/pre-push.sh`: what `pr-gate` checks

## Pull Request Process
1. Create a branch from `main`.
2. Ensure the **`core-integrity`** status check passes (formatting, linting, workspace tests).
3. If you touch board models, configs, or examples, the relevant **Smoke Tests** and **Coverage Matrix** checks will trigger automatically. Ensure they pass if triggered.
4. Update relevant documentation.
5. Your PR will be reviewed by the maintainers.


## License
By contributing, you agree that your contributions will be licensed under the MIT License.
