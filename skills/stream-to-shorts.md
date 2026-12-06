---
name: Stream to shorts
description: >-
  Use when the user wants short-form clips (YouTube Shorts, TikTok, Reels, X)
  cut from a finished livestream or long video, especially one recorded through
  Restream, to help the algorithm.
---
> Sanitized public copy. Names, paths, accounts and identifiers from the working version are removed. Written for an AI agent team and kept here as a worked example.

# Stream to shorts

Turns a finished stream into a ranked set of ready-to-post vertical shorts with captions and post text. Read and clip only: never post, publish, schedule, or create events, and spend no money unless the user says so.

## Steps
1. **Find the source.** With the Restream connector, run `list_user_events` (status `finished`, newest first) and match the user's description by title and time. If it's ambiguous or the video lives elsewhere, ask for the file or link. `create_user_clips_project` also accepts a `PublicUrl` or `VideoStorageFile`.
2. **Clip.** Check `list_user_clips_projects` for an existing project first. Otherwise call `create_user_clips_project` with sourceType `Event` (one per event), then poll `get_user_clips_project_details` about once a minute, for up to about 20 minutes. Restream returns titles, time ranges and a virality score.
3. **Read transcripts.** Call `list_event_transcriptions` (this starts transcription), then `get_event_transcript`. Scan the WHOLE stream for slurs, profanity and risky lines, including stretches that weren't clipped.
4. **Rank.** Pick 3 to 6 clips. Look for a hook in the first 2 seconds, one idea per clip, 15 to 60 seconds, and a funny, surprising or emotional payoff. Give each a flag (CLEAN, MILD, or do-not-post).
5. **Download.** Get a temporary link for each pick with `create_user_clip_download`, then curl it into a workspace folder.
6. **Review like an editor.** Fact-check claims against what you know, and verify against public records (for example, the FEC API at api.open.fec.gov) before calling something wrong. Push back on lines that read badly out of context.
7. **Make the verticals.** Render one 1080x1920 H.264/AAC 30fps file under 60s and under 100MB per clip, which works for Shorts, TikTok, Reels and X.
   - Grab frames to choose a layout. If the webcam sits over the game or browser, stack the face cam on top and the content below. If the shot is a full-frame talking head, use a face-centered crop and leave headroom.
   - Burn in big word or short-phrase captions from a faster-whisper (base) local transcription, and fix proper nouns by hand.
   - Mute or bleep cuss words in the audio and asterisk them in the captions.
   - Show a hook title for the first ~2s.
   - QA with ffprobe, frame grabs and a contact sheet.
8. **Post text.** Write a POSTS.md with paste-ready copy for each platform: X under 280 chars, a YouTube title under 100 chars plus description, and TikTok. Follow the user's labeling and hashtag rules.
9. **Hand off.** Copy the files to the user's computer (CopyFromBox, one file at a time, each under 100MB), or attach them in chat. The user posts them unless they've explicitly asked otherwise.
