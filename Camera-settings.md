# Camera settings

Camdwell shows and records exactly what the camera sends; it never re-encodes the picture. So the picture, the delay before a tile appears, the disk space used and how smoothly video plays are all decided in the camera's own settings page (or the recorder's, for cameras behind one). These are the settings that matter most.

## Quick recommendations

| Setting | Main stream | Second (sub) stream |
|---|---|---|
| Codec | H.264, or H.265 to save disk | H.264 |
| Resolution | The camera's full size | 640×360 to 1280×720 |
| Frame rate | 15 to 20 | 10 to 15 |
| I-frame interval (GOP) | Same as the frame rate (one a second), at most twice it | Same as the frame rate |
| Bit rate type | Variable (VBR), highest quality | Variable or constant |
| Bit rate limit | See the table below | 512 to 1024 kbit/s |
| Smart codec (H.264+, H.265+, U-Code, Smart Codec, Zipstream on high) | Off | Off |
| Sound | AAC, or G.711 | The same |

## Main stream and second stream

Most cameras send two streams: a large one (main) and a small one (sub).

- The wall uses the small stream where the camera has one, so many tiles play at once without straining the network or the device.
- The large view uses the main stream in the Mac and iPhone apps, and the small one on the server's web page, until you choose otherwise with its **HD** and **SD** buttons. It shows which is playing and how much data it uses.
- **The Linux server's ordinary recording keeps the small stream.** For sharper recordings, either raise the second stream's resolution and bit rate in the camera, for example to 1280×720 at 1 to 2 Mbit/s, or switch on full-quality recording, which keeps the main stream (see [[Watching and recording]]).

Make sure the second stream is switched on; some cameras ship with it off.

## I-frame interval (GOP)

Video is sent as an occasional complete picture (an I-frame, or key frame) followed by many small "what changed" frames. The I-frame interval, also called GOP, is how many frames lie between complete pictures.

It matters because nothing can be shown until a complete picture arrives:

- **Start-up delay.** With 20 frames a second and an interval of 20, a tile waits at most one second. With an interval of 250, it can wait over twelve.
- **Looking back.** You can only jump to a complete picture, and recordings are cut at them. Short intervals make the timeline precise.
- **Recovery.** After a network hiccup the picture stays broken until the next complete picture.

Set the interval equal to the frame rate (one complete picture a second). Twice the frame rate is fine if disk space is tight. Shorter than that wastes space for little gain.

Some cameras give the interval in frames, some in seconds; check which.

## Smart codecs

Hikvision H.264+ / H.265+, Uniview U-Code, Dahua Smart Codec and similar save space by stretching the I-frame interval to many seconds and changing it as they go. The result is slow-starting tiles, a coarse timeline and sometimes smeared pictures. Turn them off for cameras Camdwell watches. On some cameras the frame-rate and interval settings are greyed out until you do.

## Frame rate

15 to 20 frames a second looks smooth for a security camera. 25 or 30 uses more disk and network for little you will notice, and on some cameras it lowers picture quality in the dark because each frame gets less light. 10 to 12 is enough for a quiet scene. Avoid going below 8: movement becomes jerky and number plates smear.

Keep the frame rate a steady whole number, and change the I-frame interval to match whenever you change it.

## Bit rate

The bit rate is how much data the camera may send each second. Too low and the picture turns blocky when something moves; too high and you fill the disk and the network for nothing.

- **Variable (VBR)** uses less when the scene is still and more when it is busy, up to the limit you set. It is the best choice for recording.
- **Constant (CBR)** sends the same amount always. Use it if a slow link (Wi-Fi, a long-range bridge) needs a predictable load.

Starting points for the limit, at 15 to 20 frames a second:

| Resolution | H.264 | H.265 |
|---|---|---|
| 640×360 (sub) | 0.5 Mbit/s | 0.25 Mbit/s |
| 1280×720 | 2 Mbit/s | 1 Mbit/s |
| 1920×1080 (2 MP) | 4 Mbit/s | 2 Mbit/s |
| 2560×1440 (4 MP) | 6 Mbit/s | 3 Mbit/s |
| 3840×2160 (8 MP, 4K) | 12 Mbit/s | 6 Mbit/s |

Busy scenes (trees in wind, traffic, rain at night) need more; a quiet passage needs less. If the picture breaks into blocks when someone walks past, raise it.

## How much disk will I need?

**1 Mbit/s kept all day is about 10.8 GB.** Multiply by the bit rate, the number of cameras and the days you keep:

> 6 cameras × 1 Mbit/s × 10.8 GB × 14 days ≈ 900 GB

With VBR on a quiet scene the real figure is often half that. Camdwell deletes the oldest video first and always leaves some of the disk free, so a small disk just means fewer days.

The [[Disk calculator]] page has ready-made tables for this.

## H.264 or H.265

H.265 needs about half the bit rate for the same picture. H.264 plays on everything. A sensible mix: H.265 on the main stream if all your viewing devices are recent, H.264 on the second stream. If a tile stays black in a web browser but works in the Mac or iPhone app, switch that stream to H.264.

## Sound

Switch audio on in the camera for each stream you want to hear. Choose **AAC** if it is offered (16 kHz or higher); **G.711** (also shown as PCMU/PCMA or G.711u/G.711a) also works. Other formats (G.726, G.722, MP2, ADPCM) are not played.

For cameras behind a recorder: look-back only has sound if the camera sends sound to the recorder **and** the recorder is set to record it ("Video & Audio" rather than "Video" as the stream type).

## Clock

Set the time zone and a time server (NTP) on every camera and recorder. Camdwell's timeline uses the time video arrived, so its own times are right regardless, but the clock burned into the picture, and a recorder's look-back, are only as right as the device's clock.

## Network

- **Fixed addresses.** Give each camera a reserved address in your router (a DHCP reservation) or a static one. A camera whose address changes shows as offline until it is found again.
- **Cable beats Wi-Fi.** A Wi-Fi camera that drops frames shows as stutter and broken pictures. For Wi-Fi cameras use a lower bit rate and CBR.
- **Viewer limits.** Many cameras serve only two to four viewers in total, counting every app, recorder and server. Let one Camdwell server or recorder watch the camera and view through that.
- **RTSP and ONVIF on.** Both are off by default on many newer cameras. ONVIF often needs its own user.
- **Port 554** is the usual stream port; leave it at that unless you have a reason.

## Keep the cameras private

- Change the default password, and use the camera's own login in Camdwell, not a cloud account.
- Turn off the maker's cloud or "P2P" service (Hik-Connect, EZCloud, Easy4ip and the like) and UPnP if you do not use them. Camdwell needs neither.
- Never forward a camera's ports from your router to the internet. To watch from outside, see [[Away from home]].
- Keep the firmware up to date.
- If your router supports it, put the cameras on their own network with no internet access. Camdwell must be able to reach that network.

## Where to find these settings

| Make | Where |
|---|---|
| Hikvision | Configuration > Video/Audio > Video (pick Main Stream or Sub Stream at the top). H.264+/H.265+ is on the same page. |
| Uniview | Setup > Video & Audio > Video. U-Code is "Smart Encoding" on the same page. |
| Dahua and its relatives | Setting > Camera > Encode. |
| Others | Look for Video, Encode or Stream in the camera's web page. |

Menu names vary with model and firmware.
