Attachments
===========

Endpoints:

- [Create an attachment](#create-an-attachment)
- [Create a direct upload](#create-a-direct-upload)
- [Upload a direct upload's file](#upload-a-direct-uploads-file)
- [Poll an attachment's preview status](#poll-an-attachments-preview-status)


Create an attachment
--------------------

* `POST /attachments.json` uploads a file.

**Required request data**: The request body should be the file's raw binary data.

**Required request headers**: `Content-Type` and `Content-Length` for the file.

**Required URI query parameters**: `name` as the file name.

This endpoint will return `201 Created` with the attachment in the JSON representation:

* `attachable_sgid` - the handle to embed the attachment by in rich text. `sgid` is the same value.
* `status_url` - where to [poll its preview status](#poll-an-attachments-preview-status).
* `byte_size`, `content_type`, `filename`, and `width` and `height` in pixels when Basecamp knows them (an image's, and often a video's or PDF's), `null` otherwise.
* `key` - the file's key, which its `download_url`, `preview_url` and `thumbnail_url` are built on.
* `download_url` - where to [download the file](../README.md#downloading-files).
* `previewable` - whether Basecamp shows the file as a preview image.
* `preview_url` and `thumbnail_url` - the preview image, full size and card size. While a PDF's or video's preview is still being generated, `processing_preview` is `true`.

###### Example JSON Response
<!-- START POST /attachments.json -->
```json
{
  "id": 1046628513,
  "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiL2dpZDovL2JjMy9BdHRhY2htZW50LzEwNDY2Mjg1MTM_ZXhwaXJlc19pbgY7AFRJIghwdXIGOwBUSSIPYXR0YWNoYWJsZQY7AFQ=--f4fec6f98ff48e45ceb144416a3a68234452a864",
  "sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiL2dpZDovL2JjMy9BdHRhY2htZW50LzEwNDY2Mjg1MTM_ZXhwaXJlc19pbgY7AFRJIghwdXIGOwBUSSIPYXR0YWNoYWJsZQY7AFQ=--f4fec6f98ff48e45ceb144416a3a68234452a864",
  "status_url": "https://upload.3.basecamp.com/195539477/attachments/BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiL2dpZDovL2JjMy9BdHRhY2htZW50LzEwNDY2Mjg1MTM_ZXhwaXJlc19pbgY7AFRJIghwdXIGOwBUSSIPYXR0YWNoYWJsZQY7AFQ=--f4fec6f98ff48e45ceb144416a3a68234452a864.json",
  "caption": null,
  "byte_size": 1281,
  "content_type": "image/png",
  "width": 164,
  "height": 39,
  "key": "f628dbcc65dd018a72ae025824ffa8fb4fe3ecf8",
  "filename": "company-logo.png",
  "download_url": "https://storage.3.basecamp.com/195539477/blobs/f628dbcc65dd018a72ae025824ffa8fb4fe3ecf8/download/company-logo.png",
  "previewable": true,
  "preview_url": "https://preview.3.basecamp.com/195539477/blobs/f628dbcc65dd018a72ae025824ffa8fb4fe3ecf8/previews/full",
  "thumbnail_url": "https://preview.3.basecamp.com/195539477/blobs/f628dbcc65dd018a72ae025824ffa8fb4fe3ecf8/previews/card"
}
```
<!-- END POST /attachments.json -->

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" \
  --data-binary @pizza.png \
  -H "Content-Type: image/png" -H "Content-Length: 123" \
  https://3.basecampapi.com/$ACCOUNT_ID/attachments.json?name=pizza.png
```

Create a direct upload
----------------------

A direct upload creates the attachment first and sends its file second, in a request of its own. That second request carries nothing but the file's bytes, so it can be sent from a file on disk, report its progress, or be handed to a background transfer.

* `POST /attachments/direct_uploads.json` creates an attachment awaiting its file.

**Required parameters**: `blob` with:

* `filename` - the file's name, which can't be blank.
* `byte_size` - the file's size in bytes, a non-negative integer.
* `content_type` - the file's content type.

This endpoint will return `200 OK` with the attachment's `attachable_sgid`, and a `direct_upload` with the `url` and `headers` to [upload its file](#upload-a-direct-uploads-file) with. The `signed_id` is the same as the `attachable_sgid`. Fields not described here are subject to change. It will return `400 Bad Request` if a `blob` parameter is missing or not as described above, and `507 Insufficient Storage` if the account has reached its storage limit.

The `attachable_sgid` can upload the file for 24 hours. It never expires as a reference to the attachment in rich text.

The attachment can't be used in rich text until its file is uploaded: content that includes an attachment whose upload hasn't completed is refused with `422 Unprocessable Entity`. An attachment that isn't used in any rich text within 30 days of its creation is deleted, whether or not its file was uploaded.

###### Example JSON Request

```json
{
  "blob": {
    "filename": "company-logo.png",
    "byte_size": 1281,
    "content_type": "image/png"
  }
}
```

###### Example JSON Response
<!-- START POST /attachments/direct_uploads.json -->
```json
{
  "id": 1046628513,
  "byte_size": 1281,
  "content_type": "image/png",
  "created_at": null,
  "image_representation_id": null,
  "metadata": {},
  "filename": "company-logo.png",
  "processed_at": null,
  "updated_at": null,
  "signed_id": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiR2dpZDovL2JjMy9BdHRhY2htZW50LzEwNDY2Mjg1MTM_ZXhwaXJlc19pbiZ1cGxvYWRfdW50aWw9MTQ5NTEyNjgwMAY7AFRJIghwdXIGOwBUSSIPYXR0YWNoYWJsZQY7AFQ=--7c2a1f0e9b44d0c3a5e8f61b2d9c07e4a3f5b816",
  "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiR2dpZDovL2JjMy9BdHRhY2htZW50LzEwNDY2Mjg1MTM_ZXhwaXJlc19pbiZ1cGxvYWRfdW50aWw9MTQ5NTEyNjgwMAY7AFRJIghwdXIGOwBUSSIPYXR0YWNoYWJsZQY7AFQ=--7c2a1f0e9b44d0c3a5e8f61b2d9c07e4a3f5b816",
  "caption": null,
  "previewable": true,
  "url": "https://preview.3.basecamp.com/195539477/blobs/BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiL2dpZDovL2JjMy9BdHRhY2htZW50LzEwNDY2Mjg1MTM_ZXhwaXJlc19pbgY7AFRJIghwdXIGOwBUSSIPYXR0YWNoYWJsZQY7AFQ=--f4fec6f98ff48e45ceb144416a3a68234452a864/previews/full?signed=true",
  "preview_status_url": "https://3.basecampapi.com/195539477/attachments/BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiL2dpZDovL2JjMy9BdHRhY2htZW50LzEwNDY2Mjg1MTM_ZXhwaXJlc19pbgY7AFRJIghwdXIGOwBUSSIPYXR0YWNoYWJsZQY7AFQ=--f4fec6f98ff48e45ceb144416a3a68234452a864.json",
  "direct_upload": {
    "url": "https://3.basecampapi.com/195539477/attachments/direct_uploads/BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiR2dpZDovL2JjMy9BdHRhY2htZW50LzEwNDY2Mjg1MTM_ZXhwaXJlc19pbiZ1cGxvYWRfdW50aWw9MTQ5NTEyNjgwMAY7AFRJIghwdXIGOwBUSSIPYXR0YWNoYWJsZQY7AFQ=--7c2a1f0e9b44d0c3a5e8f61b2d9c07e4a3f5b816",
    "headers": {
      "Content-type": "image/png"
    }
  }
}
```
<!-- END POST /attachments/direct_uploads.json -->

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '{"blob":{"filename":"pizza.png","byte_size":123,"content_type":"image/png"}}' \
  https://3.basecampapi.com/$ACCOUNT_ID/attachments/direct_uploads.json
```

Upload a direct upload's file
-----------------------------

* `PUT /attachments/direct_uploads/$SGID` uploads the file of a [direct upload](#create-a-direct-upload).

Send it to the `direct_upload.url` the direct upload returned, with the `direct_upload.headers` it returned and your `Authorization` header. That URL is on the host you created the direct upload on.

**Required request data**: The request body should be the file's raw binary data.

**Required request headers**: `Content-Type` and `Content-Length` for the file.

**Optional request headers**: `Content-MD5`, the base64 encoding of the MD5 digest of the bytes you send ([RFC 1864](https://www.rfc-editor.org/rfc/rfc1864)). Send it if you might retry the request.

This endpoint will return `204 No Content` if successful. A direct upload takes its file once. Once a file has been uploaded, a request whose `Content-MD5` matches that file returns `204 No Content` and stores nothing, so a request whose response was lost can be retried. Any other request returns `403 Forbidden`, except one that was sending its file while another stored one: it returns `204 No Content` if its file was the same and `403 Forbidden` if not. A request sent more than 24 hours after the direct upload was created returns `404 Not Found`. Once uploaded, use the `attachable_sgid` as you would one from [Create an attachment](#create-an-attachment).

###### Copy as cURL

```shell
curl -s -X PUT -H "Authorization: Bearer $ACCESS_TOKEN" \
  --data-binary @pizza.png \
  -H "Content-Type: image/png" -H "Content-Length: 123" \
  -H "Content-MD5: $(openssl dgst -md5 -binary pizza.png | base64)" \
  "$DIRECT_UPLOAD_URL"
```

Poll an attachment's preview status
-----------------------------------

* `GET /attachments/$SGID.json` tells you whether an attachment's preview is still being generated. It's the `preview_status_url` a [direct upload](#create-a-direct-upload) returns.

A PDF or video gets a preview image after its file is uploaded, usually within seconds and sometimes within minutes. Poll this URL to learn when to stop waiting for it:

* `200 OK`, with the attachment as [creating it](#create-an-attachment) returns it and an `ETag`, means the preview is still being generated. Poll again later.
* `304 Not Modified` answers a request whose `If-None-Match` matches that `ETag`. Nothing has changed: the preview is still being generated.
* `403 Forbidden` means stop polling. The preview is ready, or the attachment is already used in rich text, or 5 minutes have passed since its file was uploaded, or its file was never uploaded.

A `403` doesn't say which of those happened, so don't treat it as an error. An attachment with no preview to generate answers `403` from the start.

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" "$PREVIEW_STATUS_URL"
```

Including attachments in rich text in other recordings
------------------------------------------------------

Check [Inserting an image or file attachment](rich_text.md#inserting-an-image-or-file-attachment) for details on how to do this.
