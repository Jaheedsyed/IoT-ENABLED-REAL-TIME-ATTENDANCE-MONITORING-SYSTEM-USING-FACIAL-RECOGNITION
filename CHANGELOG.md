# Changelog

## 1.0.0 - Repository consolidation

- Consolidated the uploaded enrollment, training, camera-recognition, LCD, CSV, and Firebase scripts into a Python package and CLI.
- Replaced hard-coded machine paths with a configurable local data directory.
- Added daily CSV de-duplication and optional Firebase synchronization.
- Made the LCD, buzzer, and Firebase integrations optional so the core code can be developed without Raspberry Pi peripherals.
- Removed the uploaded Firebase service-account key and documented credential rotation.
- Added unit tests, hardware notes, privacy guidance, and reproducible setup instructions.
