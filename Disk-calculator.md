# Disk calculator

How much disk your cameras need comes down to one number: the **bit rate** each camera sends. Everything else is multiplication.

**Want it worked out for you? Use the [interactive calculator](https://camdwell.com/calculator.html).** It runs in your browser and sends nothing anywhere. The tables below are for doing it by hand.

## The sum

One megabit a second, kept for a whole day, is **10.8 GB**. So:

> **disk (GB) = bit rate (Mbit/s) × 10.8 × cameras × days**

If you record only part of the day, multiply by hours ÷ 24. Then add a tenth: Camdwell deletes its oldest video first and never fills a disk to the last byte, and a formatted disk holds about 7% less than its label says.

**Worked example.** Six cameras at 2 Mbit/s, kept 14 days: 2 × 10.8 × 6 × 14 = 1,814 GB, plus a tenth ≈ 2,000 GB. A 2 TB disk is just too small once formatted; buy 4 TB.

## Step 1: find the bit rate

The surest figure is the one set in the camera (see [[Camera settings]]) for the stream that is recorded. **The Camdwell Linux server's ordinary recording keeps the camera's second (small) stream. Full-quality recording, if you switch it on, keeps the main stream instead; see [[Watching and recording]].**

If you do not know it yet, these are starting points for a busy scene at 15 to 20 frames a second:

| Picture size | H.264 | H.265 |
|---|---|---|
| 640×360 (small stream) | 0.5 Mbit/s | 0.25 Mbit/s |
| 1280×720 | 2 | 1 |
| 1920×1080 (2 MP) | 4 | 2 |
| 2560×1440 (4 MP) | 6 | 3 |
| 2592×1944 (5 MP) | 7 | 3.5 |
| 3840×2160 (8 MP, 4K) | 12 | 6 |

With variable bit rate (VBR), an average scene (garden, driveway) uses about three quarters of that and a quiet one (passage, store room) about half.

## Step 2: disk for one camera

GB needed for **one camera**, recording all day. Multiply by your number of cameras.

| Bit rate | 1 day | 7 days | 14 days | 30 days | 60 days | 90 days |
|---|---|---|---|---|---|---|
| 0.25 Mbit/s | 2.7 | 19 | 38 | 81 | 162 | 243 |
| 0.5 Mbit/s | 5.4 | 38 | 76 | 162 | 324 | 486 |
| 1 Mbit/s | 10.8 | 76 | 151 | 324 | 648 | 972 |
| 2 Mbit/s | 21.6 | 151 | 302 | 648 | 1,296 | 1,944 |
| 3 Mbit/s | 32.4 | 227 | 454 | 972 | 1,944 | 2,916 |
| 4 Mbit/s | 43.2 | 302 | 605 | 1,296 | 2,592 | 3,888 |
| 6 Mbit/s | 64.8 | 454 | 907 | 1,944 | 3,888 | 5,832 |
| 8 Mbit/s | 86.4 | 605 | 1,210 | 2,592 | 5,184 | 7,776 |
| 12 Mbit/s | 129.6 | 907 | 1,814 | 3,888 | 7,776 | 11,664 |

## Or: how long will my disk last?

Add up the bit rates of all your cameras, then read across. Days of recording, leaving a tenth of the disk free:

| All cameras together | 1 TB | 2 TB | 4 TB | 8 TB | 12 TB | 16 TB |
|---|---|---|---|---|---|---|
| 2 Mbit/s | 41 | 83 | 166 | 333 | 500 | 666 |
| 4 Mbit/s | 20 | 41 | 83 | 166 | 250 | 333 |
| 8 Mbit/s | 10 | 20 | 41 | 83 | 125 | 166 |
| 12 Mbit/s | 6.9 | 13 | 27 | 55 | 83 | 111 |
| 16 Mbit/s | 5.2 | 10 | 20 | 41 | 62 | 83 |
| 24 Mbit/s | 3.5 | 6.9 | 13 | 27 | 41 | 55 |
| 32 Mbit/s | 2.6 | 5.2 | 10 | 20 | 31 | 41 |
| 48 Mbit/s | 1.7 | 3.5 | 6.9 | 13 | 20 | 27 |
| 64 Mbit/s | 1.3 | 2.6 | 5.2 | 10 | 15 | 20 |

The sum behind it: **days = disk (TB) × 1,000 × 0.9 ÷ (total Mbit/s × 10.8)**.

## Getting more days from the same disk

- Use H.265 on the recorded stream: about half the space for the same picture.
- Use variable bit rate, so quiet hours cost little.
- Lower the frame rate to 12 to 15. Halving the frame rate saves roughly a third, not a half.
- Do not raise the I-frame interval far to save space: it slows start-up and coarsens the timeline. See [[Camera settings]].
- Mark cameras a recorder already keeps as view-only, so they are not recorded twice.

## Choosing the disk

- Buy a drive made for recording all day (sold as "surveillance" or "NAS" drives). Desktop drives and SMR drives cope badly with constant writing.
- An SD card or a cheap USB stick wears out quickly under constant recording.
- One disk is one point of failure. If the recordings matter, use two disks as a mirror, or copy the important moments elsewhere.
- Sound adds about 0.06 Mbit/s or less per camera, small enough to ignore.

The figures here are estimates. After Camdwell has recorded for a day, the size of that day's folder is the real answer.
