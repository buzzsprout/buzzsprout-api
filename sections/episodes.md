Episodes
========

Create, inspect, update, schedule, and unpublish episodes for a podcast.

Typical workflow
----------------

1. Create a private episode (`POST`).
2. [Upload audio or video](uploads.md), then complete the upload.
3. `GET .../episodes/:id` after processing finishes (`duration` will be a positive integer).
4. Optional: [chapters](chapters.md), [contributors](contributors.md).
5. Publish with `PATCH` and `"private": false` (optionally set `published_at` to schedule).

Unpublish episodes with `{ "private": true }`.

List and show
-------------

- `GET /api/:podcast_id/episodes`
- `GET /api/:podcast_id/episodes/:id`

Both return the episode representation. The list endpoint returns an array.

```json
{
  "id": 788881,
  "title": "Too small or too big?",
  "audio_url": "https://www.buzzsprout.com/140447/788881-filename.mp3",
  "artwork_url": "https://example.com/artwork.jpg",
  "media_type": "audio",
  "video_thumbnail_url": null,
  "description": "",
  "summary": null,
  "artist": "Muffin Man",
  "tags": "",
  "published_at": "2026-09-12T03:00:00.000-04:00",
  "duration": 1236,
  "hq": false,
  "magic_mastering": false,
  "guid": "Buzzsprout788881",
  "inactive_at": null,
  "custom_url": null,
  "episode_number": 5,
  "season_number": 2,
  "episode_type": "full",
  "explicit": false,
  "private": false,
  "total_downloads": 150
}
```

### Avoid reloading an unchanged list

The list endpoint returns every episode, newest first. If you keep a copy, save the response's `ETag` header and send it back as `If-None-Match` on the next request:

```bash
curl -i "https://www.buzzsprout.com/api/PODCAST_ID/episodes" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Accept: application/json" \
  -H 'If-None-Match: W/"SAVED_ETAG"'
```

- `304 Not Modified` with an empty body: no episodes were added or edited, so keep using your copy.
- `200 OK`: something changed. The body is the full list, with a new `ETag` to save.

Use `ETag` rather than `Last-Modified` for this list. New downloads change `Last-Modified` but not the `ETag`, so a `304` doesn't mean `total_downloads` is current. To get current download counts, leave out `If-None-Match`.

Create
------

- `POST /api/:podcast_id/episodes`
- Returns `201 Created` with the episode.
- Returns `400` with `{ "base": ["Unable to upload new episodes to this subscription."] }` when the subscription is suspended, or has no upload time left and its plan doesn't allow overage. This applies even when you send no media.

```bash
curl -sS -X POST "https://www.buzzsprout.com/api/PODCAST_ID/episodes" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Content-Type: application/json; charset=utf-8" \
  -H "Accept: application/json" \
  -d '{
    "title": "Too many or too few?",
    "description": "What we learned this week.",
    "private": true,
    "episode_number": 6,
    "season_number": 2,
    "episode_type": "full",
    "explicit": false
  }'
```

When `published_at` is omitted, the episode is private by default and `published_at` is set to the start of the current hour in the podcast's timezone. A future `published_at` with `"private": false` schedules publication. If you send `published_at` without `private`, the episode is public and goes live at that time once its media is processed. Send `"private": true` to keep it as a draft.

Accepted write fields: `title`, `description`, `artist`, `tags`, `published_at`, `season_number`, `episode_number`, `episode_type`, `explicit`, `private`, `custom_url`, and `summary`. For a square cover, send `artwork_url` or the multipart field `artwork_file`. To include a landscape poster, send `video_thumbnail_file` in the same multipart request.

Field notes
-----------

- `tags`: comma-separated string, not a JSON array (for example `"news,interview"`).
- `published_at`: include a timezone offset (for example `2026-09-12T09:00:00-04:00`). Without an offset, the time is read as US Eastern time, not the podcast's timezone. Always send an offset.
- `episode_type`: `full`, `trailer`, or `bonus`.
- `inactive_at`: set when an episode is removed from the active library. It is not the same as unpublishing; use `"private": true` to unpublish.
- `explicit`: defaults to `false` on create. On update, leave it out to keep the current value. A blank value is treated as `false`.
- `media_type`: `"audio"` or `"video"`. While video encoding is pending or in progress, `media_type` is still `"audio"`, but the file can't be replaced.
- `video_thumbnail_url`: for video episodes, a direct `https://storage.buzzsprout.com/...` URL for the 16:9 poster when available; otherwise `null`. Distinct from `artwork_url`, which is the square cover art.

Update or unpublish
-------------------

- `PATCH /api/:podcast_id/episodes/:id`
- `PUT /api/:podcast_id/episodes/:id`
- Returns `200 OK` with the updated episode.

```bash
curl -sS -X PATCH "https://www.buzzsprout.com/api/PODCAST_ID/episodes/EPISODE_ID" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Content-Type: application/json; charset=utf-8" \
  -H "Accept: application/json" \
  -d '{
    "private": false,
    "published_at": "2026-09-12T09:00:00-04:00",
    "explicit": false
  }'
```

Media and artwork
-----------------

Prefer [Upload audio or video](uploads.md) to attach media or replace an audio-only episode's audio. Once an episode has a video, you can't replace its media unless video encoding failed. Create the episode first, then start → PUT → complete; without **complete**, the episode has no media.

Episode JSON does not currently include a playable video stream URL.

### Set or replace a video thumbnail

On a plan that supports video, use the multipart field `video_thumbnail_file` to set the 16:9 poster when creating an episode. You can send the square cover in the same request.

```bash
curl -sS -X POST "https://www.buzzsprout.com/api/PODCAST_ID/episodes" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Accept: application/json" \
  -F "title=Season premiere" \
  -F "artwork_file=@square-cover.jpg" \
  -F "video_thumbnail_file=@poster.jpg"
```

Creation returns `201 Created`. Use the returned episode ID to [upload the video](uploads.md). Buzzsprout keeps your poster when encoding the video. If you upload audio instead, Buzzsprout discards the unused poster.

Upload a JPEG, PNG, GIF, or WebP file between 100 and 15,000,000 bytes, inclusive. Buzzsprout resizes and crops the image to fill a 1920 × 1080 poster. Choose a 16:9 image to avoid cropping.

To set or replace the poster later, send the same field on PATCH. You can do this before uploading the video or while the episode is scheduled for release. You can leave out the square cover.

```bash
curl -sS -X PATCH "https://www.buzzsprout.com/api/PODCAST_ID/episodes/EPISODE_ID" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Accept: application/json" \
  -F "video_thumbnail_file=@poster.jpg"
```

A successful update returns `200 OK`. To verify the upload, fetch the episode again and check the read-only `video_thumbnail_url`. It can be `null` until the video and its poster finish processing.

```bash
curl -sS "https://www.buzzsprout.com/api/PODCAST_ID/episodes/EPISODE_ID" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Accept: application/json"
```

### Deprecated audio fields

`audio_url` (Buzzsprout fetches a remote file) and `audio_file` (sent on the episode create/update request) still work for existing integrations, but new work should use the upload endpoints. Sending `audio_file` through create/update is deprecated: those responses include a `Deprecation` header and a `warning` object. The legacy-only `email_user_after_audio_processed` flag applies to that older audio path, not to the upload endpoints.

On a video episode, sending `audio_file` or `audio_url` on PATCH or PUT returns `400` unless video encoding failed:

```json
{
  "base": ["This episode already has a video, so its file can't be replaced. Upload the new file as a new episode."]
}
```

Errors
------

Episode endpoints use a legacy error format: validation failures are field hashes (HTTP `400`), a bad API token returns the JSON string `"Bad credentials"` with `401`, and an inaccessible podcast returns the JSON string `"User doesn't have access"` with `403`. Newer resources elsewhere in the API use `{ "error": { "code", "message", "param" } }`.

If the podcast's subscription is suspended, updates return `403` with `{ "error": { "code": "suspended", "message": "This podcast's subscription is suspended", "param": null } }`. Reads still work.
