# Contributing

1. Create a branch for each change.
2. Keep biometric datasets, attendance logs, model files, `.env` files, and service-account credentials out of Git.
3. Add or update unit tests for changes to storage, configuration, or recognition workflow.
4. Run `python -m pytest` and `python -m compileall -q src tests` before opening a pull request.
5. Document any hardware-specific wiring or dependency changes, and distinguish tested behavior from expected behavior.

Never submit real face images, personal attendance data, or private cloud credentials in an issue or pull request.
