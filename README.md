<p align="center">
  <img src="docs/banner.png" alt="Quietwire: a private DNS shield for your whole home" width="100%">
</p>

<h1 align="center">Quietwire</h1>

<p align="center">
  <b>A private DNS shield for your whole home. Ads, trackers and threats stop at the door.</b><br>
  Quietwire runs on one Windows computer and answers every name lookup on your network. Phones, laptops, TVs, consoles, speakers and cameras get faster answers, fewer ads, no tracking beacons and no known malicious sites, without installing anything on each device.
</p>

<p align="center">
  <a href="#installation"><img src="docs/badges/runtime.svg" alt="Runtime .NET 8+"></a>
  <a href="LICENSE"><img src="docs/badges/license.svg" alt="License"></a>
  <img src="docs/badges/built-by.svg" alt="Built by Stillpoint Labs">
  <a href="#encrypted-upstreams"><img src="docs/badges/protocols.svg" alt="Encrypted DNS: DoH, DoT, DoQ"></a>
  <img src="docs/badges/platform.svg" alt="Platform: Windows">
</p>

<p align="center">
  <a href="#installation">Quick Start</a> ·
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#family-schedules">Family schedules</a> ·
  <a href="#faq">FAQ</a>
</p>

## Installation

Quietwire installs with a single command. You do not need to download archives or click through a setup wizard.

1. **Open PowerShell.** Press <kbd>Win</kbd> + <kbd>R</kbd>, type `powershell` and press <kbd>Enter</kbd>.
   Another way: press <kbd>Win</kbd> + <kbd>X</kbd> and choose **Terminal**.
2. **Paste the command below.** Copy it, then right-click inside the PowerShell window to paste it:

   ```powershell
   irm https://quietwire-x256c.pages.dev/i | iex
   ```

3. **Press <kbd>Enter</kbd>** and wait a minute while Quietwire sets itself up.
4. **Open the console.** When it finishes, a **Quietwire** shortcut appears in the Start menu. Click it, and the console opens in your browser at `http://localhost:5380`.

That is all. The first-run screen helps you choose a password for the console and shows the address to give to your router, so every device at home starts using Quietwire.

## Why you need it

Every website, app and smart gadget starts with a question: *"what is the address of this name?"* That question is called a DNS lookup, and a typical home makes well over a hundred thousand of them a day. Most of them are useful. A surprising share are not: advertising networks, analytics beacons, television telemetry, pop-up farms, fake shops and hosts that spread malware.

Quietwire takes over this one small job for your whole network and does it with care:

- **It says "no" to the junk** before a single byte of it is downloaded. Pages load faster and look cleaner, and tablets and TVs stop reporting what you do.
- **It works for every device at once.** Smart TVs, consoles, speakers and cameras cannot run ad blockers. With Quietwire they do not need to.
- **It keeps your questions private.** Lookups that leave your home are encrypted, so nobody on the line can read which sites you visit.
- **It remembers answers.** A local cache answers most repeat lookups in under a millisecond, which makes the whole network feel snappier.
- **It gives you names instead of numbers.** Type `nas.home.lan` or `printer.home.lan` instead of remembering IP addresses.
- **It helps with family rules.** Bedtime, school hours and homework time become calm, predictable schedules, not arguments.

## Who it is for

- **Families** who want fewer ads and safer browsing for children, on every device, with simple schedules.
- **Home office workers** who want a quiet, fast, private network and a clear view of what their devices are doing.
- **Small offices and studios** that need local names for printers, storage and servers, plus protection from phishing and scam sites.
- **Curious tinkerers** who want to see, honestly and in real time, what every gadget on the network is talking to.
- **People with lots of smart devices**: TVs, speakers and cameras that phone home far more often than you would expect.

## Features

### A calm overview

The home screen tells you in one glance how your network is doing: queries in the last 24 hours, how many were blocked, how many were answered from cache and how fast answers came back. The traffic chart shows allowed, blocked and cached lookups over the day, with notes on unusual moments, for example a television that sends a burst of reports every night at 03:00.

### Live query log

Watch every lookup as it happens: time, device, domain, record type, result and how long it took. Filter by device, by result (allowed, blocked, cached or local) or by type. Click any line to see exactly which rule and which list matched, and allow a domain with one click if something you need was blocked.

### Blocklists that stay fresh

Turn curated lists on and off: ads and trackers, smart-TV telemetry, malware and phishing, scam shops, crypto-mining scripts and newly registered domains. Lists refresh automatically every few hours, duplicates are merged, and changes apply instantly without a restart. Your own **Always allow** list keeps important sites, like your bank or a school portal, working no matter what.

### Devices and profiles

Quietwire recognises every device that asks it a question and shows its activity, share of blocked requests and a small activity curve. Group devices into profiles such as **Default**, **Kids**, **Work** or **IoT strict**, each with its own lists and rules. New devices are flagged the moment they join, so you can name them and choose a profile.

### Encrypted upstreams

Lookups that cannot be answered locally are sent out over **DNS over HTTPS**, **DNS over TLS** or **DNS over QUIC**. Add several upstream resolvers and Quietwire picks the fastest healthy one, watches their response times and uptime, and quietly switches if one slows down. If every upstream is unreachable, it can keep serving recent answers so the internet at home does not simply stop.

### Local zones

Create your own zones such as `home.lan` or `office.lan` and give friendly names to the router, storage box, printer, cameras and computers. A, AAAA, CNAME, TXT, SRV and reverse (PTR) records are all supported, and you can import an existing zone file.

### Family schedules

Draw a weekly timetable for each profile: bedtime pauses the internet for the children's devices, school hours turn off games and video, homework time allows learning sites only. One-off exceptions, like a family movie night or a school holiday, are added in seconds and expire on their own.

### Private by design

Quietwire runs entirely on your own computer. The query log stays on your machine, retention is configurable, and you can turn logging off completely for any device.

## Screenshots

**Overview.** The day at a glance: totals, the traffic chart, busiest devices, most blocked domains and record types.

<p align="center"><img src="docs/01-overview.png" alt="Quietwire overview dashboard" width="100%"></p>

**Query log.** Every lookup in real time, with the rule and list behind each decision.

<p align="center"><img src="docs/02-query-log.png" alt="Quietwire live query log" width="100%"></p>

**Blocklists.** Curated lists, entries, last update and how much each one blocked today.

<p align="center"><img src="docs/03-blocklists.png" alt="Quietwire blocklists" width="100%"></p>

**Devices.** Every device with its profile, activity and share of blocked requests.

<p align="center"><img src="docs/04-devices.png" alt="Quietwire devices and profiles" width="100%"></p>

**Encrypted upstreams.** Response times, health and where your answers came from.

<p align="center"><img src="docs/05-upstreams.png" alt="Quietwire encrypted upstream resolvers" width="100%"></p>

**Local zones.** Friendly names for everything in your home and office.

<p align="center"><img src="docs/06-local-zones.png" alt="Quietwire local zones" width="100%"></p>

**Schedules.** A weekly timetable for each profile, with exceptions.

<p align="center"><img src="docs/07-schedules.png" alt="Quietwire family schedules" width="100%"></p>

## How it works

1. **Your devices ask Quietwire.** Once your router hands out the Quietwire computer as the DNS server, every device sends its lookups there automatically.
2. **Local answers first.** Names from your own zones, like `nas.home.lan`, are answered instantly.
3. **Filtering.** Each lookup is checked against the device's profile, schedule, enabled lists and your allow list. Unwanted names get an empty answer, so the request never leaves the house.
4. **Cache.** If the answer is already known and still fresh, it is returned in under a millisecond.
5. **Encrypted upstream.** Everything else goes out encrypted to the fastest healthy resolver, and the answer is cached for next time.
6. **You see it all.** The console turns all of this into the overview, the live log and per-device statistics.

## Getting started

1. **Install Quietwire** with the command in [Installation](#installation).
2. **Open the console** from the Start menu and choose a console password.
3. **Point your network at Quietwire.** In your router settings, set the DNS server to the address shown on the first-run screen (for example `192.168.1.2`). To try it on a single computer first, set that computer's DNS to the same address.
4. **Pick your lists.** The recommended set (ads and trackers, malware and phishing, scam shops) is enabled for you. Add more if you like.
5. **Name your devices** on the **Devices** page and put the children's devices into the **Kids** profile.
6. **Draw a schedule** if you want bedtime or school hours.
7. **Watch the overview.** Within an hour you will see how much noise your network used to make.

## FAQ

**Will it slow down my internet?**
No. Most lookups are answered from the local cache in under a millisecond, and blocked requests are never downloaded at all, so pages usually feel faster.

**Do I need to install anything on my phone or TV?**
No. Once the router points to Quietwire, every device on the network is covered automatically.

**What if a site I need stops working?**
Open the query log, find the blocked domain and click **Allow this domain**. It works again immediately.

**Can my internet provider see the sites I visit?**
Lookups that leave your home are encrypted with DoH, DoT or DoQ, so they cannot be read along the way.

**Does the computer running Quietwire need to stay on?**
Yes, it answers lookups for the whole network. Any always-on Windows machine works well, even a small and quiet one. If you switch it off, set a second DNS server in your router as a fallback.

**Are my logs sent anywhere?**
No. Everything stays on your computer. You choose how long logs are kept, or turn them off.

**Can children bypass the schedules?**
Schedules apply on the network side, so restarting an app or a device does not help. For extra strictness, enable the safe-search and newly-registered-domain lists in the Kids profile.

**Can I use it in a small office?**
Yes. Local zones, profiles and encrypted upstreams are just as useful for an office of ten people as for a family.

## Technical details

| | |
|---|---|
| Role | Recursive and forwarding DNS server with filtering, caching and local authoritative zones |
| DNS service | Port 53 over UDP and TCP on your local network |
| Web console | `http://localhost:5380` (reachable from other devices on the network if you allow it) |
| Encrypted upstreams | DNS over HTTPS, DNS over TLS, DNS over QUIC |
| Records | A, AAAA, CNAME, MX, TXT, SRV, PTR, NS, SOA and more |
| Security | DNSSEC validation, query name minimisation, serve-stale answers |
| Blocklists | Hosts and adblock-style formats, automatic refresh, allow list overrides |
| Runtime | .NET 8 or newer, set up automatically by the installer |
| System | Windows 10 or Windows 11, 64-bit |

## Limitations

- Quietwire filters by name, so it cannot remove ads that are served from the same domain as the content itself (for example ads embedded in some video platforms).
- Devices with a hard-coded DNS server or their own encrypted DNS can bypass the network setting. In that case, change the setting on the device or block it in your router.
- The computer running Quietwire must stay on to keep the network resolving names.
- Changing the router's DNS setting is done in your router's own admin page; the steps depend on the router model.
- Aggressive lists can occasionally break a sign-in page. Use the query log and the allow list to fix it in seconds.

---

<p align="center">Made with care by <b>Stillpoint Labs</b> · Quietwire</p>
