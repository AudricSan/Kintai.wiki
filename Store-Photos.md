# Store Photos

🌐 **English** · [Français](fr/Photos-de-magasin) · [日本語](ja/店舗写真)

**Requires:** the `store-photos` bundle · **Who:** people whose role has the *Store photos* permissions (view / create / update / delete — [Roles and Permissions](Roles-and-Permissions)). **Where:** menu **Reports › Photos**.

A photo check-in documents the state of the sales floor, usually once a week, so that head office can see it without being there.

## Sending photos

1. **New submission**.
2. Choose the **store** and the **week**, and optionally add **notes**.
3. **Select photos** (several at once). A progress bar shows the upload; when it is done you are taken to the submission. The total size of one submission is limited to **40 MB** — send fewer or smaller photos if you hit the limit.
4. On the submission page you can **rotate** a picture left or right if it came out sideways.

## Looking at them

The list shows submissions with their store, week and photo count; filter by day. Open one to see its pictures and notes. **Delete** removes the submission, its photos and its record (needs the *delete* permission).

## Retention and cleanup

Old photos do not pile up forever. Under **Photo Settings**:

| Setting | Effect |
|---|---|
| **Retention period (days)** | After this many days (14 by default) a submission is **archived**: its photos are compressed into an archive and a notification ("Photos archived") is sent |
| **Cleanup delay (days)** | After the retention period **plus** this delay (7 by default), the archive is **permanently deleted** |

Do this with the `photo-retention` [scheduled task](Scheduled-Tasks); without it nothing is archived or deleted. The notification tells you how many days remain, so you can download what you need first.

---
See also: [Daily Reports and HR Documents](Daily-Reports-and-HR-Documents), [Bundles Catalog](Bundles-Catalog)
