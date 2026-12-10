# Kestrel threat list

This repository holds the signed threat list that the Kestrel mobile security app downloads. It is
produced by the list pipeline and published as is; nothing here is edited by hand.

| File | Content |
|------|---------|
| `list.json` | The signed list: `{"payload": base64, "key_id": "...", "sig": base64}`. The payload is JSON with a version, creation and expiry times and the blocked domain names. The signature is Ed25519 over `"KALKAN-LIST-v1\n" + SHA-256(payload)`. |
| `status.json` | Version, creation and expiry times (Unix seconds), signing key id, number of domains, SHA-256 of `list.json`, the number of entries each source contributed, and the revoked signing keys (if any). |
| `history.jsonl` | The `status.json` of recent publications, one per line. |

The branch is rewritten on every publication (a single commit), so older lists are not kept here.

## Signing keys

The list is signed with a production Ed25519 key that is built into the app. The app rejects a list
signed by any other key, an older list than the one it has, and an expired list.

| Key id | Role | SHA-256 of the raw public key |
|--------|------|-------------------------------|
| `prod-2026-a` | active (signs every list) | `da6cbeba9f29e4cbeaa70f38ac984eda44f76221b548d216919fb8d3ef33de77` |
| `prod-2026-b` | backup (kept offline; signs only to revoke the active key) | `372f5aa3bf5f0c8a76d8502f45c4d7276f0cbfb80974a9e977599cf718f519e9` |

The earlier preview key `preview-2026-11` is retired and must not be trusted; builds made since 2026-11-26 do not accept it.

The app is not yet generally released; the format and the location can still change.

## Sources

| Source | What it contributes | Terms |
|--------|---------------------|-------|
| CERT Polska warning list (`hole.cert.pl`) | Domain names used for phishing, mostly targeting users in Poland | https://cert.pl/en/warning-list/ |

Entries are normalised, de-duplicated and filtered before signing (well-known legitimate domains and
shared hosting platforms are never listed as a whole).

Naming a source states where the data came from. It does **not** mean that the source cooperates
with, endorses or is otherwise associated with Kestrel. The data is provided without any warranty
of accuracy or completeness, by the sources and by us.

## Reporting a wrong entry

If a domain is listed here by mistake, please report it to the source that listed it (see the table
above) and open an issue in this repository so we can check our filtering.
