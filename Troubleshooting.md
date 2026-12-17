# Troubleshooting

When you ask for help, say which Camdwell you use (iPhone, Mac or server), its version, and the make and model of the camera. **Never post a password.**

## Camdwell cannot find my cameras

- The device must be on the same network as the cameras.
- **Mac:** System Settings, Privacy & Security, Local Network: Camdwell must be switched on.
- **iPhone and iPad:** Settings, Privacy & Security, Local Network: the same.
- A camera that is not found can be added by its address or its stream address (`rtsp://…`).

## A camera refuses the login

Use the login of the camera itself, not of a phone app or cloud account. Many cameras need RTSP or ONVIF switched on first, and some need a separate user for it. If the account is locked after wrong passwords, wait (often 30 minutes) or restart the camera before trying again.

## "This camera has no room for another viewer"

Some cameras serve only two to four viewers at once, counting every app and recorder watching them. When a camera is full it refuses the next viewer, and Camdwell says so.

- On the Mac, the large view keeps showing the wall's picture and its sound, and says "Camera is full". Snapshot still works.
- On the iPhone and iPad, the wall tile gives its place to the large view and takes it back when you close it.
- A camera may play in SD but refuse HD, because HD is a connection of its own.

To make room, close another viewer, or let a Camdwell server watch the camera once and view through the server. Older versions of Camdwell did not tell the camera when they stopped watching, and some cameras held the place for a while. If a camera stays full after you update, restart the camera once.

## A tile takes a long time to show

A camera that sends a complete picture only every few seconds cannot start until the next one comes. The large view then says how far apart its complete pictures are, and calls it **slow to start** when the start really did wait three seconds or more. For a camera on a Hikvision recorder whose login Camdwell has (the one used for looking back), the Mac app (0.5.16 and later) and the iPhone app (1.0.19 and later) ask the recorder for a complete picture as soon as they are kept waiting, and the picture usually comes within a fraction of a second.

The lasting fix is in the camera: turn off the camera's "smart" encoding (Hikvision H.264+/H.265+, Uniview U-Code). These modes send key pictures rarely, and video cannot start until one arrives. Then set the I-frame interval equal to the frame rate; see [[Camera settings]].

## The picture breaks into blocks or stutters

Blocks when something moves mean the bit rate limit is too low. Stutter usually means a weak network link (often Wi-Fi) or a frame rate the camera cannot hold. See [[Camera settings]].

## No sound

- Sound must be switched on in the camera's own settings, as G.711 or AAC.
- When looking back through a recorder, there is sound only if the recorder kept it for that camera. The app says "This recording has no sound." when it did not.
- The web page shows no Enhance button for a camera that sends AAC sound. The sound still plays.

## The server will not take my password

After five wrong passwords the server shuts out sign-ins for five minutes, so wait before trying again. The apps do not try a refused password again by themselves. If the server was taken back to version 0.5.6 or older after running 0.5.7, see "Going back to an older version" in [[Installing]].

If the page says "This server accepts requests only through its configured HTTPS proxy", the server has been set to accept HTTPS only: open it at its web address, not at `http://<that machine>:8719`. See [[Away from home]].

## The server will not record to my disk

The service may only write where it is allowed. Add the folder with `sudo systemctl edit camdwell` (see [[Installing]]), written as `ReadWritePaths=-/your/folder` with the `-` in front, and restart the service. Without the `-`, the service will not start while that folder is missing.

## Full-quality recording says the disk is not connected

If a folder that was used before has lost its marker file, usually because a share or disk is not mounted, Camdwell writes nothing and says so in Settings. This stops it filling the server's own disk by mistake. Connect the disk. Camdwell looks again every half minute and carries on by itself. A disk that was mounted only after Camdwell started may need `sudo systemctl restart camdwell`. Do not delete the small `.camdwell-recordings` file in the folder.

If Settings says the folder is on the server's own disk and you meant another disk or a share, it is not connected. Switch full-quality recording off, connect the disk, and choose the folder again.

## No movement marks on the timeline (Linux server)

Movement is found with FFmpeg. If FFmpeg is not installed, nothing is marked, and everything else still works. The installer adds it.

## Recognition of people and vehicles does not run

Open Settings, under Movement and objects. It shows whether recognition is on, which model is in use, and the reason if it is off. The first time, Camdwell downloads the recognition library and the model, so the server needs to reach the internet once. Recognition is weakest at night. If it gets something wrong, please [tell us](https://github.com/camdwell/camdwell/issues).

## The web page will not open

```sh
systemctl status camdwell
journalctl -u camdwell -e
```

Check that port 8719 is not blocked by a firewall on that machine.

## A widget shows an old picture, or words in place of one

- A widget is not live. Its picture is from when Camdwell last showed that camera; open Camdwell and let the camera show to bring it up to date.
- **Choose a camera:** touch and hold the widget, choose **Edit Widget** and pick one.
- **Camera removed:** the camera is no longer in Camdwell. Pick another, or remove the widget.
- **Needs Camdwell Plus:** the camera is beyond the four that the free app shows.
- With Lock Camdwell on, no picture is kept, so the widget only opens the camera.
- **On a Mac:** right-click the widget and choose **Edit "Camdwell"** to pick a camera. The picture is refreshed only while Camdwell is open.
- **Camdwell is not in Edit Widgets on a Mac:** open Camdwell once after installing version 0.5.17 or later, then open Edit Widgets again.

## A camera will not float (picture in picture)

- The button works once the camera is playing. If it says the camera cannot float yet, wait for the picture and try again.
- With Lock Camdwell on, a camera does not float by itself when you leave; use the button.
- On iPhone and iPad it needs version 1.0.20 or later.
- **On a Mac:** a camera that allows only a few viewers may refuse the second connection the floating window needs.
- **On the web page:** the Float button shows only in a browser that has a floating window of its own.

## Camdwell Plus shows as locked

Open Settings, Camdwell Plus, **Restore an Earlier Purchase** while signed in to the App Store with the same Apple account. Refunds are handled by Apple at reportaproblem.apple.com.

## Still stuck?

[Open an issue](https://github.com/camdwell/camdwell/issues) or write to support@camdwell.com.
