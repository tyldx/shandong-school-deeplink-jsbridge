# Shandong School (闪动校园) Student App: Deep-link Allowlist Bypass to JSBridge Privilege Escalation

[中文](README.zh.md)

Vulnerability research and PoC for `com.huachenjie.shandong_school` 8.8.1 (versionCode 26102914). CVE-2026-156237 ([VDB-462006](https://vuldb.com/vuln/462006)).

## Documents

| File | Content |
|---|---|
| [`REPORT.md`](REPORT.md) | Main report |
| [`poc/`](poc/) | PoC code |
| [`tools/md2pdf.py`](tools/md2pdf.py) | Markdown to PDF |

## Scope

All testing was performed on the official production app using test accounts registered and controlled by the reporter. No third-party accounts were targeted, and no credentials or data belonging to others were obtained or used.

Limitations: tested only on Android app version 8.8.1 (Android 17); the iOS app and other versions were not tested.

## License

[MIT](LICENSE)
