# QuietWall Beta 3.26 | Per-app firewall and tracker filtering for Android 10+

[Download QuietWall Beta 3.26 APK](https://github.com/johnjohnlepocon-ASEEDS/QuietWall/raw/refs/heads/main/QuietWall.apk)

Created by @johnjohnlepocon-ASEEDS with help from ChatGPT and Codex by OpenAI.

I built QuietWall because I wanted a quick way to decide which apps can go online. It’s working on my Samsung Galaxy S24 Ultra. I designed it for Android 10 and newer, and I’d love feedback from people using other phones, especially older Android versions.

**What would you change after using it for a day?** I’m especially interested in whether the controls make sense and whether any features stop working.

## Optional test builds

**Choose one.** Both signed APKs update the same Android app. Try 3.28 first if you want to test both. Android normally blocks downgrades, and uninstalling clears settings and saved profiles. Use a spare device and recheck protection after updating. Keep 3.26 if you prefer to skip experimental changes.

- [Recovery beta 3.28 APK](https://github.com/johnjohnlepocon-ASEEDS/QuietWall/raw/refs/heads/main/QuietWall-Recovery-3.28.apk) adds restart attempts, silent-by-default alerts, and fallback to bundled lists if a downloaded list fails to load. Go to **Settings → Health alerts → Recovery log** to review or clear the last 50 events. The log stays on the phone and may include Android's exit reason, the last QuietWall operation, network type and power state. Crash history requires Android 11+. Suggestions are diagnostic clues. They cannot identify another app as the cause.
- [WireGuard preview 3.29 APK](https://github.com/johnjohnlepocon-ASEEDS/QuietWall/raw/refs/heads/main/QuietWall-WireGuard-3.29-preview.apk) includes the recovery changes and adds **Settings → Personal VPN**. With protection stopped, import a trusted single-peer WireGuard profile with an IPv4 address, IPv4 DNS and a default IPv4 route. Enable WireGuard, assign blue Tracker filter apps and tap Start. Only those blue apps use the remote tunnel. Red apps stay blocked when their group is active. Green and protected apps use their normal connection. The profile is encrypted on the device. Keep the original file private.

**Protection can lapse.** Android can delay or skip a restart. Recovery is capped at three attempts in five minutes. A deliberate stop or VPN permission loss requires manual action. Neither build provides a system kill switch. The Galaxy S24 Ultra test used a simulated VPN interface for process recovery and local test peers for encrypted packets. Real-provider routing, DNS and IPv6 leaks, and network changes remain unverified. Avoid sensitive traffic while testing. No VPN subscription or server is included.

Please report your build, phone model, Android version, steps, expected result and actual result in the [XDA discussion](https://xdaforums.com/t/app-android-10-quietwall-beta-3-26-per-app-firewall-and-dns-tracker-filtering.4814844/). Never post profiles, keys, personal logs or identifying screenshots.

### SHA-256 checksums for testers

- Recovery 3.28 — 081704CC48897D5076B446EB50841E0708A94C1D8796E3C20200F68D135AAC7A
- WireGuard 3.29 — 347DBF4533ED22EC51F80E0216A9AF444F065542B34CB08F7946A882737639B0

## New in 3.26

This beta replaces the previous download. Install it over your existing QuietWall app to keep your choices. Check that protection is on after updating.

- Full block waits for traffic while idle and defers loading tracker lists until a DNS lookup needs them. Screen counters refresh every two seconds. Actual battery savings will vary.
- A warning flags blocked traffic in 20 distinct seconds within a minute. Tap to review the app’s battery settings. This indicates possible retries and does not measure battery drain.
- The warning is limited to once per app every 30 minutes per session. Health alerts are silent by default. You can change the sound under Settings → Health alerts.

## New to firewalls? Start here

Open **About** for setup and quick troubleshooting. **App guide** suggests a starting point by app type, even before you install something. The color key above the app list explains each choice. The name shows the recommendation and the button shows your saved choice. They can be different.

Tap **Guided test** for a feature to try and record whether it worked. You stay in control. The suggestion never changes your settings for you. **Health & tips** helps separate expected blocks from connection errors. If a change causes trouble, choose Unrestricted for that app or tap Stop all. You can turn protection back on without rebuilding your lists.

## Try it with one app

Start with something low-risk, like a calculator. The color of the app name is my suggested setting. The colored button shows your actual choice.

- **Red · Full block internet** blocks the app’s direct network access, including local network connections.
- **Blue · Tracker filter** keeps the app online and filters known tracker domains in DNS requests QuietWall can see.
- **Green · Unrestricted** leaves the app outside QuietWall.

Choose a setting, enable its group, and tap **Start**. Android will ask for VPN permission. QuietWall uses the local VPN slot, so starting it can replace another VPN or tracker blocker. Skip this test if you rely on another VPN. QuietWall doesn’t hide your IP or change your location.

Try a feature you normally use, then tap the app name to review activity. **Guided test** offers suggestions and lets you record your own result. If something breaks, switch the app to Unrestricted and reopen it. **Stop all** pauses both groups and keeps your choices.

## How much protection does it provide?

**Full block internet** is the strongest choice for apps you only need offline. While protection is active, it drops direct traffic routed through QuietWall. **Tracker filter** is for apps you still want online. It can reduce contact with known advertising and analytics domains, but will miss some trackers.

In controlled tests during development on a Galaxy S24 Ultra, one test app could not connect under Full block. A second reached a normal HTTPS site while two tracker lookups were blocked. A third, unrestricted app stayed online. After stopping protection the blocked app reconnected. These were sample checks, not a percentage of all trackers blocked or a guarantee for every device.

QuietWall cannot prevent every request sent through another app or system service. It does not scan for malware, hide information you give a website, or take away location and nearby-device permissions. Keep your phone updated and review app permissions separately.

## What does QuietWall do?

QuietWall combines a per-app firewall and a DNS tracker filter in one local Android VPN. You can keep a calculator offline, filter a different app and leave your browser unrestricted at the same time. The Quick Settings robot pauses or resumes protection without deleting your choices. No subscription or root access is required.

- Like NetGuard, it gives individual apps an internet on/off choice.
- Like DuckDuckGo App Tracking Protection, it aims to limit known tracker connections while keeping apps usable. QuietWall uses domain rules and shows matched lookups where Android identifies the app. It does not duplicate DuckDuckGo’s protection or include its remote VPN.
- Like Pi-hole, it checks DNS names against blocklists. It works on this phone for selected apps, without protecting the rest of your network.

This is an independent project. It does not spoof your identity, device model or GPS location. A match shows a lookup, not proof that private information leaked.

## Why does Android ask for VPN permission?

Android gives QuietWall a local traffic path for selected apps. The phone shows the VPN icon while it is active. Decisions happen on your device. QuietWall does not send your traffic to a remote QuietWall server or add an encrypted tunnel to the internet.

With only Tracker filter enabled for selected apps, QuietWall handles supported DNS lookups. With both groups active, it also relays supported TCP and UDP connections for filtered apps through the phone’s normal network. Unsupported traffic can fail. Unrestricted apps stay outside QuietWall.

Android allows one active VPN per user profile. Starting QuietWall may replace another VPN or a VPN-based tracker blocker. If you rely on one for work or privacy, keep it running and skip the live test. Stopping QuietWall may require you to reconnect that VPN manually.

## Want a remote VPN too?

QuietWall Beta 3.26 filters traffic locally. It does not hide your public IP. Here are two ways to add remote VPN coverage.

- **On the go** — For per-app firewall controls, tracker filtering and a remote VPN in one Android app, consider [Rethink DNS + Firewall](https://rethinkdns.com/app) with a compatible [WireGuard profile](https://github.com/celzero/rethink-app#readme). Android allows one active VPN per profile, so Rethink replaces QuietWall while running. Recreate your rules there and verify which apps and DNS requests use the tunnel. Keep profile files private.
- **At home** — If your router supports a VPN client, route your phone through it and keep QuietWall running on the phone. That preserves QuietWall’s local rules. Router protection ends when you leave that network. For network-wide DNS filtering, [Pi-hole](https://docs.pi-hole.net/main/post-install/) can help if clients actually use it for DNS.

These are setup suggestions. I haven’t verified every provider or router. A VPN does not make you anonymous. Check your public IP and DNS after setup, especially when switching networks.

## How DNS works

DNS is like a phone book for the internet. An app asks for a domain name and gets back a network address. Tracker filter checks the lookups it receives against enabled lists and custom rules. It refuses blocked names and passes permitted requests to Android’s resolver. It cannot read encrypted page contents. Cached answers, direct addresses and apps using their own encrypted DNS may skip these checks.

**QuietWall DNS** in Quick Settings is a shortcut to Android network settings. Opening it changes nothing. You do not need to change Private DNS to try QuietWall. If you choose an external provider such as AdGuard, that provider can receive DNS queries from across the phone. Stop all in QuietWall does not undo that setting. Restore the original option in Android if needed.

## Where the blocking rules come from

QuietWall uses its own filtering code and publicly available lists. There is no subscription. DuckDuckGo’s Android tracker list and StevenBlack’s hosts list are enabled by default. HaGeZi Multi Light and Samsung Tracker are optional under Settings → Blocklists. Enabled lists can update automatically on unmetered networks. You can also check for updates manually.

- [DuckDuckGo Android tracker list](https://github.com/duckduckgo/tracker-blocklists) · CC BY-NC-SA 4.0, noncommercial use
- [StevenBlack hosts](https://github.com/StevenBlack/hosts) · MIT, with source notices
- [HaGeZi DNS blocklists](https://github.com/hagezi/dns-blocklists) · GPL-3.0

The list licenses differ. This is a free, noncommercial beta. You can add your own domains and exceptions without editing any of the supplied files.

## Try custom filters offline

Under Settings → Custom filters, enter example.org in Block and help.example.org in Allow exceptions. Test both domains before saving. The more specific rule wins. Cancel discards a draft. Save applies it to all Tracker filter apps. Restore lets you preview one of five previous versions. Pause by turning off Use custom filters and saving.

## Before you test

This is an early personal build. It hasn’t had an independent security audit. Please leave essential phone, banking, medical, and emergency apps alone. Protection can stop after a restart or an error. Check that QuietWall says **On** before relying on it. If a list fails to load in Tracker filter or combined mode, check the protection status before continuing.

QuietWall reads the installed app list locally and keeps activity counts in memory. Enabled blocklists can update from GitHub. Health alerts are silent by default. Allowed lookups don’t prove data was shared, and encrypted DNS or direct IP connections can escape tracker filtering.

## What to include in a reply

- Phone model, Android version, and QuietWall version
- Which setting you tried and what worked or broke
- Whether switching to Unrestricted fixed it
- Any battery or performance change, how long you tested, and one thing you’d improve

Please leave out personal browsing history, account details, and unredacted screenshots. Thanks for testing!

3.26 APK SHA-256  4F8CFDC634A948A1618E50751294803CD085E2B8EF1AAABEDA159B930651282E

