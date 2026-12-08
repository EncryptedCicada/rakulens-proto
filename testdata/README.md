# Golden vectors

Byte-exact examples of the v1 framing. Both apps must decode these to the values below and, where noted, encode the values to exactly these bytes. If a test against a vector fails, one side changed the protocol.

All integers are little-endian. See `../README.md` for the format.

## control_ping.bin (9 bytes, encode + decode)

`00 04 00 00 00 4a 02 08 01`

* Envelope: channel `0x00` (control), length 4.
* Payload: `ControlMessage { ping: Ping { nonce: 1 } }`.
  Protobuf: field 9 (`ping`), wire type 2 → tag `0x4a`, length 2; then `Ping` field 1 varint → tag `0x08`, value `0x01`.

## media_single_fragment.bin (23 bytes, encode + decode)

`01 12 00 00 00 02 01 03 00 01 02 03 04 05 06 07 08 01 00 05 00 aa bb`

* Envelope: channel `0x01` (media), length 18 (16-byte header + 2 data bytes).
* Media header: `seq` = 0x0102, `flags` = 0x0003 (`END_OF_FRAME | KEYFRAME`), `pts_ns` = 0x0807060504030201, `fmt` = 1 (H.264), `rsvd` = 0, `frag` = 5.
* Data: `aa bb`.

## media_two_fragments.bin (51 bytes, decode + reassemble)

Two media envelopes back to back:

1. `seq` = 7, `flags` = 0x0002 (`KEYFRAME`), `pts_ns` = 1000, `fmt` = 1, `frag` = 0, data `KEY-` (4 bytes).
2. `seq` = 8, `flags` = 0x0001 (`END_OF_FRAME`), `pts_ns` = 1000, `fmt` = 1, `frag` = 1, data `FRAME` (5 bytes).

Reassembled: one keyframe, `pts_ns` = 1000, data `KEY-FRAME`.

## reserved_channel.bin (6 bytes, decode)

`02 01 00 00 00 ff`

* Envelope: channel `0x02` (reserved), length 1, payload `ff`. Receivers must skip it without error.
