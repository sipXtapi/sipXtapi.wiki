# ICE-Lite Support (WebRTC Interop)

**ICE-lite** (RFC 8445 §2.7 / RFC 5245 §2.7) was designed to be used by server-side
applications that have a permanent, predictable public IP address and do not require
complex NAT (Network Address Translation) traversal.

sipXtapi implements ICE-lite: the minimum subset of ICE required to interoperate with
a *full-ICE* peer such as a web browser. This, combined with [DTLS-SRTP](srtp)
and rtcp-mux, lets sipXtapi accept and answer calls from WebRTC endpoints.  

---

## What "ICE-lite" means here

An ICE-lite agent never gathers candidates, never runs connectivity checks, and never
nominates. It only:

1. Advertises a single host candidate in its SDP, plus `a=ice-lite`, `a=ice-ufrag` and `a=ice-pwd`.
2. **Responds** to STUN Binding Requests on its RTP socket, authenticating them with
   `USERNAME` + `MESSAGE-INTEGRITY` and signing the responses.
3. Accepts the peer's nomination (`USE-CANDIDATE`) and starts sending media to the address
   the nominating packet came from.

Everything hard about ICE — candidate gathering, prioritization, checklists, nomination —
stays on the browser's side. What sipXtapi had to add was the authenticated STUN responder
and a way to retarget the media path when the peer nominates.

| Capability | ICE-lite (sipXtapi) | Full ICE (browser) |
|---|---|---|
| Gathers host/srflx/relay candidates | No (single host candidate) | Yes |
| Sends STUN Binding Requests for ICE | No | Yes |
| Responds to STUN Binding Requests | **Yes, authenticated** | Yes |
| Runs connectivity checks / checklist | No | Yes |
| Nominates a pair (`USE-CANDIDATE`) | No — accepts the peer's | Yes |
| ICE role | Always controlled | Controlling |

---

## Application API

### `CpTopologyGraphInterface::setIceCredentials()`

```cpp
OsStatus setIceCredentials(int connectionId,
                           CpMediaInterface::MEDIA_STREAM_TYPE mediaType,
                           const UtlString& localUfrag,
                           const UtlString& localPwd,
                           const UtlString& remoteUfrag = "",
                           const UtlString& remotePwd   = "");
```

| Parameter | Meaning |
|---|---|
| `connectionId` | Connection returned by `createConnection()`. |
| `mediaType` | `CpMediaInterface::AUDIO_STREAM` or `VIDEO_STREAM`. |
| `localUfrag` | The value you advertise as `a=ice-ufrag` in your SDP answer. Required. |
| `localPwd` | The value you advertise as `a=ice-pwd`. Used as the HMAC-SHA1 key. Required. |
| `remoteUfrag` | The peer's `a=ice-ufrag`, from their offer. Required (used for `USERNAME` matching). |
| `remotePwd` | The peer's `a=ice-pwd`. Stored but **not used** in ice-lite mode — reserved for a future full-ICE implementation. |

Return values:

| Status | Meaning |
|---|---|
| `OS_SUCCESS` | Credentials applied to the stream's RTP socket. |
| `OS_INVALID_ARGUMENT` | Empty `localUfrag`, `localPwd` or `remoteUfrag`. |
| `OS_NOT_FOUND` | Unknown `connectionId`, or no RTP socket for that media type. |
| `OS_NOT_SUPPORTED` | `VIDEO_STREAM` requested in a build without `VIDEO`. |

Call it **after** `createConnection()` and **before** media starts flowing — in practice,
right after the SIP layer has generated the local ICE credentials for the SDP answer.
The setter is thread-safe (internal mutex on the socket); no flowgraph message hop is needed.

Calling it again re-arms the one-shot nomination callback — this is how an ICE restart is
handled.

## Putting it together: answering a WebRTC offer

sipXtapi does **not** generate the SDP answer for you — the SIP/application layer owns that.
A working ICE-lite answer needs:

1. Parse the offer: `a=ice-ufrag`, `a=ice-pwd`, `a=fingerprint`, `a=setup`, `a=rtcp-mux`,
   `m=... UDP/TLS/RTP/SAVPF`.
2. Generate your own `localUfrag` (≥ 4 chars) and `localPwd` (≥ 22 chars) — random, per call.
3. `createConnection()`, then:

```cpp
pMediaInterface->setIceCredentials(connectionId,
                                   CpMediaInterface::AUDIO_STREAM,
                                   localUfrag, localPwd,
                                   remoteUfrag, remotePwd);

// rtcp-mux must be set before RTP starts -- it decides the socket layout
pMediaInterface->setRtcpMux(connectionId, CpMediaInterface::AUDIO_STREAM, TRUE);

pMediaInterface->setDtlsSrtpParams(connectionId, CpMediaInterface::AUDIO_STREAM,
                                   remoteFingerprint,          // peer's a=fingerprint
                                   "sha-256",                  // its hash algorithm
                                   SdpMediaLine::TCP_SETUP_ATTRIBUTE_PASSIVE);
```

4. Build the answer with, at minimum:

```
a=ice-lite
a=ice-ufrag:<localUfrag>
a=ice-pwd:<localPwd>
a=candidate:1 1 UDP 2130706431 <your-ip> <rtp-port> typ host
a=rtcp-mux
a=setup:passive          (or active, per RFC 5763 against the offer)
a=fingerprint:sha-256 <CpTopologyGraphInterface::getLocalDtlsFingerprint()>
m=audio <rtp-port> UDP/TLS/RTP/SAVPF ...
```

5. Do **not** call `setConnectionDestination()` yourself for the ICE case — nomination does it
   with the correct post-NAT source address. Media flows once the browser nominates and the
   DTLS handshake completes.

---

## Requirements and build flags

* ICE-lite itself needs **no new build flags** — the STUN responder changes live in
  sipXportLib and are always compiled in.
* Real WebRTC interop additionally needs DTLS-SRTP: `ENABLE_SRTP` + `HAVE_SSL`, libsrtp and
  OpenSSL linked in. See [SRTP Support](srtp) and `readme.txt`.
* rtcp-mux should be enabled for WebRTC peers (see [Limitations](#limitations)).

---

## Limitations

* **ICE-lite only.** No candidate gathering, no connectivity checks, no checklists, no
  nomination, no ICE role conflict resolution, no aggressive nomination handling beyond
  accepting the first `USE-CANDIDATE`. The peer must be a full-ICE agent.
* **RTP socket only.** `setIceCredentials()` applies to the stream's RTP socket. A separate
  (non-muxed) RTCP socket is *not* ICE-authenticated, so **rtcp-mux is effectively required**
  for WebRTC peers. Browsers always offer `a=rtcp-mux`, so this is not a practical limit.
* **`remotePwd` is unused.** Stored for a future full-ICE implementation that would send
  outbound Binding Requests.
* **One-shot nomination.** Subsequent `USE-CANDIDATE` packets (e.g. a mid-call path switch)
  are ignored until `setIceCredentials()` is called again.
* **No TURN integration for ICE.** The existing sipXtapi STUN/TURN client is unrelated to this
  code path.
* **SDP generation is the application's job** — sipXtapi parses ICE attributes but does not
  author `a=ice-lite` / `a=candidate` lines.
* **Trickle ICE** is not handled specially; because the responder authenticates whatever
  arrives, trickled candidates from the browser simply work, but sipXtapi never trickles.

---

## Troubleshooting

Relevant log lines (facility `FAC_NET`, and `FAC_CP` for the media interface):

| Log | Meaning |
|---|---|
| `ICE Binding Request from <ip>:<port> dropped (USERNAME validation failed)` | The `USERNAME` was not `localUfrag:remoteUfrag`. Usually mismatched ufrags between your SDP answer and the `setIceCredentials()` call, or ufrags swapped. |
| `ICE Binding Request from <ip>:<port> dropped (MESSAGE-INTEGRITY validation failed)` | `localPwd` does not match the `a=ice-pwd` you advertised. |
| `OsNatSocketBaseImpl::fireIceNomination: ICE candidate nominated: <ip>:<port>` | Peer nominated; media path is about to be retargeted. |
| `CpTopologyGraphInterface::setIceCredentials: applied to connectionId=… ` | Credentials accepted. |
| `CpTopologyGraphInterface::handleIceNomination: … calling setConnectionDestination` | Destination retargeted to the nominated address. |

Enable `PRI_DEBUG` on `FAC_NET` to get a crude parse dump of every inbound STUN message.

Common symptoms:

* **Browser shows ICE checks failing / connection state `failed`** — check for the two "dropped"
  log lines above; if there are none at all, the Binding Requests are not reaching the socket
  (firewall, wrong candidate address in your answer).
* **ICE connects but no audio** — nomination succeeded but DTLS did not; look at
  [DTLS-SRTP](srtp) handshake notifications.
* **Audio one way** — you probably called `setConnectionDestination()` with SDP addresses after
  nomination already set the correct post-NAT address.

---

## References

* RFC 8445 — Interactive Connectivity Establishment (ICE); §2.7 ICE-lite, §7.2.2 USERNAME,
  §7.3.1.5 USE-CANDIDATE
* RFC 5389 / RFC 8489 — STUN; §15.4 MESSAGE-INTEGRITY, §15.5 FINGERPRINT
* RFC 5763 / RFC 5764 — DTLS-SRTP framework and `UDP/TLS/RTP/SAVP(F)`
* RFC 5761 — Multiplexing RTP and RTCP on a single port