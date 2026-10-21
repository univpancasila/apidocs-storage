# Storage UP — API Documentation

**Storage UP** (UP = *Universitas Pancasila*) is a centralized file‑storage service. Any
Universitas Pancasila application can keep its files on this service instead of on its own
server. Each consuming application gets an **API key** that is bound to one storage
**category** (folder). All uploads, downloads, and deletes stay in that category.

- **Production base URL:** `https://storage.univpancasila.ac.id`
- **API versions:** `/api/v2` (recommended) and `/api/v1` (supported)
- **Authentication:** `Api-key` request header
- **Official Laravel client (facade):** <https://github.com/univpancasila/storage-up>
- **Example integration:** <https://github.com/univpancasila/storage-up-example>

> This document describes the **raw HTTP API**. If you use Laravel, use the
> [`univpancasila/storage-up`](https://github.com/univpancasila/storage-up) facade. It wraps
> these endpoints. See [Using the Laravel facade](#using-the-laravel-facade).

---

## Table of contents

1. [Concepts](#concepts)
2. [API versions](#api-versions)
3. [Authentication](#authentication)
4. [Conventions](#conventions)
5. [Endpoints](#endpoints)
   - [Upload a file](#1-upload-a-file)
   - [Download a file](#2-download-a-file)
   - [Download a thumbnail](#3-download-a-thumbnail)
   - [Delete a file](#4-delete-a-file)
6. [Public signed URLs](#public-signed-urls)
7. [Range requests (v2)](#range-requests-v2)
8. [File constraints](#file-constraints)
9. [Error responses](#error-responses)
10. [Migrating from v1 to v2](#migrating-from-v1-to-v2)
11. [Using the Laravel facade](#using-the-laravel-facade)
12. [Quick reference](#quick-reference)

---

## Concepts

| Term | Meaning |
|------|---------|
| **Category** | A named storage folder on the service. Each category has its own `path` on disk and its own API key. An administrator creates and manages categories in the Storage UP admin backend. |
| **API key** | A secret string bound to exactly one category. Every API request must send it in the `Api-key` header. The key identifies the caller and selects the target category. |
| **File** | A stored object. Each file has a `fileId` (ULID), a generated `fileName`, a MIME type, and belongs to one category. |
| **Thumbnail** | An optional 150×150 image (aspect ratio kept). The service makes it on upload **only** when the category has `create_thumbnail` enabled and the file is JPEG or PNG. |
| **Signed URL** | A public link to a file or thumbnail, protected by a signature. It does **not** need an API key. The upload endpoint returns it. |

There is no self‑service signup. To get an API key, ask an administrator to create a storage
category for your application in the Storage UP admin panel. The administrator gives you the
generated key.

---

## API versions

There are two versions. They have the same request and response contract: same headers, same
fields, same JSON shapes, same status codes.

| | v1 | v2 |
|---|---|---|
| Path prefix | `/api/v1/storage` | `/api/v2/storage` |
| Signed public links | `/file/…` | `/v2/file/…` |
| Who sends the file bytes | PHP (8 KB chunks) | nginx (`sendfile()`) |
| 600 MB download, measured | 11.16 s | **1.24 s** |
| `Range` requests (resume, video seek) | no | **yes, `206 Partial Content`** |
| `Last-Modified` / conditional requests | no | yes |
| Hard delete (`safeDelete=false`) | removes record **and** file on disk | removes record only, see [Delete a file](#4-delete-a-file) |
| Status | supported | **recommended** |

The benchmark used the same container and the same 600 MB file. PHP worker memory was 66.7 MB in
both cases. v2 is faster because nginx sends the bytes directly and PHP does not read the file.

`v1` stays supported and is not deprecated. Use `v2` for new integrations, and for large files
or video.

In the endpoint sections below, `{version}` is `v1` or `v2`.

---

## Authentication

The `storage.authorization` middleware protects every endpoint under `/api/v1/storage` and
`/api/v2/storage`. Send your key on every request:

```
Api-key: <your-api-key>
```

The header name is `Api-key`. HTTP header names are not case-sensitive, but use this casing.

- Missing header → `401 Unauthorized` with `{"status":"failed","message":"Unauthorized"}`
- Unknown key → `401 Unauthorized` with `{"status":"failed","message":"Api Key Not Matched"}`

The API key selects the category (folder) that you read from and write to. Your key cannot
get access to the files of a different application.

---

## Conventions

- **Base path:** `https://storage.univpancasila.ac.id/api/{version}/storage`
- Successful JSON responses use this shape:

  ```json
  { "status": "success", "messages": "…", "data": { } }
  ```

- Failed JSON responses use this shape:

  ```json
  { "status": "failed", "messages": "…" }
  ```

  > Note: the auth middleware uses the singular key `message`. The controllers use
  > `messages`. Read both keys if you show the text.

- Download and thumbnail endpoints return the **raw file bytes** with the stored
  `Content-Type`. They do not return JSON.

---

## Endpoints

### 1. Upload a file

Upload a file into the category of your API key.

```
POST /api/{version}/storage/upload
```

**Headers**

| Header | Value | Required |
|--------|-------|----------|
| `Api-key` | your API key | ✅ |
| `Content-Type` | `multipart/form-data` | ✅ |
| `Accept` | `application/json` | recommended |

**Body** (`multipart/form-data`)

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `attachment` | file | ✅ | See [file constraints](#file-constraints). |

**Success — `200 OK`** (v2 example)

```json
{
  "status": "success",
  "messages": "Successfuly Upload Files",
  "data": {
    "fileId": "01J8Z9K2QH7M3X4YV5B6C7D8E9",
    "fileName": "01J8Z9K2R0A1B2C3D4E5F6G7H8.pdf",
    "link": "https://storage.univpancasila.ac.id/v2/file/01J8Z9K2QH7M3X4YV5B6C7D8E9/01J8Z9K2R0A1B2C3D4E5F6G7H8.pdf?signature=…",
    "thumbnail": "https://storage.univpancasila.ac.id/v2/file/thumbnail/01J8Z9K2QH7M3X4YV5B6C7D8E9/01J8Z9K2R0A1B2C3D4E5F6G7H8.pdf?signature=…"
  }
}
```

A `v1` upload returns the same shape. Its `link` and `thumbnail` start with `/file/…`, not
`/v2/file/…`.

| Field | Description |
|-------|-------------|
| `fileId` | Keep this value. You need it to download or delete the file. |
| `fileName` | Name that the server makes: `<ULID>.<original-extension>`. The service does **not** keep the original file name. Keep this value. |
| `link` | Public [signed URL](#public-signed-urls) to the file. It does not need an API key. |
| `thumbnail` | Public signed URL to the thumbnail. It gives an image only if the category makes thumbnails. |

**Failure**

- Validation error (for example: wrong type, too large, missing field):

  ```json
  { "status": "failed", "messages": "The file must be of type: jpg, jpeg, png, …, or apk." }
  ```

- Server or storage error — `500 Internal Server Error`:

  ```json
  { "status": "failed", "messages": "Failed Upload Files", "data": { "fileId": null, "error": "…" } }
  ```

**Example — cURL**

```bash
curl -X POST https://storage.univpancasila.ac.id/api/v2/storage/upload \
  -H "Api-key: YOUR_API_KEY" \
  -H "Accept: application/json" \
  -F "attachment=@/path/to/document.pdf"
```

**Example — PHP (Guzzle)**

```php
$response = $client->post('https://storage.univpancasila.ac.id/api/v2/storage/upload', [
    'headers'   => ['Api-key' => 'YOUR_API_KEY', 'Accept' => 'application/json'],
    'multipart' => [[
        'name'     => 'attachment',
        'contents' => fopen('/path/to/document.pdf', 'r'),
        'filename' => 'document.pdf',
    ]],
]);

$data = json_decode($response->getBody(), true)['data'];
```

Keep `$data['fileId']` and `$data['fileName']` in your application database.

---

### 2. Download a file

Returns the raw file bytes. You must send the API key of the category that owns the file.

```
GET /api/{version}/storage/get/{fileId}/{fileName}
```

**Path parameters**

| Param | Description |
|-------|-------------|
| `fileId` | The `fileId` from [upload](#1-upload-a-file). |
| `fileName` | The `fileName` from upload. It must match exactly. |

**Headers**

| Header | Value | Required |
|--------|-------|----------|
| `Api-key` | your API key | ✅ |
| `Range` | `bytes=<start>-<end>` | optional, **v2 only**, see [Range requests](#range-requests-v2) |

**Responses**

- `200 OK` — raw bytes. `Content-Type` is the stored MIME type of the file.
- `206 Partial Content` — **v2 only**, when you send a valid `Range` header.
- `404 Not Found` — `{"status":"failed","messages":"Not Found"}` when no file in **your
  category** has this `fileId` and `fileName`.

`.apk` files are sent as a download (`Content-Disposition: attachment`) with
`Content-Type: application/vnd.android.package-archive`. All other files are sent `inline`.

**Example**

```bash
curl -L https://storage.univpancasila.ac.id/api/v2/storage/get/01J8Z9K2QH7M3X4YV5B6C7D8E9/01J8Z9K2R0A1B2C3D4E5F6G7H8.pdf \
  -H "Api-key: YOUR_API_KEY" \
  -o document.pdf
```

> For public access without a key (for example, to show a file in a web page), use the signed
> `link` from the upload response. See [Public signed URLs](#public-signed-urls).

---

### 3. Download a thumbnail

Returns the 150×150 thumbnail that the service made on upload. A thumbnail exists only when
the category makes thumbnails and the file is JPEG or PNG.

```
GET /api/{version}/storage/get/{fileId}/thumbnail/{fileName}
```

**Path parameters** — same as [download](#2-download-a-file).

**Headers**

| Header | Value | Required |
|--------|-------|----------|
| `Api-key` | your API key | ✅ |

**Responses**

- `200 OK` — raw thumbnail bytes.
- `404 Not Found` — `{"status":"failed","messages":"Not Found"}` if the file is not in your
  category. In **v2**, you also get `404` when the file exists but has no thumbnail.

**Example**

```bash
curl -L https://storage.univpancasila.ac.id/api/v2/storage/get/01J8Z9K2QH7M3X4YV5B6C7D8E9/thumbnail/01J8Z9K2R0A1B2C3D4E5F6G7H8.jpg \
  -H "Api-key: YOUR_API_KEY" \
  -o thumb.jpg
```

---

### 4. Delete a file

Delete a file that you uploaded.

```
POST /api/{version}/storage/delete
```

**Headers**

| Header | Value | Required |
|--------|-------|----------|
| `Api-key` | your API key | ✅ |
| `Accept` | `application/json` | recommended |

**Body** (`application/x-www-form-urlencoded` or `application/json`)

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `fileId` | string | ✅ | The `fileId` from upload. |
| `fileName` | string | ✅ | The `fileName` from upload. |
| `safeDelete` | boolean | ✅ | See the table below. |

**`safeDelete` behavior**

| Value | v1 | v2 |
|-------|----|----|
| `true` | **Soft delete.** The database record is soft‑deleted (you can recover it). The file stays on disk. | Same as v1. |
| `false` | **Hard delete.** The service removes the file from disk **and** permanently deletes the database record. | The service permanently deletes the database record. The file **stays on disk**. |

**Responses**

- `200 OK`:

  ```json
  { "status": "success", "messages": "successfully delete file", "data": null }
  ```

- `404 Not Found` — `{"status":"failed","messages":"Not Found"}` if the file is not in your
  category.
- Validation error — `{"status":"failed","messages":"…"}` if a field is missing or
  `safeDelete` is not a boolean.

**Example — cURL**

```bash
curl -X POST https://storage.univpancasila.ac.id/api/v2/storage/delete \
  -H "Api-key: YOUR_API_KEY" \
  -H "Accept: application/json" \
  -d "fileId=01J8Z9K2QH7M3X4YV5B6C7D8E9" \
  -d "fileName=01J8Z9K2R0A1B2C3D4E5F6G7H8.pdf" \
  -d "safeDelete=false"
```

> ⚠️ `safeDelete=false` is permanent. You cannot recover the record. Use `safeDelete=true` if
> you possibly must recover it later.

---

## Public signed URLs

The upload response contains `link` and `thumbnail`. These are **signed URLs**. Anyone can
open them **without** an API key. Use them to show files (images, PDFs, video) in web pages,
in an `<iframe>`, or to share with end users.

```
GET /file/{fileId}/{fileName}                 # v1 file
GET /file/thumbnail/{fileId}/{fileName}       # v1 thumbnail
GET /v2/file/{fileId}/{fileName}              # v2 file (nginx, Range supported)
GET /v2/file/thumbnail/{fileId}/{fileName}    # v2 thumbnail
```

- The `?signature=…` query parameter gives access. The service checks the signature on each
  request.
- An incorrect or missing signature returns `401`:

  ```json
  { "status": "failed", "messages": "Invalid Signature/Unauthorized" }
  ```

- A correct signature for a missing file returns `404`:

  ```json
  { "status": "failed", "messages": "Not Found" }
  ```

- These routes have a `noindex` policy. Search engines do not index the files.
- These routes do not send `X-Frame-Options`. Other domains can show them in an `<iframe>`.

**Do not** make these URLs yourself. Always use the `link` / `thumbnail` values from the upload
response, with their `signature` query string. A `v1` signature is not valid on a `/v2/file/`
path, and a `v2` signature is not valid on a `/file/` path.

---

## Range requests (v2)

`v2` downloads accept the HTTP `Range` header. This applies to the API download and to the
`/v2/file/` signed link.

```
GET /api/v2/storage/get/{fileId}/{fileName}
Api-key: <key>
Range: bytes=0-999
```

```
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-999/26941
Content-Length: 1000
```

Use this to continue an interrupted download of a large file, and to seek in a video without
downloading the full file. Browsers do this automatically for `<video>` elements that use a
`/v2/file/` link.

---

## File constraints

These rules apply to the `attachment` field on [upload](#1-upload-a-file), for v1 and v2:

| Constraint | Value |
|------------|-------|
| Allowed extensions | `jpg`, `jpeg`, `png`, `pdf`, `xls`, `xlsx`, `doc`, `docx`, `ppt`, `pptx`, `mp4`, `m4a`, `mov`, `avi`, `apk` |
| APK MIME types | `application/vnd.android.package-archive`, `application/octet-stream`, `application/zip`, `application/java-archive`, `application/x-zip-compressed` |
| Maximum size | `5242880` KB (**5 GB**) |
| Field name | `attachment` (required) |

The service rejects other files with a `status: failed` validation message. The service
changes the stored file name to `<ULID>.<original-extension>`. It does not keep the original
name, so keep the returned `fileName` in your own database.

---

## Error responses

| HTTP | Condition | Body |
|------|-----------|------|
| `401` | No `Api-key` header | `{"status":"failed","message":"Unauthorized"}` |
| `401` | `Api-key` not known | `{"status":"failed","message":"Api Key Not Matched"}` |
| `401` | Signed URL with incorrect or missing signature | `{"status":"failed","messages":"Invalid Signature/Unauthorized"}` |
| `404` | File not in your category | `{"status":"failed","messages":"Not Found"}` |
| `200`* | Upload or delete validation failed | `{"status":"failed","messages":"…"}` |
| `500` | Storage failure during upload | `{"status":"failed","messages":"Failed Upload Files","data":{"fileId":null,"error":"…"}}` |

\* Validation failures use the `status: failed` envelope with HTTP `200`. **Always check the
`status` field**. Do not use only the HTTP status code.

---

## Migrating from v1 to v2

1. Change `v1` to `v2` in the API path. Authentication, field names, status codes, and error
   bodies do not change.
2. New uploads return `/v2/file/…` links. Links from old `v1` uploads continue to work. You do
   not have to change the links that you stored.
3. If your application uses `safeDelete=false` and you need the file removed from disk, see
   the v2 difference in [Delete a file](#4-delete-a-file).

**v2 security** — v2 does the same checks as v1, in the same sequence:

- The `Api-key` must match a category. If not, the response is `401`.
- The file must be in that category. If not, the response is `404`. An API key cannot read the
  files of a different category, also with a correct `fileId`.
- Public links must have a correct signature. If not, the response is `401`.
- v2 also rejects stored paths that are absolute or that contain `..`, `\`, or empty segments
  (`404`).

nginx sends v2 files through an internal location. You cannot get access to this location from
outside. A direct request to it returns `404`.

---

## Using the Laravel facade

For Laravel applications, the official package wraps this API.

**Install**

```bash
composer require univpancasila/storage-up
php artisan vendor:publish --tag=storageup-config
php artisan vendor:publish --tag=storageup-migrations
php artisan migrate
```

**Configure** (`.env`)

```env
STORAGE_UP_API_URL=https://storage.univpancasila.ac.id
STORAGE_UP_API_KEY=your-api-key-here
STORAGE_UP_UPLOAD_ENDPOINT=/api/v2/storage/upload
STORAGE_UP_DELETE_ENDPOINT=/api/v2/storage/delete
STORAGE_UP_UPLOAD_RETRY=3
STORAGE_UP_DELETE_RETRY=10
STORAGE_UP_MAX_SIZE=10240
```

To use v1, set the endpoints to `/api/v1/storage/upload` and `/api/v1/storage/delete`.

**Use**

```php
use Univpancasila\StorageUp\Facades\StorageUp;

$file = StorageUp::apiKey(config('storageup.api_keys.default'))
    ->for($user)
    ->collection('documents')
    ->upload($request->file('document'));

$files  = StorageUp::getFile($user, 'documents');
$latest = StorageUp::getFile($user, 'documents', latest: true);

StorageUp::deleteFile($file);
StorageUp::deleteAllFiles($user, 'documents');
StorageUp::deleteAllFiles($user);
```

For more data, see the [package repo](https://github.com/univpancasila/storage-up) and the
[example app](https://github.com/univpancasila/storage-up-example).

---

## Quick reference

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `POST` | `/api/v2/storage/upload` | `Api-key` | Upload a file (`attachment`). Returns v2 links. |
| `GET` | `/api/v2/storage/get/{fileId}/{fileName}` | `Api-key` | Download file bytes. nginx sends them. `Range` supported. |
| `GET` | `/api/v2/storage/get/{fileId}/thumbnail/{fileName}` | `Api-key` | Download thumbnail bytes. |
| `POST` | `/api/v2/storage/delete` | `Api-key` | Delete a file (`fileId`, `fileName`, `safeDelete`). |
| `GET` | `/v2/file/{fileId}/{fileName}` | signed URL | Public file access. nginx sends it. `Range` supported. |
| `GET` | `/v2/file/thumbnail/{fileId}/{fileName}` | signed URL | Public thumbnail access. |
| `POST` | `/api/v1/storage/upload` | `Api-key` | Upload a file (`attachment`). Returns v1 links. |
| `GET` | `/api/v1/storage/get/{fileId}/{fileName}` | `Api-key` | Download file bytes. |
| `GET` | `/api/v1/storage/get/{fileId}/thumbnail/{fileName}` | `Api-key` | Download thumbnail bytes. |
| `POST` | `/api/v1/storage/delete` | `Api-key` | Delete a file (`fileId`, `fileName`, `safeDelete`). |
| `GET` | `/file/{fileId}/{fileName}` | signed URL | Public file access. |
| `GET` | `/file/thumbnail/{fileId}/{fileName}` | signed URL | Public thumbnail access. |

**All authenticated requests:** `Api-key: <your-api-key>`
**Base URL:** `https://storage.univpancasila.ac.id`
