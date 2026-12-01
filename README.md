# Android Permission Checker

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Version](https://img.shields.io/badge/Version-v1.0.0-orange?style=flat)](https://github.com/A-z-exe/AndroidPermissionChecker/releases)
[![CI](https://github.com/A-z-exe/AndroidPermissionChecker/actions/workflows/ci.yml/badge.svg)](https://github.com/A-z-exe/AndroidPermissionChecker/actions/workflows/ci.yml)

CLI tool that reads an `AndroidManifest.xml`, lists the permissions an app requests,
flags the dangerous ones and returns a weighted risk score. Runs offline — no APK,
no emulator, no network.

## Install

```bash
git clone https://github.com/A-z-exe/AndroidPermissionChecker.git
cd AndroidPermissionChecker
python -m pip install -r requirements.txt   # colorama is optional
```

## Usage

```bash
# text report
python main.py path/to/AndroidManifest.xml

# machine-readable report
python main.py path/to/AndroidManifest.xml --output json

# try the bundled sample
python main.py examples/AndroidManifest.xml
```

### Sample output

```
Total Permissions     : 6
Normal Permissions    : 1
Dangerous Permissions : 5
Risk Score            : 85/100  →  High
```

## How the score works

Each permission in the table below adds its weight; the total is capped at 100.

| Score | Level |
|-------|-------|
| 0–29 | Low |
| 30–69 | Medium |
| 70–100 | High |

Weights are deliberately simple (for example `READ_SMS` 25, `ACCESS_BACKGROUND_LOCATION`
25, `CAMERA` 20, `WRITE_CONTACTS` 15, `POST_NOTIFICATIONS` 5). Edit `DANGEROUS_PERMS`
in `main.py` to match your own model — the score is a teaching aid, not a verdict.

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Low risk |
| `5` | Medium risk |
| `10` | High risk |
| `2` | Manifest missing or invalid XML |
| `3` | Unexpected error |

Exit codes make the tool usable in CI: fail a build when an app crosses a threshold.

## JSON output

`--output json` prints a single object with `total_permissions`,
`normal_permissions`, `dangerous_permissions`, `risk_score`, `risk_level`,
`dangerous_list`, `normal_list` and `all_permissions`.

## Getting a manifest from an APK

```bash
apktool d target.apk -o decoded        # decoded/AndroidManifest.xml
python main.py decoded/AndroidManifest.xml --output json
```

Only inspect apps you own or are explicitly authorized to analyze.

## License

MIT — see [LICENSE](LICENSE).

Author: [AmirHossein Zarei](https://a-z-exe.github.io/) · [GitHub](https://github.com/A-z-exe)
