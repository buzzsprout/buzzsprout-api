Transcripts
===========

[Episodes](episodes.md) can have two transcript resources:

1. **High-fidelity**: provided by Buzzsprout (generated automatically after an episode is processed). Segment (word)-level text with timestamps you can read and edit.
2. **Custom public**: a transcript file you upload to replace what is shown publicly.

They are separate. Uploading a custom transcript does not start Buzzsprout transcription, and deleting a custom transcript does not remove the high-fidelity one. Any podcast member can call these endpoints. On a free plan, uploading a custom transcript returns `403` with `code: "forbidden"` unless the episode already has an uploaded transcript file. While the subscription is suspended, uploads, deletes, and high-fidelity edits return `403` with `code: "suspended"`.

High-fidelity transcripts
-------------------------

Buzzsprout provides the high-fidelity transcript. The API can fetch and replace its segments, but it cannot create or delete one.

### Get

* `GET /api/:podcast_id/episodes/:episode_id/high_fidelity_transcript`
* Returns `404` if the episode does not have a high-fidelity transcript.

The response is the JSON segment array:

```json
[
  {
    "start_time": 0.547,
    "end_time": 0.627,
    "body": "Hi,",
    "speaker": "Speaker 01",
    "type": "text"
  }
]
```

### Replace

* `PUT /api/:podcast_id/episodes/:episode_id/high_fidelity_transcript`
* `PATCH /api/:podcast_id/episodes/:episode_id/high_fidelity_transcript`
* The request body is the raw segment array shown above, without a containing object.
* Returns `200` and the normalized segment array after a successful update.
* Returns `404` if the episode does not have a high-fidelity transcript.
* Returns `403` with `code: "suspended"` if the podcast's subscription is suspended.

```bash
curl -sS -X PUT "https://www.buzzsprout.com/api/PODCAST_ID/episodes/EPISODE_ID/high_fidelity_transcript" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Content-Type: application/json; charset=utf-8" \
  -H "Accept: application/json" \
  -d '[
    {"start_time": 0.0, "end_time": 1.2, "body": "Hello", "speaker": "Host", "type": "text"}
  ]'
```

Each segment supports these fields:

| Field | Required | Format |
| --- | --- | --- |
| `start_time` | Yes | A non-negative number of seconds. |
| `body` | Yes | A non-empty string. |
| `end_time` | No | A non-negative number of seconds that is not before `start_time`. |
| `speaker` | No | A string. |
| `type` | No | `text` or `punc`; defaults to `text`. |

The array must contain at least one segment. Unsupported fields, missing required fields, and invalid field values return `422 Unprocessable Entity` without changing the existing transcript.

Older high-fidelity transcripts can contain legacy `type` values, such as `word` or `punctuation`. GET returns them as stored, but PUT and PATCH accept only `text` and `punc`. Before sending a transcript back, change `word` to `text` and `punctuation` to `punc`, or remove `type` to use the default `text`.

```json
{
  "error": {
    "code": "invalid",
    "message": "File segment 1 must include body",
    "param": "transcript"
  }
}
```

Custom public transcripts
-------------------------

Upload your own transcript file when you want to replace the public transcript. Use this path for create/replace/delete of that custom file. An upload replaces every custom transcript on the episode, including one edited in Buzzsprout.

`GET /transcript` returns whatever is public right now: the custom transcript if one exists, otherwise the published high-fidelity transcript. For the editable segment array, use the high-fidelity endpoints above.

### Get

* `GET /api/:podcast_id/episodes/:episode_id/transcript`
* Returns `404` when neither a custom nor a published high-fidelity transcript is available.

```json
{
  "id": 99,
  "status": "transcribed",
  "published": true,
  "download_url": "https://www.buzzsprout.com/transcripts/..."
}
```

### Create or replace

* `POST /api/:podcast_id/episodes/:episode_id/transcript`
* Multipart form fields:
  * `transcript_file`: the transcript file
  * `transcript_format`: accepted formats: [`srt`](#srt-file-format) or [`json`](#json-file-format)
* Returns `201 Created` and the JSON object above.
* Missing `transcript_file` or `transcript_format` returns `400 Bad Request`.
* A file that cannot be parsed for the given format returns `422` with `code: "invalid"` and `param: "transcript_file"`.
* An empty file, an SRT file with no transcript text, or a JSON file with no segments also returns `422`, and the existing transcript stays.
* On a free plan, returns `403` with `code: "forbidden"` unless the episode already has an uploaded transcript file, which you can replace.
* Returns `403` with `code: "suspended"` if the podcast's subscription is suspended.

```bash
curl -sS -X POST "https://www.buzzsprout.com/api/PODCAST_ID/episodes/EPISODE_ID/transcript" \
  -H "Authorization: Token token=YOUR_API_TOKEN" \
  -H "User-Agent: ExamplePodcastClient/1.0" \
  -H "Accept: application/json" \
  -F "transcript_file=@episode.srt" \
  -F "transcript_format=srt"
```

#### SRT file format

Save SRT transcripts as UTF-8 plain text. Each cue must contain a sequence number, a timestamp line, one or two lines of transcript text, and a blank line before the next cue.

```srt
1
00:00:00,000 --> 00:00:03,250
Host: Welcome to the show.

2
00:00:03,500 --> 00:00:07,900
Today we're talking about the SRT
transcript format.

3
00:00:08,100 --> 00:00:11,400
Guest: Thanks for having me.
```

Follow these rules when creating an SRT file:

* Number cues sequentially, starting with `1`.
* Write timestamps as `HH:MM:SS,mmm --> HH:MM:SS,mmm`. Use two digits for hours, minutes, and seconds; three digits for milliseconds; a comma before milliseconds; and spaces around `-->`.
* Keep cues in playback order, with each end time later than or equal to its start time.
* Put one or two lines of transcript text after each timestamp. Additional lines in the same cue are not imported.
* Separate cues with one blank line.
* To identify a speaker, begin the first text line with `Speaker name: `. Add a new label whenever the speaker changes. Unlabeled cues inherit the previous speaker. A colon on the first text line is treated as a speaker delimiter.
* Do not add a file header, Markdown code fences, JSON, or explanatory text.

An invalid cue causes the upload to return `422 Unprocessable Entity`, so validate the entire file before uploading it.

Some exporters write negative start times, either with a leading minus (`-00:00:01,500`) or as negative milliseconds (`00:00:00,-12`). The API clamps a negative start time to `00:00:00,000` and leaves the cue's end time and all later cues unchanged. A negative end time is rejected with `422`.

#### JSON file format

The `json` format is Descript's JSON export: an object with a `segments` array. It is not the high-fidelity segment array shown above.

```json
{
  "segments": [
    {
      "startTime": 0.0,
      "endTime": 3.25,
      "body": "Welcome to the show.",
      "speaker": "Host"
    },
    {
      "startTime": 3.5,
      "endTime": 7.9,
      "body": "Thanks for having me.",
      "speaker": "Guest"
    }
  ]
}
```

* Every segment needs a `startTime` that is a finite, nonnegative number of seconds (`0` is valid) and a `body` that is a nonblank string. If any segment fails these checks, the upload returns `422` and the existing transcript stays.
* `endTime` (seconds) and `speaker` are optional. Note the camelCase names.
* Each segment must be an object.
* Other fields are ignored.
* The file must contain at least one segment.

### Delete

* `DELETE /api/:podcast_id/episodes/:episode_id/transcript`
* Removes every custom transcript (uploaded files and transcripts edited in Buzzsprout), not the high-fidelity transcript.
* Returns `204 No Content`, or `404` when no custom transcript exists.
* Returns `403` with `code: "suspended"` if the podcast's subscription is suspended.
