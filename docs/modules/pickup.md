# Drop-off & Pickup Management

!!! note
    Available since **sERP v2**.

sERP's Pickup module manages who is allowed to collect each child, verifies that person at the gate with a PIN, and logs every drop-off and pickup — with push/SMS alerts to parents built in rather than run as a separate system. Access it from **Pickup Management** in the main navigation menu.

Pickup roles are granted per user the same way as any other module: **Operate Pickup Gate**, **Manage Pickup Settings**, and **View Pickup Reports** can be assigned independently — so gate/security staff can be given check-in access without any administrative visibility into the rest of the module.

---

## Approved Pickup Persons

A pickup person is normally registered by the parent themselves, from the Parent Portal (**Pickup Persons**) or the sERP mobile app — see [Portals & Self-Service](portals.md). Staff can also add or look one up on a parent's behalf from **Pickup Management → Approved Pickup Persons**, for support situations.

1. Click **Add Pickup Person** and enter the person's full name, relationship to the student, an optional phone number, and a PIN (4–6 digits).
2. Optionally set a **Valid From** / **Valid Until** date — leave both blank for a standing approval, or set them for a one-off/temporary pickup (e.g. a visiting relative).
3. Click **Save**. The PIN is given to the pickup person directly — share it with them, not with the school.

Removing a pickup person takes effect immediately: they will fail PIN verification at the gate from that moment on, even mid-day.

!!! tip
    A PIN is never shown again once set — share it with the pickup person right away. To change it, remove the person and re-add them with a new PIN.

## Gate Check-in

Go to **Pickup Management → Gate Check-in** — designed for a tablet at the gate.

**Pending Queue** — shows every parent who has tapped **I'm Here for Pickup** in the app, so staff know who has arrived without a PA announcement. Selecting a queued entry (or searching for a student directly, for schools without the app) opens that student's approved pickup persons.

**Verifying a pickup** — select the person collecting the child from the approved list and enter their PIN. A correct PIN records the pickup and releases the child; an incorrect PIN is rejected and nothing is recorded.

**Drop-off** — search for the student and click **Confirm Drop-off**. No PIN is required, since arriving on campus isn't the safety-critical direction the way leaving with someone is.

!!! warning
    If a person collecting a child isn't on the approved list, staff can use **Override** instead of PIN verification — a reason is required, and the override is immediately logged and alerted to both the parent and a school admin, so a bypass is never silent.

## Settings

Go to **Pickup Management → Settings**:

* **Send push/SMS alerts to parents** — switched on by default once the module is configured; off entirely suppresses drop-off/pickup/override notifications.
* **Request expiry** — how long an "I'm here" request stays in the gate queue before it's dropped as stale (default 45 minutes).
* **Late pickup cutoff time** — a reference time for identifying students still on campus past the expected pickup window.
* **Allow self-checkout** — a school-wide switch for older students who may leave campus without a registered pickup person; still requires marking individual students as eligible.

## Alerts

Every drop-off, pickup, and override sends an alert to the student's guardians: a push notification if they have the sERP mobile app installed and notifications enabled, falling back to SMS otherwise. An override additionally alerts a school admin directly, regardless of the general alert setting, since a bypassed verification is the one event that should never pass unnoticed.
