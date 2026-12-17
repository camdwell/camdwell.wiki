# Camdwell

Camdwell finds the cameras on your network and shows them all on one screen. It records them, lets you look back through the day, and moves the cameras that can move. Your video stays on your own disk: there is no account and no cloud.

**Status: early-stage and actively developed.** The iPhone and iPad app is released on the App Store; the Mac app and Linux server are also available as early releases. Work started on 28 November 2026. Camdwell is built with heavy AI help (Claude Code), directed and tested by one person: see [how Camdwell is made](https://github.com/camdwell/camdwell#how-camdwell-is-made). It works on the author's cameras (Hikvision, Uniview and generic ONVIF models), where it runs beside Surveillance Station, not instead of it. Expect rough edges, especially with camera brands not yet tested; please [report what does not work](https://github.com/camdwell/camdwell/issues).

![The Camdwell camera wall in a browser](https://raw.githubusercontent.com/camdwell/camdwell/main/docs/wall.jpg)

## Start here

| I want to… | Page |
|---|---|
| Put Camdwell on a Mac, a Linux machine, Docker or Proxmox | [[Installing]] |
| Get my cameras to show | [[Adding cameras]] |
| Set up my cameras for a good picture (frame rate, GOP, bit rate) | [[Camera settings]] |
| Work out how big a disk I need | [[Disk calculator]] |
| Watch, record and look back | [[Watching and recording]] |
| Watch when I am not at home | [[Away from home]] |
| Fix something that does not work | [[Troubleshooting]] |
| Build it myself | [[Building from source]] |

## Which Camdwell is for me?

| | Mac app | Linux server | iPhone and iPad app |
|---|---|---|---|
| For | A Mac that is on when you want to watch | A small always-on machine, a NAS or a Proxmox container | Watching from your phone or tablet |
| You use it through | The app | A web page, from any device on your network | The app |
| Records | Yes | Yes | No (it plays what a server or recorder kept) |
| Extras | Sound enhancer, monitor mode, a floating camera, a desktop widget, clips from a server | Full-quality recording, rules, built-in recognition, monitor mode and a floating camera on the web page | Sound enhancer, monitor mode, picture in picture, widgets, clips to Photos, looking back through a recorder or your own server |
| Needs | macOS 14 or later, Apple silicon | Debian 13 or Ubuntu 24.04, or Docker; 64-bit Intel/AMD | iOS or iPadOS 17 or later |

They work alone or together. A common setup is the Linux server recording at home, with the phone app watching through it.

## Privacy

Camdwell talks to your cameras and to the addresses you give it, and sends no usage data. The only thing it fetches by itself is the recognition library and model, once, if you switch recognition on (and Cloudflare's connector, if you choose a Cloudflare tunnel in the Mac app). Remote viewing is off unless you turn it on. See the [privacy page](https://camdwell.com/privacy.html).

## Links

- Website: [camdwell.com](https://camdwell.com)
- Downloads: [releases](https://github.com/camdwell/camdwell/releases)
- iPhone and iPad: [App Store](https://apps.apple.com/app/id6840964698), and the beta of the next version: [testflight.apple.com/join/R3EPhBHa](https://testflight.apple.com/join/R3EPhBHa)
- Questions and problems: [issues](https://github.com/camdwell/camdwell/issues) or support@camdwell.com
