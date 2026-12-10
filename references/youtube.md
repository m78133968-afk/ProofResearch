# YouTube research module

Load when the user asks to find, analyze, summarize, compare, or verify information from YouTube videos, channels, playlists, or creator ecosystems.

## Source workflow
1. Search YouTube for the exact topic plus meaningful synonyms; prioritize original uploads, official channels, subject-matter experts, and primary recordings.
2. Capture video title, channel, URL, publication date, duration, and available description. Record the access date for time-sensitive research.
3. Inspect the actual video or a reliable transcript/captions when available. A title, thumbnail, description, or search snippet is not evidence for everything said in the video.
4. For important claims, locate timestamps and quote/paraphrase only the relevant short passage. Cross-check consequential factual claims against primary documents or independent sources.
5. Distinguish the creator's opinion, sponsored segment, personal experience, demonstration, and independently verified fact.
6. Treat comments, likes, views, and subscriber counts as engagement signals, not proof of truth, demand, or quality. They may be manipulated or context-dependent.
7. Check upload date versus event date; old videos may be outdated. Verify current prices, product features, laws, and API behavior elsewhere.
8. If captions/transcript or video playback are unavailable, state the limitation. Never pretend to have watched or transcribed a video.

## Direct API adapter contract
When the host provides a configured YouTube connector or YouTube Data API adapter, prefer it for structured discovery. The adapter should expose only the operations needed:
- `search_videos(query, published_after?, region_code?, language?, max_results?)`
- `get_video(video_id)` for snippet, channel, publication date, duration, and public statistics
- `get_channel(channel_id)` and `get_playlist(playlist_id)` when relevant
- `get_transcript(video_id, languages?)` only through an authorized, supported captions/transcript mechanism

Use official YouTube Data API access for search and public metadata where configured. OAuth is required for user-authorized/private account data and restricted actions. API keys, OAuth tokens, and client secrets belong in the host's secret manager/environment, never in this repository, prompts, logs, or committed files.

YouTube Data API metadata access does not automatically grant transcript access. Do not imply that captions are available through the Data API for every video. Respect YouTube terms, creator rights, privacy, rate limits, and the permissions of the connected account. Do not scrape around access controls.

## Output
For video-based findings, cite the video URL and include timestamp(s) when available. State whether the source was directly watched, transcript-inspected, metadata-only, or inaccessible. For material factual claims, triangulate beyond YouTube where practical.
