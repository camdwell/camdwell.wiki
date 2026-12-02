# Adding cameras

## Let Camdwell find them

Camdwell looks for cameras with ONVIF discovery, UPnP, Bonjour and a sweep of the local network. The device running Camdwell must be on the same network as the cameras.

You type one username and password, and Camdwell tries it on the cameras it found, **at most twice per camera**. Cameras lock an account after a few wrong passwords, so Camdwell never keeps retrying by itself.

Use the login of the camera itself, not of the maker's phone app or cloud account.

## Add one by hand

A camera that is not found can be added by typing its address, or its stream address (it starts with `rtsp://`).

## Before a camera will answer

Many cameras need something switched on in their own settings first:

- the stream ("RTSP") and often "ONVIF" must be enabled;
- some makes need a separate ONVIF user created;
- the camera should send H.264 or H.265 video. "Smart" encoding modes (Hikvision H.264+/H.265+, Uniview U-Code) can make a camera slow to start; try turning them off if a tile takes long to show.

See [[Camera settings]] for frame rate, I-frame interval, bit rate and the rest.

## Walls

Put cameras on named walls (Home, Shop, Yard…) and switch between them. Let Camdwell fit every camera on the screen, or choose how many sit side by side.

## View-only cameras

A camera can be marked **view-only**: it is connected only while you look at it and is not recorded. That suits cameras a recorder (NVR) already keeps, and cameras that allow few viewers. It is a tick box in the web page; in the Mac app it is set in `cameras.json` for now.

## Cameras behind a recorder or relay

A camera shown through a recorder or a relay (such as go2rtc) can be given its own address and login: right-click or long-press its tile, **Turn and Zoom…**. Its controls and saved positions then work in the Mac and iPhone apps.

## Moving the camera list between devices

In the Mac app, **File > Export Camera List** writes a file the iPhone and iPad app can bring in.

Next: [[Watching and recording]]
