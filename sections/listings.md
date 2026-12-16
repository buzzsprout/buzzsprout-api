Listings
========

Directory listings for a podcast. There is no directory search. GET every directory (listed and unlisted) and inspect `status`, then submit remaining one-click directories in one request. Submitting requires **admin or owner**.

List directories
----------------

* `GET /api/:podcast_id/listings`

Pandora is omitted. Unlisted directories that have never been submitted have `id: null`.

`status` is one of:

| Status | Meaning |
| --- | --- |
| `listed` | Buzzsprout has the link to the show in that directory. `url` is the link. |
| `submitted` | Buzzsprout sent, or is sending, the RSS feed to the directory and is waiting for a link. |
| `failed` | Buzzsprout still has no link 7 days after the submission. The directory may have rejected the show, or may not have listed it yet, and Buzzsprout doesn't record a reason. The status changes to `listed` if a link arrives later. |
| `unlisted` | The show hasn't been submitted to this directory. |

Some apps get their listing from another directory instead of from a submission:

* Overcast, Castro, Castbox, and Goodpods follow Apple Podcasts. Submitting to Apple Podcasts marks them `submitted`, and they become `listed` when Apple Podcasts lists the show.
* TrueFans follows Podcast Index in the same way.

Don't submit these apps directly. Their status reflects the directory they follow.

YouTube can't be submitted through the API. Set it up from the **Directories** page in Buzzsprout, where video plans connect a YouTube channel. Like any other row, YouTube shows `listed` once Buzzsprout has the show's YouTube link.

```json
[
  {
    "id": 10,
    "directory": "Apple",
    "name": "Apple Podcasts",
    "status": "listed",
    "url": "https://podcasts.apple.com/podcast/id123"
  },
  {
    "id": null,
    "directory": "Spotify",
    "name": "Spotify",
    "status": "unlisted",
    "url": null
  }
]
```

Submit all
----------

* `POST /api/:podcast_id/listings/submit_all`: **admin or owner only**.
* Submits every remaining one-click directory that has no listing yet (any status). Apps that follow another directory, YouTube, and directories that need a manual process are left alone. GET listings again later to see `listed` or `failed`.
* There is no way to pick directories: the request submits all of them.
* This includes Amazon Music and iHeartRadio. Submitting to them means accepting their terms, so make sure the podcaster agrees before calling this endpoint.
* Returns `202 Accepted` and the listings array (same shape as GET).

```bash
curl -sS -X POST "https://www.buzzsprout.com/api/PODCAST_ID/listings/submit_all" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Accept: application/json"
```

Errors
------

If the authenticated user's email is unverified, or the podcast lacks a published episode, artwork, description, author, or category:

```json
{
  "error": {
    "code": "ineligible",
    "message": "Podcast is not eligible to submit to directories",
    "param": null
  }
}
```

Editors who attempt submit receive `403` with `code: "forbidden"`.

If the podcast's subscription is suspended, submit returns `403` with `code: "suspended"`. See [Request and response format](../README.md#request-and-response-format).
