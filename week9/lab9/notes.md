# Week 9 lab notes: same change three ways

> DRAFT by Claude Code. Every answer points to raw output in `runs/` or `safe-*.txt` (file:line).
> I'll rewrite these in my own words.

Setup notes: everything ran in one `python:3.12` container (`nlab`), with sw1 on 127.0.0.11 and sw2 on
127.0.0.12 (`runs/m0-portcheck.txt`, `runs/m0-baseline.txt`). gNMI needed `GRPC_DNS_RESOLVER=native`,
because gRPC's default resolver didn't use the `/etc/hosts` names (`runs/m0-portcheck.txt` vs
`runs/m0-portcheck-native-resolver.txt`, `runs/m4-env.txt`).

## Step 1: NETCONF by hand

- **Which capabilities show a candidate datastore and confirmed commit?** `capability:candidate:1.0` and
  `capability:confirmed-commit:1.1` (`runs/m1-netconf-by-hand-received.txt:5-6`).
- **Which module does it implement?** `example-vlans`, revision 2026-11-27 (`runs/m1-netconf-by-hand-received.txt:9`).
- **What's my session ID?** 3 (`runs/m1-netconf-by-hand-received.txt:11`).
- **What does get show that get-config doesn't, and why?** `get` includes `oper-status` on every port
  (`runs/m1-netconf-by-hand-received.txt:56-75`); `get-config` (from line 14) has only configuration.
  get-config reads a configuration datastore (running); get returns config plus operational state.
- **What is message-id for?** Each `rpc-reply` echoes the id sent (`runs/m1-netconf-by-hand-received.txt:14,50,81`),
  so a client can match a reply to its request.

## Step 2: NETCONF from Python

- **Rerun:** no error, same five `ok` replies (`runs/m2-rerun-swlog.txt`): merge is idempotent.
- **`--op create`: which error, and why would I want it?** `data-exists` (`runs/m2-create-existing.txt:32,38`).
  It's useful when I mean "this must be new": it stops me silently overwriting something already there.
- **`--name Cameras`: which rule stopped it, where, and was anything committed?** The `pattern` rule
  `[a-z][a-z0-9-]*` on the VLAN name, at `edit-config` (`runs/m2-invalid-name.txt:38`). Nothing was committed:
  the script discarded the candidate (`runs/m2-invalid-name.txt:40`).
- **`--target running`: why refused?** `operation-not-supported`, "no :writable-running capability"
  (`runs/m2-target-running.txt:37`). The hello in Step 1 lists no `:writable-running`
  (`runs/m1-netconf-by-hand-received.txt:2-10`).
- **Locks: who holds the lock?** `lock-denied`: "already locked by session 11", with the session id in
  `<error-info>` (`runs/m2-lock-nc.txt:11-19`). **Why is rc_vlan.py refused?** `409 Conflict`, "The candidate
  datastore is locked by NETCONF session 11" (`runs/m2-lock-rc.txt:12,19`): the lock covers every protocol.
- **Confirmed commit, not confirmed:** VLAN 30 answered 200 from 14:59:21 until 15:00:12 and 404 from
  15:00:17 (`runs/m2-confirmed-60-poll.txt`). The switch logged `ROLLBACK: no confirming commit within 60 s`
  (`runs/m2-confirmed-60-swlog.txt:22`).
- **What happens when the session ends before the timeout?** It rolls back at once: "session 15 ended before
  confirming its commit" (`runs/m2-confirmed-ctrlc-swlog.txt:15`), and VLAN 30 went 200 → 404 the same
  second (`runs/m2-confirmed-ctrlc-poll.txt`).

## Step 3: RESTCONF

- **What did content=config leave out?** The state leaf `member-count` (`runs/m3-discovery.txt:23,28` vs
  the `?content=config` reply from line 34).
- **Rerun: which status, and which NETCONF operation does POST behave like?** `409 Conflict` with `data-exists`
  (`runs/m3-rerun.txt:12,18`). POST behaves like NETCONF `create`.
- **`--name Cameras` error body vs NETCONF rpc-error: which fields are the same?** error-type, error-tag,
  error-path and error-message, with the same values (`runs/m3-invalid-name.txt:17-20` vs
  `runs/m2-invalid-name.txt`). RESTCONF adds an HTTP status (400); NETCONF adds error-severity.
- **`--port eth9`: is VLAN 30 there now?** Yes. POST got 201, then PATCH got 404 `data-missing`
  (`runs/m3-bad-port.txt:12,24,30`), and VLAN 30 still answers 200 (`runs/m3-bad-port-leftover.txt:12`).
  **What would a client have to do to clean up?** Send its own DELETE for VLAN 30 (a compensating request).
  **What could another client see in the meantime?** A VLAN 30 "cameras" with no ports in it
  (`member-count: 0` in `runs/m3-bad-port-leftover.txt`), half of the change.

## Step 4: gNMI

- **`--also-bad`: which gRPC status, and were the two good updates applied?** `INVALID_ARGUMENT`
  (`runs/m4-also-bad.txt:44`). No: the switch logged "Set — nothing applied" (`runs/m4-also-bad-swlog.txt:4`),
  and the Get afterwards shows only VLANs 1 and 10 (`runs/m4-also-bad.txt:47-65`). That's the opposite of
  Step 3, where the VLAN stayed after the PATCH failed.
- **Subscribe to eth3's oper-status:** the first update is `up` with `sync_response: true`
  (`runs/m4-subscribe-eth3.txt:23,28`). Then `down` and `up` arrived as the RESTCONF PATCHes happened
  (`runs/m4-subscribe-eth3.txt:37,50`, `runs/m4-subscribe-eth3-actions.txt`).
- **Subscribe to /vlans and run nc_vlan.py: what arrives?** First the current VLANs 1 and 10 with
  `sync_response: true` (`runs/m4-subscribe-vlans.txt:17-48`), then one update with VLAN 30's id, name and
  member-count (`runs/m4-subscribe-vlans.txt:51-65`). A NETCONF commit showed up on a gNMI stream: one datastore.

## Step 5: Compare

See `compare.md`. NETCONF used the most bytes (2081, vs 1062 for RESTCONF and 194 for gNMI).

## Step 6: Two switches

- **two_switches.py:** sw1 committed, sw2 failed with `data-exists`, and the network was left mixed
  (`runs/m6-two-switches.txt:3,5,8-9`).
- **safe-1:** sw2 failed in Prepare, both were discarded, nothing committed (`safe-1.txt:3,8,11-12`).
- **safe-2:** both committed with a 30 s timeout (`safe-2.txt:7-8`). Both rolled back at 15:04:59
  (`runs/m6-safe-2-swlog.txt:12,30`) and ended with no VLAN 30 (`safe-2.txt:13-14`).
- **safe-3:** both confirmed (`safe-3.txt:10-11`) and both have VLAN 30 cameras (`safe-3.txt:14-15`,
  `runs/m6-state-after-safe-3.txt`).

**Could I write this script with RESTCONF alone? What's missing?** No. RESTCONF in this lab has no candidate
to stage in, no validate without applying, no lock, and no confirmed commit. Every request applies at once
(`runs/m3-bad-port.txt:38`). The only way to "roll back" is to send compensating DELETEs, and those can fail too.

**With gNMI alone? What does its atomic Set give me, and what doesn't it?** A Set is all-or-nothing on one
switch (`runs/m4-also-bad-swlog.txt:4`). It can't stage a change on two switches and commit them together, and
there's no confirmed commit to undo sw1 if sw2 fails afterwards. Two Sets give the same mixed state as
two_switches.py (`runs/m6-two-switches.txt:8-9`).

**My script crashes between phase 3 and phase 4. What happens, and why?** Both switches have a confirmed
commit pending, and the sessions end with the crash. Each switch rolls back when the session that made the
confirmed commit ends (`runs/m2-confirmed-ctrlc-swlog.txt:15`), or at the latest after the 30 s timeout
(`runs/m6-safe-2-swlog.txt:12,30`). The network goes back to how it was. (Not tested as a real crash.)

**What if it crashes after confirming sw1 but before confirming sw2?** sw1 keeps the change, since it's
confirmed, and sw2 rolls back. The network is mixed again, like `runs/m6-two-switches.txt:8-9`. Confirmed
commit shrinks the window, but the confirm phase itself isn't atomic across switches. (Reasoned, not tested.)

## Wrap-up questions

**1. The switch's hello offered base:1.1, but my hand-typed session used ]]>]]>. Why? What does ncclient use?**
Framing is negotiated: 1.1 chunked framing is used only if both hellos list base:1.1. My hello offered only
base:1.0, so the session stayed on `]]>]]>` (`runs/m1-netconf-by-hand-swlog.txt:1`). ncclient offers 1.1 and gets
chunked framing (`runs/m2-base-swlog.txt:2`).

**2. When would I rather get create's data-exists error than merge's silent success?** When something already
there means a conflict I must look at. two_switches.py uses create, which is how it found sw2's old VLAN 30
"legacy-printers" (`runs/m6-two-switches.txt:5`, `safe-1.txt:3`). With merge it would have renamed the printers'
VLAN to cameras without a word.

**3. RESTCONF applied half my change in Step 3; gNMI applied none of it in Step 4. Which does automation that
runs again and again want, and why?** All-or-nothing. After a failed gNMI Set the device is exactly as before
(`runs/m4-also-bad-swlog.txt:4`), so the next run starts clean. After RESTCONF's half change, VLAN 30 is left
behind (`runs/m3-bad-port-leftover.txt:12`), and the next run's POST fails with 409 `data-exists`
(`runs/m3-rerun.txt:12`) until someone cleans up.

**4. The lock in Step 2 stopped RESTCONF too. Why must a device's locks apply across all its protocols?**
All three protocols change the same datastore (a NETCONF commit showed up on a gNMI subscription:
`runs/m4-subscribe-vlans.txt:51-65`). If the lock only covered NETCONF, a RESTCONF or gNMI write could land
between my edit and my commit, and my commit would overwrite it or include it without my knowing
(`runs/m2-lock-rc.txt:12,19`).

**5. Where in Week 10's automation at scale would I use a confirmed commit?** When pushing one change to many
devices from a script or pipeline: commit confirmed everywhere, run checks, then confirm. As in `safe-3.txt`,
if a check fails, the script crashes, or a device becomes unreachable, everything rolls back by itself
(`safe-2.txt:13-14`). Also on any change that could cut off my own management access.
(Week 10 hasn't been covered yet, so this is a guess from its title.)
