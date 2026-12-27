# Every check

Ramparo runs **102 checks**. **39** of them come with a fix that is previewed first and has an undo.
The rest are advice, information, or things only you can change.

- **Importance** is Ramparo's default. You can change it per check in the app.
- **Source** is the page the check is based on. Most UniFi checks read settings through UniFi's unofficial local
  interface. Ubiquiti doesn't document it, so those checks link to its help center.

| Area | Checks | With a fix |
|---|---|---|
| [Defender](#defender) | 33 | 27 |
| [This PC](#this-pc) | 33 | 12 |
| [Browsers](#browsers) | 6 | 0 |
| [Router](#router) | 27 | 0 |
| [Breaches](#breaches) | 3 | 0 |

## Defender

### Attack surface reduction

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Block Adobe Reader from creating child processes | Stops Adobe Reader from starting other programs, which malicious PDFs try to do. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block JavaScript or VBScript from launching downloaded programs | Stops scripts from starting programs they just downloaded, a common way malware gets in. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block Office apps from creating child processes | Stops Word, Excel and PowerPoint from starting other programs, a common first step of macro malware. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block Office apps from creating executable content | Stops Office from writing programs and scripts to disk, which macro malware does to install itself. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block Office apps from injecting code into other processes | Stops Office from injecting code into other programs to hide malware. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block Outlook from creating child processes | Stops Outlook from starting other programs, which phishing attachments and exploits rely on. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block Win32 API calls from Office macros | Stops Office macros from calling Windows directly, which malware macros use to run their payload. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block abuse of vulnerable signed drivers | Stops programs from saving known-vulnerable drivers that attackers use to reach the Windows kernel and switch off security tools. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block credential stealing from LSASS | Stops programs from reading passwords and other sign-in secrets out of Windows' login process. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block executable content from email and webmail | Stops programs and scripts opened straight from email from running. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block persistence through WMI event subscriptions | Stops malware from hiding in WMI so it restarts after every reboot without a file in Startup. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block potentially obfuscated scripts | Stops scripts that hide what they do, a common trick of malware. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block rebooting into Safe Mode | Stops malware from restarting the PC in Safe Mode, where protection is weaker. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block untrusted and unsigned programs from USB drives | Stops unsigned, unknown programs on USB sticks and drives from running. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block use of copied or impersonated system tools | Stops copies of Windows' own tools, or programs pretending to be them, which attackers use to slip past protection. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |

### Attack surface reduction: audit first

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Block programs started through PSExec and WMI | Stops attackers from starting programs remotely or through WMI. | Optional | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Block programs unless they're widespread, old enough or trusted | Only lets programs run that many PCs use, that have been around a while, or that are on a trusted list. | Optional | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |
| Use advanced protection against ransomware | Blocks files that look like ransomware, judged by Microsoft's cloud. | Optional | Yes | [Link](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference) |

### Cloud protection

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Automatic sample submission | Sending suspicious files to Microsoft lets the cloud check them fully and block them for you and everyone else. | Recommended | Yes | [Link](https://learn.microsoft.com/powershell/module/defender/set-mppreference) |
| Cloud protection level | A higher level lets Defender block more unknown, suspicious files using Microsoft's cloud; the default only blocks what is clearly malicious. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/specify-cloud-protection-level-microsoft-defender-antivirus) |
| Cloud-delivered protection | Cloud protection lets Defender check unknown files against Microsoft's latest threat data within seconds. | Important | Yes | [Link](https://learn.microsoft.com/powershell/module/defender/set-mppreference) |

### Core protection

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Antivirus is on | A PC with no working antivirus has nothing checking the files and programs you open. | Important |  | [Link](https://learn.microsoft.com/windows/win32/api/wscapi/nf-wscapi-wscgetsecurityproviderhealth) |
| Block potentially unwanted apps | Blocks adware, bundled installers and similar software that slows the PC down or shows ads. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/detect-block-potentially-unwanted-apps-microsoft-defender-antivirus) |
| Network protection | Blocks connections to known malicious and phishing sites from every app, not just the browser. | Recommended | Yes | [Link](https://learn.microsoft.com/defender-endpoint/enable-network-protection) |
| Real-time protection | Real-time protection scans files and programs as they open; without it Defender only finds malware during scans. | Important | Yes | [Link](https://learn.microsoft.com/defender-endpoint/manage-tamper-protection-individual-device) |
| Tamper protection | Tamper protection stops malware and other programs from quietly turning Defender's protections off. | Important |  | [Link](https://learn.microsoft.com/defender-endpoint/manage-tamper-protection-individual-device) |
| Virus definitions up to date | Old definitions miss new malware. Defender normally updates them several times a day. | Important |  | [Link](https://learn.microsoft.com/previous-versions/windows/desktop/defender/msft-mpcomputerstatus) |

### Ransomware protection

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Controlled Folder Access | Controlled Folder Access stops unknown programs from changing files in Documents, Pictures, Desktop and other folders, a second wall against ransomware. | Optional | Yes | [Link](https://learn.microsoft.com/windows/client-management/mdm/policy-csp-defender) |

### Threats and scans

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Defender's event log size | Rules in audit mode only record what they would block. When Defender's log is full, Windows overwrites the oldest events, so you can't see what a rule caught during the whole test. | Recommended | Yes | [Link](https://learn.microsoft.com/windows/win32/api/winevt/ne-winevt-evt_channel_config_property_id) |
| Recent threats | Shows what Defender found in the last 90 days and what it did about it. | Optional |  | [Link](https://learn.microsoft.com/previous-versions/windows/desktop/defender/msft-mpthreatdetection) |
| Scans | Shows when Defender last scanned the PC and its own scan schedule. Real-time protection checks files as they're used; scans catch what's already on disk. | Optional |  | [Link](https://learn.microsoft.com/previous-versions/windows/desktop/defender/msft-mpcomputerstatus) |
| Scheduled scan | Real-time protection checks files as they're used; a regular scan catches anything already on disk that slipped past. | Recommended | Yes | [Link](https://learn.microsoft.com/previous-versions/windows/desktop/defender/msft-mppreference) |
| Threats that need you | A threat Defender couldn't remove, or that's waiting for you, may still be on the PC. | Important |  | [Link](https://learn.microsoft.com/previous-versions/windows/desktop/defender/msft-mpthreatdetection) |

## This PC

### Accounts and UAC

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Administrator protection | Administrator protection gives each elevation its own hidden admin token and asks for Windows Hello, so malware can't reuse your admin rights. | Optional |  | [Link](https://learn.microsoft.com/windows/client-management/mdm/policy-csp-localpoliciessecurityoptions) |
| Built-in Administrator account disabled | The built-in Administrator account has a well-known name and skips UAC, so attackers target it. | Recommended | Yes | [Link](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/understand-security-identifiers) |
| Guest account disabled | The Guest account lets people use the PC without a password. | Recommended | Yes | [Link](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/understand-security-identifiers) |
| UAC asks before elevating | If UAC elevates without asking, any program you run as an administrator gets full control of the PC. | Important | Yes | [Link](https://learn.microsoft.com/windows/security/application-security/application-control/user-account-control/settings-and-configuration) |
| UAC prompts on the secure desktop | The secure desktop dims the screen so other programs can't click or fake the UAC prompt. | Recommended | Yes | [Link](https://learn.microsoft.com/windows/security/application-security/application-control/user-account-control/settings-and-configuration) |
| User Account Control on | UAC makes programs ask before they get administrator rights, which makes it harder for malware to take over the PC unnoticed. | Important | Yes | [Link](https://learn.microsoft.com/windows/security/application-security/application-control/user-account-control/settings-and-configuration) |

### Device security

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| LSA protection | LSA protection stops other programs from reading passwords and sign-in secrets out of the Windows login process. | Recommended | Yes | [Link](https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) |
| Memory integrity | Memory integrity uses virtualization to stop malicious or vulnerable drivers from changing the Windows kernel. | Recommended |  | [Link](https://learn.microsoft.com/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity) |
| Secure Boot certificates are the 2023 ones | The Secure Boot certificates from 2011 expired in 2026; without the 2023 ones this PC can't get new security fixes for the way Windows starts. | Recommended |  | [Link](https://support.microsoft.com/topic/registry-key-updates-for-secure-boot-windows-devices-with-it-managed-updates-a7be69c9-4634-42e1-9ca1-df06f43f360d) |
| Smart App Control | Smart App Control blocks programs that are unsigned and unknown to Microsoft's cloud, which stops a lot of new malware. | Optional |  | [Link](https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/appcontrol) |
| TPM 2.0 | The TPM chip protects BitLocker keys, Windows Hello and other secrets, and Windows 11 needs TPM 2.0. | Important |  | [Link](https://learn.microsoft.com/windows/win32/api/tbs/nf-tbs-tbsi_getdeviceinfo) |
| Windows 11 | Ramparo's checks are built for Windows 11, and Windows 10's regular support ended in October 2025. | Important |  | [Link](https://learn.microsoft.com/windows/release-health/windows11-release-information) |
| Windows version still gets security updates | Each Windows 11 version stops getting security fixes after two or three years, even though Windows 11 itself carries on. | Important |  | [Link](https://learn.microsoft.com/windows/release-health/windows11-release-information) |

### Firewall and network

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| AI servers reachable from the network | Local AI tools like Ollama, LM Studio or ComfyUI usually have no password: anyone who can reach them on the network can run models, read your files through them, or use your GPU. | Important |  | [Link](https://learn.microsoft.com/windows/win32/api/iphlpapi/nf-iphlpapi-getextendedtcptable) |
| Firewall on for every network type | Windows Firewall stops other devices from connecting to programs on this PC unless a rule lets them in. | Important | Yes | [Link](https://learn.microsoft.com/windows/win32/api/netfw/nn-netfw-inetfwpolicy2) |
| Incoming connections blocked by default | With Block as the default, only programs you or Windows have allowed can be reached from the network. | Important | Yes | [Link](https://learn.microsoft.com/windows/win32/api/netfw/nn-netfw-inetfwpolicy2) |
| LLMNR turned off | LLMNR is an old way to find names on the local network; an attacker on the same Wi-Fi can answer it and capture sign-in hashes. | Recommended | Yes | [Link](https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-dnsclient) |
| NetBIOS over TCP/IP off | NetBIOS name lookups can be answered by an attacker on the same network to capture sign-in hashes, like LLMNR. | Recommended | Yes | [Link](https://learn.microsoft.com/windows/win32/cimwin32prov/win32-networkadapterconfiguration) |
| Network type | Public is the strictest type and hides this PC from other devices; Private allows sharing and discovery on a trusted home network. | Optional |  | [Link](https://learn.microsoft.com/windows/win32/api/netfw/nn-netfw-inetfwpolicy2) |
| Programs reachable from the network | A program that listens on the network and is let through the firewall can be reached by other devices, so any weakness in it can be used to attack this PC. | Recommended |  | [Link](https://learn.microsoft.com/windows/win32/api/iphlpapi/nf-iphlpapi-getextendedtcptable) |
| Windows features reachable from the network | Some Windows features (file sharing, Wi-Fi Direct, Delivery Optimization) accept connections through rules that ship with Windows. They're normal, but it helps to know what's open. | Optional |  | [Link](https://learn.microsoft.com/windows/win32/api/netfw/nn-netfw-inetfwrule) |

### Remote access

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Remote Assistance off | Remote Assistance lets someone you invite see and control this PC; scammers ask people to accept it. | Recommended | Yes | [Link](https://learn.microsoft.com/windows/client-management/mdm/policy-csp-remoteassistance) |
| Remote Desktop off | Remote Desktop lets people sign in to this PC over the network; attackers scan for it and try passwords. | Recommended | Yes | [Link](https://learn.microsoft.com/windows-hardware/customize/desktop/unattend/microsoft-windows-terminalservices-localsessionmanager-fdenytsconnections) |
| SMBv1 removed | SMBv1 is the old file-sharing protocol that WannaCry and NotPetya spread through; nothing modern needs it. | Important |  | [Link](https://learn.microsoft.com/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3) |

### Saved passwords and Wi-Fi

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| No open Wi-Fi joined automatically | If Windows joins a password-free network by itself, anyone can set up a network with the same name (e.g. 'Free Airport WiFi') and your PC connects to it, so they can watch or tamper with your traffic. | Recommended |  | [Link](https://learn.microsoft.com/windows/win32/api/wlanapi/nf-wlanapi-wlangetprofile) |
| Passwords saved in browsers | Passwords saved in a browser can be stolen by malware running as you; a password manager with a master password (or passkeys) protects them better. | Optional |  | [Link](https://learn.microsoft.com/windows/win32/api/shlobj_core/nf-shlobj_core-shgetknownfolderpath) |
| Saved Wi-Fi networks | Every saved network is one Windows may join again; forgetting old ones (hotels, cafés, ex-workplaces) keeps the list short. | Optional |  | [Link](https://learn.microsoft.com/windows/win32/api/wlanapi/nf-wlanapi-wlangetprofilelist) |

### Startup items

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| New startup items | Malware and unwanted software make sure they start with Windows; a program, task, service or driver you didn't expect to be there is worth a look. | Recommended |  | [Link](https://learn.microsoft.com/windows/win32/setupapi/run-and-runonce-registry-keys) |
| Startup items | Shows how many programs, tasks, services and drivers start with Windows, not counting Windows' own. | Optional |  | [Link](https://learn.microsoft.com/windows/win32/setupapi/run-and-runonce-registry-keys) |
| Startup items removed | Something that used to start with Windows is gone: usually an uninstalled program, sometimes a sign that settings were changed. | Optional |  | [Link](https://learn.microsoft.com/windows/win32/setupapi/run-and-runonce-registry-keys) |

### Updates and software

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| No out-of-support software | Programs past their end of support get no more security fixes, so holes found in them stay open. | Recommended |  | [Link](https://learn.microsoft.com/windows/win32/msi/uninstall-registry-key) |
| Support dates list | Shows how current the support dates are. Run online checks to refresh them from endoflife.date. | Optional |  | [Link](https://endoflife.date/docs/api/v1/) |
| Windows Update is working | Windows installs updates by itself, but it doesn't warn you when Windows Update has quietly stopped checking, can't run, or keeps failing the same update. Then security fixes stop reaching this PC. | Important |  | [Link](https://learn.microsoft.com/windows/win32/api/wuapi/) |

## Browsers

### Extensions

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Extensions removed from the store | Stores remove extensions that turned malicious or broke their rules, but the browser can keep the copy you already have. | Recommended |  | [Link](https://mozilla.github.io/addons-server/topics/api/addons.html) |
| New extensions | An extension you didn't add yourself can be a sign of adware or a program that installed it quietly. | Recommended |  | [Link](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions) |
| Risky extensions | An extension that can read and change every site, or control the browser, can steal passwords and sessions if it's malicious or gets sold. | Important |  | [Link](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions) |

### Secure DNS

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Browser DNS skips your filter | A browser that uses its own secure DNS provider skips the filtering your router or DNS service does for every other app. | Recommended |  | [Link](https://chromeenterprise.google/policies/#DnsOverHttpsMode) |

### Your browsers

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Ad blocker in every browser | Ads and trackers are a common way malware and scams reach you; an ad blocker such as uBlock Origin stops them before they load. | Recommended |  | [Link](https://www.cisa.gov/sites/default/files/publications/Capacity_Enhancement_Guide-Securing_Web_Browsers_and_Defending_Against_Malvertising_for_Federal_Agencies.pdf) |
| Browsers found | Shows each browser profile Ramparo found, how many extensions it has, and its secure DNS setting. | Optional |  | [Link](https://support.mozilla.org/en-US/kb/profiles-where-firefox-stores-user-data) |

## Router

### Changes

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Firewall rules changed | Shows custom firewall rules added, removed or changed since you last marked them as seen. | Optional |  | [Link](https://help.ui.com/hc/en-us) |
| New devices on the network | A device you don't recognize on your network could be a neighbor on your Wi-Fi or something that shouldn't be there. | Recommended |  | [Link](https://help.ui.com/hc/en-us) |
| Router settings changed | Shows what changed on the router since you last marked it as seen, so changes you didn't make stand out. | Optional |  | [Link](https://help.ui.com/hc/en-us) |

### Checked from this PC

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| No UPnP router answers on your network | A router that answers UPnP lets any program or device on your network open ports to the internet without asking you, including malware. | Important |  | [Link](https://openconnectivity.org/developer/specifications/upnp-resources/upnp/internet-gateway-device-igd-v-2-0/) |
| Ports opened through UPnP | Each mapping is a port on your internet connection that leads to a device at home, opened by a program without asking you. | Important |  | [Link](https://openconnectivity.org/developer/specifications/upnp-resources/upnp/internet-gateway-device-igd-v-2-0/) |
| Your router doesn't answer NAT-PMP or PCP | NAT-PMP and PCP do the same as UPnP: any program on your network can ask the router to open a port to the internet. | Important |  | [Link](https://www.rfc-editor.org/rfc/rfc6887) |

### Exposure

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Port forwards | Each port forward lets anyone on the internet reach a device at home, so a weakness in that device can be attacked directly. | Recommended |  | [Link](https://help.ui.com/hc/en-us) |
| UPnP and NAT-PMP off | With UPnP or NAT-PMP, any device or program on your network can open ports to the internet without asking you, including malware. | Important |  | [Link](https://help.ui.com/hc/en-us) |

### Threat protection

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Ad blocking and DNS filtering | Shows whether the gateway blocks ads and known malicious domains for every device. | Optional |  | [Link](https://help.ui.com/hc/en-us) |
| Content filtering | Shows which content filters the gateway applies. | Optional |  | [Link](https://help.ui.com/hc/en-us) |
| Country blocking | Shows whether the gateway blocks traffic to or from chosen countries. | Optional |  | [Link](https://help.ui.com/hc/en-us) |
| Intrusion prevention on | Intrusion prevention (IPS) blocks known attacks and malware traffic at the gateway; detection only (IDS) just warns. | Important |  | [Link](https://help.ui.com/hc/en-us) |
| Tor traffic blocked | Malware often hides its traffic in Tor; most homes never use it. | Optional |  | [Link](https://help.ui.com/hc/en-us) |

### Updates and backups

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Automatic updates on | With automatic updates, security fixes reach your network without you having to remember. | Recommended |  | [Link](https://help.ui.com/hc/en-us) |
| UniFi Network up to date | Updates to the UniFi Network app fix security holes in the software that runs your whole network. | Important |  | [Link](https://help.ui.com/hc/en-us) |
| UniFi devices up to date | Gateways, switches and access points with old firmware can have known security holes. | Important |  | [Link](https://help.ui.com/hc/en-us) |

### Wi-Fi and networks

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Guest Wi-Fi isolated | Guests' devices shouldn't be able to see or reach each other, or your own devices. | Recommended |  | [Link](https://help.ui.com/hc/en-us) |
| Networks and DNS servers | Shows your networks (VLANs) and which DNS servers they hand out, where the gateway itself sends DNS, and whether it uses encrypted DNS, so you can spot one that skips your filtering. | Optional |  | [Link](https://help.ui.com/hc/en-us) |
| No weak Wi-Fi security | Open, WEP or WPA1 Wi-Fi lets nearby people join or read your traffic. | Important |  | [Link](https://help.ui.com/hc/en-us) |
| No weak guest Wi-Fi | On open or weakly protected guest Wi-Fi, people nearby can join, read unencrypted traffic or knock devices off. If you want it that way, you can accept it. Your other networks are checked separately. | Recommended |  | [Link](https://help.ui.com/hc/en-us) |
| Protected management frames | Without protected management frames, anyone nearby can knock devices off your Wi-Fi. | Recommended |  | [Link](https://help.ui.com/hc/en-us) |
| WPA3 offered | WPA3 protects Wi-Fi passwords against offline guessing; transition mode keeps older devices working. | Optional |  | [Link](https://help.ui.com/hc/en-us) |
| WPS off | WPS has known weaknesses that let attackers join a Wi-Fi network without the password. | Recommended |  | [Link](https://help.ui.com/hc/en-us) |

### Your checklist

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Automatic backups on | A recent backup lets you restore your whole network setup after a failure or a bad change. | Recommended |  | [Link](https://help.ui.com/hc/en-us/articles/360008976393) |
| Remote access only if you use it | Remote access lets your gateway be managed through Ubiquiti's cloud from anywhere. If you only manage it at home, turning it off removes that way in. | Recommended |  | [Link](https://help.ui.com/hc/en-us/articles/115012240067-UniFi-How-to-enable-remote-access-for-remote-management) |
| SSH off or keys only | SSH gives full control of the gateway; with password sign-in, someone on your network can try to guess it. | Recommended |  | [Link](https://help.ui.com/hc/en-us/articles/204909374) |
| Two-factor sign-in on your UI account | Your UI account can manage your gateway from anywhere through Ubiquiti's cloud. With only a password, a leaked password is enough to take over your network. | Important |  | [Link](https://help.ui.com/hc/en-us/sections/17312616134551) |

## Breaches

### Passwords

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Ramparo's saved logins in password leaks | A password that appears in known leaks is tried first by attackers, so it should be changed. | Important |  | [Link](https://haveibeenpwned.com/API/v3) |

### Sites you use

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| New breaches for your sites | A breach at a site you use can expose your account there even if your email address isn't in the leaked data yet. | Recommended |  | [Link](https://haveibeenpwned.com/API/v3) |

### Your email addresses

| Check | Why it matters | Importance | Fix | Source |
|---|---|---|---|---|
| Breaches with your email address | When a site you use is breached, whatever it held about you (often your password) can be used against you or your other accounts. | Important |  | [Link](https://xposedornot.com/api_doc) |

## Still being tested

These are switched off until what they read is confirmed. Only the command line's `--dev` option runs them.

- Apps up to date
- BitLocker on the Windows drive
- Secure Boot
