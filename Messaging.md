# Messaging

🌐 **English** · [Français](fr/Messaging) · [日本語](ja/Messaging)

Bundle: `src/Bundles/Messaging/`, feature key `messaging` (see [Feature Flags and Bundles](Activity-Log-and-Settings#feature-flags-and-bundles)).

## Threads and messages

Persistence goes through `MessageRepositoryInterface` (no standalone Eloquent models — thread/message/participant are repository-level concepts, not Eloquent classes). Sending a message creates a thread + first message + participant rows (creator marked read, recipients unread), then notifies recipients through the [notification system](Notifications-and-Feedback#notifications). Replying appends a message, flips other participants back to unread, and notifies them.

The same controller serves both `/admin/messages*` and `/employee/messages*`, scoping visible stores to what the viewer manages. A per-store feature toggle can disable "messages" for employees at a given store (see [Managing Stores](Managing-Stores#store-settings-separate-tables-same-form)) — though admins/managers are never blocked by it.

## Live updates (SSE)

`/messages/{id}/stream` opens a Server-Sent-Events connection: sets SSE headers, releases the PHP session lock so it doesn't block other requests, then polls for new messages every second for up to 25 seconds, pushing them as SSE events (with `Last-Event-ID`/`?since=` support for reconnection) and heartbeats when idle. The client's `EventSource` auto-reconnects once the 25s window closes.

## Routes

Admin: `/admin/messages*` (compose, send, list, thread view/reply, delete thread/message). Employee: `/employee/messages*` (same shape). API: `/api/v1/messages/threads*` — see [API Reference](API-Reference#messaging-bundle).

---
See also: [Notifications and Feedback](Notifications-and-Feedback)
