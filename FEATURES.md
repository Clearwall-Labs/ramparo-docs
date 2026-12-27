# Feature guide

What Ramparo does, area by area. Everything on this page works in the current test builds, on Windows 11. There's no public
release yet. For the full list, see [every check](CHECKS.md). Pictures show made-up example data.

## How it works

1. **Check.** Ramparo checks your PC each time it opens. It only reads.
2. **Understand.** The Overview lists what needs you, most important first. Beside it, every check is a stone in a wall
   and a problem is a cracked stone. Select one to see what was found, why it matters, how important it is, and a link to
   its source.
3. **Decide.** Fix it, accept it with a reason, or set a reminder.
4. **Undo.** "Changes" lets you put a setting Ramparo changed back to its old value.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/check-dark.png">
  <img src="docs/images/check-light.png" alt="One check with example data: LLMNR is on, with what it is now, after the fix and after an undo, the steps Ramparo takes, and its buttons.">
</picture>

### What a check can say

| State | Meaning |
|---|---|
| OK | Everything this check covers was read, and it's fine. The three audit-first rules and Controlled Folder Access also count as OK in test mode. For a checklist item, you checked it off yourself |
| Needs you | Something could be safer |
| Couldn't be checked | Part of it couldn't be read, with the reason. It isn't counted as OK |
| For your information | Useful to know, nothing to fix |
| For you to check | Something Ramparo can't read, with steps for checking it yourself |
| Not checked yet | It needs an online check that hasn't run, or it waits for you to ask on a Public network |
| Doesn't apply | It isn't relevant on this PC or router |
| Accepted / Reminder set | You decided. An accepted item opens again if its value changes |

## Fixes and undo

- **Several fixes, one admin prompt.** Choose "Review fixes", leave out what you don't want, and review every change as
  *now → becomes*, with side effects and whether a restart is needed. Canceling changes nothing.
- **Checked afterward.** Ramparo reads each setting back. If Tamper Protection or a policy kept the old value, it says
  "Not done" instead of claiming success.
- **An undo for every fix.** It tells you if the setting has changed since Ramparo set it, and lets you decide. If
  Windows refuses to take the old value back, for example because of Tamper Protection or a policy, Ramparo says so.
- **What Ramparo leaves to you:** memory integrity, BitLocker, Secure Boot, Tamper Protection, and installing or
  removing software.

## Defender

- **Protection at a glance:** whether antivirus is on, real-time, cloud, network and tamper protection, unwanted apps,
  and how old the virus definitions are.
- **Attack surface reduction, for home users.** These 18 rules block common malware tricks, but Microsoft's
  instructions for them are written mostly for managed PCs. Ramparo splits them in two: 15 to turn on now, and 3 to
  audit first (test mode: Windows notes what a rule would have blocked, but blocks nothing).
- **Audit periods.** Choose 1 week, 2 weeks or your own length. Ramparo counts how often a rule would have blocked
  something and names the programs with the most hits. When the time is up for an audit-first rule or Controlled Folder
  Access, the Overview says so the next time you open Ramparo. The rule's page shows what was caught, so you know what
  switching to block would stop. Not ready to decide? "Keep testing" adds one more period. You can test any of the other
  rules first, too. Those stay under "Needs you" until they block, and their page says when the test is over. Once a rule
  blocks, you see what it stopped in the last 30 days.
- **A log that lasts the whole test.** Test results are kept in Defender's event log, and Windows overwrites the oldest
  ones when it's full. Ramparo tells you if yours is too small for your test, and suggests a size based on how fast it
  fills.
- **Controlled Folder Access without the surprises.** It starts in audit mode, shows which programs would have been
  blocked, and lets you allow the ones you trust. Known script runners can't be allowed, and Ramparo warns you when a
  program sits in a folder where another program could replace it. If your code projects cause many of the hits, it
  explains how a Dev Drive avoids them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/test-finished-dark.png">
  <img src="docs/images/test-finished-light.png" alt="Controlled Folder Access with example data: its test is finished, with 12 hits from two programs, a box to switch it to block, a Keep testing button, and a box to allow each program.">
</picture>

- **Exceptions that stay small.** Exclude a file or folder from one rule instead of from Defender as a whole.
- **Threats that need you:** anything Defender didn't clearly finish dealing with, however old. A separate check
  counts the threats from the last 90 days and lists up to 10 of them.
- **Scans:** run a quick or full scan, and set Defender's own schedule: day, time, type, whether to catch up on missed
  scans, and whether to wait until the PC is idle.

## This PC

- **Firewall and exposure.** See whether the firewall is on for every network type, and which programs other devices can
  reach, going by your firewall rules (TCP connections only; rules for Microsoft Store apps aren't compared).
- **Local AI servers.** Finds well-known AI tools such as Ollama, LM Studio and ComfyUI that other devices on your network can
  reach. They usually have no password.
- **Remote access and old protocols:** Remote Desktop, Remote Assistance, SMBv1, LLMNR and NetBIOS.
- **Accounts:** User Account Control, the built-in Administrator and Guest accounts, and Administrator protection.
- **Device security:** TPM 2.0, memory integrity, LSA protection, Smart App Control and the 2023 Secure Boot
  certificates.
- **Updates and support:** whether Windows Update has quietly stopped or keeps failing the same update, whether your
  Windows version is still supported, and well-known software that no longer gets fixes, such as old versions of Python,
  .NET, Java and Office.
- **Startup.** Programs, scheduled tasks, services and drivers that start with Windows, with Windows' own left out by
  checking their signature. New ones stand out until you mark them as known, and removed ones are listed too. The first
  check lists what's already there as known, so look through it once yourself.
- **Saved Wi-Fi and passwords:** how many Wi-Fi networks are saved, whether Windows joins an open one by itself, and
  which browsers have a password store. Ramparo never reads the passwords.

## Browsers

Works with every profile of a standard install of Chrome, Edge, Brave, Vivaldi, Opera, Firefox, LibreWolf, Floorp, Zen and
Waterfox, by reading the browser's own files. Beta, portable and Microsoft Store versions may not be found.

- Which browser profiles have no ad blocker. Brave's built-in Shields count.
- Extensions that can read and change every site, or control the browser. Mark the ones you trust, and Ramparo stops
  warning about them. A few well-known ad and tracker blockers and password managers are trusted from the start.
- Extensions added since last time, until you mark them as known.
- Secure DNS that sends lookups around the filter on your router or in this PC's DNS settings.
- Extensions that were removed from their store, with an online check.

## Router

**With any router,** Ramparo asks from your PC whether programs can open ports through UPnP, NAT-PMP or PCP, and lists the
ports already opened through UPnP. On a network Windows marks as Public, it waits for you to ask, unless it's a router
you added. It can't see ports you forwarded by hand, except on a UniFi gateway you've added.

**With a UniFi gateway** that runs UniFi OS, such as a Dream Machine or Cloud Gateway, add a View Only login to also see:
- Updates for the console and its devices.
- Intrusion prevention, Tor and country blocking, content filtering and DNS filtering.
- Port forwards, UPnP, which DNS each network and internet connection uses, and whether the gateway encrypts its DNS.
- Wi-Fi security: weak encryption, WPA3, protected management frames, WPS and guest isolation. Guest Wi-Fi that is open or
  has weak settings has its own check, so you can accept it without hiding a problem on your other networks.
- New devices on your network, and router or firewall settings that changed since you last looked.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/guest-wifi-dark.png">
  <img src="docs/images/guest-wifi-light.png" alt="The guest Wi-Fi check with example data: an open guest network, what that means, and buttons to accept it as is or set a reminder.">
</picture>

Ramparo only reads from the router. You confirm the router's certificate the first time, and your login is never sent to
a device with a different one. The settings come through UniFi's unofficial local interface, which Ubiquiti doesn't
document. A UniFi update can break these checks, and the app says so beside them.

**More than one router?** Add each one with its own name, address and login. Each check of a router's settings says which one it's about, and
Ramparo keeps known devices, seen settings and accepted risks apart. If one can't be reached right now, such as at another
house, its checks say so and the others still run. For now, that's UniFi only.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/two-routers-dark.png">
  <img src="docs/images/two-routers-light.png" alt="Router checks with example data for two routers, Home and Office: a port forward on the Office router needs attention, and the list shows each settings check once per router.">
</picture>

**Your checklist** covers what Ramparo can't reliably read, such as two-factor sign-in on your UI account, remote access,
the router's automatic backups and SSH. Each item has steps, and comes back once a year.

## Breaches

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/breaches-dark.png">
  <img src="docs/images/breaches-light.png" alt="A breach check with example data: one breach with a box to check for each kind of leaked data, and an older one that's fully handled.">
</picture>

- **Email addresses:** checked with XposedOrNot, and also Have I Been Pwned if you have your own key. Ramparo
  sends them the address itself, and says so before you add one.
- **Sites:** list the ones you use. Ramparo downloads the public breach list and compares it on your PC.
- **Passwords:** check one you type, or Ramparo's saved logins. Only the first 5 characters of a hash are sent, never
  the password.
- **What to do about each leak:** short advice for each kind of leaked data. Check each one off as you deal with it, and
  Ramparo keeps the date.
- **National Public Data (US):** a link to a search page for that breach, which you open and use yourself.

## Keeping track

- **Overview:** each area's status, and what changed since the last check, such as new problems and fixed ones.
- **Decisions:** accept with a reason, set a reminder, or change how important a check is to you.
- **To-dos:** your own list, for anything Ramparo can't check.
- **History:** the last 52 checks, with what changed in each.
- **Reports:** HTML or Markdown, with most personal details removed unless you choose to include them. Read a report before
  you share it, because [some details stay](PRIVACY.md#reports-and-exports).

## Logins and keys

The Passwords page lists every login and key Ramparo uses, such as your routers'. They're kept in Windows Credential
Manager, and Ramparo shows only the last 4 characters. You can remove them there, change a router login, and
add or rename routers.

## Look and setup

- **Light and dark.** Follows Windows, or choose one yourself.
- **Install it or carry it.** Setup offers an install for this PC or a portable copy in a folder you choose. A newer
  setup updates the installed one, and your settings and history stay.

## Command line

`ramparo.exe`, in the `cli` folder next to the app, runs the same checks and never changes a setting.

```
ramparo check                          # results on your screen
ramparo check --json                   # for scripts, with most personal details removed
ramparo check --online                 # include the online checks
ramparo report --out report.html       # or report.md
```

`check` returns 1 if any check finds a problem, including ones you accepted. If none does but some checks couldn't be
read, it returns 3. It returns 0 only when neither is the case. Checks that weren't run, such as online ones, don't
change the number.
