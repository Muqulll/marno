# Marno Wire Protocol Specification (v0.1 Draft)

This document defines how Marno peers discover each other, establish a trusted connection, and transfer files or clipboard data over a local network.

## 1. Discovery (mDNS / DNS-SD)

Peers broadcast their presence on the local network using mDNS:

- **Service Type:** `_marno._tcp.local.`
- **Default Port:** `53317` (TCP)
- **TXT Records:**
  - `id` — Persistent random UUIDv4 identifying the device
  - `name` — Human-readable device name (e.g., `EliteBook-850-G8`, `Galaxy-S22`)
  - `proto` — Protocol version (`1`)

Peers only use mDNS to discover each other's IP address, port, and device ID. No files or sensitive data are sent over mDNS.

## 2. Transport & Security

- **Transport:** TCP
- **Encryption:** TLS 1.3 (planned for v0.2; plain TCP allowed only on trusted local dev builds during v0.1)
- **Trust Model (v0.2):**
  1. Each device generates a self-signed TLS certificate on first launch.
  2. First-time pairing displays a 6-digit numeric code on both screens.
  3. Once confirmed by the user, both peers pin each other's certificate SHA-256 fingerprint.
  4. Unpaired devices cannot initiate file transfers or clipboard pushes.

## 3. Message Framing

TCP is a raw byte stream, so every message is **length-prefixed**:

```text
[ 4 bytes: uint32 big-endian payload length ][ 1 byte: message type ][ N bytes: payload ]
```

- `N` is the exact byte length of `payload` and **excludes** the 4-byte length prefix and 1-byte message type.
- **Message Types:**
  - `0x01` — **JSON Control Message** (UTF-8 encoded JSON)
  - `0x02` — **Binary File Chunk** (raw file bytes)

## 4. Control Messages (`0x01`)

All control messages are JSON objects containing a `"type"` field.

### `HELLO` (Handshake)
Sent by both peers immediately after connecting.
```json
{
  "type": "HELLO",
  "proto": 1,
  "device_id": "550e8400-e29b-41d4-a716-446655440000",
  "device_name": "EliteBook-850-G8"
}
```

### `OFFER` (Request to Send File)
Sent by the sender before transmitting file bytes. `size` is a non-negative integer (`uint64`) in bytes; `sha256` is a 64-character lowercase hex digest.
```json
{
  "type": "OFFER",
  "transfer_id": "a1b2c3d4",
  "filename": "video.mp4",
  "size": 104857600,
  "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
}
```

### `ACCEPT` / `REJECT`
Receiver's response to an `OFFER`.
```json
{
  "type": "ACCEPT",
  "transfer_id": "a1b2c3d4"
}
```
```json
{
  "type": "REJECT",
  "transfer_id": "a1b2c3d4",
  "reason": "USER_DECLINED"
}
```

### `DONE` (Transfer Complete)
Sent by the receiver after verifying the SHA-256 checksum matches the `OFFER`.
```json
{
  "type": "DONE",
  "transfer_id": "a1b2c3d4",
  "status": "OK"
}
```

### `ERROR`
Sent if either side encounters a fatal issue (disk full, checksum mismatch, aborted).
```json
{
  "type": "ERROR",
  "transfer_id": "a1b2c3d4",
  "reason": "CHECKSUM_MISMATCH"
}
```

### `CLIPBOARD` (Planned)
Sent after pairing/authentication to push clipboard content directly to a peer.
```json
{
  "type": "CLIPBOARD",
  "mime": "text/plain",
  "content": "https://example.com"
}
```

## 5. File Transfer Flow

In `v0.1`, a single TCP connection carries **one transfer at a time**, so `0x02` frames do not repeat `transfer_id`.

1. Sender opens a TCP connection to the receiver's discovered IP and port.
2. Both sides exchange `HELLO`.
3. Sender sends `OFFER` with the file name, exact byte size, and SHA-256 hash.
4. Receiver sanitizes `filename` (stripping directory traversal such as `../` or leading `/`), resolves any collision policy (e.g., reject or suffix), and responds with `ACCEPT` or `REJECT`.
5. On `ACCEPT`, sender streams the file as `0x02` binary frames in **64 KiB chunks** (`65536` bytes; final chunk may be smaller).
6. Receiver writes incoming chunks to a temporary `<filename>.part` file while tracking bytes received.
7. Once `bytes_received == size`, the receiver computes the SHA-256 hash of the `.part` file:
   - If it matches: atomically rename `<filename>.part` → `<filename>` and send `DONE`.
   - If it fails: delete `<filename>.part` and send `ERROR` (`CHECKSUM_MISMATCH`).
8. On disconnect or cancel before completion, the receiver removes any incomplete `.part` file.

## 6. Versioning & Compatibility

- Breaking changes to message framing or required fields increment `proto`.
- Unknown optional JSON fields must be ignored by receivers for forward compatibility.
