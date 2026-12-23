# HD-104: Windows rejects both passwords after a reset

**Status:** Completed, December 1, 2026 (simulated ticket)

## Reported problem

Taylor reset a Microsoft account password. Windows then rejected both the old and the new password.

## What I checked

1. The new Microsoft password worked in a browser, and a separate administrator account could sign in to Windows. That pointed to Taylor's Windows sign-in rather than the whole computer.
2. Taylor's Windows account was a **local account**, not a Microsoft account.
3. I asked Taylor what "old password" meant. Taylor had tried two Microsoft account passwords, but not the local password that used to work.

## Cause

Resetting the Microsoft account password did not change the local Windows password.

## Resolution

I asked Taylor to use the existing local password.

## Verification

I signed out of the administrator account, signed in as Taylor, and confirmed that Taylor's desktop loaded.

## What I would tell the user

> "You changed your password online, but that change doesn't update this computer. The computer still uses your old computer password, so please sign in with that one. If you want the computer to use your new password too, you can change it on the computer itself after you sign in."
