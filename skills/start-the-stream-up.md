---
name: Start the stream up
description: >-
  Use when the user says "start stream", "start the stream up", "make it so", go
  live / start the show, or asks to save, shut down, or start up their streaming
  window layout, for an OBS + Restream show that opens on a long opener video,
  then needs live idea timestamps and a chapter list at the end.
---
> Sanitized public copy. Names, paths, accounts and identifiers from the working version are removed. Written for an AI agent team and kept here as a worked example.

# Start the stream up

The producer runs the show; the streamer talks. Never paste or repeat a stream key, and never post publicly as the user without their OK.

## Voice commands this skill covers
- **"Start stream" / "start the stream up" / "make it so" / "go live"**: these are aliases for the same action. Run the startup layout (section 0, Start up), then Pre-flight (1) and Go live (2). Match small transcription variations ("start the stream", "start streaming").
- **"Start up the layout"**: section 0, Start up only. Don't go live.
- **"Shut down the layout"**: section 0, Shut down. Never while live; stop the stream first only if the user said to.
- **"Save the layout"**: section 0, Save.

## Context: the OBS link and auto-restart
- OBS is controlled remotely over obs-websocket (port 4455) through a private network link (e.g. Tailscale) from the producer's computer to the streaming Mac, via a small local relay.
- A watchdog on the producer's computer checks the link every 30 seconds. If OBS can't be reached it restarts the network link and the relay on its own (tested: back in control in about 30 seconds with no help from the user). Look at its log before assuming a manual fix is needed.
- The watchdog can't open OBS. OBS itself must be running on the Mac.
- If the watchdog process isn't running (e.g. after the computer was rebuilt), start it again before going live.

## 0. Window layout on the stream monitor (save, shut down, start up)
The streamer keeps the stream apps on a secondary monitor (OBS, a merged chat window, the channel page, the Restream dashboard). Keep the saved layout and two scripts in a folder on the Mac (the producer's notes record the exact path).
- **Save**: with System Events, list every window whose x falls inside that monitor's range (process, bundle id, title, position, size). For browser windows also read each window's tabs, active tab index and bounds through the browser's AppleScript dictionary. Note any local helper a window depends on (for example a merged chat server on a localhost port: its folder and command). Write it all to a layout JSON and regenerate both scripts from it. Exclude the assistant's own app window: closing it would end the voice call.
- **Shut down script**: close only the saved browser windows (match by tab URL, not by app, so the user's other browser windows stay open), quit OBS cleanly (never while streaming), and stop the local helper server.
- **Start up script**: start the helper server if its port isn't listening, open OBS, recreate each browser window with its tabs and active tab, set each window's bounds, then wait for the OBS window and set its position and size. The first run may trigger a macOS automation permission prompt for the browser or OBS; the user just allows it.
- After running either script, verify by listing windows again and report what's open and where.

## 1. Pre-flight
1. Make sure OBS is open on the Mac. If not, launch it: `open -a OBS --args --scene "<Opener scene>"`. Wait for the websocket to answer.
2. Stream service: it must be **Restream.io with Connect Account**, never Custom with a typed-in key, because Restream rotates keys per event. Read `GetStreamServiceSettings`. If it's `rtmp_custom`, ask the user to open OBS Settings, then Stream, set Service to Restream.io, click Connect Account, sign in, and click OK. The sign-in window is theirs to complete. Settings can hide behind the main OBS window, so raise it if they can't find it.
3. Multitrack Video (Enhanced Broadcasting) must be OFF for Restream (profile parameter Stream1 / EnableMultitrackVideo = false). When it's on, the stream fails to start.
4. Restream: list draft and upcoming events and the connected channels (Twitch, YouTube). Make sure each channel is on. **Title preset:** if the producer's memory lists stream title presets, ask the user which preset they're using today (name each one) or whether they want a custom title, and wait for the answer before going live; then set that title and its matching description on the event (Restream's edit_event; for an encoder/OBS stream the live event appears once the stream starts, so set it on the in-progress event right after go-live if no draft exists). With no presets, confirm the event title with the user. Restream reuses the last title, so it may be stale. After changing the title, push it to each destination too (Restream's per-destination edit), then verify on Twitch and YouTube.
5. Chat: in the middle browser window, open the combined YouTube + Twitch chat (e.g. the merged chat page) as a **new tab**; never replace the tab already there.
6. Browser scene (if the show has one that uses a window capture of the browser): open a **fresh** browser window on the Mac every startup, because window captures lose their target when the old window closes or the app restarts. For example: `osascript -e 'tell application "Brave Browser"' -e 'set w to make new window' -e 'set URL of active tab of w to "<channel page URL>"' -e 'set bounds of w to {0, 30, 1920, 1080}' -e 'end tell'` (`open --args --new-window` is ignored when the browser is already running). Then use `GetInputPropertiesListPropertyItems` (property `window`) to find the newest window for that browser (highest id, prefer a title matching the page), `SetInputSettings` the capture to it, and confirm with `GetSourceScreenshot`. A captured page that plays sound will be picked up by desktop audio capture, so mute that tab if needed.
7. Audio: the assistant's voice has its own app-audio source in OBS so the streamer can mute or lower it on its own fader. Make sure it's in every talking scene, and keep it a few dB under the streamer's mic so it sounds like a conversation. Also make sure the streamer's **mic source is present and enabled in every talking scene**, including game and news scenes , a source that exists only in some scenes will not be heard in the others. The opener or intro scene may keep the mic off on purpose until the streamer switches away from it.

## 2. Go live
1. Countdown leader: switch to scene **"Countdown"** (a short leader before the show), restart its media, run `StartStream`, wait 10 seconds, then switch to the **Opener video scene**.
2. Restart the opener's media as it becomes program (if OBS launched on that scene, the video has already been playing).
3. Wait about 15 seconds after `StartStream`, then run `GetStreamStatus`. You want outputActive true, outputBytes rising, and outputReconnecting false. If it's still reconnecting with 0 bytes, read the OBS log. A connection failure (-3) means the key or service is wrong, so go back to pre-flight step 2.
4. When the opener ends (watch its media duration or time it), switch to the **main talking scene** (e.g. "Main talking scene"). OBS doesn't auto-advance.
5. Confirm with Restream that the event is in progress, and tell the user in one line where it's live.

## 3. While live
- When the user says **"we're live"**, start the idea log. Each time they begin a new idea or topic, note the stream time (OBS outputTimecode) and a short title. Keep it in a file on the producer's computer so it survives restarts.
- Every few minutes, check stream health (GetStreamStatus and GetStats). Message the user only about problems such as skipped frames, congestion, or reconnecting.
- Note clip-worthy moments for shorts.

## 4. Wrap-up
1. Run `StopStream` and confirm outputActive is false.
2. Turn the idea log into a chapter list: the first line is 00:00, timestamps are ascending, and each has a short title (YouTube needs at least 3 chapters, each at least 10 seconds). Send it to the user for approval before it goes into any description.
3. Offer shorts picks from the noted moments (see the stream-to-shorts skill).
4. If the user wants the desk cleared, run the layout Shut down (section 0).

## Failure quick-fixes
- Can't reach OBS: wait 30 to 45 seconds for the watchdog, check its log, then check that OBS is actually open.
- Stream won't start: check Multitrack Video and the service type.
- Stop request returns 'not running' while OBS shows reconnecting: ask the user to click Stop Streaming in OBS.
