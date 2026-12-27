# FreeCode public data

Shared records for [approved public apps](https://github.com/0XFREEAI/freecode-public-apps). [Open the Field Notes board](https://myapp.freecode.fun/).

## Privacy

Everyone can read this repository. The public board accepts anonymous edits and deletions. Git history can retain earlier values, even when a note is removed from the board. Use public, non-sensitive information only. The GitHub account that commits relay updates is the service identity, not an attribution to the individual visitor.

## What is saved

Each approved shared app has a JSON file at `tables/<subdomain>.json`. Changes are committed to the main branch before other visitors receive a live update. FreeCode relays requests and keeps only short-lived state in memory. No visitor needs a GitHub login. New visitors can load the last confirmed data after other browsers close.

An owner can initialize an approved table with this format.

```json
{
  "release": "SHA256_OF_THE_APPROVED_BINARY_PACKAGE",
  "version": 1,
  "records": {
    "welcome": {"rev": 1, "value": "Hello from FreeCode"}
  }
}
```

Use the exact digest from the corresponding published app. Enable the shared flag in its app directory entry. An existing table and matching release are required to accept edits. Level of access is public for every record on the board.

Every accepted change advances the table version. Each record has its own revision so simultaneous edits to different records can be saved independently. An edit based on a stale revision of the same key is rejected. Deletions are represented with a null value. Preserve those markers when maintaining a table.

Keys use 1–96 ASCII letters, digits, underscores or hyphens. Values are strings of up to 2,000 characters. Tables have a limit of 8,192 keys including deletion markers and 900,000 bytes of encoded JSON. The relay limits write traffic to protect the GitHub account. This is intended for small shared boards. A browser can read a cached copy if GitHub is unreachable. Online confirmation is required for durable public writes.
