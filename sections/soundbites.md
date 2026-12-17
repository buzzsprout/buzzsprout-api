Soundbites
==========

Create a short video clip from processed [episode](episodes.md) audio. The clip uses the episode's artwork, or the podcast's artwork if the episode has none. This endpoint does not accept a custom image, but an image already uploaded for the soundbite in Buzzsprout is still used for the artwork-only layout.

* `POST /api/:podcast_id/episodes/:episode_id/soundbite` returns `202 Accepted`. Each episode has one soundbite. Posting again replaces its settings and renders a new clip.
* `GET /api/:podcast_id/episodes/:episode_id/soundbite` returns the saved configuration and `creating_video` status, or `404` before a soundbite exists.
* `DELETE /api/:podcast_id/episodes/:episode_id/soundbite` returns `204 No Content`.

```bash
curl -sS -X POST "https://www.buzzsprout.com/api/PODCAST_ID/episodes/EPISODE_ID/soundbite" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Content-Type: application/json; charset=utf-8" \
  -H "Accept: application/json" \
  -d '{
    "start_time": 10,
    "duration": 15,
    "aspect_ratio": "square",
    "artwork": "episode"
  }'
```

`start_time` and `duration` are in seconds. Defaults are `start_time` `0`, `duration` `30`, and `aspect_ratio` `square`. Clips are capped at 60 seconds. If the clip would run past the end of the episode, Buzzsprout moves the start earlier.

`aspect_ratio` is `square`, `portrait`, or `landscape`. An unknown `aspect_ratio` is accepted, but no clip is made.

`artwork` picks the layout, not the image. `"episode"` shows text and artwork. Any other value, or leaving it out, shows artwork only. Optional request-only styling fields are `background_color`, `text_color`, `wave_color`, `text_line_1`, and `text_line_2`. The artwork-only layout uses only `wave_color`.

Response:

```json
{
  "id": 88,
  "creating_video": true,
  "start_time": 10.0,
  "duration": 15.0,
  "aspect_ratio": "square",
  "artwork": "episode"
}
```

In the response, `artwork` is `"episode"` for the text and artwork layout and `"podcast"` for the artwork-only layout. Both use the episode's artwork, or the podcast's if the episode has none. The artwork-only layout uses an image uploaded for the soundbite in Buzzsprout instead, when there is one.

The API does not return a rendered video. When a GET shows `creating_video` as false, rendering has stopped. The clip is usually ready to view in Buzzsprout, but it may be missing if rendering failed, for example because of an unknown `aspect_ratio`.

Errors
------

Creation returns `422` if the episode audio is not processed yet:

```json
{
  "error": {
    "code": "unprocessable",
    "message": "Episode audio is not processed yet",
    "param": null
  }
}
```

GET before a soundbite exists returns `404`.

If the podcast's subscription is suspended, POST returns `403` with `{ "error": { "code": "suspended", "message": "This podcast's subscription is suspended", "param": null } }`. GET still works.
