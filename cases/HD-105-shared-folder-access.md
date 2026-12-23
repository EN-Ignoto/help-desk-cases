# HD-105: User is denied access to a shared folder

**Status:** Completed, December 1, 2026 (simulated ticket)

## Reported problem

Taylor, a standard user, could sign in to Windows but was denied access to the TeamDocs shared folder. Taylor needed to read the files, not change them.

## What I checked

I signed in as Taylor and got the same access denied result.

## Resolution

From the administrator account, I added Taylor through the folder's sharing settings. The share permission showed **Everyone: Read**, and the folder's Security tab listed Taylor.

## Verification

Signed in as Taylor:

- Opening the sample document from the share worked.
- Saving a change back to the share was blocked, which matched the read-only requirement.

## Limitation

I checked the permissions after adding Taylor, so I did not record what they were before the change. Next time I would record them first.

## Why both checks matter

I tested opening to confirm that Taylor had the access they needed, and saving to confirm that they did not have more than they needed. I tested from Taylor's account because an administrator has different permissions, so a test from that account would not show what Taylor can do.

## What I noticed

Taylor could save a copy to their own Downloads folder and edit that copy. The original on the share did not change. Read-only access protects the original file, but it does not stop someone from copying what they can read.
