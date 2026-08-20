# Overview

SDES-SRTP and DTLS-SRTP are both supported in sipXmediaLib / sipXmediaAdapterLib.

However this support is disabled in the default builds.

When RTCP is enabled (the default - i.e. `EXCLUDE_RTCP` is not defined), outbound 
RTCP reports are protected as SRTCP and inbound SRTCP is unprotected, under the 
negotiated crypto suite. Both the SDES and the DTLS-SRTP key paths are supported. 
RFC 5761 rtcp-mux is supported as well.

# Build Requirements

- The preprocessor define **ENABLE_SRTP** must be defined in:
  - **sipXmediaLib** — the SRTP/SRTCP implementation itself
  - **sipXmediaLibTest** — to compile `MpSrtpTest`
  - **sipXmediaAdapterLibTest** — to compile `CpDtlsTest` and `CpSrtcpTest`

  Defining it anywhere else has no effect. No public header is conditional on it,
  and callers such as `CpTopologyGraphInterface` simply call into sipXmediaLib
  (see the "Will NoOp if ENABLE_SRTP is not defined" call sites). In particular
  **sipXmediaAdapterLib** does *not* need it.

- **libsrtp** must be linked into sipXmediaLib and anything that links it.  On
  Windows you can add the (`sipXmediaLib/contrib/libsrtp`) as a project reference.
  On Linux it is more common to just install the libsrtp package (libsrtp2-dev).

- For DTLS-SRTP support, **HAVE_SSL** must be defined, and the OpenSSL headers and
  import libraries must be on the include and link paths, in:
  - **sipXmediaLib** — `MpDtls`, `MpDtlsIdentity`
  - **sipXmediaAdapterLibTest** — to compile `CpDtlsTest`
  - **sipXportLib** — not used by DTLS-SRTP itself, but enabling `HAVE_SSL` in
    sipXmediaAdapterLibTest also compiles `CpCryptoTest`, which links
    `UtlCryptoKeySym` and `OsSocketCryptoProxy` — classes that live wholly inside
    `#ifdef HAVE_SSL`

  sipXtackLib also has `HAVE_SSL` code, but it is for SIP and HTTP over TLS and is
  unrelated to DTLS-SRTP.

# SRTCP

## Where the SRTCP key comes from

This differs between the two keying protocols:

- **SDES** (RFC 4568) carries one master key per media line, and it protects both
  SRTP and SRTCP however the ports are laid out.
- **DTLS-SRTP** (RFC 5764) keys a DTLS association, and *without* rtcp-mux, RTP and
  RTCP are separate associations with unrelated master keys. *With* rtcp-mux there
  is one association and one key covering both.

## Implementation notes

- Outbound RTCP is rendered on the RTCP manager thread rather than the media
  thread, so the RTCP renderer keeps its own libsrtp session, separate from
  `MprToNet`'s. `MprFromNet` likewise keeps separate unprotect contexts for RTP
  and RTCP.

  Under SDES both contexts hold the same master key, which is sound because RFC
  3711 derives the SRTP and SRTCP session keys from it under different labels — an
  RTCP-only session is equivalent to the RTCP half of a shared one. Under
  DTLS-SRTP without rtcp-mux they hold genuinely different master keys, one per
  association, so the split is mandatory rather than merely convenient.

- With DTLS-SRTP, keys do not exist until the handshake completes. RTCP reports
  generated before that are **dropped rather than sent unprotected**, and inbound
  RTCP received before that is discarded. Both mirror what the media path already
  does during the handshake window.

- The same withholding latch applies to SDES, since `startRtpSend()` posts the key
  asynchronously while socket setup happens synchronously. The latch engages only
  for a crypto suite that can actually be keyed — a suite libsrtp has no cipher
  for, or a build without `ENABLE_SRTP`, leaves RTCP flowing in the clear rather
  than silently stopping it. Unencrypted media is logged loudly by
  `MpSrtp::setSrtpParams`; silently dead RTCP would not be.

- **DTLS-SRTP runs two handshakes per connection** without rtcp-mux: one over the
  RTP socket and one over the RTCP socket. RFC 5764 section 3 requires a separate
  DTLS association for each source/destination port pair, and section 4.2 has each
  association discard the key material for traffic it does not carry. So the RTP
  association keys SRTP and the RTCP association keys SRTCP, from two unrelated
  master keys. Both must complete before `getDtlsSrtpStatus()` reports the
  connection complete and verified.

# Application Use

## SDES-SRTP Support

SDES-SRTP is enabled on a per-connection basis through the **startRtpSend()** and
**startRtpReceive()** overloads on `CpTopologyGraphInterface` that accept a
`SdpMediaLine::SdpCryptoSuiteType` and a base64-encoded master key+salt string.

The SIP/SDP layer is responsible for negotiating the crypto suite and key via the
SDP `a=crypto` attribute (RFC 4568), then passing those values into the two
`startRtp*` calls after `setConnectionDestination()`.

The standard (no-crypto) overloads of both methods remain available for
unencrypted sessions; calling the crypto overload on a connection already
configured for DTLS-SRTP is an error.

## DTLS-SRTP (RFC 5764) Support

At application startup, optionally call the static
**CpTopologyGraphInterface::setDtlsIdentity()** with paths to a PEM certificate and
matching private key; if omitted, a self-signed ECDSA P-256 certificate is
auto-generated on first use.

Call the static **getLocalDtlsFingerprint()** to retrieve the fingerprint string to
advertise in outgoing SDP `a=fingerprint` lines.

Per connection, call **setDtlsSrtpParams()** with the remote fingerprint, hash
algorithm (e.g. `"SHA-256"`), and the resolved `a=setup` role
(`TCP_SETUP_ATTRIBUTE_ACTIVE` or `TCP_SETUP_ATTRIBUTE_PASSIVE` — the SIP layer must
resolve `actpass` before calling). The DTLS handshake starts automatically once
both `setDtlsSrtpParams()` and `setConnectionDestination()` have been called; SRTP
keys are installed internally on completion. Use the non-keyed overloads of
`startRtpSend()` and `startRtpReceive()` for DTLS-SRTP connections — do not pass
keys manually.

Completion or failure is reported via the notification dispatcher as
`DTLS_HANDSHAKE_COMPLETE` or `DTLS_HANDSHAKE_FAILED`. **getDtlsSrtpStatus()** is a
non-blocking poll-based alternative, returning `handshakeComplete`,
`fingerprintVerified`, and the negotiated suite.

The static **setDtlsSrtpProfiles()** and **setDtlsHandshakeTimeout()** methods allow
optional process-level tuning of the offered cipher suites and handshake timeout
respectively.

## rtcp-mux (RFC 5761) Support

```cpp
OsStatus setRtcpMux(int connectionId,
                    CpMediaInterface::MEDIA_STREAM_TYPE mediaType,
                    UtlBoolean enabled);
```

Enable multiplexing per connection and stream, **only once it has actually been
negotiated — never merely proposed.** RFC 5761 section 5.1.1: if the answer does
not contain `a=rtcp-mux`, the offerer must not multiplex.

- **As offerer:** put `a=rtcp-mux` in the offer, then call this only if the answer
  echoes it. Nothing needs to be called at offer time — the connection keeps
  listening on both ports meanwhile, which is exactly what section 5.1.1 requires.
- **As answerer:** call this before generating an answer that echoes `a=rtcp-mux`.

When enabled:

- RTCP is sent to, and expected on, the RTP port. The RTCP socket stays open but
  idle, and the `rtcpPort` argument of `setConnectionDestination()` is ignored.
- Inbound packets can no longer be told apart by which socket delivered them, so
  they are classified by packet type instead (section 4: the RTCP types 192–223
  never collide with an RTP payload type). sipXtapi's own dynamic payload IDs
  start at 96 and so never alias.
- DTLS-SRTP collapses to a single association covering the one port, which keeps
  both halves of its key material — one handshake instead of two.

**Ordering matters, in two ways:**

- Call before `startRtpSend()` / `startRtpReceive()`. Those bind the sockets into
  the flowgraph and start the RTCP renderer, and the renderer needs to know which
  socket to write to.
- Call before the DTLS-SRTP handshake is triggered, i.e. before whichever of
  `setDtlsSrtpParams()` / `setConnectionDestination()` completes that pair.
  Multiplexing decides whether one DTLS association suffices or two are required.

It is refused with `OS_INVALID_STATE` once RTP is running, since the socket layout
cannot change under a live stream.

rtcp-mux does **not** require SRTP — it works on a plain build with neither
`ENABLE_SRTP` nor `HAVE_SSL` defined.

## Diagnostics: inbound packet counts

```cpp
OsStatus getRtpPacketCounts(int connectionId,
                            CpMediaInterface::MEDIA_STREAM_TYPE mediaType,
                            int& rtpPackets,
                            int& rtcpPackets);
```

Returns inbound packets accepted on a connection: RTP, and RTCP that was
classified, ungated, and successfully unprotected.

This answers "is the peer's media arriving" and "is its RTCP getting through" —
and it matters most under rtcp-mux, where RTCP shares the RTP port and a
misclassification would otherwise fail silently.

The counters are incremented on the NetInTask thread and read without
synchronisation, so a value may lag the wire by a packet.

# Application Responsibilities

SDP negotiation is entirely the application's job; the media layer only consumes
the result:

| Attribute | Parsed by sipXsdpLib / sipXtackLib? |
|---|---|
| `a=crypto` (RFC 4568) | Yes — suite types are modelled in `SdpMediaLine` |
| `a=fingerprint` / `a=setup` (RFC 5764) | Application supplies the resolved values |
| `a=rtcp-mux` (RFC 5761) | **No** — not implemented anywhere in sipXsdpLib or sipXtackLib. `setRtcpMux()` is how the negotiated result reaches the media layer. |

# Tests

| Suite | Project | Requires |
|---|---|---|
| `MpSrtpTest` | sipXmediaLibTest | `ENABLE_SRTP` |
| `MpRtcpMuxTest` | sipXmediaLibTest | RTCP only — runs on a plain build |
| `CpSrtcpTest` | sipXmediaAdapterLibTest | `ENABLE_SRTP` + RTCP |
| `CpRtcpMuxTest` | sipXmediaAdapterLibTest | RTCP only — runs on a plain build |
| `CpDtlsTest` | sipXmediaAdapterLibTest | `ENABLE_SRTP` + `HAVE_SSL` |
| `CpCryptoTest` | sipXmediaAdapterLibTest | `HAVE_SSL` (also in sipXportLib) |

The rtcp-mux suites are deliberately gated on RTCP alone rather than on
`ENABLE_SRTP`, because multiplexing does not depend on SRTP and the Release
configurations do not define `ENABLE_SRTP` — anything gated on it compiles to
nothing in CI.