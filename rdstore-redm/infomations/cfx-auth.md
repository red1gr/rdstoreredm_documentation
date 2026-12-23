# Cfx auth

The Cfx asset escrow system encrypts the critical files of RDStore resources to protect them from unauthorized use or changes. Read more about the [escrow system](https://forum.cfx.re/t/introducing-asset-escrow-for-your-resources/4777151).

## Failed to verify protected resource

**Error:** `Failed to verify protected resource rd_resourcename`

**Cause:** files were corrupted or skipped during transfer.

**Fix:** upload all the files again, including the `.fxap` files.

## Missing required entitlement

**Error:** `You lack the required entitlement to use rd_resourcename`

**Cause:** your server license key doesn't belong to the account that bought the asset.

**Fix:** check in Keymaster that the license key is on the purchasing account, then restart your server.

## Syntax errors

**Error:** `SYNTAX ERROR </1>` or similar.

**Cause:** outdated artifacts, or edited encrypted files.

**Fix:** update to artifact version 4960 or newer, don't edit encrypted files, and restart your server.
