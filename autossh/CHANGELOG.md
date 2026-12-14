# Changelog

## 0.3.1

- Fix the app exiting with code 100 right after start: it now runs with
  `init: false`, so the base image's s6-overlay init is PID 1 instead of
  Docker's init.
- Drop the unused core configuration mapping (the deprecated `config`
  map type); the tunnel never reads it.
- Rebuilt on ApexOS app base 21.0.11 (Alpine 3.24).
