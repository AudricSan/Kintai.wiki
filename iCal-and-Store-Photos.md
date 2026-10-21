# iCal Feed and Store Photos

🌐 **English** · [Français](fr/iCal-and-Store-Photos) · [日本語](ja/iCal-and-Store-Photos)

## iCal Feed

On the profile page's "iCal" tab, one shareable calendar URL is auto-generated per store the employee belongs to (`IcalToken`, created lazily on first visit). Each URL has a "regenerate" button that deletes the old token and issues a fresh random 32-byte hex token, invalidating the previous URL.

The feed itself (`/ical/{token}/{store_id}/shifts.ics`) is a **public route** protected only by the opaque token — no login required. It emits an RFC 5545 calendar with a 1-hour refresh hint, one event per shift from the last 30 days onward (recently-deleted shifts appear as `CANCELLED`), and one all-day event per approved time-off request.

## Store Photos

A per-store weekly photo check-in feature (e.g. documenting store condition on a weekly cadence) — its own bundle, `src/Bundles/StorePhoto/`.

A "submission" (`StorePhotoSubmission`) has a week label, notes, and a configurable retention period (default 14 days, tunable via the `photo_retention_days` app setting), and contains one or more images (`StorePhotoImage`). Admins create a submission and upload images (jpg/jpeg/png/gif/webp only) either all at once or incrementally via AJAX. Uploaded images are automatically compressed server-side to 300 KB or less (progressively lower JPEG quality, then downscaling if needed) before being written to disk — images with transparency (PNG alpha, GIF) are re-encoded as lossless PNG instead to preserve it. A file GD can't decode as an image is rejected (422) rather than saved unchecked. Only admins can delete a submission (removes files + DB rows).

Routes: `/admin/photos*` (list, settings, create, upload, show, delete).

---
See also: [Daily Reports and HR Documents](Daily-Reports-and-HR-Documents), [Activity Log and Settings](Activity-Log-and-Settings)
