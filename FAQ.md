# Questions and answers

## Can I download it?

Not yet. Ramparo is in alpha and there's no public release.

## Is it free?

Yes, and it will stay free: no paid version, no ads and no account.

## Is it open source?

That's the plan. The source is currently private and is planned to go public under the AGPL, a license that lets anyone use, study, change and share it.

## Does it replace my antivirus?

No. Ramparo isn't antivirus software. It helps you get more out of Microsoft Defender and the other protection you already have. It can't guarantee that nothing gets through.

## Which Windows versions does it work on?

Windows 11, on a 64-bit Intel or AMD PC. It needs Microsoft's free .NET 10 Desktop Runtime. If that's missing, setup offers to open the download page.

Windows on Arm, macOS and Linux are on the [roadmap](ROADMAP.md).

## Can it break something?

A stricter setting can stop a program, game or device you rely on. That's why you see every change first, rules more likely to block a program you use start in test mode, and every fix comes with an undo. Keep backups all the same.

## Does it touch my games?

It doesn't touch game folders, drivers or anti-cheat software. Some Windows settings can affect games, and Ramparo tells you before you change one.

## Which routers does it work with?

On any router, Ramparo checks whether programs can open ports, and lists the ports opened through UPnP. It can't see ports you forwarded by hand. A full settings audit, which does see them, works only with gateways that run UniFi OS, such as a Dream Machine or Cloud Gateway. It only reads, and covers the gateway's default site. You can add more than one gateway, each with its own login. Other brands are on the [roadmap](ROADMAP.md).

## What does it send to the internet?

Nothing until you start an online check or turn one on, add a router that isn't on your local network, or open a link. If you add an email address to watch for breaches, every online check sends that address to XposedOrNot (and to Have I Been Pwned, if you saved your own key), and Ramparo tells you so when you add it. A password you check isn't sent: only the first 5 characters of its hash are. Some fixes turn on Defender features that send data to Microsoft. You see every change first. [Privacy](PRIVACY.md) has the full list.

## Can I use it on a work or school PC?

Please don't. Those are managed by someone else, and your changes may be undone or cause problems.

## Is it made with AI?

Mostly, yes. [How AI is used](AI-DISCLOSURE.md) explains what that means.

## How do I report a security problem?

[Privately, on GitHub](SECURITY.md).
