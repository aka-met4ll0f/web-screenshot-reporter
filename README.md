# web-screenshot-reporter

![CI](https://github.com/aka-met4ll0f/web-screenshot-reporter/actions/workflows/ci.yml/badge.svg)
![Type](https://img.shields.io/badge/Type-Automation-orange)

## Description
Batch web screenshot script with a navigable HTML index.

## Included scripts
- `web_screenshot_report.sh`: captures screenshots and builds a simple web viewer.

## Quick summary
| Script | Input | Output | Typical use |
|---|---|---|---|
| `web_screenshot_report.sh` | Host list + destination folder | `.png` captures + `index.html` | Visual evidence for web-surface reviews |

## Requirements
- Bash on Linux.
- `webscreenshot` command available in PATH.

## Usage
1. Grant execution permissions:
   - `chmod +x web_screenshot_report.sh`
2. Run the script:
   - `./web_screenshot_report.sh hosts.txt salida_screens`
3. Open the output:
   - `salida_screens/index.html`

## Author
- Author: **met4ll0f**
- GitHub: `https://github.com/aka-met4ll0f`

## Legal Notice
Use only with target-owner permission or in a controlled lab/CTF. The creator is not responsible for misuse.
