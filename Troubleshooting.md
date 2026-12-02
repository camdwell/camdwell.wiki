# Troubleshooting

When you ask for help, say which Camdwell you use (iPhone, Mac or server), its version, and the make and model of the camera. **Never post a password.**

## Camdwell cannot find my cameras

- The device must be on the same network as the cameras.
- **Mac:** System Settings, Privacy & Security, Local Network: Camdwell must be switched on.
- **iPhone and iPad:** Settings, Privacy & Security, Local Network: the same.
- A camera that is not found can be added by its address or its stream address (`rtsp://…`).

## A camera refuses the login

Use the login of the camera itself, not of a phone app or cloud account. Many cameras need RTSP or ONVIF switched on first, and some need a separate user for it. If the account is locked after wrong passwords, wait (often 30 minutes) or restart the camera before trying again.

## "The camera may already have as many viewers as it allows"

Some cameras serve only two to four viewers at once, counting every app and recorder watching them. Close another viewer, or let a Camdwell server watch the camera once and view through the server.

## A tile takes a long time to show

Turn off the camera's "smart" encoding (Hikvision H.264+/H.265+, Uniview U-Code). These modes send key pictures rarely, and video cannot start until one arrives. Then set the I-frame interval equal to the frame rate; see [[Camera settings]].

## The picture breaks into blocks or stutters

Blocks when something moves mean the bit rate limit is too low. Stutter usually means a weak network link (often Wi-Fi) or a frame rate the camera cannot hold. See [[Camera settings]].

## No sound

- Sound must be switched on in the camera's own settings, as G.711 or AAC.
- In look-back through a recorder, there is sound only if the recorder kept it for that camera. The app says "This recording has no sound." when it did not.

## The server will not record to my disk

The service may only write where it is allowed. Add the folder with `sudo systemctl edit camdwell` (see [[Installing]]) and restart the service.

## The web page will not open

```sh
systemctl status camdwell
journalctl -u camdwell -e
```

Check that port 8719 is not blocked by a firewall on that machine.

## Camdwell Plus shows as locked

Open Settings, Camdwell Plus, **Restore an Earlier Purchase** while signed in to the App Store with the same Apple account. Refunds are handled by Apple at reportaproblem.apple.com.

## Still stuck?

[Open an issue](https://github.com/camdwell/camdwell/issues) or write to support@camdwell.com.
