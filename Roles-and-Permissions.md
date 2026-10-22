# Roles and Permissions

🌐 **English** · [Français](fr/Roles-et-permissions) · [日本語](ja/役割と権限)

**Who:** the Owner creates and edits roles. Managers with the right permission can give an existing role to people in their own stores.

Kintai does not have fixed "admin / manager / employee" accounts. Instead you build **roles** — a name plus a list of things the role may do — and **give a role to each person**, either everywhere or for one store only.

## The three roles you start with

| Role | What it is |
|---|---|
| **Owner** | Can do everything, everywhere. Cannot be edited or deleted. At least the person who installed Kintai holds it. |
| **Manager** | Runs a store: employees, shifts, stores (view and edit), payroll. Editable. |
| **Employee** | Standard access, no management right. Editable but starts empty. |

You can edit Manager and Employee, delete them (once nobody holds them) or create as many other roles as you need — for example a "Deputy manager" who can approve leave but not see payroll.

## Creating or editing a role

Menu **Settings › Roles** (Owner only).

1. Click **New role** (or the pencil on an existing one).
2. Give it a **name**, a **colour** and a **description**.
3. Tick the permissions. They are grouped in cards, one per feature, with a counter ("3 / 5") and **Select all / Deselect all** per card.
4. Optionally switch on **Show manager navigation**. This is independent from the permissions: it only decides whether people with this role see the management menus and admin dashboard instead of the employee ones. A role with management permissions but without this switch still lands on the employee screens.
5. Optionally, for each permission, choose **All stores**: the permission then applies to every store, whichever store the person was given the role for.
6. Save.

A role can only be deleted when nobody holds it: the page says "This role is still assigned to at least one user — remove it first".

**Users with this role** (at the bottom of the role page) lists the holders, lets you remove one and add employees who already belong to a store.

## What the permissions are

The Core provides four groups; every enabled [bundle](Bundles) adds its own, and they disappear from the page while the bundle is off (they come back untouched when you switch it on again).

| Group | Actions | Provided by |
|---|---|---|
| Employees | view, create, update, delete | Core |
| Shifts | view, create, update, delete, import | Core |
| Stores | view, create, update, delete | Core |
| Payroll | view, generate, export | Core |
| Time off | view, create, update, approve, delete | Time Off |
| Shift swaps | view, create, update, approve, delete | Shift Swaps |
| Open shifts | view, publish, approve | Open Shifts |
| Time clock | view, update, delete | Time Clock |
| Daily reports | view, create, update, submit, approve, delete | Daily Reports |
| Hiring reports | view, create, update, delete | Hiring Reports |
| Resignation reports | view, create, update, delete | Resignation Reports |
| Messaging | view, send, delete | Messaging |
| Store photos | view, create, update, delete | Store Photos |
| Notebook | view, create, manage | Notebook |
| Tomorrow's schedule check | view, submit, approve, settings | Planning Check |
| Feedback | view, update, delete | Feedback |

**Owner-only, never delegable:** instance settings, roles, languages, bundles, license, backups and updates.

## Giving a role to someone

There is no separate "assign role" screen; you do it where you manage people:

- **For one store** — on the store's **Members** section, or from the employee page (**Assign to store**), pick the person and the role. The role applies to that store only.
- **Changing it later** — same screens, role drop-down then **Apply**.
- **Owner** — on the employee form, the role list contains Owner. Choosing it hides the store field because Owner applies to the whole organisation.

A person can hold different roles in different stores (Manager in store A, Employee in store B). Their rights are the combination of all of them, each limited to its own store, unless the permission is set to **All stores**.

## Things people can always do for themselves

Whatever their role, everybody can clock themselves in and out, request their own leave, write and submit their own daily report and send feedback. Management permissions only matter for other people's data.

## Good to know

- Managers only see the stores where they hold a role with the matching permission; lists and statistics are filtered accordingly.
- Someone with **view** but not **update** on employees opens the employee page in read-only mode.
- A 403 page means the role lacks the permission, or has it for another store. See [Troubleshooting](Troubleshooting).

---
For developers: permission keys are `group.action` strings checked by `PermissionService`; the API applies the same rules, see [API Reference](API-Reference) and [Security Overview](Security-Overview).

See also: [Managing Employees](Managing-Employees), [Managing Stores](Managing-Stores), [Bundles](Bundles)
