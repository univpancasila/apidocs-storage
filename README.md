# Storage UP — API Documentation

**Storage UP** (UP = *Universitas Pancasila*) is a centralized file‑storage service. Any
Universitas Pancasila application can offload its file storage to this service instead of
keeping files on its own server. Each consuming application is issued an **API key** that is
bound to a dedicated storage **category** (folder). All uploads, downloads, and deletes are
scoped to that category.

- **Production base URL:** `https://storage.univpancasila.ac.id`
- **API version prefix:** `/api/v1`
- **Authentication:** `Api-key` request header
- **Official Laravel client (facade):** <https://github.com/univpancasila/storage-up>
- **Example integration:** <https://github.com/univpancasila/storage-up-example>

> This document describes the **raw HTTP API**. If you build on Laravel, prefer the
> [`univpancasila/storage-up`](https://github.com/univpancasila/storage-up) facade, which
> wraps these endpoints. See [Using the Laravel facade](#using-the-laravel-facade).

---

## Table of contents

1. [Concepts](#concepts)
2. [Authentication](#authentication)
3. [Conventions](#conventions)
4. [Endpoints](#endpoints)
   - [Upload a file](#1-upload-a-file)
   - [Download a file](#2-download-a-file)
   - [Download a thumbnail](#3-download-a-thumbnail)
   - [Delete a file](#4-delete-a-file)
5. [Public signed URLs](#public-signed-urls)
6. [File constraints](#file-constraints)
7. [Error responses](#error-responses)
8. [Using the Laravel facade](#using-the-laravel-facade)
9. [Quick reference](#quick-reference)

---

## Concepts

| Term | Meaning |
|------|---------|
| **Category** | A named storage bucket/folder on the service. Each category has its own `path` on disk and its own API key. Created and managed by an administrator in the Storage UP admin backend. |
| **API key** | A secret string bound to exactly one category. Every API request must send it in the `Api-key` header. The key both authenticates the caller and selects the target category. |
| **File** | A stored object. Each file has a `fileId` (ULID), a generated `fileName`, a MIME type, and belongs to one category. |
| **Thumbnail** | An optional 150×150 (aspect‑ratio preserved) image generated automatically on upload, **only** when the category has `create_thumbnail` enabled. |
| **Signed URL** | A public, signature‑protected link to a file or thumbnail that needs **no** API key. Returned by the upload endpoint. |

There is no self‑service signup. To obtain an API key, an administrator creates a storage
category for your application in the Storage UP admin panel and shares the generated key.

---

## Authentication

Every endpoint under `/api/v1/storage` is protected by the `storage.authorization`
middleware. Send your key on every request:

```
Api-key: <your-api-key>
```

The header name is `Api-key` (case‑insensitive per HTTP, but use this casing to be safe).

- Missing header → `401 Unauthorized` with `{"status":"failed","message":"Unauthorized"}`
- Unknown key → `401 Unauthorized` with `{"status":"failed","message":"Api Key Not Matched"}`

The API key implicitly determines which category (folder) you read from and write to. You
can never reach another application's files with your key.

---

## Conventions

- **Base path** for all calls below: `https://storage.univpancasila.ac.id/api/v1/storage`
- Successful JSON responses use the shape:

  ```json
  { "status": "success", "messages": "…", "data": { } }
  ```

- Failed JSON responses use:

  ```json
  { "status": "failed", "messages": "…" }
  ```

  > Note: the auth middleware uses the singular key `message`, while controller responses use
  > `messages`. Parse defensively if you read the human‑readable text.

- Binary endpoints (download / thumbnail) return the **raw file bytes** with the stored
  `Content-Type`, not JSON.

---

## Endpoints

### 1. Upload a file

Upload a file into the category bound to your API key.

```
POST /api/v1/storage/upload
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
| `attachment` | file | ✅ | Subject to [file constraints](#file-constraints). |

**Success — `200 OK`**

```json
{
  "status": "success",
  "messages": "Successfuly Upload Files",
  "data": {
    "fileId": "01J8Z9K2QH7M3X4YV5B6C7D8E9",
    "fileName": "1718000000.pdf",
    "link": "https://storage.univpancasila.ac.id/file/01J8Z9K2QH7M3X4YV5B6C7D8E9/1718000000.pdf?signature=…",
    "thumbnail": "https://storage.univpancasila.ac.id/file/thumbnail/01J8Z9K2QH7M3X4YV5B6C7D8E9/1718000000.pdf?signature=…"
  }
}
```

| Field | Description |
|-------|-------------|
| `fileId` | Store this. Required to download or delete the file later. |
| `fileName` | Server‑generated name (`<timestamp>.<ext>`). The original filename is **not** preserved. |
| `link` | Public [signed URL](#public-signed-urls) to the file. No API key needed to open it. |
| `thumbnail` | Public signed URL to the thumbnail. Only resolves to an image if the category has thumbnails enabled. |

**Failure**

- Validation error (e.g. wrong type, too large, missing field):

  ```json
  { "status": "failed", "messages": "The attachment must be a file of type: jpg, jpeg, png, …" }
  ```

- Server/storage error — `500 Internal Server Error`:

  ```json
  { "status": "failed", "messages": "Failed Upload Files", "data": { "fileId": null, "error": "…" } }
  ```

**Example — cURL**

```bash
curl -X POST https://storage.univpancasila.ac.id/api/v1/storage/upload \
  -H "Api-key: YOUR_API_KEY" \
  -H "Accept: application/json" \
  -F "attachment=@/path/to/document.pdf"
```

**Example — PHP (Guzzle)**

```php
$response = $client->post('https://storage.univpancasila.ac.id/api/v1/storage/upload', [
    'headers'   => ['Api-key' => 'YOUR_API_KEY', 'Accept' => 'application/json'],
    'multipart' => [[
        'name'     => 'attachment',
        'contents' => fopen('/path/to/document.pdf', 'r'),
        'filename' => 'document.pdf',
    ]],
]);

$data = json_decode($response->getBody(), true)['data'];
// persist $data['fileId'] and $data['fileName'] in your application
```

---

### 2. Download a file

Returns the raw file bytes. Requires the API key for the owning category.

```
GET /api/v1/storage/get/{fileId}/{fileName}
```

**Path parameters**

| Param | Description |
|-------|-------------|
| `fileId` | The `fileId` returned by [upload](#1-upload-a-file). |
| `fileName` | The `fileName` returned by upload. Must match exactly. |

**Headers**

| Header | Value | Required |
|--------|-------|----------|
| `Api-key` | your API key | ✅ |

**Responses**

- `200 OK` — raw bytes, `Content-Type` set to the file's stored MIME type.
- `404 Not Found` — `{"status":"failed","messages":"Not Found"}` when no file matches the
  `fileId` + `fileName` **within your category**.

**Example**

```bash
curl -L https://storage.univpancasila.ac.id/api/v1/storage/get/01J8Z9.../1718000000.pdf \
  -H "Api-key: YOUR_API_KEY" \
  -o document.pdf
```

> For public, no‑key access (e.g. embedding in a page), use the signed `link` from the upload
> response instead. See [Public signed URLs](#public-signed-urls).

---

### 3. Download a thumbnail

Returns the 150×150 thumbnail generated at upload time. Only available when the category was
configured with thumbnails enabled.

```
GET /api/v1/storage/get/{fileId}/thumbnail/{fileName}
```

**Path parameters** — same as [download](#2-download-a-file).

**Headers**

| Header | Value | Required |
|--------|-------|----------|
| `Api-key` | your API key | ✅ |

**Responses**

- `200 OK` — raw thumbnail bytes.
- `404 Not Found` — `{"status":"failed","messages":"Not Found"}` if the file does not exist
  in your category. (If the category has no thumbnails enabled, no thumbnail will exist.)

**Example**

```bash
curl -L https://storage.univpancasila.ac.id/api/v1/storage/get/01J8Z9.../thumbnail/1718000000.pdf \
  -H "Api-key: YOUR_API_KEY" \
  -o thumb.jpg
```

---

### 4. Delete a file

Delete a previously uploaded file.

```
POST /api/v1/storage/delete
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
| `safeDelete` | boolean | ✅ | See behavior below. |

**`safeDelete` behavior**

| Value | Effect |
|-------|--------|
| `true` | **Soft delete.** The database record is soft‑deleted (recoverable); the physical file stays on disk. |
| `false` | **Hard delete.** The physical file is removed from disk **and** the database record is force‑deleted (permanent). |

**Responses**

- `200 OK`:

  ```json
  { "status": "success", "messages": "successfully delete file", "data": null }
  ```

- `404 Not Found` — `{"status":"failed","messages":"Not Found"}` if the file is not found in
  your category.
- Validation error — `{"status":"failed","messages":"…"}` if a field is missing or
  `safeDelete` is not a boolean.

**Example — cURL**

```bash
curl -X POST https://storage.univpancasila.ac.id/api/v1/storage/delete \
  -H "Api-key: YOUR_API_KEY" \
  -H "Accept: application/json" \
  -d "fileId=01J8Z9K2QH7M3X4YV5B6C7D8E9" \
  -d "fileName=1718000000.pdf" \
  -d "safeDelete=false"
```

> ⚠️ `safeDelete=false` permanently removes the file from disk and cannot be undone. Use
> `safeDelete=true` if you may need to recover the record later.

---

## Public signed URLs

The upload response includes `link` and `thumbnail` — these are **signed URLs** that anyone
can open **without** an API key. They are ideal for embedding files (images, PDFs) directly in
web pages or sharing with end users.

```
GET /file/{fileId}/{fileName}                     # the file
GET /file/thumbnail/{fileId}/{fileName}           # the thumbnail
```

- Access is granted by the `?signature=…` query parameter that Storage UP appends. The
  signature is verified on every request.
- An invalid or missing signature returns `401`:

  ```json
  { "status": "failed", "messages": "Invalid Signature/Unauthorized" }
  ```

- A valid signature for a missing file returns `404`:

  ```json
  { "status": "failed", "messages": "Not Found" }
  ```

- These routes are served with a `noindex` policy so files are not indexed by search engines.

**Do not** construct these URLs by hand — always use the `link` / `thumbnail` values returned
by the upload endpoint, including their `signature` query string.

---

## File constraints

Applied to the `attachment` field on [upload](#1-upload-a-file):

| Constraint | Value |
|------------|-------|
| Allowed extensions / MIME | `jpg`, `jpeg`, `png`, `pdf`, `xls`, `xlsx`, `doc`, `docx`, `ppt`, `pptx` |
| Maximum size | `30720` KB (**30 MB**) |
| Field name | `attachment` (required) |

Files outside these rules are rejected with a `status: failed` validation message. The stored
filename is regenerated as `<unix-timestamp>.<original-extension>`; the original name is not
retained, so keep the returned `fileName` in your own database.

---

## Error responses

| HTTP | Condition | Body |
|------|-----------|------|
| `401` | No `Api-key` header | `{"status":"failed","message":"Unauthorized"}` |
| `401` | `Api-key` not recognized | `{"status":"failed","message":"Api Key Not Matched"}` |
| `401` | Signed URL with bad/missing signature | `{"status":"failed","messages":"Invalid Signature/Unauthorized"}` |
| `404` | File not found in your category | `{"status":"failed","messages":"Not Found"}` |
| `200`* | Upload/delete validation failed | `{"status":"failed","messages":"…"}` |
| `500` | Storage failure during upload | `{"status":"failed","messages":"Failed Upload Files","data":{"fileId":null,"error":"…"}}` |

\* Validation failures are returned with the `status: failed` envelope. **Always branch on the
`status` field**, not solely on the HTTP status code.

---

## Using the Laravel facade

For Laravel apps, the official package wraps this API.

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
STORAGE_UP_UPLOAD_ENDPOINT=/api/v1/storage/upload
STORAGE_UP_DELETE_ENDPOINT=/api/v1/storage/delete
STORAGE_UP_UPLOAD_RETRY=3
STORAGE_UP_DELETE_RETRY=10
STORAGE_UP_MAX_SIZE=10240
```

**Use**

```php
use Univpancasila\StorageUp\Facades\StorageUp;

// Upload and attach to an Eloquent model + collection
$file = StorageUp::apiKey(config('storageup.api_keys.default'))
    ->for($user)
    ->collection('documents')
    ->upload($request->file('document'));

// Retrieve
$files  = StorageUp::getFile($user, 'documents');
$latest = StorageUp::getFile($user, 'documents', latest: true);

// Delete
StorageUp::deleteFile($file);
StorageUp::deleteAllFiles($user, 'documents');
StorageUp::deleteAllFiles($user);
```

See the [package repo](https://github.com/univpancasila/storage-up) and the
[example app](https://github.com/univpancasila/storage-up-example) for full details.

---

## Quick reference

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `POST` | `/api/v1/storage/upload` | `Api-key` | Upload a file (`attachment`). |
| `GET` | `/api/v1/storage/get/{fileId}/{fileName}` | `Api-key` | Download file bytes. |
| `GET` | `/api/v1/storage/get/{fileId}/thumbnail/{fileName}` | `Api-key` | Download thumbnail bytes. |
| `POST` | `/api/v1/storage/delete` | `Api-key` | Delete a file (`fileId`, `fileName`, `safeDelete`). |
| `GET` | `/file/{fileId}/{fileName}` | signed URL | Public file access (no key). |
| `GET` | `/file/thumbnail/{fileId}/{fileName}` | signed URL | Public thumbnail access (no key). |

**All authenticated requests:** `Api-key: <your-api-key>`
**Base URL:** `https://storage.univpancasila.ac.id`
