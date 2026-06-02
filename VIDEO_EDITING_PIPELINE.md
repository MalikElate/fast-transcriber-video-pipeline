# Video Editing Pipeline — Techniques & Process

## Source Format
- Raw footage: iPhone MOV/MP4 files, portrait or landscape depending on the capture.
- Short-form output: usually H.264 MP4 (1080x1920 portrait, 9:16).
- Long-form output: usually H.264 MP4 (1920x1080 landscape, 16:9), unless the user explicitly made a portrait long-form draft.

## Step 1: Whisper Transcription (Audio Analysis)
- Extract audio from raw MOV: `ffmpeg -i raw.MOV -ar 16000 -ac 1 -b:a 64k audio.mp3`
- Transcribe via Groq Whisper API (`whisper-large-v3-turbo`) with word-level and segment-level timestamps
- Use `response_format=verbose_json` with `timestamp_granularities[]=word` and `timestamp_granularities[]=segment`
- Output: exact timestamps for every word and sentence, used to plan cuts

## Naming Process: Use Wispr/Whisper Before Renaming
- Before naming a raw clip, transcribe or inspect it with Wispr/Whisper and use what is actually said in the clip as the title source.
- The final dashboard title should correspond to an existing idea in `public/video-ideas.json`; if the wording differs, align it to the closest matching video idea instead of inventing a new title.
- Do not infer the title from the previous filename, poster frame, or the last dashboard card.
- Use filename slugs that match the verified title and format: `title_slug_short_form_source.mov`, `title_slug_short_form_raw.mp4`, `title_slug_short_form_poster.jpg`.
- After renaming, update `src/data/videos.ts`, `public/video-state.json`, and `public/video-ideas.json` together so the dashboard card, pipeline state, and idea checklist stay aligned.
- Running correction: `how_to_transcribe_lyrics_from_a_song_short_form_*` was corrected to match the existing `How To Transcribe Live Audio To Text` idea and renamed to `how_to_transcribe_live_audio_to_text_short_form_*`.

## Format Labeling Rules: Short vs Long
- Decide `short-form` vs `long-form` before writing filenames or dashboard metadata.
- Use the user's explicit wording first. If they say "this one is short" or "long form", that overrides any existing filename.
- Check the matching `public/video-ideas.json` idea next. A `short` idea should produce a short-form entry; a `full-length` idea should produce a long-form entry; a `both` idea can have either or both formats in the video pipeline.
- Use `ffprobe` as a sanity check: portrait 9:16 and sub-60-second clips are usually short-form; landscape 16:9 and longer clips are usually long-form. Do not use this as the only source of truth.
- Never label a clip as long-form just because the short-form slug was already used, renamed, or reassigned. Re-check the title, idea, format, aspect ratio, and duration for each asset after any correction.
- Mistake to avoid: `How to Transcribe Lyrics from a Song` was incorrectly left as `long_form` after the old lyrics short slug was reassigned to `How To Transcribe Live Audio To Text`. The remaining lyrics clip was portrait and user-made as a short, so it should be labeled `short_form`.

## Step 2: Silence Detection
- Run ffmpeg silence detection: `ffmpeg -i raw.MOV -af silencedetect=noise=-30dB:d=0.5 -f null -`
- Identifies silence gaps with start time, end time, and duration
- Gaps > 0.5s are candidates for removal

## Step 3: Visual Frame Review
- Extract review frames every 0.5 seconds before finalizing cuts:
  `ffmpeg -i raw.MOV -vf fps=2 tmp/frame_review/frame_%05d.jpg`
- Review the full frame sequence alongside the transcript/silence output.
- Verify cuts do not remove moments where important UI, gestures, text, screen content, or the speaker's face is visible and needed for context.
- Do not cut solely from audio. If a silent or repeated section contains an important visual transition, screen action, or setup moment, keep it or trim around it carefully.
- For screen recordings or demos, confirm the cursor, app state, uploaded file, result text, buttons, and before/after states are visible long enough to understand.
- If the subject moves partly off screen, avoid cutting in/out at a moment that makes the framing feel broken.

## Step 4: Edit Planning (Manual from Whisper Output + Frame Review)
- Map Whisper segments to identify:
  - **Dead air**: gaps > 1s between speech segments
  - **Duplicate takes**: same sentence repeated (keep the better take)
  - **Stutters**: partial words, false starts, repeated phrases
  - **Filler**: "um", "uh", "thank you" at the end, unnecessary reactions
- Build a segment list of only the clean, usable portions with precise in/out timestamps
- Add ~0.1-0.2s padding around cuts to avoid clipping speech

### Fast Demo Edit Notes
- Cut failed detours completely when the user asks for the successful path only, but preserve the spoken bridge into the next useful action.
- Make sure the URL is visible on screen when the viewer needs to know what site to use.
- Strong preference: make small sub-second dead-air cuts between clear actions. Avoid aggressive cuts inside visual transitions unless the transition is truly disposable.
- Review contact sheets at 0.5-second intervals after exporting. If a jump shows a blank/loading/desk frame for too long, trim that specific beat and re-export.
- Do not optimize for the shortest possible runtime. Optimize for "snappy but still understandable."

## Step 5: Segment-Based Cutting (ffmpeg concat demuxer)
- Write a concat file with precise inpoint/outpoint for each segment:
  ```
  file '/path/to/raw.MOV'
  inpoint 0.0
  outpoint 6.4
  file '/path/to/raw.MOV'
  inpoint 13.4
  outpoint 26.0
  ```
- Process with: `ffmpeg -f concat -safe 0 -i segments.txt [filters] output.mp4`
- This approach re-reads the same source file multiple times, extracting only the good parts

## Step 6: Video Filters (applied in one pass)
All filters chained in a single `-vf` string:

### Center Crop to Portrait
- `crop=ih*9/16:ih` — crops landscape to portrait by taking center slice
- `scale=1080:1920` — scales to standard 9:16 portrait resolution

### Title Caption Overlay (White Box Style)
- Matches TikTok/Reels keyword overlay format
- White solid background box, black bold text, centered horizontally, positioned at top (4% from top)
- **IMPORTANT**: Do NOT use `\n` for multi-line text — ffmpeg drawtext renders `\n` as a literal "n" character when passed through shell
- Instead, use **two separate drawtext filters** stacked vertically:
  ```
  drawtext=text='LINE 1':fontsize=72:fontcolor=black:box=1:boxcolor=white:boxborderw=20:x=(w-text_w)/2:y=h*0.04,
  drawtext=text='LINE 2':fontsize=72:fontcolor=black:box=1:boxcolor=white:boxborderw=20:x=(w-text_w)/2:y=h*0.04+100
  ```
- Each drawtext gets its own white box, both centered, second line offset by +100px

### Burned-In SRT Captions (TikTok Speech Style)
- Used for videos with word-by-word speech captions
- `subtitles=captions.srt:force_style='FontName=Arial,FontSize=18,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BackColour=&HC0000000,BorderStyle=4,Outline=0,Shadow=0,Alignment=2,MarginV=160,MarginL=120,MarginR=120,Bold=1'`
- `BorderStyle=4` = solid opaque black box behind text (not outline, not shadow)
- Wide margins (MarginL/R=120) to prevent text going off screen on portrait video
- High MarginV (160) to position in lower safe area

## Step 7: Encoding
- Codec: `libx264 -preset medium -crf 20` — good quality/size balance
- Audio: `aac -b:a 128k`
- `movflags +faststart` — enables progressive download / streaming

## Step 8: Poster Frame Generation
- Extract frame 30 (about 1 second in): `ffmpeg -i output.mp4 -vf "select=eq(n\,30)" -frames:v 1 -q:v 2 poster.jpg`

## Step 9: Verification Pass (Second Whisper Transcription + Visual Check)
- Re-transcribe the final output MP4 through Whisper
- Confirm:
  - No stutters or duplicate takes remain
  - No large unexplained gaps (> 2s) between segments
  - All speech is coherent and flows naturally
  - No words cut off mid-sentence
- Re-check final output frames around every edit point to confirm visual continuity and that no important on-screen information was cut off
- If issues found, re-cut from raw footage and re-process

## Step 10: Caption Trailing Comma Rule (Only When Asked)
- Only do this step when the user explicitly asks for captions, burned captions, caption QA, or caption cleanup.
- All generated captions: no on-screen caption should end with a trailing comma
- Commas inside caption text are fine, but never as the last character shown on screen
- Applies to both SRT and VTT files

## Tools Used
- **ffmpeg 7.1.1** — all video/audio processing, cropping, captioning, encoding
- **ffprobe** — video metadata inspection (dimensions, duration, codec)
- **Groq Whisper API** (`whisper-large-v3-turbo`) — audio transcription with timestamps
- **libass** — ASS/SSA subtitle rendering for burned-in captions
- **drawtext filter** — title/keyword text overlays

## File Organization
```
raw_footage/           — original iPhone MOV files (never modified)
public/videos/         — processed MP4 outputs + poster JPGs
public/captions/       — SRT and VTT subtitle files
tmp/                   — intermediate processing files
src/data/videos.ts     — video metadata, beats, tags
public/video-state.json — pipeline status (raw/in-progress/done/posted)
```
