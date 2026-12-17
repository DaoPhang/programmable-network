# Week 9: same change three ways (NETCONF, RESTCONF, gNMI) 

The change: VLAN 30 "cameras" on sw1, and port eth3 into VLAN 30. One run of each script:
`runs/m2-base.txt` (nc_vlan.py), `runs/m3-base.txt` (rc_vlan.py), `runs/m4-base.txt` (gn_vlan.py).

## How I measured

- Byte counts come from the switch's own log (terminal 2), saved per run as `runs/*-swlog.txt`.
Each request line ends `[N bytes in, M bytes out]`.
- Only the requests that make the change are counted, not the read-backs (get-config, GET, Get) and
not gNMI's Capabilities, as the lab page says.
- What the log counts is different per protocol (from reading labdevice.py's logging code):
NETCONF counts the whole XML message including the `<rpc>` / `<rpc-reply>` wrapper, but not the
1.1 chunk framing;
RESTCONF counts the HTTP request line, headers and body, and the response headers and body;
gNMI counts the protobuf messages only, without gRPC/HTTP/2 framing.
None of them include SSH or TLS encryption overhead.
- Messages = requests plus replies. For NETCONF there are two counts: the 5 RPCs that make the change, and
the whole session (adding the hello exchange and close-session). The switch doesn't log the hello's
size, so the hello is counted as messages only, not bytes.

## Table


|                                            | NETCONF                                                                                                                                                                                                              | RESTCONF                                                                                                                                                                                    | gNMI                                                                                                                                      |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Transport and port                         | SSH subsystem `netconf`, port 830 (`runs/m1-netconf-by-hand-swlog.txt:1`)                                                                                                                                            | HTTPS, port 443, self-signed cert (`runs/m3-discovery.txt`)                                                                                                                                 | gRPC over HTTP/2, port 9339, no TLS in the lab (`runs/m0-portcheck-native-resolver.txt`)                                                  |
| Encoding                                   | XML (`runs/m2-base.txt`)                                                                                                                                                                                             | JSON, `application/yang-data+json` (`runs/m3-base.txt`)                                                                                                                                     | protobuf, values as `json_ietf` (`runs/m4-base.txt`)                                                                                      |
| Messages for the change                    | 5 RPCs = 10 messages (lock, edit-config, validate, commit, unlock: `runs/m2-base-swlog.txt:3-8`). Whole session: 14 (+ hello each way, + close-session and its reply)                                                | 2 requests = 4 messages (POST, PATCH: `runs/m3-base-swlog.txt:3,5`)                                                                                                                         | 1 Set = 2 messages (`runs/m4-base-swlog.txt:5`)                                                                                           |
| Bytes, both ways, for the change           | 1381 in + 700 out = **2081** (`runs/m2-base-swlog.txt:3-8`). With close-session (184 + 140): 2405, hello not logged                                                                                                  | 373 + 175 + 390 + 124 = **1062** (`runs/m3-base-swlog.txt:3,5`)                                                                                                                             | 114 + 80 = **194** (`runs/m4-base-swlog.txt:5`)                                                                                           |
| What an error looks like                   | `<rpc-error>` with error-type, error-tag, error-severity, error-path, error-message (`runs/m2-invalid-name.txt`); lock errors add `<error-info><session-id>` (`runs/m2-lock-nc.txt`)                                 | HTTP status (400, 404, 409) plus `ietf-restconf:errors` JSON with the same fields: error-type, error-tag, error-path, error-message (`runs/m3-invalid-name.txt:12-18`, `runs/m3-rerun.txt`) | gRPC status code plus one text string: `INVALID_ARGUMENT: Unsatisfied range - value "5000" ...` (`runs/m4-also-bad.txt:44`)               |
| What was all-or-nothing                    | Everything between lock and commit: a failed edit-config was discarded, "nothing was committed" (`runs/m2-invalid-name.txt`). A confirmed commit can also be undone as a whole (`runs/m2-confirmed-60-swlog.txt:22`) | Each request on its own: POST 201 then PATCH 404 left VLAN 30 behind (`runs/m3-bad-port.txt:12,24`, `runs/m3-bad-port-leftover.txt`)                                                        | One Set: 2 good updates + 1 bad one, "nothing applied" (`runs/m4-also-bad-swlog.txt:4`, Get after it shows only VLANs 1 and 10)           |
| Can you stage a change and apply it later? | Yes: candidate datastore, validate, then commit; confirmed commit with automatic rollback (`runs/m2-confirmed-60-poll.txt`)                                                                                          | No: every write goes straight to running (`running changed` in `runs/m3-base-swlog.txt`)                                                                                                    | No: Set applies at once (`running changed` in `runs/m4-base-swlog.txt`)                                                                   |
| Can you be told when something changes?    | Not used in this lab (the switch's hello has no notification capability: `runs/m1-netconf-by-hand-received.txt`)                                                                                                     | No, only polling (the 5-second curl loop in `runs/m2-confirmed-60-poll.txt`)                                                                                                                | Yes: Subscribe STREAM/ON\_CHANGE, first update with `sync_response: true`, then each change as it happened (`runs/m4-subscribe-eth3.txt`) |
| You'd choose it for…                       | Config changes that must be safe: staged, validated, locked, confirmed, rollback                                                                                                                                     | Quick scripts, web tools and one-off reads/writes, since any HTTP client works                                                                                                              | Telemetry and streaming state from many devices; small atomic Sets                                                                        |


## Which protocol used the most bytes, and why? Does it matter?

NETCONF used the most for this change (2081 bytes, about 2x RESTCONF and about 10x gNMI). It sends more
messages (5 RPCs with their replies, because of lock, validate and unlock) and every one is
XML with namespaces and an `<rpc>` wrapper; even an `<ok/>` reply is 140 bytes.
RESTCONF's bytes are mostly HTTP headers: the POST body was 85 bytes but the request was 373 (`runs/m3-base.txt:12`,
`runs/m3-base-swlog.txt:3`). gNMI's protobuf is binary and has no text tags.

For one change it doesn't matter: 2 KB is nothing. For a counter every second from 2,000 switches it does:
polling with RESTCONF GETs costs headers on every request and every response, while a gNMI subscription
sends only the changed value in a small protobuf message, over one long-lived stream.

## Which protocol for which job

- NETCONF: changing device configuration safely, especially across several devices (candidate, validate,
confirmed commit, locks). Step 6 uses it for that reason.
- RESTCONF: simple integrations and quick reads, or a single change where partial failure is easy to clean up.
- gNMI: monitoring and telemetry at scale (Subscribe), and atomic multi-path changes to one device.