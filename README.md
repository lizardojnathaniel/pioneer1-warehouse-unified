# Pioneer 1 Warehouse — Unified Inventory

Private development repository for the Unified Inventory application.

## Current milestone

- Connects to the existing Firebase project `rig-site-inventory`.
- Authenticates with the existing Firebase email/password account.
- Reads the existing Rig Site `items` collection in real time.
- Shows a consolidated warehouse view and item details.
- Includes matching priority: Part Number, then JDE Number, then Item Name.
- Does not write to or delete existing Rig Site records.
- Drilling Yard stock is intentionally not enabled until its collection design and Firestore security rules are reviewed.

## Safety

The original `my-inventory` application and its data remain untouched. Do not add write operations or deploy a Drilling Yard collection until the Firestore rules have been reviewed and the new collection permissions are prepared.

## Local preview

Serve this folder using a local web server (not `file://`) and open `index.html`. Sign in with the existing Rig Site Inventory administrator email and password.
