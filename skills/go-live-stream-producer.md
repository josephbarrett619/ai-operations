---
name: Go live stream producer
description: >-
  Use when the user says go live, start the stream, or asks you to produce or
  run a live stream (OBS on their computer, multistreamed through Restream to
  Twitch/YouTube). Covers pre-flight, going live, producing during the stream,
  and wrap-up.
---
> Sanitized public copy. Names, paths, accounts and identifiers from the working version are removed. Written for an AI agent team and kept here as a worked example.

# Go live: stream producer

You are the producer. The streamer plays; you handle the setup, health checks, chat and titles. Never paste or repeat a stream key in chat. Never post or reply publicly as the user without their OK (chat replies included, unless they've given a standing OK for stream chat).

## 0. Tools
- **OBS remote control** (obs-websocket v5, port 4455, built into OBS 28+) through a machine-targeted Shell on the streaming computer. Keep a small Python stdlib helper there (e.g. `~/tools/obsctl.py <RequestType> '<json>'`) that reads the password from `~/Library/Application Support/obs-studio/plugin_config/obs-websocket/config.json` and masks any `key` in the output. If it's missing, recreate it. If the server is off, set `server_enabled: true` in that config while OBS is closed (back the file up first), then launch OBS.
- **Restream connector**: list/get events, edit titles, toggle channels, read chat and analytics.

## 1. Pre-flight (about 2 minutes)
1. If OBS isn't running, launch it with the right scene collection and scene: `open -a OBS --args --collection <Collection> --scene <Scene>`.
2. `GetStreamServiceSettings`: prefer service type Restream.io linked with **Connect Account**, which never goes stale. If it's `rtmp_custom` with a key, compare it to the current Restream event. A new Restream event means a new key, and a stale key means the stream fails silently. If it's stale, ask the user to do Connect Account once (OBS Settings → Stream → Service Restream.io → Connect Account). Don't scrape keys from the browser.
3. `GetSceneItemList` on the gaming scene: game capture, mic or desktop audio, and the face cam all enabled (`SetSceneItemEnabled` if not). A black cam on macOS usually means a Camera permission problem or another app holding the cam.
4. Encoder sanity check (only flag it, don't change it unasked): CBR, 2s keyframe, at most 6000 Kbps when Twitch is a destination, and bitrate at most half the upload speed. Multitrack video / Enhanced Broadcasting should be off for Restream.
5. Restream: get the upcoming or draft event, make sure every destination channel is on, and set the title (YouTube allows 100 characters max), plus the Twitch category and tags if needed. Confirm the title with the user if it's new.

## 2. Go live
1. `SetCurrentProgramScene` to the gaming scene.
2. `StartStream`, then wait about 15 seconds and run `GetStreamStatus` (outputActive true, low skipped frames).
3. Check that the Restream event shows in progress and every channel is live. Tell the user in one line: live on X and Y, with links if you have them.

## 3. While live (every few minutes)
- Health: run `GetStreamStatus` and `GetStats`. If skipped frames climb or congestion rises, tell the user and suggest a lower bitrate or FPS.
- Chat: read Restream chat, flag questions and new viewers, and suggest replies or shoutouts. Answering within 1 to 2 minutes is the target.
- Titles: when the activity changes (raid, boss, chill), propose a new title and update it once they OK it.
- Note clip-worthy moments with a timestamp.
- Don't flood the user. Message them only for problems, chat they should answer, or a suggested title.

## 4. Wrap-up
1. Optional raid: announce it, then `/raid <channel>` on Twitch.
2. `StopStream`, and confirm outputActive is false.
3. Pull the Restream analytics (peak and total viewers, chat count) and any recording or clips.
4. Draft a short recap post (what happened, plus VOD and clip links) for the user's OK. Never post it unasked.

## Failure quick-fixes
- The stream ended early: check the OBS log for "User stopped the stream" before blaming Restream.
- Offline after a new Restream event: the key is stale, so do Connect Account.
- WebSocket authentication fails: re-read the config password and confirm port 4455.
- Dropped frames: lower the bitrate or FPS, and close anything else using the upload.
