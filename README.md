# Codex YOLO PyQt PyCharm Skills

Codex skills for turning existing Windows Python computer-vision assets into runnable PyCharm and PyQt deliverables.

## Included Skills

- `windows-pyqt-ultralytics-desktop-app`
- `pycharm-runnable-python-deliverable`

## Why This Exists

Many local ML projects already have weights, configs, datasets, or custom modules. The right task is often not retraining; it is inspecting the real assets, loading them correctly, wrapping inference in a usable UI or script, and smoke-testing the result in the same Windows/PyCharm environment the user will use.

## Install

Copy the skill folders you want into your Codex skills directory:

```powershell
Copy-Item -Recurse .\skills\windows-pyqt-ultralytics-desktop-app "$env:CODEX_HOME\skills\"
```

If `CODEX_HOME` is not set, copy them into your user `.codex\skills` directory.

## Maintenance Notes

These skills emphasize existing asset discovery, dependency compatibility, Windows-safe path handling, and runnable verification over large rewrites.
