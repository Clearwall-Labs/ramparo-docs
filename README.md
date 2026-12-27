# Ramparo

**Your PC has walls. Ramparo finds the gaps.**

*Defense in depth for your PC, your network and your life online.*

**[Website](https://clearwall-labs.github.io/ramparo-docs/)** · [Features](FEATURES.md) · [Every check](CHECKS.md) · [Roadmap](ROADMAP.md) · [FAQ](FAQ.md) · [Privacy](PRIVACY.md)

Windows has strong protection built in, but much of it is switched off or buried in settings. And your PC is only one layer. Ramparo checks them all:

- **Your PC:** Microsoft Defender, Windows security settings, out-of-support software and new startup items
- **Your network:** apps that open doors on your router by themselves, and a detailed, read-only audit of UniFi routers
- **Your life online:** risky browser extensions, and emails or passwords exposed in known breaches

It tells you in plain language what matters most, and can fix many PC settings with a few clicks. You see every change first, and each one comes with an undo. Strict rules can run in test mode, so you know what they'd block before they block it. And if Ramparo couldn't read part of a check, it says so instead of showing OK.

No account. No telemetry. No scare tactics.

**Status: alpha.** Ramparo works, but it's still being tested, so keep backups. New features and security improvements are added often. **Coming next:** weekly checks with notifications, and backup checks. **Later:** optional AI explanations, using a local or cloud model you choose, and support for more router brands. There's no public release yet. The source is currently private and is planned to go public under the AGPL.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.png">
  <img src="docs/images/overview-light.png" alt="The Overview with example data: six checks that need attention, most important first, beside the walls for the router, browsers, PC, Defender and breaches. Six cracked amber stones mark the problems.">
</picture>

<sub>Every picture here shows made-up example data.</sub>

## What sets it apart

- **It makes Defender's strict rules usable at home.** Rules more likely to block a program you use start in test mode (Windows calls it audit mode). Ramparo counts what they would have blocked, names the programs with the most hits, and tells you when the test is over the next time you open it, so you can decide.
- **It looks past the PC, and at your router from both sides.** Defender, Windows, your browsers, your router and known breaches, in one place. Ramparo reads a UniFi router's settings, and separately asks any router from your PC whether programs can open ports. It also finds well-known local AI tools, such as Ollama, that other devices on your network can reach.
- **It shows what's new.** New startup items and browser extensions stand out, and so do new devices on a UniFi router. Changed router settings are listed too. Mark what you know, and it stops standing out. The first check lists what's already there as known, so look through it once yourself.
- **Every fix comes with an undo.** You see *now → becomes* and the likely side effects before anything happens. Ramparo saves the old value, makes the change, then reads it back to confirm Windows kept it.
- **It never guesses "OK".** If part of a check couldn't be read, Ramparo says so, and why. Each check explains why it matters and links to [its source](CHECKS.md). For most UniFi checks, that's only the front page of Ubiquiti's help center.
- **It's private, and asks for little.** No telemetry and no account. Internet checks run only when you start them or turn them on. The app has no admin rights: a small separate helper gets them for one job you approve, then closes.

## What works today

These work in the current test builds, on Windows 11. The [feature guide](FEATURES.md) has the details.

| | |
|---|---|
| **Defender** | Core and cloud protection, 18 attack surface reduction rules, Controlled Folder Access, threats that still need you, scans and scan schedule |
| **This PC** | Firewall and programs reachable from the network, local AI servers left open, remote access, accounts and admin prompts, device security, Windows Update, out-of-support software, new startup items |
| **Browsers** | Missing ad blockers, risky and new extensions, extensions removed from their store, secure DNS that skips your filter |
| **Router** | On any router: whether programs can open ports, and the ports opened through UPnP. On UniFi: updates, threat protection, port forwards, Wi-Fi security, new devices and changed settings, for one or more routers |
| **Breaches** | Email addresses and sites you watch, passwords found in known leaks, and what you've already dealt with |
| **Keeping track** | Reports you can save (most personal details removed), the last 52 checks, your own decisions, reminders and to-dos, and a command line version that never changes a setting |

## What is planned

Weekly checks with notifications, backup checks, a check for where a file came from, more fixes, optional AI explanations (local or cloud, your choice) and support for more router brands. Checks for drive encryption (BitLocker), Secure Boot and app updates are still being tested. None of these are ready yet. The [roadmap](ROADMAP.md) has the full list.

## Project health

<!-- project-health:start (filled in by a script) -->
- **581 automated tests pass** (252 for the check engine, fixes and reports, 309 for reading and changing Windows settings, 20 for the window). Last full run: Dec 27, 2026, on commit 79.
- **Security tests** ask the code that runs with admin rights for things it must not do: unknown changes, a different place for its undo list, and an undo list someone has edited. It has to refuse them.
- **Security tests** hide part of what the checks for Windows updates, saved Wi-Fi networks and startup items need to read, and confirm the result isn't shown as OK.
- **Checked on every push to the main version:** the tests, except those that need a real home PC; strict code checks, where every warning counts as an error; code formatting; exact, locked versions of every library; a scan for secrets and private details.

<sub>79 commits since Nov 16, 2026. Last code update: Dec 27, 2026. Figures as of Dec 27, 2026.</sub>
<!-- project-health:end -->

## Privacy and security

Ramparo has no servers and sends nothing to Clearwall Labs. Internet checks send only what they need, to the services listed under [Privacy](PRIVACY.md), and [How Ramparo stays safe](SECURITY-DESIGN.md) shows how changes are made and where the limits are.

> [!WARNING]
> **Changing security settings can have side effects.** A stricter setting can stop a program, game or device you rely on. For example, Controlled Folder Access can stop a game from saving to Documents. You see every change first and each fix has an undo, but keep backups, and don't use Ramparo on a PC managed by an employer or school. It comes without any warranty.

Ramparo isn't antivirus software and can't guarantee protection. It helps you set up and watch the protection you already have.

Found a security problem? Please [report it privately](SECURITY.md).

## More

- [Questions and answers](FAQ.md)
- [Ideas and corrections](https://github.com/Clearwall-Labs/ramparo-docs/issues): open an issue. Issues are public, so leave out personal details.
- [How AI is used to build Ramparo](AI-DISCLOSURE.md)
- [Name and logo rules](TRADEMARKS.md)
- [Clearwall Labs](https://github.com/Clearwall-Labs), who make it

This repository holds Ramparo's public pages, not its source.

The text and pictures here are licensed under [CC BY-SA 4.0](LICENSE.md): you can share and adapt them, also commercially, if you credit Clearwall Labs and share your version under the same license. The [name and logo](TRADEMARKS.md) aren't included.

Ramparo isn't affiliated with or endorsed by Microsoft or Ubiquiti.
