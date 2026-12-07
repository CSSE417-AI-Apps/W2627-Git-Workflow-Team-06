# Podcast proposals: rhit-nityareddy

Theme: **true crime**. I chose one show that we could get as caption files (.vtt) and one that is audio only and would need Whisper, so together they cover both kinds of source that Lab 1 needs.

Research done 2026-12-07. Episode counts change weekly, so treat them as estimates.

---

## 1. Rotten Mango (caption files, .vtt)

- **Host:** Stephanie Soo
- **Links:**
  - Podcast listing (episode count): https://podscan.fm/podcasts/rotten-mango
  - Background on the show: https://podsauce.com/articles/stephanie-soo-delves-into-grisly-crimes-and-more-on-rotten-mango
  - Episode list example: https://ko.player.fm/series/rotten-mango/ep-386-new-nth-room-middle-schoolers-deepfake-videos-of-mom-sister-classmates-in-humiliation-room
- **About how many episodes:** about **540**. Podscan lists 543. Since 2020 the show has put out new episodes once or twice a week.
- **Why the transcripts would be interesting to search:**
  - It covers a very wide range of cases: US cold cases, Korean and other Asian crime stories (for example the "Nth Room" episodes), cults, scams and internet crime. That gives a large corpus with lots of different names, places and dates.
  - It works well for factual questions ("Which episodes involve deepfakes?", "What happened in the Nth Room case?") and for questions that need information from several episodes ("Which cases happened in South Korea?").
  - The host speaks quickly and casually, so it is a good test of how well retrieval copes with informal speech.
- **Where transcripts could come from:**
  - **YouTube captions (.vtt).** Stephanie Soo is a YouTuber, and full episodes appear to be posted as videos on YouTube (not yet verified against the channel). If they are, a tool like `yt-dlp` can download the captions as `.vtt` files (`--write-subs` / `--write-auto-subs`).
  - **To check:** I did **not** confirm whether the captions are uploaded by the creator or auto-generated, because yt-dlp isn't installed on my machine. Auto-captions have no punctuation or speaker labels and they mangle names, which affects chunking. Someone should run yt-dlp on one video before we commit to this show.
  - Audio is also available from the podcast RSS feed, so Whisper is a fallback.

---

## 2. Casefile True Crime (audio only, Whisper)

- **Host:** anonymous Australian narrator
- **Links:**
  - Official site: https://casefilepodcast.com/
  - Latest episode page (Case 359): https://casefilepodcast.com/case-359-helen-bailey/
  - Episode list: https://en.wikipedia.org/wiki/List_of_Casefile_True_Crime_Podcast_episodes
  - Show overview: https://en.wikipedia.org/wiki/Casefile
- **About how many episodes:** about **359** numbered cases (Case 359, "Helen Bailey", came out December 2026). The show started in January 2016 and releases weekly or every two weeks. Some cases have several parts, so there are more audio files than case numbers. Wikipedia notes that a few cases (13, 19, 30, 55) were removed. The feed has about 428 items in total if you include bonus episodes ([Podimo](https://podimo.com/en/shows/casefile-true-crime)).
- **Why the transcripts would be interesting to search:**
  - The episodes are carefully researched, fact-heavy narration of a single case. They are full of names, dates, places and court outcomes, which makes them a good fit for questions with exact answers ("Who was convicted in the Helen Bailey case, and when?").
  - There is one narrator and no banter, so a Whisper transcript should come out clean.
  - Each episode page lists sources and court documents, which we could use to check the system's answers during evaluation.
- **Where transcripts could come from:**
  - **Audio only.** I found no transcripts on the official site (the Case 359 page has a synopsis, credits and sources only) or on Wikipedia. We would download the MP3s from the RSS feed and run **Whisper** on them.
  - **Cost warning:** Casefile episodes are long, often an hour or more (my estimate; check the lengths in the RSS feed). Running all of them on a laptop would take days. I suggest transcribing a subset, for example the most recent 50 to 100 cases, or splitting the batch across teammates' machines.

---


