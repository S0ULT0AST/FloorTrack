# FloorTrack Decisions

Code and architecture decisions for FloorTrack, newest first. Each entry records what was decided, why, and the alternatives that were rejected.

---

## 2027-01-01: Fix Serial on the live Apps Script FloorTrack (Version 139)

**Scope:** The live Google Apps Script app ("Floor Track Backend"), not the Next.js rebuild in this repo. Eddie approved this as a one-time exception to the rule that the live Apps Script version is not touched.

**Decision:** Version 139 adds a "✎ Fix Serial" button under Edit Details for **unsold** items in `FloorTrack.html`, with a new server file `SerialFix.gs` (`fixItemSerial`). `Code.gs` was not changed.

**Behavior:**
- Only `eddie@charliewilsons.com` with the admin role sees or can use it, and the server checks this again.
- The old serial can't be deleted or blanked. The user has to enter a corrected serial, and the fix is rejected if that serial is blank, unchanged, or already used by another unsold item.
- The fix is blocked on items with an active transfer, a batch queue entry, or a lock held by another user. Completed and cancelled transfers are not rewritten.
- The sheet is updated first and rolled back if the app's save fails.
- Every fix writes a `SERIAL_FIX` audit entry with the old serial, the new serial, and who made the change. The item keeps a `priorSerials` list, so its activity log still shows its history under old serials.
- **Reason field:** In Version 139, the popup's reason field is **optional**. When a reason is entered, it is written to the audit entry. Making it required is a planned follow-up and needs a new version.

**Why:** Serial typos kept recurring. Serials that were blank or changed with no explanation made it impossible to trace problems back to their cause.

**Alternatives rejected:**
- Allowing the serial field to be edited or deleted directly. This made it too easy to wipe a serial with no accountability.
- A free-text note with no structured audit entry. It was too vague for auditing.
- Editing `Code.gs` directly. That risked overwriting newer live logic, so the fix was added as a separate file.
- Allowing fixes on sold items. That would break matching between the Email Log and Tracker.

**Deployment:** Version 139 was published as a new version of the existing web app deployment, not as a new deployment, so the URL, logins, and data stay the same. Version 138 is kept, and switching the deployment back to it is a one-click rollback. The separate Version 61 deployment was not touched.
