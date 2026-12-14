# Installing

Downloads are on the [releases page](https://github.com/camdwell/camdwell/releases).

## Mac

1. Download the disk image (`.dmg`) from the releases page.
2. Open it and drag Camdwell to Applications.
3. The first time it runs, macOS asks to let it find devices on your local network. Choose **Allow**; without it Camdwell cannot see your cameras.

The file is named `Camdwell-<version>.dmg`.

Needs macOS 14 or later on Apple silicon.

Version 0.5.17 adds monitor mode, a floating camera, a widget and saving a clip while looking back. They are described in [[Watching and recording]].

## Linux

For Debian 13 or Ubuntu 24.04 on 64-bit Intel/AMD. Download `camdwell-<version>-linux-x86_64.tar.gz`. It is on the [latest release](https://github.com/camdwell/camdwell/releases/latest). The Linux server has its own version number, which the file name carries, so it can differ from the release's number. Then:

```sh
tar xzf camdwell-*-linux-x86_64.tar.gz
cd camdwell-*-linux-x86_64
sudo sh install.sh
```

The installer also installs FFmpeg, which Camdwell uses to notice movement. Everything else works without it.

To upgrade, unpack the newer download and run its `install.sh` the same way. It keeps your settings and restarts Camdwell. (A Proxmox container updates differently: see below.)

Open `http://<that machine>:8719` in a browser and choose a password.

Camdwell runs as its own service account (`camdwell`), keeps its files in `/var/lib/camdwell`, and starts at boot. Useful commands:

```sh
systemctl status camdwell        # is it running?
journalctl -u camdwell -e        # what it last said
sudo systemctl restart camdwell
```

### Recording to another disk

The service may only write to its own folder until you allow more. Mount the disk, then:

```sh
sudo systemctl edit camdwell
```

and add:

```ini
[Service]
ReadWritePaths=-/mnt/your-disk
```

The `-` lets the service start even when the disk is not connected. Restart the service and choose the folder under Settings in the web page. A disk that is mounted only after Camdwell has started needs the service restarted.

### Going back to an older version

An older server reads `settings.json` but drops what it does not know the next time it saves: the full-quality folder and cameras, the rules and their secret addresses, and the snapshot limits. Keep a copy of `settings.json` before you go back. Full-quality recordings are ordinary MP4 files and stay where they are.

## Docker and Synology Container Manager

The Linux server is also an image, `ghcr.io/camdwell/camdwell`, for Docker, Podman or Synology Container Manager on 64-bit Intel/AMD. `latest` is the newest release; a tag such as `0.5.5` pins a server version. Use the host's network, so that Camdwell can find your cameras (discovery uses multicast, which a container's own network does not pass on):

```sh
docker run -d --name camdwell --restart unless-stopped --network host \
  -e TZ=Europe/London -v ./camdwell:/var/lib/camdwell ghcr.io/camdwell/camdwell:latest
```

or use the [compose file](https://github.com/camdwell/camdwell/blob/main/packaging/docker/compose.yaml). On a Synology NAS: Container Manager, Project, Create, paste the compose file and change the folders to ones on your volume (for example `/volume1/docker/camdwell`). Then open `http://<that machine>:8719` and choose a password.

Set `TZ` to your time zone so that rule schedules and times are right. Settings, the smaller recording and events live in the folder mounted at `/var/lib/camdwell`. For full-quality recording, mount another folder or share (for example at `/recordings`) and choose it under Settings.

To update, pull the newer image and recreate the container, for example `docker compose pull && docker compose up -d` in the compose file's folder. Settings and recordings stay in the mounted folders, and a newer server takes them over as they are.

The image runs Camdwell as its own user (number 8719), not as root, and includes FFmpeg. Recording many cameras, and recognition in particular, is real work: on a small NAS start with a few cameras and watch its load. Models with an ARM processor cannot run the image yet.

## Proxmox

Run this in the Proxmox VE host's shell:

```sh
bash -c "$(curl -fsSL https://raw.githubusercontent.com/camdwell/camdwell/main/proxmox/ct/camdwell.sh)"
```

It creates a small Debian 13 container (2 cores, 2 GB memory, 8 GB disk) with Camdwell running in it, and prints the address to open. To update an existing container, type `update` inside it.

The script uses the Proxmox VE community-scripts build engine but lives in the Camdwell repository; Camdwell is not listed on the community-scripts site. As with any script you run as root, [read it first](https://github.com/camdwell/camdwell/blob/main/proxmox/ct/camdwell.sh).

## iPhone and iPad

The app is on the [App Store](https://apps.apple.com/app/id6840964698).

New versions come to a public beta first, through Apple's TestFlight. The beta also works where the App Store does not list Camdwell yet. To join it:

1. Install Apple's [TestFlight](https://apps.apple.com/app/testflight/id899247664) app from the App Store.
2. On the iPhone or iPad, open **[testflight.apple.com/join/R3EPhBHa](https://testflight.apple.com/join/R3EPhBHa)**, or point its camera at this code:

   [[https://raw.githubusercontent.com/camdwell/camdwell/main/docs/testflight-qr.png|width=160px|alt=QR code for the Camdwell TestFlight beta]]

3. Tap **Accept**, then **Install**.

Needs iOS or iPadOS 17 or later. It is free for up to four cameras; Camdwell Plus is a single purchase that shows as many as you have. The first time it runs, allow it to find devices on your local network.

Version 1.0.20 adds monitor mode, picture in picture, widgets and saving a clip while looking back; it was available in the public beta before its App Store release. They are described in [[Watching and recording]].

Next: [[Adding cameras]]
