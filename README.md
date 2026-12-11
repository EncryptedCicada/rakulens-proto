# rakulens-proto

The wire protocol shared by the Rakulens Linux host (`rakulens`, Rust) and the Rakulens Android app (`rakulens-android`, Kotlin). It's language-neutral: each app generates its own types from the schema and implements the framing below, and both test their framing against the same golden byte vectors.

Both repositories include this one as a **git submodule** at `rakulens-proto/`.

```
proto/v1/control.proto   control messages (protobuf, package proto.v1)
testdata/                golden byte vectors + what they must decode to (see testdata/README.md)
```

## Protocol v1.0

The protocol runs over the Android Open Accessory (AOA) bulk pipe: one bulk IN and one bulk OUT endpoint, each a plain byte stream. A USB transfer may carry part of a message or several messages, so receivers must parse incrementally.

### Envelope

Every unit, in both directions, is wrapped in a 5-byte little-endian envelope:

```
 0        1                5
 +--------+----------------+---------------------+
 | chan u8| length u32 LE  | payload (length B)  |
 +--------+----------------+---------------------+
```

| `chan` | Payload |
|---|---|
| `0x00` | Control: exactly one protobuf `ControlMessage` (`proto/v1/control.proto`) |
| `0x01` | Media: media header + codec bytes (below) |
| `0x02`–`0x0F` | Reserved. Receivers skip them by length (forward compatibility) |
| anything else | Protocol error: tear the session down |

* `length` must not exceed the receiver's advertised limit (`Hello.max_control_message_size` / `max_media_fragment_size`; until Hello, 1 MiB). Larger is a protocol error.
* There is no magic number, checksum or resync: USB bulk delivery is reliable and ordered, so a framing error means a bug, and the session is torn down.

### Media header

The first 16 bytes of every media payload, little-endian:

```
 0      2      4               12     13     14     16
 +------+------+---------------+------+------+------+-------------
 |seq   |flags |pts_ns  u64    |fmt   |rsvd  |frag  | data ...
 |u16   |u16   |               |u8    |u8    |u16   |
 +------+------+---------------+------+------+------+-------------
```

| Field | Meaning |
|---|---|
| `seq` | Per-fragment counter across the whole session, wraps at 65535. A gap means lost data. |
| `flags` | bit 0 `END_OF_FRAME` (last fragment of a frame) · bit 1 `KEYFRAME` · bit 2 `CODEC_CONFIG` (H.264 SPS/PPS) · bit 3 `DISCONTINUITY` (new stream or reset; set on its first fragment) |
| `pts_ns` | Presentation timestamp in nanoseconds (capture time). Same for all fragments of a frame. |
| `fmt` | `MediaFormat` value from the schema (v1: always 1 = H.264) |
| `rsvd` | 0 |
| `frag` | Fragment index within the frame, from 0 |

Receivers reassemble fragments until `END_OF_FRAME`. After a `seq` gap or `DISCONTINUITY` they discard the partial frame and wait for the next keyframe (codec config still passes), and may send `RequestKeyframe`.

### Control flow

```
host → Hello                       (host always speaks first)
phone → Hello, CameraList, CapabilityList
host → ProbeRequest  ⇄  phone → ProbeResponse   (accept / counter-offer / impossible)
host → CommitRequest →  phone → CommitAck       (camera + encoder ready; rotation to display upright)
host → StreamStart   →  phone streams media
host → StreamStop
both → Ping / Pong every second; ErrorMessage on failure
```

During negotiation an `ErrorMessage` fails only that negotiation; outside it, it ends the session. A new host `Hello` restarts the session on the phone.

### Versioning

* `ProtocolVersion.major`: breaking changes (framing or semantics). Peers refuse a different major.
* `ProtocolVersion.minor`: additive changes. Unknown protobuf fields, messages and enum values are ignored; reserved channels are skipped.
* Change the schema only additively within v1 (new field numbers, new oneof cases). Never reuse or renumber fields; mark removed ones `reserved`.

## Using it

```sh
# add to rakulens (host) or rakulens-android (app)
git submodule add git@github.com:EncryptedCicada/rakulens-proto.git rakulens-proto

# after cloning either app
git submodule update --init

# pick up a newer protocol revision
git -C rakulens-proto pull && git add rakulens-proto
```

Each app pins the protocol revision it was built and tested against; bump the submodule in both when the schema or vectors change.
