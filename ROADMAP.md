# Roadmap

Nothing on this page is available yet. The order can change, and there are no dates: each step ships when it's ready. New
features that change something get a preview and an undo, like today's.

## For the first public release

- **Signed builds,** and the source made public under the AGPL
- **Easy to get and keep up to date:** downloads on GitHub and through winget, and a notice in the app when there's a new version
- **A list of the components in each release,** and proof of how it was built
- **Checks for drive encryption (BitLocker), Secure Boot and app updates,** once what they read is confirmed
- **A diagnostic file for bug reports.** You start it, see what's in it, and it stays on your PC until you share it
- **Longer help** for each part of the window, and a full accessibility check
- **More testing** on real PCs

## Coming next

- **Weekly checks with notifications,** off until you turn them on, with a tray icon that shows new findings
- **Backup checks:** whether your backups are recent and kept in more than one place. Optionally, making backup archives with your own copy of 7-Zip
- **File checks:** scan a file with Defender, and see where it was downloaded from
- **DNS filtering:** see whether a filter is protecting this PC
- **More fixes,** such as removing the old SMBv1 protocol or closing a program's opening in the firewall, and browser settings such as adding an ad blocker or turning off secure DNS that skips your filter
- **Missing Windows updates:** search for them with an online check you start, and compare your Windows build with Microsoft's latest
- **Windows on Arm** builds

## Later

- **Optional AI explanations** of what a result means, and answers about your own report. You choose a model that runs on your own PC, or a cloud service with your own key. Off by default, and never able to change settings
- **A weekly digest of new threats**
- **File reputation from VirusTotal,** with your own key. Only a file's fingerprint (hash) is sent, never the file. Optionally, a watch on your Downloads folder
- **Support for more router brands,** starting with OPNsense and FRITZ!Box
- **A list of the devices on your network,** including smart home devices
- **A disk space helper** that shows what takes up room
- **Translations**
- **macOS and Linux**
