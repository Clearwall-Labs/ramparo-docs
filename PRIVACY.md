# Privacy

Ramparo is built to keep what it learns about your PC on your PC. This page is about the current test builds. There's no
public release yet.

## The short version
- **No telemetry, analytics, crash reporting or accounts.** Ramparo doesn't phone home.
- **Internet use only for things you start or turn on:** "Check online", "Check breaches now", "Check password",
  the "Include online checks every time" setting (off by default), `--online` on the command line, a router address you
  enter that isn't on your local network, and links you click.
- **Local network use with every check.** A check runs each time you open Ramparo, when you start one,
  after some changes you make in it, and when you use `ramparo check` or `ramparo report`. It asks the router whether it opens ports when a program asks.
  On a network Windows marks as Public, it does this only if the router is one you added or you press "Check this
  network". If you added a router and its checks are on, every check also connects to its address, whatever network
  you're on. If that address isn't on your local network, the connection goes over the internet. Your login is sent
  only if the certificate is the one you confirmed.
- **What Ramparo saves stays on your PC**, in `%LOCALAPPDATA%\Ramparo`. The list of changes it made is in the Windows
  registry, where every account on the PC can read it but only administrators can change it. What Ramparo sends, and
  where, is in the table below.
- **Secrets stay in Windows Credential Manager** (router login, Have I Been Pwned key). They are never written to
  Ramparo's files or reports.
- **Ramparo never uses, shows or saves** Wi-Fi passwords, browser passwords or cookies, or BitLocker recovery keys. A
  UniFi router's answers can include Wi-Fi passwords; Ramparo ignores them and keeps no copy.

## What is sent where, and when

"Check online", "Include online checks every time" and `--online` run every online check below, including the breach checks
for the email addresses, sites and saved logins you added. "Check breaches now" runs only the breach checks.

| When | Sent to | What is sent |
|---|---|---|
| Online checks: app updates (still being tested: runs only with `--dev` on the command line) | Microsoft's winget community repository, through Windows' own Windows Package Manager | What Windows Package Manager sends when it looks for updates |
| Online checks: support dates | endoflife.date | The names of products on Ramparo's own fixed list (for example "python" and "nodejs"), whether or not you have them |
| Online checks: browser extensions | chromewebstore.google.com, microsoftedge.microsoft.com, addons.mozilla.org | The IDs of the extensions installed from each store, to see whether they're still listed |
| Breach checks: email addresses you add | api.xposedornot.com, and haveibeenpwned.com if you saved your own key | **The email address itself.** XposedOrNot has no private lookup for emails. Have I Been Pwned has one on its higher plans, but Ramparo doesn't use it. The app says so where you add one. With your own key, that key is also sent to Have I Been Pwned |
| Breach checks: sites you add | haveibeenpwned.com | Not your sites: Ramparo downloads the public breach list and matches the sites on your PC |
| Password checks (one you type, and Ramparo's own saved logins) | api.pwnedpasswords.com | Only the first 5 characters of the password's SHA-1 hash. The password and the rest of the hash stay on your PC |
| Router checks (every check while router checks are on, and when you add the router, change its login or check its certificate again) | The router address you enter | The login you entered, to sign in (only if the certificate is the one you confirmed), then read-only (GET) requests during a check, then a sign-out. Checking the certificate sends no login |
| Checks from this PC (every check, but on a Public network only if it's a router you added or you press "Check this network") | The networks this PC is connected to, which can include a work network or a VPN: a UPnP router search that every device on the network can see, NAT-PMP and PCP "are you there" packets to the router, and, for a device that answers as a UPnP router, requests for its description and port mapping list | This PC's local network address, which the packets need. Nothing is sent to an internet service, and nothing on the router is changed |

Ramparo's requests to the online services and to routers you added say that they come from Ramparo. Those to the
extension stores also give its version. The checks from this PC don't. The app updates check is made by Windows Package
Manager, not by Ramparo itself. Like any website, each online service also sees your internet (IP) address. Links in the
app (store pages, help pages, the National Public Data search) open in your web browser; Ramparo itself sends nothing for
them. If .NET is missing, setup offers to open Microsoft's download page the same way.

Some fixes turn on Defender features that send data to Microsoft, such as cloud protection and sample submission.
Ramparo shows each change before you apply it.

More about these services: [Have I Been Pwned](https://haveibeenpwned.com/Privacy),
[XposedOrNot](https://xposedornot.com/privacy), [endoflife.date](https://endoflife.date), and the
[Chrome Web Store](https://policies.google.com/privacy), [Microsoft](https://privacy.microsoft.com) and
[Mozilla](https://www.mozilla.org/privacy/) for the extension stores. Microsoft also runs winget.

## What is kept on your PC
In `%LOCALAPPDATA%\Ramparo`. By default Windows lets only your account, administrators and Windows itself read it. The
files aren't encrypted, so programs you run can read them too:
- `settings.json`: your settings.
- `history\`: the last 52 check results from the app, with their details, such as device names and addresses, file
  paths, sites you watch and masked email addresses.
- `decisions.json`: findings you accepted, reminders, importance you changed, checklist items you checked off, and your own to-dos.
- Lists for spotting new things: startup items with their full commands, browser extensions, router devices (names and
  MAC addresses), router settings, and audit dates.
- `routers.json` (`router.json` until you add or change a router in a newer version): each router's name and address, and
  the certificate you confirmed. Not the logins.
- `breach-watch.json`: the email addresses and sites you watch, and the breaches you marked as handled.
- `out-of-support.json`: refreshed support dates.
- `undo.json` or `undo.older-….json`: only if you used an early test version, its old list of changes.
- Copies ending in `.damaged`, if a file couldn't be read.

In the Windows registry, `HKEY_LOCAL_MACHINE\SOFTWARE\Ramparo`: every change Ramparo made and the old value, so it can
be undone. Changes you've undone stay in the list too. It includes the paths of programs, files and folders Ramparo
allowed through Controlled Folder Access or excluded from an ASR rule. Every account and program on this PC can read it;
only administrators can change it.

In Windows Credential Manager, entries that start with `Ramparo:`: the logins and keys you saved.

Windows shows Defender's allow and exclusion lists only to administrators. Ramparo reads them through its admin helper
when you ask and after each fix or undo, and keeps the full lists **in memory only**. The exception is entries you add
or remove with Ramparo: their paths are in the registry list above.

"Remove router…" in "Passwords" deletes that router's name, address, certificate and login, its devices list and
settings, with their `.damaged` copies, and what you decided about its checks. Earlier results in `history\` stay.

### Removing everything
Setup and uninstall never touch the folder, the registry key or your saved logins. To remove everything:
1. In Ramparo, undo the changes you don't want to keep in "Changes". You can't undo them there after step 4. If it
   shows a list from an older test version, note those old values first.
2. Remove each router and any other login in "Passwords", and the Have I Been Pwned key in "Breaches". You can also delete
   every entry that starts with `Ramparo:` in Windows Credential Manager.
3. Close Ramparo and delete the folder `%LOCALAPPDATA%\Ramparo`.
4. As an administrator, delete the registry key `HKEY_LOCAL_MACHINE\SOFTWARE\Ramparo`.

Reports you saved stay where you put them.

## Reports and exports
"Export report…", `ramparo report` and `ramparo check --json` leave out personal details unless you choose to include
them: user name, PC name, user-folder paths, local IP and MAC addresses, email addresses, Windows account IDs, router
addresses, and the names of routers, Wi-Fi networks, devices, network adapters and browser profiles.

Some things stay: names shorter than 3 letters, common names like "Guest" and words Ramparo's own texts use, your name
inside a longer word, sites you watch and breaches found, program and extension names, other file paths, startup
commands, public IP addresses, and anything personal in your own notes. Read a report before you share it.

Plain `ramparo check` prints everything on your screen. It removes nothing, but shows the email addresses you watch
masked (`f***@example.com`).

## Changes
Any change to what Ramparo sends or keeps is recorded on this page.
