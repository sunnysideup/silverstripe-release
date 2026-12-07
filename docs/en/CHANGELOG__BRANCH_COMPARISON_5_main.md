# Breaking changes: 5 -> main

Compared: `5` (f4a694e) -> `main` (e734295), generated 2026-12-07.

## Summary

The only breaking change is in `composer.json`. The module now requires Silverstripe framework 6.3.10 or newer, so sites on framework 4 or 5 can no longer install it.

## Breaking changes

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`.
  - Likely to break: sites or modules on Silverstripe 4 or 5 can no longer install this branch.
  - Fix: upgrade the project to Silverstripe 6 (6.3.10 or newer) before switching, or stay on branch `5`.
- `sunnysideup/flush-front-end` (`5.x-dev`) is no longer required.
  - Likely to break: projects that relied on this module being installed through this package will lose it.
  - Fix: require `sunnysideup/flush-front-end` directly in your own `composer.json` if you still use it.
