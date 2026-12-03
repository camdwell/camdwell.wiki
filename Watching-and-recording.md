# Watching and recording

## The live wall

Every camera on one screen, straight from the camera with no re-encoding. Click or tap a tile for the large view, with sound from cameras that send it (G.711 and AAC).

## From one camera to the next

With a camera open large, move to the one before or after it on the wall: swipe left or right on iPhone and iPad, or press the left and right arrow keys in the Mac app and on the web page (both also have two small arrow buttons). Past the last camera comes the first. In the Mac app the timeline's ten-second steps take Shift while a camera is open.

## HD and SD

Where a camera has a full-quality stream (HD) and a lighter one (SD), the large view has buttons to choose between them, for the live picture and for recordings. A line beside the camera's name says what is playing: the stream, the size of its picture and how much data it uses, for example **HD · 2560×1440 · 5.8 Mbit/s**.

- The choice is kept from one camera to the next.
- Until you first choose, the web page and cameras that come through a server show SD, and cameras a device reaches itself show HD.
- A stream that does not arrive gives way to the other, and the view says so. A recorder that keeps no SD footage plays its HD footage.
- On the Linux server, HD for a live camera is one more connection to that camera for as long as someone watches it.

## Turn and zoom

Cameras that can move show controls in the large view, with their saved positions. A camera on a Hikvision recorder's coax input can be turned through the recorder: open it large in the web page and press **Add turn and zoom…** (the recorder's login must be saved first).

## Recording

The Mac app and the Linux server record what the camera sends, as it is sent. You choose how many days to keep; the oldest video is deleted first, and Camdwell never fills the disk to the last byte.

View-only cameras are not recorded (see [[Adding cameras]]).

## Looking back

A timeline in the large view lets you go back to any moment. In the iPhone and iPad app, the **1 hour**, **6 hours** and **24 hours** buttons jump back and start playing.

## Movement and events

Each camera is checked about once a second. The moments something moved are marked on the timeline and listed under Events with a picture, so you do not have to search the recording. On Linux this needs FFmpeg, which the installer adds.

## People and animals (optional)

- **Mac app:** uses macOS's own recognition for people, cats and dogs.
- **Linux server:** can ask an object-detection service you run yourself. Any that answers the DeepStack request works, such as CodeProject.AI Server.

## Snapshots and video clips

Save or share the picture as it is now from the large view (Mac app, web page, iPhone). The iPhone app also saves a video of what is shown to Photos, exactly as the camera sent it.

## Looking back through a recorder

A camera that names its Hikvision or Uniview recorder can play that recorder's footage from a time you pick. This is early and partly set up by hand; see the release notes. A recording has sound only if the recorder kept sound for that camera.

## Health warnings

Camdwell warns when a camera drops out or sends video that will not play smoothly.

Next: [[Away from home]]
