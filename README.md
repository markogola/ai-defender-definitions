# AI Antivirus Defender – virus definitions

Signed virus definitions for the AI Antivirus Defender Android app.

- `threat_db.json` – malware signatures (SHA-256 hashes from MalwareBazaar/abuse.ch, package names, content patterns)
- `threat_db.json.sig` – ECDSA P-256 signature; the app rejects any file whose signature doesn't verify

Malware hash data courtesy of [MalwareBazaar](https://bazaar.abuse.ch/) by abuse.ch.
