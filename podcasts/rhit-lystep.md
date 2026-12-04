# Podcast proposals: rhit-lystep

Two podcasts our team could use for Lab 1 (Search Podcast Transcripts).
Episode counts and audio hours come from each show's public RSS feed, checked on 2026-12-04.

## 1. Distractible

- **Link:** [Apple Podcasts](https://podcasts.apple.com/us/podcast/distractible/id1567659047) · RSS feed: <https://feeds.megaphone.fm/QCD8163454930>
- **Hosts:** Mark Fischbach (Markiplier), Bob Muyskens and Wade Barnes
- **Why it's interesting to search:** It's a comedy show where each host brings a topic and they score points. The talk goes off on long tangents, so it's hard to remember *which* episode a bit came from. Questions like "Which episode did they argue about dice?" or "What were all of Wade's topics?" are what a transcript search is good for. Three recurring voices also make it a good test of transcription quality.
- **Transcript source:** **Audio only.** Every episode in the RSS feed has a downloadable MP3, but the feed has no transcript or caption files (no `podcast:transcript` tags). Spotify shows transcripts in its app, but listeners can't download them and there is no public API for them. We would transcribe the MP3s with Whisper.
- **Episodes:** **466** in the feed (May 2021 to Dec 2026), averaging about 60 minutes each, for **about 465 hours** of audio.
- **Whisper cost:** At the ~17× realtime from the lab notes, all of it would take **about 27 hours** of transcription. That's doable overnight over a couple of nights, or we could start with the most recent 100 to 200 episodes.

## 2. The Joe Rogan Experience

- **Link:** [Apple Podcasts](https://podcasts.apple.com/us/podcast/the-joe-rogan-experience/id360084272) · RSS feed: <https://feeds.megaphone.fm/GLT1412515089>
- **Host:** Joe Rogan
- **Why it's interesting to search:** It has long-form interviews with a huge range of guests: scientists, comedians, athletes, politicians. That makes it a good fit for questions like "What did guests say about sleep?" or "Which episodes discuss AI?". The episodes are long and wander between topics, so we'd need to chunk transcripts well to get good retrieval.
- **Transcript source:** **Audio only** from the RSS feed. Every episode has a downloadable MP3, and there are no transcript or caption files. As with Distractible, Spotify's in-app transcripts can't be downloaded. Since Spotify exclusivity ended in February 2024, the show is on Apple Podcasts and YouTube again, so some recent episodes may have YouTube captions. We haven't checked that.
- **Episodes:** **2,794** items in the feed (Dec 2009 to Dec 2026). That includes about 2,517 numbered episodes (the latest is #2592) plus about 190 *JRE MMA Show* and 66 *Fight Companion* episodes. They average about 2 hours 40 minutes each, for **about 7,500 hours** of audio.
- **Whisper cost:** Transcribing everything would take **about 440 hours (18+ days)** at ~17× realtime, which isn't realistic. We'd have to pick a subset, for example 150 recent numbered episodes (~400 hours of audio, ~24 hours of Whisper).

## Notes for the team

- **Neither show publishes caption files.** Lab 1 wants some podcasts with captions (like `.vtt`) and some audio-only ones. If we pick these two, the third podcast should have caption files so we aren't transcribing everything ourselves.
- **Whisper time adds up fast.** Distractible fits our budget easily. JRE is about 16× bigger, so we'd only use part of it.
