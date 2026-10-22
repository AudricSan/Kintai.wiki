# Dashboard

🌐 **English** · [Français](Tableau-de-bord) · [日本語](ダッシュボード)

**Who:** everyone (managers and employees have different dashboards) · **Where:** the home page after sign-in.

The dashboard is a grid of **widgets**: counters (shifts today, pending requests, clocked-in staff…), lists, and widgets added by active bundles. Which widgets exist depends on your permissions, the store's enabled features and the installed [bundles](Bundles-Catalog).

## Customizing

Click **Customize** to enter edit mode:

- **Show or hide** widgets with the checklist (a hidden widget keeps its place if it comes back later).
- **Move**: drag a widget by its ⠿ handle, or use the up/down arrows (touch screens, keyboard).
- **Resize** on a **12-column grid**: width from 1 to 12 columns and a minimum height of 1 to 6 rows with the − / + buttons, within each widget's own limits. Layouts shrink to 6 columns on tablets and one column on phones.
- **Collapse** a widget with ▾, and switch to a **compact density**.
- **Reset layout** returns to the default (Core widgets first, then bundle widgets).

Every change is saved immediately, per user. The same preferences are available through the API (`GET|PUT /api/v1/users/{user_id}/dashboard-prefs`, see [API Reference](API-Reference)).

## Several layouts and role defaults

**Save as** stores the current layout under a name (5 per dashboard, unique names); a drop-down switches between them, and later changes update the active one. **Owners** can make their current layout the default of a **role**: users of that role who have not saved anything get it, those who already customized keep theirs, and "Reset" gives anyone their role's default.

## Live refresh and wall mode

Counters refresh every 60 s and lists every 120 s without reloading the page (bundle widgets declare their own interval). Refreshing pauses when the tab is hidden, while editing, for a collapsed widget, or when focus is inside it; **Refresh** forces a pass and the last update time is shown.

**Enable wall mode** shows the dashboard full screen without bars (for a screen in the back office): the screen is kept awake when the browser allows it, **Esc** or "Exit wall mode" leaves it. It runs behind your own session; if the session expires, a clear message replaces the frozen screen. The wall-mode button is hidden on phones (screens of 768 px or less), and **Exit wall mode** only exists while the mode is on.

---
See also: [Profile and Preferences](Profile-and-Preferences), [Bundles](Bundles), [Creating a Bundle](Creating-a-Bundle) (dashboard widgets)
