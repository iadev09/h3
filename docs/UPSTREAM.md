# Upstream review

Reviewed 2026-12-06 from fork `0c73138` and common base `43745ad`, with 11
fork-only commits and four upstream-only commits. Merge `e4b9d39` brought in
upstream through `8485672` (#370, #393, #394, #395). The WebTransport driver,
CONNECT lifecycle, close capsules and error mapping from #381–#384 remain
the fork's baseline.

The `adopt:` prefix marks an adaptation maintained in the fork. Its subject
identifies the upstream PR or commit. Exact imports retain the original
commits and authorship.

| Upstream PR | Reviewed head | Fork decision |
| --- | --- | --- |
| [#368](https://github.com/hyperium/h3/pull/368) | `09edd81` | Merged at `a0b95af`. Preserve ownership of DATA chunks across Quinn writes and backpressure. |
| [#373](https://github.com/hyperium/h3/pull/373) | `a0a7a53` | Merged at `f35549d`. Empty DATA frames do not end a body. |
| [#339](https://github.com/hyperium/h3/pull/339) | `0662899` | Merged at `785587a`. Deliver buffered frame bytes before a connection error. Peer stream resets still surface immediately. |
| [#341](https://github.com/hyperium/h3/pull/341) | `4709a75` | `2bd1cb5` takes the implementation through `38d625c` and adds validation of the datagram setting's boolean wire values. |
| [#385](https://github.com/hyperium/h3/pull/385) | `32eca77` | `f52b616` waits for the final response. Its test uses numeric status 103 with the existing `http` dependency. |
| [#378](https://github.com/hyperium/h3/pull/378), [#377](https://github.com/hyperium/h3/pull/377) | `7ab9d00`, `e40e3f1` | `1612691` sets a local 64 KiB field section limit and makes header map capacity handling fallible. The peer default stays unlimited. |
| [#366](https://github.com/hyperium/h3/pull/366), [#387](https://github.com/hyperium/h3/pull/387) | `d1b6b8d`, `22a5aae` | `4a4479a` caps known buffered frames at 1 MiB by default and discards unknown payloads incrementally. DATA and WebTransport remain streaming. |
| [#394](https://github.com/hyperium/h3/pull/394) | `9eba1f4` | `864a377` keeps the full CONNECT stream ID on the wire and uses contiguous request ordinals for retirement. |
| [#364](https://github.com/hyperium/h3/pull/364) | `4a9656f` | `f249195` adapts received field checks with stream-scoped errors. Cookie field lines remain separate at the protocol boundary. |
| [#374](https://github.com/hyperium/h3/pull/374) | `2929487` | Already covered by the single connection driver for both stream directions. Revisit if the driver gains separate waiters. |
| [#363](https://github.com/hyperium/h3/pull/363) | `9358b6e` | Deferred. The proposed codepoint serves an older WebTransport dialect. Revisit with browser tests and explicit session-capacity behavior. |
| [#380](https://github.com/hyperium/h3/pull/380) | `b41ee63` | Deferred. The active stateless decoder already rejects dynamic references. Revisit before enabling dynamic QPACK on connections. |
| [#391](https://github.com/hyperium/h3/pull/391) | `c047e02` | Deferred as a whole. Header checks overlap #364. Evaluate critical-stream closure independently. |

The remaining open PRs reviewed include #389 (duplicate SETTINGS coverage),
#392 (fuzz infrastructure), and #390 (release). API changes and unrelated
features remain outside this update. The upstream extension-stream buffer
limit from #370 is configurable and defaults to unlimited. The advertised
WebTransport session count still does not enforce admission by itself.

When a PR changes or merges, compare its new head with the reviewed SHA and
the matching `adopt:` commit. Check whether the upstream version preserves
fork ownership and error semantics before reconciling it by merge. Record the
accepted SHA and any remaining adaptation here. Protocol references include
[RFC 9114](https://www.rfc-editor.org/rfc/rfc9114.html),
[RFC 9204](https://www.rfc-editor.org/rfc/rfc9204.html),
[RFC 9297](https://www.rfc-editor.org/rfc/rfc9297.html), and
[WebTransport over HTTP/3 draft 17](https://datatracker.ietf.org/doc/html/draft-ietf-webtrans-http3-17).

## Validation

The macOS arm64 workspace suite passed with all features and Quinn 0.11.9.
Feature builds covered H3 and Quinn without defaults, Quinn with `datagram`,
and WebTransport without defaults.

The #368 A/B compared release builds in four alternating runs per binary.
Four concurrent quiche clients downloaded 128 HTTP/3 responses of 2 MiB per
run over loopback. Full body verification passed before timed requests. Median
throughput was 120.8 MiB/s before and 118.1 MiB/s after. This trial did not
establish a throughput gain. The buffer test verifies payload storage is
shared, and the suite exercises cancelling a send under flow control.

### Claviron end-to-end

On 2026-12-06, Claviron `0.2.9` used all four local fork packages at `8326149`
with official Quinn `0.11.12` on macOS arm64. The `edge-server` and `uv-link`
examples ran on loopback. The client was aioquic `1.9.2` and verified TLS
against the test CA.

- HTTP/3 negotiated `h3`. A static GET returned `200` with the expected body.
  A POST through Orbit returned `200` and echoed all 32 KiB byte for byte.
- Two WebTransport CONNECT requests on one QUIC connection returned `200`
  with session IDs 8 and 12. Their bidirectional streams echoed text and a
  48 KiB binary message. A close capsule reset only its own session's stream.
  The sibling session and a later HTTP/3 GET continued to work.

The same checks passed again after resolving the four fork packages at
`0.0.5` and rebuilding the Claviron `0.2.9` source checkout. The Claviron
package version stayed at `0.2.9`.

Browser and production deployment testing remain open.
