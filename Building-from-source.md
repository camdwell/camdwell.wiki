# Building from source

```sh
swift build -c release            # the server (camdwell) and the test tool (camdwell-scan)
swift test
cd App && xcodegen generate       # the Mac app; then build the Camdwell scheme in Xcode
cd iOS && xcodegen generate       # the iPhone and iPad app; open CamdwellIOS.xcodeproj
```

Everything is written in Swift with no third-party code in it. On Linux, movement detection runs FFmpeg as a separate program when it is installed.

| Folder | What it holds |
|---|---|
| `Sources/CamKit` | The shared engine: discovery, ONVIF, RTSP, recording |
| `Sources/camdwell` | The Linux server and its web page |
| `Sources/camdwell-scan` | A command-line test tool |
| `App/` | The Mac app |
| `iOS/` | The iPhone and iPad app |
| `packaging/`, `proxmox/` | The Linux installer, the service file and the Proxmox script |

## Reporting a camera that does not work

Open an [issue](https://github.com/camdwell/camdwell/issues) with the make, the model and what happened. Never include a password.
