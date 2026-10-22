# Notebook

🌐 **English** · [Français](fr/Carnet-de-notes) · [日本語](ja/ノート)

**Requires:** the `notebook` bundle. **Where:** the **Team notes** tile on the [Dashboard](Dashboard) (for employees it is called **Notes from my stores**), and the notebook page opened from it.

The notebook is a small shared board: a manager leaves a message — a reminder, a change of routine, a thank-you — and everyone in the store sees it when they open their dashboard.

## Reading notes

Notes appear on the dashboard, newest first, with the author. Pinned notes stay at the top. Notes that have **expired** disappear by themselves; **Show expired** / **Hide expired** on the notebook page reveals or hides them.

## Writing a note

Needs the *Notebook › create* permission.

1. **New note**.
2. Type the **message** (it cannot be empty).
3. Choose where it is shown: one of your stores, or the **whole organization**.
4. Optionally set an **expiry date** ("Expires on") after which the note is no longer shown.
5. **Publish**. Colleagues of the store are notified ("New note from …").

You can edit or delete a note you may manage ("Permanently delete this note?").

## Pinning

With the *Notebook › manage* permission, **Pin** keeps a note at the top, **Unpin** releases it.

Permissions: *Notebook › view / create / manage* ([Roles and Permissions](Roles-and-Permissions)). An API mirrors the notebook at `/notebook-entries` ([API Reference](API-Reference)).

---
See also: [Dashboard](Dashboard), [Messaging](Messaging)
