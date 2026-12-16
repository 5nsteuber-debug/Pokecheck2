# PokéCheck Android

Native Android wrapper with an offline-persisted checklist (localStorage) and live German species names from PokéAPI.

## Build
GitHub Actions runs automatically on push to main/master. You can also start it manually under Actions → Build PokéCheck APK → Run workflow.
Download `PokeCheck-APK` from the workflow run's Artifacts section.

The app needs internet access on first load to fetch the current PokéAPI species list. Checklist marks are stored locally on the device.
