# MCP for supported AI assistants

Buzzsprout's MCP server lets a supported AI assistant work in Buzzsprout for a podcaster. It can read podcasts, episodes, transcripts, and stats, and it can also make changes: create, upload, edit, publish, and schedule episodes, edit chapters, contributors, transcripts, and podcast details, submit the show to podcast directories, create Visual Soundbites, and send a message to Buzzsprout support.

The server is for AI-assistant integrations and needs a registered Buzzsprout OAuth application. It doesn't replace the REST API.

## At a glance

| Item | Details |
| --- | --- |
| MCP endpoint | `https://www.buzzsprout.com/mcp` |
| Transport | Streamable HTTP over HTTPS |
| Authentication | OAuth authorization-code flow with PKCE (`S256`), using a registered Buzzsprout OAuth application |
| OAuth resource identifier | `https://www.buzzsprout.com/mcp` |
| Required scope | `api` |
| Tools | 46 tools: 20 that only read and 26 that change data. See [Tools](#tools). |
| Resources | `buzzsprout://guidance`, shared guidance for assistants, and the Visual Soundbite card (a `ui://buzzsprout/visual-soundbite-...html` app resource that `open_visual_soundbite` points to) |
| Prompts | Starter prompts for common tasks, such as publishing an episode or a monthly check-in |
| Authorization | The connected podcaster's current role on each podcast applies to every request |

## Authentication and connection setup

### Prerequisites

Use a remote MCP client configured with a registered Buzzsprout OAuth application. OAuth authentication requires the `api` scope.

The tools can change the podcaster's data, as described in [Tools](#tools). MCP access tokens are issued for the MCP endpoint and are not accepted by the REST API. REST API OAuth tokens are not accepted at `/mcp`.

### Connection procedure

1. Add `https://www.buzzsprout.com/mcp` as a remote MCP server in the client configured with the registered application.
2. Complete Buzzsprout OAuth sign-in and approval. The client uses the authorization-code flow with PKCE (`S256`) and `resource=https://www.buzzsprout.com/mcp`.
3. The client authenticates MCP requests with an OAuth bearer access token, not the API token from the podcaster's profile.

See [Errors and limits](#errors-and-limits) for authentication failures and OAuth discovery.

## Permissions

Every call uses the connected podcaster's current role on the podcast. A change to their role applies to the next call.

* Any team member (editor, admin, or owner) can use most tools, including creating, editing, publishing, and scheduling episodes.
* `update_podcast` and `submit_to_directories` need an **admin or owner**.
* Some tools also check the podcast's subscription. For example, episode, podcast, and transcript changes are refused while the subscription is suspended, new episodes and uploads are refused when the plan has no upload time left and doesn't allow overage, and free plans can't create a custom transcript.
* Unlike the REST API, MCP asks for the podcaster's agreement to the Amazon Music and iHeartRadio terms before submitting to them.

The tools can't delete episodes, change billing or plans, manage team members, or change account settings. To remove an episode from listeners, set `private: true` with `update_episode`. Permanent deletion happens in Buzzsprout.

## Shared guidance

Read `buzzsprout://guidance` with MCP `resources/read` for shared terminology (downloads, date ranges, episode states, directory statuses) and links to Buzzsprout help articles. The resource is served as `text/plain` and needs the same authentication as the tools.

## Tools

The server describes each tool, with its full input schema, in `tools/list`. The tables below summarize them. "Required inputs" lists only the required ones; most tools accept optional inputs too.

### Podcasts

| Tool | What it does | Required inputs | Changes data |
| --- | --- | --- | --- |
| `list_podcasts` | List the podcasts the connected podcaster can access. | None | No |
| `update_podcast` | Change podcast details such as title, description, categories, or artwork. Admin or owner only. | `podcast_id` | Yes |
| `update_podcast_autocorrect` | Add, change, or remove the words Buzzsprout corrects in future transcripts. | `podcast_id`, `operations` | Yes |
| `get_embed_player` | Get the embed code for the podcast player or one published episode. | `podcast_id` | No |
| `get_upload_allowance` | Check how much upload time is left on the plan. | `podcast_id` | No |

### Episodes and media

| Tool | What it does | Required inputs | Changes data |
| --- | --- | --- | --- |
| `list_episodes` | List every episode of a podcast, in any state. | `podcast_id` | No |
| `get_episode` | Get one episode's details, schedule, and state. | `podcast_id`, `episode_id` | No |
| `create_episode` | Create a new episode as a private draft. | `podcast_id`, `request_id`, `title` | Yes |
| `update_episode` | Change an episode's details, or publish, schedule, or unpublish it. | `podcast_id`, `episode_id` | Yes |
| `import_episode_media` | Attach audio or video to an episode from a public link. | `podcast_id`, `episode_id`, `request_id`, `url`, `filename`, `content_type` | Yes |
| `start_episode_upload` | Start a direct audio or video upload and get upload URLs. | `podcast_id`, `episode_id`, `request_id`, `filename`, `content_type`, `byte_size` | Yes |
| `complete_episode_upload` | Finish a direct upload so Buzzsprout processes the file. | `podcast_id`, `episode_id`, `upload_id` | Yes |
| `abort_episode_upload` | Cancel an upload or link import that hasn't finished. | `podcast_id`, `episode_id`, `upload_id` | Yes |
| `import_episode_artwork` | Set an episode's artwork from a public image link. | `podcast_id`, `episode_id`, `request_id`, `url`, `filename`, `content_type` | Yes |
| `get_episode_processing_status` | Check whether an episode's media, transcript, and artwork are ready. | `podcast_id`, `episode_id` | No |

### Chapters

| Tool | What it does | Required inputs | Changes data |
| --- | --- | --- | --- |
| `get_episode_chapters` | Read an episode's chapters. | `podcast_id`, `episode_id` | No |
| `create_episode_chapter` | Add one chapter. | `podcast_id`, `episode_id`, `start_time` | Yes |
| `update_episode_chapter` | Change one chapter. | `podcast_id`, `episode_id`, `chapter_id` | Yes |
| `delete_episode_chapter` | Delete one chapter. | `podcast_id`, `episode_id`, `chapter_id` | Yes |
| `replace_episode_chapters` | Replace all of an episode's ordinary chapters at once. Their IDs and images are discarded; ad chapters are kept. | `podcast_id`, `episode_id`, `chapters` | Yes |

### Contributors

| Tool | What it does | Required inputs | Changes data |
| --- | --- | --- | --- |
| `list_contributors` | List a podcast's hosts and guests, or the ones credited on one episode. | `podcast_id` | No |
| `create_contributor` | Add a host or guest to the podcast. | `podcast_id`, `name`, `role` | Yes |
| `update_contributor` | Change a host or guest's details. | `podcast_id`, `contributor_id` | Yes |
| `delete_contributor` | Delete a host or guest and all their episode credits. | `podcast_id`, `contributor_id` | Yes |
| `add_episode_contributor` | Credit a host or guest on an episode. | `podcast_id`, `episode_id`, `contributor_id` | Yes |
| `remove_episode_contributor` | Remove a credit from one episode. | `podcast_id`, `episode_id`, `contributor_id` | Yes |

### Transcripts

| Tool | What it does | Required inputs | Changes data |
| --- | --- | --- | --- |
| `get_episode_transcript` | Read an episode's transcript. | `podcast_id`, `episode_id` | No |
| `search_podcast_transcripts` | Search for words or phrases across a podcast's transcripts. | `podcast_id`, `terms` | No |
| `update_episode_transcript` | Find and replace words in a transcript, with a preview first. | `podcast_id`, `episode_id`, `expected_version`, `changes` | Yes |
| `start_episode_transcript_upload` | Start uploading an edited transcript file. | `podcast_id`, `episode_id`, `expected_version`, `byte_size` | Yes |
| `complete_episode_transcript_upload` | Save an uploaded transcript file. | `podcast_id`, `episode_id`, `upload_id` | Yes |
| `replace_episode_transcript` | Replace the episode's custom transcript with SRT or HTML. A custom transcript in the other format is removed. Free plans can't create a new one. | `podcast_id`, `episode_id`, `expected_version`, `format`, `content` | Yes |
| `delete_episode_transcript` | Delete all of the episode's custom transcripts. The high-fidelity transcript is kept. | `podcast_id`, `episode_id`, `expected_version` | Yes |

### Podcast directories

| Tool | What it does | Required inputs | Changes data |
| --- | --- | --- | --- |
| `get_directory_listings` | See each directory's listing status, the listing checklist, and directory terms. | `podcast_id` | No |
| `submit_to_directories` | Submit the show to the directories the podcaster chooses. Amazon Music and iHeartRadio are sent only when they're listed in `accepted_terms`, after the podcaster has seen and agreed to their terms; otherwise nothing is submitted. Admin or owner only. | `podcast_id`, `directories` | Yes |

### Stats

| Tool | What it does | Required inputs | Changes data |
| --- | --- | --- | --- |
| `get_podcast_downloads` | Total downloads for a podcast between two dates. | `podcast_id`, `start_date`, `end_date` | No |
| `get_episode_downloads` | Download totals for chosen episodes between two dates. | `podcast_id`, `episode_ids`, `start_date`, `end_date` | No |
| `get_podcast_performance` | Daily downloads for the last 7, 30, or 90 days. | `podcast_id` | No |
| `get_episode_performance` | Compare episodes' downloads in their first 7, 30, or 90 days. | `podcast_id`, `episode_ids` | No |
| `get_podcast_audience` | All-time downloads by listening app, device, device type, country, or continent. Covers the latest 5 published episodes unless `episodes` is set (`latest_1`, `latest_10`, or `all`). | `podcast_id`, `dimension` | No |
| `get_video_performance` | All-time video downloads and YouTube views for the latest 5 published video episodes, or the number set in `episodes`. | `podcast_id` | No |
| `get_achievements` | Milestones the podcast has reached and progress toward the next ones. | `podcast_id` | No |

### Visual Soundbites

| Tool | What it does | Required inputs | Changes data |
| --- | --- | --- | --- |
| `open_visual_soundbite` | Open an interactive card in the chat for choosing a clip and its look. | `podcast_id` | No |
| `create_visual_soundbite` | Render the chosen clip as a video. | `podcast_id`, `episode_id`, `token`, `color`, `position` | Yes |
| `get_visual_soundbite_status` | Check a render and get the video links when it's ready. | `podcast_id`, `episode_id`, `render_id` | No |

### Support

| Tool | What it does | Required inputs | Changes data |
| --- | --- | --- | --- |
| `contact_support` | Send a message to Buzzsprout support. Limited to 3 messages per hour. | `podcast_id`, `message` | Yes |

### Response format

Successful results return JSON in a `text` content block, except transcript content, which comes back as an embedded HTML or Markdown resource. When `open_visual_soundbite` is given an `episode_id`, its text block is a short summary, and the data is in `structuredContent`. Always check `result.isError` before treating a result as a success.

### Downloads and dates

Download tools count downloads, not unique listeners or retention. Dates are `YYYY-MM-DD` strings in the podcast's time zone, and ranges include both `start_date` and `end_date`.

`get_episode_downloads` leaves out episodes with zero downloads. A valid episode missing from a successful response had 0 downloads in that range.

### Retrying writes

`create_episode`, `start_episode_upload`, `import_episode_media`, and `import_episode_artwork` take a `request_id`. Send the same `request_id` when retrying, so a repeated call doesn't do the work twice. Transcript edits take an `expected_version` from the latest read, and are refused if the transcript changed since.

## Errors and limits

* Missing or invalid tool inputs return a tool error: `result.isError` is `true`, with a text message.
* Unknown podcasts and podcasts the podcaster can't access get the same not-found error, usually `Podcast not found`, so the message never shows whether the podcast exists.
* Unexpected server failures can return a JSON-RPC error with the message `Internal error`.
* Requests without a valid token for the MCP endpoint, including expired or revoked tokens, return HTTP `401` with a `WWW-Authenticate` header pointing to `https://www.buzzsprout.com/.well-known/oauth-protected-resource/mcp` for OAuth discovery.
* MCP requests are limited to 60 per minute per authorization value, or per IP address without one. Over the limit, the server returns HTTP `429` with a `Retry-After: 60` header and JSON-RPC error code `-32029`. The error's `data` is `{"code": "rate_limited", "retry_after_seconds": 60, "request_applied": false}`. Wait that long, then retry the same call with the same arguments.
* `contact_support` has its own limit of 3 messages per hour per podcaster.
