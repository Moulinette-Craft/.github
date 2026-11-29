# Integrating a platform with Moulinette Cloud

This document is for developers who want to integrate Moulinette Cloud into a platform other than FoundryVTT or Owlbear Rodeo (VTT, desktop application, prep tool, etc.). It describes API v2, the one used by both existing clients.

## 1. Summary

Moulinette Cloud is a catalog of media for tabletop role-playing games (maps, images, sounds, PDFs, FoundryVTT documents). You integrate with it through an HTTP/JSON API. There is no SDK to install and no API key: users are identified by a **session**, an identifier that your client generates and that the user validates by signing in with Patreon.

### Workflow

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant C as Your client
    participant M as Moulinette (API v2)
    participant O as Patreon
    participant S as Storage (Azure / CDN)

    rect rgb(240, 240, 240)
    Note over U,O: Sign-in
    C->>C: Generate a session identifier (26 characters)
    C->>U: Open the OAuth page (state = session)
    U->>O: Grant access
    O->>M: Callback (code, state)
    M->>M: Store the session
    loop Every 2 s, up to 120 s
        C->>M: GET /session/valid
        M-->>C: valid: true or false
    end
    C->>M: GET /user
    M-->>C: Profile, access rights, possibly a new guid
    end

    rect rgb(240, 240, 240)
    Note over C,S: Usage
    C->>M: POST /search
    M-->>C: Facets and assets (100 per page)
    C->>S: Thumbnails and previews
    U->>C: Choose an asset
    C->>M: GET /asset/{id}
    M-->>C: Signed URLs, valid for 1 hour
    C->>S: Download the file and its dependencies
    C->>C: Import the media into the platform
    end
```

| Step | What the client does | Reference |
|---|---|---|
| 1. Connect | Generates a session, opens the OAuth page, polls the server until the session is valid | [§3](#3-authentication) |
| 2. Load the profile | Calls `GET /user` and stores `guid` if one is returned | [§3.4](#34-session-rotation) |
| 3. Search | Calls `POST /search`, page by page, with the facets it needs | [§6.3](#63-post-search) |
| 4. Display | Builds the preview URL based on the `perms` field | [§5](#5-building-file-urls) |
| 5. Resolve | Calls `GET /asset/{id}` when the user chooses an asset | [§6.4](#64-get-assetid) |
| 6. Import | Downloads the bytes and stores them in the platform, without keeping the signed URL | [§7](#7-importing-an-asset) |

### Before you start

1. **The session identifier is exactly 26 characters long.** Signing in fails with any other length.
2. **The server replaces the session identifier about every 24 hours.** A client that ignores the new `guid` signs its user out.
3. **Signed URLs expire.** Download the file; never link to it from a scene or a document.
4. **Errors may return HTML.** Check the HTTP status before parsing the JSON.
5. **Contact Moulinette before you publish your integration.** The existing OAuth client ID belongs to Moulinette ([Discord](https://discord.gg/xg3dcMQfP2)).

### Table of contents

1. [Summary](#1-summary)
2. [Concepts](#2-concepts)
3. [Authentication](#3-authentication)
4. [API conventions](#4-api-conventions)
5. [Building file URLs](#5-building-file-urls)
6. [API reference](#6-api-reference)
7. [Importing an asset](#7-importing-an-asset)
8. [Sample client](#8-sample-client)
9. [Checklist](#9-checklist)

---

## 2. Concepts

| Term | Meaning |
|---|---|
| **Creator** | The author of the media. Filters use the display name (`"Tom Cartos"`); storage paths use `creator_ref` (`"animatedmaps"`). |
| **Pack** | A set of assets published by a creator. Identified by `pack_ref` (integer). |
| **Asset** | A file in a pack. Identified by `_id` (integer). |
| **Session** | The 26-character identifier that represents the signed-in user, also called `guid`. The value `anonymous` stands for a visitor who is not signed in. |
| **Dependency** | A file referenced by a FoundryVTT document (JSON) with the `#DEP#` prefix. |

### Asset types

| Value | Type | Format | Usable outside FoundryVTT |
|---|---|---|---|
| `1` | Scene | FoundryVTT JSON + dependencies | Background image or video, to be extracted ([§7.2](#72-scene)) |
| `2` | Map | Image or video | Yes |
| `3` | Image | Image or video | Yes |
| `4` | PDF | `.pdf` | Yes |
| `5` | Actor | FoundryVTT JSON | Needs conversion |
| `6` | Item | FoundryVTT JSON | Needs conversion |
| `7` | Audio | `.ogg`, `.mp3` | Yes |
| `8` | JournalEntry | FoundryVTT JSON | Needs conversion |
| `9` | Playlist | FoundryVTT JSON | Needs conversion |
| `10` | Macro | FoundryVTT JSON | No |
| `11` | RollTable | FoundryVTT JSON | Needs conversion |
| `12` | Adventure | FoundryVTT JSON | No |
| `98` | ScenePacker | FoundryVTT Scene Packer module | No |

Images and videos are usually `.webp`, `.webm` or `.mp4`. Maps and images are told apart by file dimensions, so a large illustration may be classified as a Map.

> Type `2` groups Map, Scene and ScenePacker, both when searching and when counting types. Other types are not grouped: `1` returns scenes only.

### Access rights

The server computes access rights. The client only reads the numeric `perms` field in the results:

| `perms` | Meaning | Downloadable |
|---|---|---|
| `0` | Free pack, accessible | Yes |
| `1` | Paid pack, accessible | Yes |
| `-1` | Preview only | No |

To access a pack, the user must meet two conditions:

1. **Support Moulinette**, through Patreon, a Stripe subscription or a gift. This condition does not apply on Tuesdays (server time), nor to packs from the `moulinette` creator.
2. **Be entitled to the pack**: free pack, purchased pack, or the appropriate support level (Patreon tier, gift). The creator may also require a minimum total amount or duration of support.

An `anonymous` visitor has no access rights: all their results have `perms = -1`, including free packs.

---

## 3. Authentication

### 3.1 Generate the session

Generate 26 alphanumeric characters with a cryptographic random generator. Create a new identifier for each sign-in.

The identifier is a **secret**: it is all that is needed to act on behalf of the user. Keep it private (local storage, GM-only setting) and never put it in state shared between players. Because it appears in the URL of `GET` requests, mask it in your logs.

### 3.2 Open the OAuth page

Open the URL in a browser or a new tab. Encode all parameters.

| Parameter | Value |
|---|---|
| URL | `https://www.patreon.com/oauth2/authorize` |
| `response_type` | `code` |
| `client_id` | `K3ofcL8XyaObRrO_5VPuzXEPnOVCIW3fbLIt6Vygt_YIM6IKxA404ZQ0pZbZ0VkB` |
| `redirect_uri` | `https://assets.moulinette.cloud/patreon/callback` |
| `scope` | `identity identity.memberships` |
| `state` | session identifier |

The `client_id` and `redirect_uri` go together: the server itself exchanges the code for a token. You cannot redirect the user back to your application, and your client handles no OAuth secret. After signing in, the user sees a page asking them to close the tab.

### 3.3 Wait for validation

Poll [`GET /session/valid`](#61-get-sessionvalid) every 2 seconds, for up to 120 seconds (the values used by the existing clients). Treat anything other than `200` with `"valid": true` as "not ready yet". If the user denies authorization, the client is not notified: the wait simply times out.

Wait until the session is valid before using it for other calls.

### 3.4 Session rotation

| Duration | Rule |
|---|---|
| 24 h | After this time, the server replaces the identifier with a new one and deletes the old one. |
| 30 d | The session expires. The user must sign in again. |
| 6 min | How long the server caches the profile and access rights. |

**Any** authenticated call can trigger the replacement, but only `GET /user` returns the new identifier, in the `guid` field. That field remains available through the old identifier for the 6 minutes of the cache; after that, the session is lost.

Rules to follow:

- On startup, call `GET /user?force=0` **first**, on its own, and wait for the response.
- If the response contains `guid`, store it immediately and use it for all subsequent calls.
- If the application stays open, call `GET /user?force=0` again at least every 5 minutes while it is active.
- Do not call `force=1` in parallel with other requests: `force=1` bypasses the cache, and therefore the `guid` it holds.

### 3.5 Recognize a signed-in user

| `GET /user` response | State |
|---|---|
| `{}` | Identifier of the wrong length, or `anonymous` |
| Without `fullName` | Unknown or expired session, or revoked Patreon token: offer to sign in again |
| With `fullName` | Signed in |

An unknown session does **not** return an error: the response has status `200` and contains `packs`. Do not rely on the status or on the presence of `packs`.

### 3.6 Session limit

The number of simultaneous sessions depends on the user's support for Moulinette: 1 without support, then 3 (*Dwarf miner*), 5 (*blacksmith*), 10 (*goldsmith*), 20 (*goldsmith II*), 30 (*goldsmith III*), 50 (*noble*). Beyond that, the oldest sessions are deleted. A user without support who signs in to your client may therefore be signed out of FoundryVTT.

### 3.7 Sign out

There is no sign-out API. Delete the local identifier, clear your caches and go back to `anonymous`.

---

## 4. API conventions

| Item | Value |
|---|---|
| Base URL | `https://assets.moulinette.cloud/api/v2` |
| Format | JSON, UTF-8 encoded |
| Headers | `Accept: application/json` and `Content-Type: application/json` |
| Session (GET) | `?session=<id>` parameter |
| Session (POST) | `scope.session` field |
| CORS | allowed for all origins |
| HTTP cache | disabled by the server |

There is no `Authorization` header. Always send the session as a string (`"anonymous"` by default): `null` causes a `500` error.

### `scope` object

```json
{ "session": "<id or anonymous>", "mode": "cloud-all" }
```

| `mode` | Content |
|---|---|
| `cloud-all` | The whole catalog, including inaccessible assets (`perms = -1`) |
| `cloud-accessible` | Accessible assets, including free ones |
| `cloud-supported` | Accessible assets, excluding free packs |

### Errors

| Status | Cause | Body |
|---|---|---|
| `400` | Missing or invalid required parameter | HTML (JSON for `/gameicons/download`) |
| `403` | Access denied (`/scenepacker-assets`) | `[]` |
| `404` | Unknown resource or route | HTML, or `[]` for `/scenepacker-assets` |
| `500` | Internal error, including some parameters of the wrong type | HTML |

Missing access rights generally do **not** produce an error: the response has status `200`, with an empty list or without the download fields.

### Good practices

The application defines no quota, but facets are expensive. Debounce user input, avoid parallel searches, and only request a facet if it may have changed ([§6.3](#63-post-search)).

---

## 5. Building file URLs

| Name | URL | Access |
|---|---|---|
| `STORAGE` | `https://mttestorage.blob.core.windows.net/` | Signed URL |
| `STORAGE_PRIVATE` | `https://mttecloudstorage.blob.core.windows.net/` | Signed URL |
| `PREVIEWS` | `https://moulinette-previews.nyc3.cdn.digitaloceanspaces.com/` | Public |

In this table, `basepath` is `filepath` without its extension.

| Need | URL | Validity |
|---|---|---|
| Thumbnail, `perms >= 0`, except audio | `STORAGE` + `{pack.creator_ref}/{pack.path}/{thumb}` | 1 h |
| Watermarked thumbnail, `perms = -1` | `PREVIEWS` + `{pack.creator_ref}/{pack.path}/{basepath}.webp` | Unlimited |
| Audio sample | `PREVIEWS` + `{pack.creator_ref}/{pack.path}/{basepath}.ogg` | Unlimited |
| Full file (`/asset/{id}`) | `{base_url}/{file_url}` | 1 h |
| Dependency (`/asset/{id}`) | `{base_url}/{deps[i]}` | 1 h |
| Soundpad sound | `STORAGE` + `{pack.creator_ref}/{pack.path}/{uri}` | 1 h |
| Private file | `{pack.path}/{path}?{pack.sas}` | 24 h |

- **Thumbnails.** 400 × 400 px for maps and 200 × 200 px for images, padded with transparency. Use `main_color` as the background color. Some assets have no thumbnail: provide a placeholder.
- **Audio samples.** 15 seconds, starting at the 30-second mark, in `.ogg` whatever the original format. They only exist if the duration is at least 45 seconds. Below that, play the full file if the asset is accessible.
- **CORS.** Azure storage allows reads from any origin. The `PREVIEWS` CDN returns no CORS header: use `<img>` or `<audio>` without the `crossorigin` attribute, rather than `fetch`, a canvas you need to read back, or a WebGL texture.

### Encoding

`thumb`, `file_url`, `uri` and the items in `deps` are **unencoded** paths followed by an **already encoded** signature (`path/my file.webp?se=...&sig=...`). Names often contain spaces, apostrophes, `&` or parentheses. Encode each path segment and leave the signature unchanged:

```ts
function storageUrl(base: string, pathAndQuery: string): string {
  const i = pathAndQuery.lastIndexOf("?");
  const path = i < 0 ? pathAndQuery : pathAndQuery.slice(0, i);
  const query = i < 0 ? "" : pathAndQuery.slice(i);
  const encoded = path.split("/").map(encodeURIComponent).join("/");
  return `${base.replace(/\/+$/, "")}/${encoded}${query}`;
}
```

---

## 6. API reference

All paths are relative to `https://assets.moulinette.cloud/api/v2`.

| Method and path | Purpose |
|---|---|
| [`GET /session/valid`](#61-get-sessionvalid) | Check the sign-in |
| [`GET /user`](#62-get-user-and-get-userpacks) | Profile and access rights |
| [`GET /user/packs`](#62-get-user-and-get-userpacks) | Accessible packs |
| [`POST /search`](#63-post-search) | **Paginated search, with facets** |
| [`GET /asset/{id}`](#64-get-assetid) | **Details and download URLs** |
| [`POST /assets`, `/creators`, `/packs`](#65-post-assets-creators-and-packs) | Simplified variants of the search |
| [`POST /all-assets`](#66-post-all-assets) | Full accessible catalog |
| [`POST /private-assets`](#67-post-private-assets) | The user's private files |
| [`GET /soundpads/sounds/{creator}`](#68-get-soundpadssoundscreator) | Sounds for soundpads |
| [`POST /gameicons/download`](#69-post-gameiconsdownload) | SVG icon from game-icons.net |
| [`POST /scenepacker-assets/{packId}`](#610-post-scenepacker-assetspackid) | Scene Packer files (FoundryVTT) |
| [`GET /check`](#611-get-check) | Service status |

The server's other routes are internal or inherited from earlier versions: do not rely on them.

### 6.1 `GET /session/valid`

Tells whether the user has completed the sign-in.

| Parameter | Required | Description |
|---|---|---|
| `session` | Yes | Session identifier |
| `source` | Yes | `patreon` |

```json
{ "valid": true }
```

- Use it only while signing in: this route does not check the 30-day expiry. To get the state of a session, use `GET /user`.
- Treat any error as `false`.

### 6.2 `GET /user` and `GET /user/packs`

| Parameter | Required | Description |
|---|---|---|
| `session` | Yes | Session identifier |
| `force` | No | `1` to recompute access rights without the 6-minute cache ("Refresh" button) |

Sample `/user` response (fictitious values):

```json
{
  "id": 1234567,
  "user_id": 1234567,
  "fullName": "Jane Doe",
  "vanity": "janedoe",
  "patron": "Dwarf blacksmith",
  "platinum": false,
  "pledges": [
    { "id": "5431601", "vanity": "moulinette", "pledge": "Dwarf blacksmith", "paid": 60.0, "since": "2025-01-10T00:00:00.000+00:00", "days": 320 }
  ],
  "gifts": [{ "id": 5431600, "vanity": "moulinette", "tier": "Dwarf miner" }],
  "purchased": ["832"],
  "packs": { "42": 0, "9577": 1 },
  "guid": "0a1b2c3d4e5f60718293a4b5c6"
}
```

| Field | Description |
|---|---|
| `fullName` | Name to display |
| `vanity` | Public Patreon name, may be `null` |
| `patron` | Moulinette support tier. Absent if the user does not support Moulinette. |
| `pledges` | Active support (Patreon, plus Stripe for Moulinette). `paid` is in US dollars. |
| `gifts` | Gifted access |
| `purchased` | Identifiers of purchased packs |
| `packs` | Accessible packs: `{ "<pack_ref>": 0 (free) or 1 (paid) }` |
| `guid` | **New session identifier to store**, if present |

All fields are optional ([§3.5](#35-recognize-a-signed-in-user)). Ignore any field not listed here.

`GET /user/packs?session=<id>` returns only the `packs` object. This route fails (`500`) with `anonymous`: prefer `/user`.

### 6.3 `POST /search`

Main route. Returns 100 assets per page and, on request, the facets needed to build filters.

```json
{
  "scope": { "session": "anonymous", "mode": "cloud-all" },
  "type": 2,
  "searchTerms": "tavern",
  "wholeWord": false,
  "creator": "Animated Dungeon Maps",
  "pack": "9577",
  "folder": null,
  "page": 0,
  "facets": { "types": true, "creators": true, "packs": true, "folders": false }
}
```

| Field | Type | Description |
|---|---|---|
| `scope` | object | **Required**, including `mode` ([§4](#4-api-conventions)) |
| `type` | integer or `null` | **Required key.** With `null`, only the `types` facet is computed: the response contains no `assets`. |
| `searchTerms` | string | Space-separated words, all required |
| `wholeWord` | boolean | `false`: words starting with the term. `true`: exact words. |
| `creator` | string | Exact display name, as returned by the facet |
| `pack` | **string** | One or more `pack_ref` separated by `;` (`"9577;9578"`). A number causes a `500` error. A non-numeric string filters by name prefix. |
| `folder` | string | Beginning of the path within the pack |
| `page` | integer | Starts at `0` |
| `facets` | object | Facets to compute |

The search covers the file path without its extension, split into words. It covers neither the pack name nor the creator name. Single-character words are not indexed.

Sample response (excerpt from a real search):

```json
{
  "types": [{ "_id": 2, "total_assets": 2896 }, { "_id": 7, "total_assets": 211 }],
  "creators": [{ "name": "Animated Dungeon Maps", "total_assets": 490 }],
  "packs": [{ "pack_ref": 832, "name": "01 Floating tavern", "creator": "Tactical Master", "total_assets": 4 }],
  "assets": [
    {
      "_id": 6826,
      "type": 2,
      "filepath": "ADMaps_LEGENDARY TAVERN 1st Floor HD - GRIDDED.webp",
      "filesize": 137296,
      "perms": -1,
      "pack_ref": 9577,
      "pack": {
        "name": "221 - Legendary Tavern Top Floor",
        "creator": "Animated Dungeon Maps",
        "creator_ref": "animatedmaps",
        "path": "221._Legendary_Tavern._Top_Floor"
      },
      "main_color": "32251F",
      "size": { "width": 1920, "height": 1080 },
      "assetpath": "animatedmaps/221-legendary-tavern-top-floor-9577/admaps-legendary-tavern-1st-floor-hd-gridded-webp"
    }
  ]
}
```

#### Asset fields

| Field | Description |
|---|---|
| `_id`, `type`, `filepath`, `filesize` | Identifier, type, path within the pack, size in bytes |
| `perms` | `0`, `1` or `-1` ([§2](#access-rights)) |
| `pack_ref`, `pack` | The asset's pack, with the parts needed to build URLs |
| `thumb` | Signed thumbnail. Present only if `perms >= 0`. |
| `assetpath` | Readable path, for information only. Not used for downloading. |
| `main_color` | Dominant color in hexadecimal, without `#` (images and scenes) |
| `size` | `{ width, height }` in pixels (images and scenes) |
| `scene` | Optional scene attributes: `hasWalls`, `hasLights`, `hasTokens`, `hasSounds`, `hasNotes`, `hasDrawings`, `hasTiles`, and `width` / `height` in grid cells |
| `audio` | `{ duration }` in seconds; sometimes `title`, `bitrate`, `genre`, `name`, `nameAlt`, `categ`, `order` |
| `pdf` | `{ pages }` |

Metadata (`main_color` and the fields after it) may be missing. There is generally no `name` field: derive the name from `filepath`. For a scene, `filesize` includes the background image.

#### Facets

| Facet | Scope |
|---|---|
| `types` | Terms and mode. Maps, scenes and ScenePacker are added up under `2`. |
| `creators` | Terms, mode and type. The `creator` filter is not applied. |
| `packs` | Same, limited to `creator` if provided |
| `folders` | Selected pack and creator. List of paths, to be requested for a pack. |

The `packs` key may also be present when only `creators` is requested. The existing clients merge packs from the same creator whose names differ only by a ` 4K` or ` HD` suffix, joining their `pack_ref` values with `;`.

| What changed | Facets to request |
|---|---|
| Terms, mode or type | `types`, `creators`, `packs` |
| Creator | `packs` |
| Pack | `folders` |
| Page | none |

#### Pagination

The response does not give the total. Request subsequent pages until you receive `"assets": []`. A page may contain fewer than 100 assets without being the last one. If you discard some types (ScenePacker, for example), a page may become empty after your own filtering: continue with the next one.

### 6.4 `GET /asset/{id}`

Returns the details of an asset and, if the user is entitled to it, the download URLs.

| Parameter | Required | Description |
|---|---|---|
| `id` (path) | Yes | The asset's `_id` |
| `session` | No | Session identifier (`anonymous` by default) |

Sample response for an accessible asset (signatures shortened):

```json
{
  "_id": 6825,
  "type": 1,
  "filepath": "ADMaps_LEGENDARY TAVERN 2nd Floor HD - Gridless.json",
  "filesize": 64413086,
  "creator": "Animated Dungeon Maps",
  "creator_url": "https://www.patreon.com/animatedmaps",
  "pack": "221 - Legendary Tavern Top Floor",
  "pack_ref": 9577,
  "perms": {
    "isFree": false,
    "tiers": [{ "id": "5468440", "title": "Extra ", "amount": 13.0 }]
  },
  "main_color": "3E2B22",
  "scene": {},
  "size": { "width": 1920, "height": 1080 },
  "base_url": "https://mttestorage.blob.core.windows.net/animatedmaps/221._Legendary_Tavern._Top_Floor",
  "file_url": "ADMaps_LEGENDARY TAVERN 2nd Floor HD - Gridless.json?se=...&sig=...",
  "deps": ["webm/background.webm?se=...&sig=..."]
}
```

| Field | Description |
|---|---|
| `base_url`, `file_url` | **Present only if the user has access to the asset.** Signature valid for 1 hour. |
| `deps` | Signed dependencies, for accessible `.json` files |
| `creator_url` | The creator's page, to offer when the asset is not accessible |
| `perms` | Tiers giving access to the pack (amounts in US dollars) |

> The format differs from `/search`: here `pack` and `creator` are strings, and `perms` is an object. To know whether the asset can be downloaded, test for the presence of `base_url`.

An unknown asset returns `404`.

### 6.5 `POST /assets`, `/creators` and `/packs`

Same body as `/search`, but `type` must be a non-zero integer. The `facets` field is ignored by `/creators` and `/packs`, which set their own.

| Route | Response |
|---|---|
| `/assets` | Array of assets, in the same format as `/search` |
| `/creators` | `[{ "name": "Tom Cartos", "assets": 2 }]` |
| `/packs` | `[{ "pack_ref": 7966, "name": "Astral Fishing Rewards", "assets": 2 }]` |

A single call to `/search` with facets is preferable to these three calls.

### 6.6 `POST /all-assets`

Returns all accessible assets at once, for local searching. The response can be very large.

```json
{ "scope": { "session": "<id>", "mode": "cloud-accessible" } }
```

`mode` is required. `cloud-supported` excludes free packs; other values return all accessible assets.

```json
{
  "packs": {
    "9577": { "name": "...", "creator": "...", "creator_ref": "animatedmaps", "path": "...", "sas": "se=...&sig=..." }
  },
  "assets": [
    { "_id": 6826, "pack_ref": 9577, "type": 2, "filepath": "...", "filesize": 137296, "perms": 1, "meta": {}, "size": { "width": 1920, "height": 1080 } }
  ]
}
```

- Assets have neither `pack` nor `thumb`. Look up the pack with `packs[pack_ref]` and build the thumbnail: `STORAGE` + `{creator_ref}/{path}/{basepath}_thumb.webp?{sas}`.
- `meta` is always empty: metadata is at the root of the asset.
- The response is cached for 24 hours per session and mode. New support or a new purchase may therefore not show up right away, and `sas` (valid for 24 hours when created) may be close to expiring.
- To download a file, always call `/asset/{id}`.

### 6.7 `POST /private-assets`

Returns the files the user has uploaded to Moulinette Cloud themselves. Requires *Dwarf blacksmith* support for Moulinette or higher; otherwise the response is `[]`.

```json
{ "scope": { "session": "<id>" } }
```

```json
[
  {
    "publisher": "My Publisher",
    "website": "",
    "packs": [
      {
        "id": 12,
        "name": "My Pack",
        "path": "https://mttecloudstorage.blob.core.windows.net/user1234567/my-pack",
        "license": "© My Publisher",
        "licenseUrl": "",
        "url": "",
        "sas": "se=...&sig=...",
        "deps": [],
        "showCase": false,
        "assets": [
          "tokens/goblin.webp",
          { "type": "scene", "name": "Cave", "path": "cave.json", "img": "cave.webp", "deps": ["cave.webp"] }
        ]
      }
    ]
  }
]
```

An asset is either a **string** (a path; derive the type from the extension) or an **object** with `type` (`scene`, `img`), `path`, `name`, `img` and, for a scene, `deps`. Ignore unknown types.

- File: `{pack.path}/{path}?{pack.sas}`
- Thumbnail: `{pack.path}/{path without extension}_thumb.webp?{pack.sas}` (based on `img` for an object)
- These assets have no identifier and do not go through `/asset/{id}`. `pack.id` may be an integer or a string.

### 6.8 `GET /soundpads/sounds/{creator}`

Returns all accessible sounds from a creator at once, excluding free packs.

| Parameter | Required | Description |
|---|---|---|
| `creator` (path) | Yes | `Tabletop Audio` or `Michael Ghelfi`, to be encoded. Any other value returns `[]`. |
| `session` | No | Session identifier. Without a valid session: `[]`. |

```json
[
  {
    "_id": 1001,
    "filepath": "Alien Starship/wind_interior.ogg",
    "perms": 1,
    "uri": "Alien Starship/wind_interior.ogg?se=...&sig=...",
    "pack": { "pack_ref": 55, "creator_ref": "tabletopaudio", "path": "..." },
    "audio": { "duration": 12.5, "title": "Wind Interior", "categ": ["B/G"], "order": 642 }
  }
]
```

Conventions of the existing clients, to follow if you want the same presentation:

- Group by the last folder in the path; filter by `audio.categ`.
- A file at the root is a variant of the sound whose name has the same prefix (before the first `_`).
- A sound whose path contains `loop` is looped by default.

> **Tabletop Audio license.** The $3 tier (`pledge.id = "362212"`) only allows listening, not downloading, unless the user also has one of the tiers `362213` to `362216`. The server does not enforce this rule: your client must. See [tabletopaudio.com/about](https://tabletopaudio.com/about.html).

URLs expire after 1 hour: reload the list during long game sessions.

### 6.9 `POST /gameicons/download`

Relay to download an icon from [game-icons.net](https://game-icons.net), which does not allow direct calls from a browser. No session required.

```json
{ "url": "1x1/lorc/dragon-head" }
```

Despite its name, `url` expects the icon's **identifier** (letters, digits, `/` and `-`), not a full URL.

The response is the SVG source (white on black), served as `text/html`. If the icon does not exist, the status is still `200` and the body is an HTML page: check that the content starts with `<svg`. An identifier in an invalid format returns `400`.

### 6.10 `POST /scenepacker-assets/{packId}`

Intended for the FoundryVTT Scene Packer module. `packId` is the `pack_ref`; the body contains `scope.session`. The response maps each file in the pack to a signed URL valid for 1 hour:

```json
{ "mtte.json": "https://...", "data/assets/map.webp": "https://..." }
```

Returns `[]` without a session, `403` without access and `404` if the pack is unknown.

---

## 7. Importing an asset

### 7.1 Single file

For maps, images, sounds and PDFs:

1. Call `GET /asset/{id}` when the user takes the action.
2. If `base_url` is absent, offer to open `creator_url`.
3. Download `{base_url}/{file_url}`. If it fails, call `/asset/{id}` again to get a new signature.
4. Store the bytes in your platform.

To avoid duplicates, use `creator_ref`, the pack and `filepath` as the storage key, without the signature.

### 7.2 Scene

The file is a FoundryVTT document. To keep only the background image or video:

1. Download the JSON (`{base_url}/{file_url}`).
2. Read the background, depending on the FoundryVTT version: `img` (v9 and earlier), `background.src` (v10 and later), or the first `levels[].background.src` (scenes with levels).
3. Remove the `#DEP#` prefix.
4. Find the item in `deps` whose path, before `?`, is identical.
5. Download `{base_url}/{dep}`. The background may be a video (`.webm`, `.mp4`).

### 7.3 Other FoundryVTT documents

Download all the `deps`, then replace each `#DEP#` in the JSON with the location of your copies. The structure of the document depends on the FoundryVTT version and the game system.

---

## 8. Sample client

Minimal TypeScript example, for browsers. `storageUrl` is defined in [§5](#encoding).

```ts
const SERVER = "https://assets.moulinette.cloud";
const API = `${SERVER}/api/v2`;
const PATREON_CLIENT_ID = "K3ofcL8XyaObRrO_5VPuzXEPnOVCIW3fbLIt6Vygt_YIM6IKxA404ZQ0pZbZ0VkB";

let session = localStorage.getItem("moulinette:session") ?? "anonymous";

function saveSession(id: string): void {
  session = id;
  localStorage.setItem("moulinette:session", id);
}

async function api(path: string, body?: unknown): Promise<any> {
  const res = await fetch(`${API}${path}`, {
    method: body === undefined ? "GET" : "POST",
    headers: { Accept: "application/json", "Content-Type": "application/json" },
    body: body === undefined ? undefined : JSON.stringify(body),
  });
  if (!res.ok) throw new Error(`Moulinette: HTTP ${res.status}`);
  return res.json();
}

function newSessionId(): string {
  const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
  return Array.from(crypto.getRandomValues(new Uint8Array(26)), (b) => chars[b % chars.length]).join("");
}

// 1. Sign-in
async function connect(): Promise<boolean> {
  const id = newSessionId();
  window.open("https://www.patreon.com/oauth2/authorize?" + new URLSearchParams({
    response_type: "code",
    client_id: PATREON_CLIENT_ID,
    redirect_uri: `${SERVER}/patreon/callback`,
    scope: "identity identity.memberships",
    state: id,
  }), "_blank");

  for (let i = 0; i < 60; i++) {
    await new Promise((resolve) => setTimeout(resolve, 2000));
    const res = await api(`/session/valid?session=${id}&source=patreon`).catch(() => null);
    if (res?.valid) {
      saveSession(id);
      return true;
    }
  }
  return false;
}

// 2. Profile: call this first on startup
async function loadUser(): Promise<any | null> {
  const user = await api(`/user?session=${encodeURIComponent(session)}&force=0`);
  if (user.guid) saveSession(user.guid);
  return user.fullName ? user : null;
}

// 3. Search
async function searchMaps(searchTerms: string, page = 0): Promise<any> {
  const first = page === 0;
  return api("/search", {
    scope: { session, mode: "cloud-all" },
    type: 2,
    searchTerms,
    page,
    facets: { types: first, creators: first, packs: first },
  });
}

// 4. Preview
function previewUrl(asset: any): string {
  const folder = `${asset.pack.creator_ref}/${asset.pack.path}`;
  const audio = asset.type === 7;
  if (!audio && asset.perms >= 0 && asset.thumb) {
    return storageUrl("https://mttestorage.blob.core.windows.net", `${folder}/${asset.thumb}`);
  }
  const base = asset.filepath.replace(/\.[^/.]+$/, "");
  return storageUrl("https://moulinette-previews.nyc3.cdn.digitaloceanspaces.com",
    `${folder}/${base}.${audio ? "ogg" : "webp"}`);
}

async function get(url: string): Promise<Response> {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`Download: HTTP ${res.status}`);
  return res;
}

// 5. Download (null: no access)
async function download(assetId: number): Promise<Blob | null> {
  const asset = await api(`/asset/${assetId}?session=${encodeURIComponent(session)}`);
  if (!asset.base_url) return null;

  let target: string = asset.file_url;
  if (asset.type === 1) {
    const scene = await (await get(storageUrl(asset.base_url, target))).json();
    const src: string | undefined =
      scene.img ||
      scene.background?.src ||
      scene.levels?.find((l: any) => l.background?.src)?.background.src;
    const path = src?.replace("#DEP#", "");
    const dep = asset.deps?.find((d: string) => d.slice(0, d.lastIndexOf("?")) === path);
    if (!dep) throw new Error("Scene background not found");
    target = dep;
  }
  return (await get(storageUrl(asset.base_url, target))).blob();
}
```

---

## 9. Checklist

- [ ] Moulinette has been told about the integration.
- [ ] The session identifier is 26 characters long, random, and kept private.
- [ ] `GET /user` is the first call on startup, and `guid` is stored.
- [ ] An expired session (`fullName` absent) leads to an offer to sign in again.
- [ ] The HTTP status is checked before parsing the JSON.
- [ ] Facets are only requested when needed, and user input is debounced.
- [ ] Pagination stops on an empty page received from the server.
- [ ] Previews work for `perms = -1` and for `perms >= 0`.
- [ ] Files are copied into the platform, with no persistent signed URL.
- [ ] Paths containing spaces, `&`, `#` or apostrophes are encoded.
- [ ] Locked assets point to the creator's page.
- [ ] The Tabletop Audio license rule is enforced.
