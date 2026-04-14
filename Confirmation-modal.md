## Deletion confirmation modal

**Why:** Users could not complete delete after duplicates and did not trust end-state actions. These frames address that by (1) showing **backup status at the moment of confirm**, not elsewhere, (2) stating **recoverability up front** so deletion is less scary, (3) **error prevention** for mixed selections via a warning + **Delete anyway**, and (4) **immediate undo** after the fact.

Confirm modal → notification for immediate undo option.

### Confirmation (all backed up)

Backup summary + “safe to remove” + **30-day recovery** line before **Delete**.

![](wireframe-deletion-confirm-all-backed-up.png)

### Confirmation variant (risk)

When not everything is backed up: explicit **permanent** warning; primary action becomes **delete anyway** so the user has the final say.

![](wireframe-deletion-confirm-not-all-backed-up.png)

### Post-delete toast

Confirms count / space freed; **undo** for quick recovery.

![](wireframe-deletion-post-action-toast.png)
