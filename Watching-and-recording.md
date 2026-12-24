# Watching and recording

## The live wall

Every camera on one screen, straight from the camera with no re-encoding. Click or tap a tile for the large view, with sound from cameras that send it (G.711 and AAC).

## Monitor mode

For a screen left showing your cameras: a spare iPad on a charger, a Mac behind a screen on the wall, or a browser on a tablet.

**iPhone and iPad** (from version 1.0.20): **Settings**, **Monitor mode**, **Monitor Mode**.

- After a few seconds without a touch, the wall's buttons go away. Touch the screen to bring them back. With VoiceOver or Switch Control on, the buttons stay where they are.
- The screen stays on while Camdwell is in front.
- **Show the Next Wall** lets your walls take turns by themselves. It needs two or more walls, and a wall stays for at least 30 seconds after the screen is touched.
- **Dim at Night** turns the screen down between **Dim From** and **Dim Until**, to the **Brightness at Night** you choose. The screen is turned down, never up. A touch brings your own brightness back for a minute, and in the morning it returns by itself.
- To keep the device on Camdwell alone, switch on Guided Access in the Settings app, under Accessibility.

**Mac** (from version 0.5.17): **Settings**, **Monitor**, **Monitor mode**.

- 10 seconds after the pointer last moved, the toolbar and the timeline hide and the wall fills the window. Move the pointer over the window to bring them back.
- The display stays on while the wall is in front and not covered by another window.
- **Show the next wall** lets your walls take turns by themselves. It needs two or more walls, and a wall stays for at least 30 seconds after you touch the Mac.
- **Dim at night** darkens the picture between **Dim from** and **Dim until**, to the **Brightness at night** you choose. The display's own brightness is left alone. Moving the pointer brings the full picture back for a minute.
- Nothing hides or turns while a camera is open large or a setup window is showing.

**Web page** (from server 0.5.6): the **Monitor** button at the top. Each browser keeps its own choices, so every screen can be set up differently, and an account that can only watch may use it too.

- Ten seconds after the last touch the top of the page goes away and the wall fills the screen. A touch brings it back; that touch does not open a camera.
- **Show the next wall**, **Dim at night**, **Dim from**, **Dim until** and **Brightness at night** work as in the apps.
- **Fill the Screen** takes away the browser's own bars.
- The browser keeps the screen on only when the page is opened through an https address or on the server's own machine. Otherwise set the tablet itself never to sleep.

## A floating camera

**iPhone and iPad** (picture in picture, from version 1.0.20): a camera's large view has a button at the top right that floats the camera in a small window over your other apps. Touch the window's own button to bring the camera back to Camdwell, or close the window to stop it.

- **Settings**, **Picture in Picture**, **Float the Camera When Leaving** floats the camera by itself when you leave Camdwell from a large view.
- A floating camera stays connected and keeps using data until its window is closed.
- With Lock Camdwell on, a camera does not float by itself. One you float with the button stays on screen while Camdwell is locked.

**Mac** (from version 0.5.17): with a camera shown large, click **Float** or press F; or right-click a tile and choose **Float in a Small Window**. The camera plays in a small window that stays above your other apps and comes along to every desktop. Drag its corner to resize it; close it, or choose **Stop Floating**, to end it. It is a second connection to the camera, so a camera that allows only a few viewers may refuse it.

**Web page** (from server 0.5.6): a camera shown large has a **Float** button that puts it in the browser's own floating window. The button shows only in browsers that have such a window; it was tried in Chrome. The floating window closes when you close the large view.

## Widgets

**iPhone and iPad** (from version 1.0.20): touch and hold the Home Screen or the Lock Screen, add a Camdwell widget, then touch and hold the widget and choose **Edit Widget** to pick the camera.

- **Camera Picture** (Home Screen) shows a camera's latest picture, its name and the time the picture was taken. Touch it to open the camera.
- **Open Camera** (Lock Screen) opens a camera in Camdwell. It shows no picture.
- A widget is not live. It shows the picture from when Camdwell last showed that camera, and says how old it is. Open Camdwell to bring it up to date.
- The picture is kept on the device for the widget only, left out of device backups, and removed when the widget or the camera is removed. None is kept while Lock Camdwell is on.

**Mac** (from version 0.5.17): right-click the desktop and choose **Edit Widgets**, find Camdwell and drag **Camera Picture** to the desktop or to Notification Centre, in any of three sizes. Then right-click the widget, choose **Edit "Camdwell"** and pick the camera.

- It shows the camera's latest picture, its name and the time the picture was taken. Click it to open that camera in Camdwell.
- The picture is brought up to date every five minutes while Camdwell is open. A camera marked view-only is refreshed only while its wall is showing.
- The picture is kept on the Mac for the widget only, left out of backups, and removed when the widget or the camera is removed.

## From one camera to the next

With a camera open large, move to the one before or after it on the wall: swipe left or right on iPhone and iPad, or press the left and right arrow keys in the Mac app and on the web page (both also have two small arrow buttons). Past the last camera comes the first. In the Mac app the timeline's ten-second steps take Shift while a camera is open.

## HD and SD

Where a camera has a full-quality stream (HD) and a lighter one (SD), the large view has buttons to choose between them, for the live picture and for recordings. A line beside the camera's name says what is playing: the stream, the size of its picture and how much data it uses, for example **HD · 2560×1440 · 5.8 Mbit/s**.

- The choice is kept from one camera to the next.
- Until you first choose, the web page and cameras that come through a server show SD, and cameras a device reaches itself show HD.
- A stream that does not arrive gives way to the other, and the view says so. A recorder that keeps no SD footage plays its HD footage.
- On the Linux server, HD for a live camera is one more connection to that camera for as long as someone watches it.
- Recorders often send a 16:9 camera as a half-width picture (960×1080 or 1280×1440), and analogue cameras as 960×480, 960×576 or 704/720 wide. Camdwell shows these at their true shape on the web page (server 0.5.4 and later), in the Mac app (0.5.15 and later) and in the iPhone app (1.0.18 and later); the line beside the name still gives the size the camera sends.

## Sound enhancer

Camera microphones are small, far from whoever is speaking, and they hiss. With a camera open large and its sound on, **Enhance** cleans the sound up.

- Mac app: the Enhance button, or the E key. The sliders button beside it opens the amounts.
- iPhone and iPad: the waveform button beside the speaker.
- Web page: the Enhance button in the large view, and the sliders button beside it.

There are five amounts. Adjust them by ear while the camera plays:

| Amount | What it does |
|---|---|
| Noise Reduction | Turns down hiss, hum, fans and steady traffic. Too much muffles voices: start low. |
| Room Echo | Turns down the ring of the room that makes a voice sound hollow. |
| Voice Clarity | Brings out the words and takes out boxiness. |
| Loudness | Brings quiet sound up, and holds loud sound back. |
| Rumble Cut | Removes wind and low rumble. |

One usual setting serves every camera. Move a slider while a camera is open and that camera gets amounts of its own. **Use the Usual** gives the camera back the usual amounts. **Make These the Usual** gives its amounts to every camera without its own.

The Enhance switch is each camera's own too: switching it on for one camera leaves the others as they were.

The settings are kept on the device, or in the browser, where you made them. In the apps the sound is cleaned on your device. For the web page the server cleans it before sending. The web page can enhance cameras that send G.711 sound, which is most of them. A camera that sends AAC sound plays in the page as the camera sent it.

The enhancer starts switched off. It works on live and recorded sound.

## Turn and zoom

Cameras that can move show controls in the large view, with their saved positions. A camera on a Hikvision recorder's coax input can be turned through the recorder: open it large in the web page and press **Add Turn and Zoom…** (the recorder's login must be saved first).

## Recording

The Mac app and the Linux server record what the camera sends, as it is sent. You choose how many days to keep; the oldest video is deleted first, and Camdwell never fills the disk to the last byte.

View-only cameras are not recorded (see [[Adding cameras]]).

### Full-quality recording (Linux server)

The ordinary recording keeps the smaller stream that the wall shows. Full-quality recording keeps each camera you choose in its best picture instead, with its sound, as ordinary MP4 files that any video player opens. Nothing is re-encoded.

- It is off until you choose a folder, and no camera is recorded until you tick it. The folder can be a network share.
- It makes a second connection to each camera you choose, and main streams are much larger than the smaller ones. Choose a few cameras first, and use the [[Disk calculator]].
- In the web page: **Settings**, **Full-quality recording**. Type the folder's full path, choose **Use This Folder**, choose how many days to keep, then tick the cameras. Each camera can have days of its own.
- The service must be allowed to write in the folder; see "Recording to another disk" in [[Installing]].
- Each camera gets a folder for each day, with one file for every ten minutes.
- Camdwell never takes the disk down to its last bytes. It keeps 5 GB free, or a twentieth of the disk if that is more (on a small disk, a quarter), and deletes the oldest video first when the disk runs low.
- If a folder that was used before is not connected, Camdwell writes nothing and says so in Settings. It carries on by itself when the folder comes back.
- A view-only camera that you tick here is still recorded in full quality.
- The Mac app does not have full-quality recording.

## Looking back

A timeline in the large view lets you go back to any moment. On the web page, a thin band under the timeline shows where footage exists, and the timeline reaches back to the oldest full-quality footage, even when the smaller recording is off.

Full-quality footage plays when you ask for it and when the smaller recording does not hold the moment.

### On iPhone and iPad

Open a camera large. When a recorder or your Camdwell server keeps its footage, the buttons under the picture look back.

- **1 hour**, **6 hours** and **24 hours** jump back and start playing.
- From version 1.0.21, the switch above the timeline sets how much time it shows: **Overview**, **5 min** or **1 min**. Changing it does not move the playback. Version 1.0.26 adds **10 min**, and draws the closer views larger with the times written under them.
- The skip buttons move back or forward by an amount that suits the view: one minute and ten minutes in Overview, 10 seconds and one minute in 10 min and 5 min, and 10 seconds in 1 min.
- **Pick an Exact Time** opens a date and a time.
- From version 1.0.21, when the direct connection to a recorder fails and a Camdwell server you have paired also keeps that camera, playback carries on through the server. See [[Away from home]] for pairing.

From version 1.0.23:

- A recording kept by a Camdwell server can play slower or faster, from a quarter of the speed up to four times. Choose the speed from the menu beside the pause button. Sound plays at normal speed only.
- With such a recording, the two step buttons move back or forward one picture at a time. Hold a button to keep stepping.
- Footage that a recorder plays does not have the speeds or single pictures.
- **Recent Events**, in the wall menu at the top of the screen, lists the movement your Camdwell server recorded in the last three days, each with a picture. Filter by camera, and tap an event to look back at that moment.
- Cameras stop playing when the device locks, including a camera in picture in picture.

### In the Mac app

Open a camera large. When a recorder or your Camdwell server keeps its footage, a strip under the picture looks back. Click or drag it to a moment; it is brighter where there is a recording.

- **1 Hour**, **6 Hours** and **24 Hours** show that much time on the strip and play from near its start. **Go to…** opens a date and a time. **Live** goes back to the live picture.

From version 0.5.19, while a recording plays:

- **Overview**, **5 min** and **1 min** set how much time the strip shows. Changing it does not move the picture. Version 0.5.25 adds **10 min**, and draws the closer views larger with the times written underneath.
- The skip buttons suit the view: one minute and ten minutes in Overview, 10 seconds and one minute in 10 min and 5 min, and 10 seconds in 1 min.
- The pause button, or the space bar, holds the recording at the picture on screen. Press it again to play on.
- A recording kept by a Camdwell server can play slower or faster, from a quarter of the speed up to four times. Sound plays at normal speed only.
- With such a recording, the two step buttons, or the `,` and `.` keys, move back or forward one picture at a time. Hold a button to keep stepping.
- Footage that a recorder plays has pause and the timeline views, but not the speeds or single pictures.
- When the direct connection to a recorder fails and a Camdwell server you have paired also keeps that camera, playback carries on through the server. The server's address must begin with https. Pair it in **Settings**, **Camdwell Server**.
- A recording is paused when the screen locks or the Mac goes to sleep. Live pictures and recording carry on.

### Save clip

On the web page, while you look back, **Save clip** gives you up to an hour of full-quality footage as one MP4 file, with the pictures and sound as they were recorded. Choose a camera and a length of 1, 5 or 15 minutes, counted from the time shown. The button appears only when some camera has full-quality footage, and it is hidden on narrow screens.

On iPhone and iPad, from version 1.0.20: while you look back, touch **Start Here** at the moment the clip should begin and **End Here** where it should stop, then **Save Clip**. The clip goes to Photos, and **Share the Clip** sends it elsewhere. A Camdwell server hands over its full-quality recording in moments, up to an hour. Footage from a recorder is saved as it plays, up to ten minutes; leave the camera open until it is done.

In the Mac app, from version 0.5.17: while you look back at a camera that a Camdwell server records in full quality, click **Start Here** at the moment the clip should begin and **End Here** where it should stop, then **Save Clip…** and choose where the MP4 file goes. A clip can be up to an hour long. Footage that a recorder keeps cannot be saved from the Mac app yet.

On iPhone and iPad from version 1.0.26, and in the Mac app from version 0.5.25, there is a quicker way:

1. Look back to the moment the clip should start.
2. Choose a length: **30 s**, **1 min**, **2 min**, **5 min** or **10 min**. The clip starts at the moment on screen.
3. If an end is not quite right, drag its yellow handle under the timeline. The picture goes to that moment when you let go.
4. Choose **Save Clip**.

While a clip is marked, the closer views of the timeline stand still, so the handles stay where you put them. The clip's start and end times are buttons that take you to that moment. **Clear** takes the marks away.

## Movement and events

Each camera is checked about once a second. The moments something moved are marked on the timeline and listed under Events with a picture, so you do not have to search the recording. On Linux this needs FFmpeg, which the installer adds.

In the Mac app, from version 0.5.19, the **Events** window also lists what a paired Camdwell server kept in the last three days, with its pictures, beside the movement the Mac noticed itself. Click an event to watch it.

## People, vehicles, cats and dogs

- **Mac app:** uses macOS's own recognition for people, cats and dogs.
- **Linux server:** can recognise people, vehicles, cats and dogs by itself. See below.
- **Linux server, other ways:** it can ask an object-detection service you run yourself (any that answers the DeepStack request works, such as CodeProject.AI Server), or take detections from another program (see "Rules and detections from outside").

### Built-in recognition (Linux server)

Switch it on in **Settings**, under **Movement and objects**, for all cameras or for chosen ones.

- It looks only where the picture moved, and needs three looks to agree before it says anything.
- Things that stand still, such as a parked car, are remembered and not announced again until they move.
- What it finds is marked on the timeline as Camdwell's own, apart from detections that come from outside.
- It runs on the processor, with no graphics card, and never uses more than half of one core.
- The first time, Camdwell downloads the recognition library (ONNX Runtime) and the model, and checks them. Settings shows which model is in use.
- It is weakest at night.

The usual model is YOLOX-Tiny. YOLOX-S is larger. It finds more small and parked vehicles, and takes about twice the time for each look. To choose it:

```sh
sudo systemctl edit camdwell
```

Add:

```ini
[Service]
Environment=CAMDWELL_DETECT_MODEL=yolox-s
```

Then restart the service:

```sh
sudo systemctl restart camdwell
```

Recognition makes mistakes. Please [report what it gets wrong](https://github.com/camdwell/camdwell/issues).

## Rules and detections from outside (Linux server)

Another program that spots people, vehicles or animals can mark them on a camera's timeline, with a picture.

- A rule is one camera and one label, such as `person`. Add rules in **Settings**, **Detections from outside**.
- Each rule has its own secret address. Give it to the program that does the spotting. It uses the same form as Surveillance Station's webhook.
- A rule can keep a picture, follow a weekly schedule, and tell another address (Home Assistant, n8n) about each event. Schedules can be set only through the web address for now.
- Treat the address like a password. It needs no sign-in, so the address is the only key. If one leaks, choose **New Address**. If Camdwell can be reached from the internet, allow that address only from the machine that runs the detector.
- No rules exist until you add them.

The details are in [RECORDING-AND-RULES.md](https://github.com/camdwell/camdwell/blob/main/RECORDING-AND-RULES.md).

## Snapshots and video clips

Save or share the picture as it is now from the large view (Mac app, web page, iPhone). The iPhone app also saves a video of what is shown to Photos, exactly as the camera sent it. To save a stretch of recorded footage instead, see [Save clip](#save-clip).

### Snapshot library (Linux server)

A copy of each picture that a rule makes is kept for 30 days and up to 2 GB, unless you change that under **Settings**, **Snapshots**. The newest are listed there, and **Show More** lists older ones. Movement events are not copied into it.

### The picture as it is now

`/still/<camera>.jpg` gives the latest picture of a camera. When you are signed in, it just works. For another system, such as Home Assistant, make a key in **Settings** and add it to the address.

## Looking back through a recorder

A camera that names its Hikvision or Uniview recorder can play that recorder's footage from a time you pick. This is early and partly set up by hand; see the release notes. A recording has sound only if the recorder kept sound for that camera.

## Health warnings

Camdwell warns when a camera drops out or sends video that will not play smoothly.

Next: [[Away from home]]
