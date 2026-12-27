# How Ramparo stays safe

A security tool that can change your PC should have to earn it. This page says how Ramparo is built, what keeps it safe and what it doesn't protect against.

## The parts

| Part | What it may do |
|---|---|
| **The app and the command line** | Run as you, without admin rights. They read settings and show results |
| **The helper** | The only part that runs as administrator. It makes one approved set of changes, runs a scan you started, or reads Defender's allow and exclusion lists, then closes |
| **The undo list** | Kept where only administrators can change it |

Ramparo reads settings through Windows itself, browser files and your router. It never starts PowerShell, a command prompt or a script. For a scan, it starts Defender's own scan program.

## A check, step by step

1. Ramparo reads a setting, and notes **anything it couldn't read**.
2. It compares the value with the recommended one. Each check names [its source](CHECKS.md).
3. If the value looks fine but something was missing, the result is "Couldn't be checked", never "OK".

A check that still needs confirming is switched off. Only the command line's `--dev` option runs it.

## A change, step by step

1. You choose one or more fixes and review each as *now → becomes*.
2. Windows asks for administrator approval, once for the whole set.
3. The helper checks each change against the kinds it has built in, and each value against what that change allows. That includes the path of any program or folder you allow or exclude.
4. It saves the old value to the undo list, writes the new one, then reads it back.
5. If Windows didn't keep the value, the result says so. If that can't be confirmed either way, the change stays in "Changes" so you can still undo it.

## Safeguards

| Risk | What Ramparo does |
|---|---|
| Another program tries to make the helper do something else | Only the built-in kinds of change, with checked values. Only administrators can change the undo list |
| A change breaks something | Preview, saved old value, undo, and test mode first for rules more likely to block a program you use. If Windows refuses an undo, Ramparo says so |
| A change can't be reversed | Ramparo doesn't offer it |
| A wrong "all clear" | If part of a check couldn't be read, it's never shown as OK. It says "Couldn't be checked", or "Needs you" if a problem was found anyway. A result names the main things it doesn't compare |
| A file or answer made to fill the memory | What Ramparo reads from browsers, your network and web services has a size limit. Anything over it counts as not read |
| Leaked logins and keys | Kept in Windows Credential Manager. Not written to files, logs, reports or command lines |
| A fake router | You confirm each router's certificate first. Its login isn't sent to a device with a different one |
| Personal details in a shared report | Removed by default, with the exceptions listed under [Privacy](PRIVACY.md#reports-and-exports) |

Drivers, games and anti-cheat software are off limits.

## Known limits

- **Ramparo isn't antivirus software.** It helps you set up and watch the protection Windows and your router already have.
- **Builds are unsigned for now.** Windows shows "Unknown publisher". Signing is planned before the first public release.
- **A portable copy is less protected.** Its helper sits in a folder that other programs running as you can change. The installed version, in Program Files, is safer for making changes.
- **Windows' prompt names Ramparo's helper, not the change.** Only approve a prompt you started yourself.
- **Malware already running on your PC** may be able to interfere with Ramparo.
- **Policies can win.** Settings managed by group policy may be put back. The next check shows it.

The [project health](README.md#project-health) section shows the latest test results. Found a problem? Please [report it privately](SECURITY.md).
