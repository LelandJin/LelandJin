# Hi there, I'm Leland Jin 👋

[![README CI](https://github.com/LelandJin/LelandJin/actions/workflows/readme-ci.yml/badge.svg)](https://github.com/LelandJin/LelandJin/actions/workflows/readme-ci.yml)

I build native Windows tooling, small pieces of signed-artifact infrastructure, and front ends for AI coding agents. I also report and patch security issues in embedded firmware and its companion mobile apps.

## Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [Civ6-2K-Online-Fix](https://github.com/LelandJin/Civ6-2K-Online-Fix) | Unofficial fix for the Windows Steam version of Civilization VI when 2K services stay offline. It verifies the game build before touching the process and fails closed on anything it does not recognise. The 2.x line extends [yeeesy's original](https://github.com/yeeesy/Civ6-2K-Online-Fix) with newer game builds, 2K DNS/DoH/hosts repair, and mod auto-download repair. | C++, PowerShell, C# |
| [kimi-2007](https://github.com/LelandJin/kimi-2007) | Third-party web client that puts the Kimi Code CLI inside a 2007-era instant messenger window. It drives the real CLI in headless mode, streams tool calls over SSE, supports slash commands and multiple sessions, and ships as a single-file executable. | JavaScript, CSS, Node.js SEA |
| [ghosternus-id](https://github.com/LelandJin/ghosternus-id) | Experimental read-only registry of signed SSH public-key profiles, published through GitHub Pages. Private keys never leave the device, and the build rejects malformed, duplicated, or tampered profiles. | JavaScript, SSH signatures |
| [geoip](https://github.com/LelandJin/geoip) | GeoIP country and ASN databases mirrored weekly from [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip) by a GitHub Action, with SHA-256 checksums. | GitHub Actions |

## Open source contributions

Security fixes proposed to Beken's IoT SDKs and voice recorder apps, currently open upstream:

- [bekencorp/bk_idk#1](https://github.com/bekencorp/bk_idk/pull/1): reject unauthenticated FTP logins
- [bekencorp/bk_avdk_smp#7](https://github.com/bekencorp/bk_avdk_smp/pull/7): reject unauthenticated FTP on both cores
- [bekencorp/bk_idk_voice_record#1](https://github.com/bekencorp/bk_idk_voice_record/pull/1): fail closed unless the configured FTP credentials match
- [bekencorp/Recorder_app_android#2](https://github.com/bekencorp/Recorder_app_android/pull/2): stop falling back to hardcoded SoftAP and FTP credentials
- [bekencorp/Recorder_app_ios#1](https://github.com/bekencorp/Recorder_app_ios/pull/1): require BLE transfer credentials and drop hardcoded defaults

## Currently exploring

- CCP's open-sourced Carbon game engine and building it on Linux
- Terminal AI coding agents and the harnesses around them
- Observability tooling with Grafana

## Toolbox

- **Languages:** C++, C, TypeScript, JavaScript, Python, PowerShell
- **Areas:** Windows internals, embedded and IoT firmware, mobile companion apps, signing and release pipelines, GitHub Actions

## GitHub activity

[![Leland Jin's GitHub stats](https://github-readme-stats.vercel.app/api?username=lelandjin&theme=tokyonight&show_icons=true)](https://github.com/LelandJin)

[![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=lelandjin&theme=tokyonight&show_icons=true&layout=compact)](https://github.com/LelandJin)

## Get in touch

Open an issue on the relevant repository, or find me here as [@LelandJin](https://github.com/LelandJin).
