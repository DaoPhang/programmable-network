# Week 8 lab notes: YANG with pyang and yanglint

Student ID suffix 6042, so NN = 42. Lab page:
<https://firdaussahran.github.io/wic2005/weeks/week-08/#tab-lab>

All commands ran in the `yanglab` container (`python:3.12`, `week8/` mounted at `/lab`), from
`/lab/lab8`, with `M=/usr/local/share/yang/modules` set in each shell. The output below is copied
from those runs. `[exit N]` is the exit code the command returned.

## Step 0: a container with YANG tools

Windows terminal, from `week8/`:

~~~
docker run -dit --name yanglab -v "${PWD}:/lab" -w /lab python:3.12
docker exec yanglab sh -c "pip install pyang pyyaml requests && apt-get update && apt-get install -y libyang3-tools"
~~~

(`requests` was added to the install line now, for the assignment's `sync.py`.)

Container:

~~~
$ pyang --version
pyang 2.7.1
$ yanglint --version
yanglint 3.12.2
$ ls $M
iana
ietf
$ ls $M/iana | head
iana-crypt-hash.yang
iana-hardware.yang
iana-if-type.yang
iana-routing-types.yang
~~~

Both versions match the ones the page expects. `$M/ietf` holds 69 IETF modules, including
`ietf-interfaces`, `ietf-ip`, `ietf-inet-types`, `ietf-access-control-list` and `ietf-netconf`.

## Step 1: read a real model (ietf-interfaces)

~~~
$ pyang -f tree $M/ietf/ietf-interfaces.yang
module: ietf-interfaces
  +--rw interfaces
  |  +--rw interface* [name]
  |     +--rw name                        string
  |     +--rw description?                string
  |     +--rw type                        identityref
  |     +--rw enabled?                    boolean
  |     +--rw link-up-down-trap-enable?   enumeration {if-mib}?
  |     +--ro admin-status                enumeration {if-mib}?
  |     +--ro oper-status                 enumeration
  |     +--ro last-change?                yang:date-and-time
  |     +--ro if-index                    int32 {if-mib}?
  |     +--ro phys-address?               yang:phys-address
  |     +--ro higher-layer-if*            interface-ref
  |     +--ro lower-layer-if*             interface-ref
  |     +--ro speed?                      yang:gauge64
  |     +--ro statistics
  |        +--ro discontinuity-time    yang:date-and-time
  |        +--ro in-octets?            yang:counter64
  ...                                  (in-/out- counters, all ro)
  x--ro interfaces-state
     x--ro interface* [name]
        x--ro name               string
        x--ro type               identityref
        ...                      (the same state leaves again, all x--ro)
~~~

(The full output was 58 lines; the `...` lines above are where I cut the counters.)

- **List key:** `interface* [name]`, so the key is `name`. One interface is addressed as
  `/interfaces/interface[name='eth1']`.
- **Can set (rw), three of them:** `name`, `description`, `type`, `enabled` (and
  `link-up-down-trap-enable` if the device supports `if-mib`).
- **Can only read (ro), three of them:** `oper-status`, `phys-address`, `speed`, `if-index`,
  and everything under `statistics`.
- **Where `type`'s identityref values come from:**

  ~~~
  $ grep -n "identity ethernetCsmacd" $M/iana/iana-if-type.yang
  163:  identity ethernetCsmacd {
  $ sed -n 163,170p $M/iana/iana-if-type.yang
    identity ethernetCsmacd {
      base iana-interface-type;
  ...
  $ grep -n -A3 "identity iana-interface-type" $M/iana/iana-if-type.yang
  139:  identity iana-interface-type {
  140-    base if:interface-type;
  $ grep -n "identity interface-type" $M/ietf/ietf-interfaces.yang
  68:  identity interface-type {
  ~~~

  The chain is: `ietf-interfaces` defines only the empty base `interface-type` (line 68). The
  separate IANA module `iana-if-type` derives `iana-interface-type` from it (line 139), and every
  real type, such as `ethernetCsmacd` (line 163), is derived from that. So the allowed values
  live in a module that IANA maintains, not in `ietf-interfaces`.
- **`x--ro interfaces-state`:** `x` means deprecated (`status deprecated` at lines 660, 672,
  678, ...). It is the pre-NMDA separate state tree. Since NMDA, state sits in the same
  `interfaces` tree (the `ro` nodes) and the datastore tells config and state apart. It stays in
  the module so old clients keep working.

## Step 2: augment, and finding your way

~~~
$ pyang -f tree $M/ietf/ietf-ip.yang | head
module: ietf-ip

  augment /if:interfaces/if:interface:
    +--rw ipv4!
    |  +--rw enabled?      boolean
    |  +--rw forwarding?   boolean
    |  +--rw mtu?          uint16
    |  +--rw address* [ip]
    |  |  +--rw ip                     inet:ipv4-address-no-zone
    |  |  +--rw (subnet)
$ pyang -f tree --tree-path /interfaces/interface/ipv4/address $M/ietf/ietf-interfaces.yang $M/ietf/ietf-ip.yang
module: ietf-interfaces
  +--rw interfaces
     +--rw interface* [name]
        +--rw ip:ipv4!
           +--rw ip:address* [ip]
              +--rw ip:ip                     inet:ipv4-address-no-zone
              +--rw (ip:subnet)
              |  +--:(ip:prefix-length)
              |  |  +--rw ip:prefix-length?   uint8
              |  +--:(ip:netmask)
              |     +--rw ip:netmask?         yang:dotted-quad {ipv4-non-contiguous-netmasks}?
              +--ro ip:origin?                ip-address-origin
~~~

Markers:

- `augment /if:interfaces/if:interface:` says `ietf-ip` adds its nodes inside another module's list.
- `ip:` in the combined tree marks nodes that come from the augmenting module `ietf-ip`.
- `!` on `ipv4!` is a presence container: its existence means IPv4 is on.
- `(ip:subnet)` is a choice with two cases `:(ip:prefix-length)` and `:(ip:netmask)`: one or the other.
- `{ipv4-non-contiguous-netmasks}?` is a feature the device may not support.

For my address `10.42.1.1/24` on `eth1`:

- Data path to the prefix length:
  `/interfaces/interface[name='eth1']/ipv4/address[ip='10.42.1.1']/prefix-length`
  (with module prefixes: `/if:interfaces/if:interface[if:name='eth1']/ip:ipv4/ip:address[ip:ip='10.42.1.1']/ip:prefix-length`)
- RESTCONF URL for the same leaf:
  `/restconf/data/ietf-interfaces:interfaces/interface=eth1/ietf-ip:ipv4/address=10.42.1.1/prefix-length`

## Step 3: check data against a real model

I changed every `10.7.` to `10.42.` and checked the file:

~~~
$ sed -i s/10\.7\./10.42./g interfaces.json
$ grep -n "\"ip\"" interfaces.json
11:            {"ip": "10.42.1.1", "prefix-length": 24}
20:            {"ip": "10.42.255.1", "prefix-length": 32}
$ IF="$M/ietf/ietf-interfaces.yang $M/ietf/ietf-ip.yang $M/iana/iana-if-type.yang"
$ yanglint -t config -p $M $IF interfaces.json && echo VALID
VALID
~~~

Then the four deliberate errors. Each one was made with `sed` into a copy in `/tmp`, so
`interfaces.json` itself was never changed and each error was undone before the next one.

~~~
### error 1: prefix length 33
$ sed s/\"prefix-length\":\ 24/\"prefix-length\":\ 33/ interfaces.json > /tmp/err1.json
$ yanglint -t config -p $M $IF /tmp/err1.json && echo VALID
libyang err : Unsatisfied range - value "33" is out of the allowed range. (/ietf-interfaces:interfaces/interface[name='eth1']/ietf-ip:ipv4/address[ip='10.42.1.1']/prefix-length) (line 11)
libyang err : Mandatory choice "subnet" data do not exist. (/ietf-interfaces:interfaces/interface[name='eth1']/ietf-ip:ipv4/address[ip='10.42.1.1'])
YANGLINT[E]: Failed to parse input data file "/tmp/err1.json".
[exit 1]

### error 2: type iana-if-type:ethernet
$ sed s/iana-if-type:ethernetCsmacd/iana-if-type:ethernet/ interfaces.json > /tmp/err2.json
$ yanglint -t config -p $M $IF /tmp/err2.json && echo VALID
libyang err : Invalid identityref "iana-if-type:ethernet" value - identity not found in module "iana-if-type". (/ietf-interfaces:interfaces/interface[name='eth1']/type) (line 7)
libyang err : Mandatory node "type" instance does not exist. (/ietf-interfaces:interfaces/interface[name='eth1'])
YANGLINT[E]: Failed to parse input data file "/tmp/err2.json".
[exit 1]

### error 3: address 10.42.1.300
$ sed s/10\.42\.1\.1/10.42.1.300/ interfaces.json > /tmp/err3.json
$ yanglint -t config -p $M $IF /tmp/err3.json && echo VALID
libyang err : Failed to convert IPv4 address "10.42.1.300". (/ietf-interfaces:interfaces/interface[name='eth1']/ietf-ip:ipv4/address/ip) (line 11)
libyang err : List instance is missing its key "ip". (/ietf-interfaces:interfaces/interface[name='eth1']/ietf-ip:ipv4/address) (line 12)
YANGLINT[E]: Failed to parse input data file "/tmp/err3.json".
[exit 1]

### error 4: remove lo0's name
$ sed /\"name\":\ \"lo0\",/d interfaces.json > /tmp/err4.json
$ yanglint -t config -p $M $IF /tmp/err4.json && echo VALID
libyang err : List instance is missing its key "name". (/ietf-interfaces:interfaces/interface) (line 23)
YANGLINT[E]: Failed to parse input data file "/tmp/err4.json".
[exit 1]
~~~

| Error | First message | Path reported | Rejected by |
|---|---|---|---|
| prefix length 33 | `Unsatisfied range - value "33"` | `.../interface[name='eth1']/ietf-ip:ipv4/address[ip='10.42.1.1']/prefix-length` | the `range "0..32"` on `prefix-length` in ietf-ip |
| type `iana-if-type:ethernet` | `Invalid identityref ... identity not found in module "iana-if-type"` | `.../interface[name='eth1']/type` | the identityref: no such identity derived from `interface-type` |
| address `10.42.1.300` | `Failed to convert IPv4 address "10.42.1.300"` | `.../interface[name='eth1']/ietf-ip:ipv4/address/ip` | the type `inet:ipv4-address-no-zone`, derived from `inet:ipv4-address`, whose pattern allows each octet only 0-255 |
| no `name` on `lo0` | `List instance is missing its key "name"` | `/ietf-interfaces:interfaces/interface` | the list key: every list entry needs its key |

Errors 1 to 3 print a second message (missing choice, missing `type`, missing key `ip`). Those
follow from the first: the bad value is dropped, so the node then looks absent. Error 4 has no
`[name=...]` in its path, because without its key the entry has no name to be addressed by.

## Step 4: the lecture's module, for real

~~~
$ pyang --strict example-vlans.yang && echo CLEAN
CLEAN
$ pyang -f tree example-vlans.yang
module: example-vlans
  +--rw vlans
  |  +--rw vlan* [id]
  |     +--rw id              vlan-id
  |     +--rw name            string
  |     +--rw purpose?        enumeration
  |     +--rw qos-priority?   uint8
  |     +--ro member-count?   uint32
  +--rw ports
     +--rw port* [name]
        +--rw name           string
        +--rw enabled?       boolean
        +--rw access-vlan?   -> /vlans/vlan/id
        +--rw trunk-vlans*   vlan-id
        +--ro oper-status?   enumeration
$ for f in vlans-good.json vlans-bad-*.json; do echo "== $f"; yanglint -t config example-vlans.yang $f; done
== vlans-good.json
== vlans-bad-name.json
libyang err : Unsatisfied pattern - "Guest WiFi" does not conform to "[a-z][a-z0-9-]*". (/example-vlans:vlans/vlan[id='30']/name) (line 17)
libyang err : Mandatory node "name" instance does not exist. (/example-vlans:vlans/vlan[id='30'])
YANGLINT[E]: Failed to parse input data file "vlans-bad-name.json".
== vlans-bad-port.json
libyang err : Invalid leafref value "30" - no target instance "/vl:vlans/vl:vlan/vl:id" with the same value. (/example-vlans:ports/port[name='eth1']/access-vlan)
YANGLINT[E]: Failed to parse input data file "vlans-bad-port.json".
== vlans-bad-range.json
libyang err : Unsatisfied range - value "5000" is out of the allowed range. (/example-vlans:vlans/vlan/id) (line 15)
libyang err : List instance is missing its key "id". (/example-vlans:vlans/vlan) (line 18)
YANGLINT[E]: Failed to parse input data file "vlans-bad-range.json".
== vlans-bad-voice.json
libyang err : A voice VLAN needs a qos-priority. (/example-vlans:vlans/vlan[id='20'])
YANGLINT[E]: Failed to parse input data file "vlans-bad-voice.json".
~~~

`vlans-good.json` prints nothing, so it is valid. The statement in `example-vlans.yang` that
rejects each bad file:

| File | What is wrong | Statement (line) |
|---|---|---|
| `vlans-bad-range.json` | VLAN id 5000 | `range "1..4094";` in `typedef vlan-id` (line 16) |
| `vlans-bad-name.json` | name `"Guest WiFi"` (capitals and a space) | `pattern '[a-z][a-z0-9-]*';` on `name` (line 34) |
| `vlans-bad-voice.json` | voice VLAN 20 with no `qos-priority` | `must "not(purpose = 'voice') or qos-priority"` on `list vlan` (line 25); its `error-message` is the text yanglint printed |
| `vlans-bad-port.json` | `eth1` on access VLAN 30, which doesn't exist | `type leafref { path "/vl:vlans/vl:vlan/vl:id"; }` on `access-vlan` (line 72) |

## Step 5: write my own module (`example-wifi.yang`)

The module follows the page's specification:

| Spec | How it's written |
|---|---|
| module, namespace, prefix, revision, import | `module example-wifi`, `urn:example:wifi`, `wf`, `revision 2026-12-17`, `import example-vlans { prefix vl; }` |
| `wifi` → `network`, keyed by `ssid` | `container wifi { list network { key "ssid"; ... } }` |
| `ssid` 1 to 32 characters | `type string { length "1..32"; }` |
| `vlan` required, must exist | `type leafref { path "/vl:vlans/vl:vlan/vl:id"; } mandatory true;` |
| `security`, default `wpa3-personal` | `enumeration` of `open`, `wpa2-personal`, `wpa3-personal`, `default "wpa3-personal"` |
| `passphrase` 8 to 63, required unless open | `length "8..63"`, plus `must "security = 'open' or passphrase"` on the list |
| `bands` one or more of 2.4, 5, 6 | `leaf-list` of `enumeration` `"2.4"`, `"5"`, `"6"`, `min-elements 1` |
| `hidden` default false | `type boolean; default "false";` |
| `clients` reported by the device | `config false; type uint32;` |

The passphrase rule is a `must` on the list, not `mandatory` on the leaf, because it depends on
another leaf. It is written as "open, or there is a passphrase" so a missing `security` still
counts as secured: yanglint fills in the default `wpa3-personal` before checking the `must`.

~~~
$ pyang --strict example-wifi.yang && echo CLEAN
CLEAN
$ pyang -f tree example-wifi.yang
module: example-wifi
  +--rw wifi
     +--rw network* [ssid]
        +--rw ssid          string
        +--rw vlan          -> /vl:vlans/vlan/id
        +--rw security?     enumeration
        +--rw passphrase?   string
        +--rw bands*        enumeration
        +--rw hidden?       boolean
        +--ro clients?      uint32
$ yanglint -t config example-wifi.yang wifi-good.json && echo VALID
VALID
~~~

The tree is the same as the one on the page, line for line.

My two bad files, each breaking one rule:

- `wifi-bad-1.json`: network `Staff` with `security` `wpa2-personal` and no `passphrase`.
- `wifi-bad-2.json`: network `Cafe-Guest` on VLAN 42, which isn't in the file's VLANs (10 and 30).

~~~
$ yanglint -t config example-wifi.yang wifi-bad-1.json && echo VALID
libyang err : A secured network needs a passphrase. (/example-wifi:wifi/network[ssid='Staff'])
YANGLINT[E]: Failed to parse input data file "wifi-bad-1.json".
[exit 1]
$ yanglint -t config example-wifi.yang wifi-bad-2.json && echo VALID
libyang err : Invalid leafref value "42" - no target instance "/vl:vlans/vl:vlan/vl:id" with the same value. (/example-wifi:wifi/network[ssid='Cafe-Guest']/vlan)
YANGLINT[E]: Failed to parse input data file "wifi-bad-2.json".
[exit 1]
~~~

An extra test of the `must` (the lecture's "must is code, test it"): a network with no `security`
and no `passphrase`. It must be rejected, because the default is `wpa3-personal`:

~~~
$ cat /tmp/wifi-default-sec.json
{"example-vlans:vlans": {"vlan": [{"id": 10, "name": "users"}]},
 "example-wifi:wifi": {"network": [{"ssid": "Staff", "vlan": 10, "bands": ["5"]}]}}
$ yanglint -t config example-wifi.yang /tmp/wifi-default-sec.json && echo VALID
libyang err : A secured network needs a passphrase. (/example-wifi:wifi/network[ssid='Staff'])
YANGLINT[E]: Failed to parse input data file "/tmp/wifi-default-sec.json".
[exit 1]
~~~

## Step 6: configuration or state?

~~~
$ yanglint -t config example-vlans.yang vlans-state.json
libyang err : Unexpected data state node "member-count" found. (/example-vlans:vlans/vlan[id='10']/member-count) (line 7)
libyang err : Unexpected data state node "oper-status" found. (/example-vlans:ports/port[name='eth1']/oper-status) (line 22)
YANGLINT[E]: Failed to parse input data file "vlans-state.json".
[exit 1]
$ yanglint example-vlans.yang vlans-state.json && echo VALID
VALID
$ yanglint -p $M $IF interfaces.json
libyang err : Mandatory node "admin-status" instance does not exist. (/ietf-interfaces:interfaces/interface[name='eth1'])
libyang err : Mandatory node "oper-status" instance does not exist. (/ietf-interfaces:interfaces/interface[name='eth1'])
libyang err : Mandatory node "if-index" instance does not exist. (/ietf-interfaces:interfaces/interface[name='eth1'])
libyang err : Mandatory node "discontinuity-time" instance does not exist. (/ietf-interfaces:interfaces/interface[name='eth1']/statistics)
libyang err : Mandatory node "admin-status" instance does not exist. (/ietf-interfaces:interfaces/interface[name='lo0'])
libyang err : Mandatory node "oper-status" instance does not exist. (/ietf-interfaces:interfaces/interface[name='lo0'])
libyang err : Mandatory node "if-index" instance does not exist. (/ietf-interfaces:interfaces/interface[name='lo0'])
libyang err : Mandatory node "discontinuity-time" instance does not exist. (/ietf-interfaces:interfaces/interface[name='lo0']/statistics)
YANGLINT[E]: Failed to parse input data file "interfaces.json".
[exit 1]
~~~

- With `-t config`, the file is treated as a configuration datastore (`<running>`, `<candidate>`).
  State nodes (`config false`) aren't allowed there, so `member-count` and `oper-status` are
  "unexpected data state node".
- Without `-t config`, the file is treated as all of a device's data, as in `<operational>`.
  `vlans-state.json` is then valid. `interfaces.json` fails, because a device must report the
  state leaves the model makes mandatory (`admin-status`, `oper-status`, `if-index`,
  `statistics/discontinuity-time`), and the file holds configuration only.

`wifi-clients.json` is `wifi-good.json` with `"clients": 12` added to the `Staff` network:

~~~
$ yanglint -t config example-wifi.yang wifi-clients.json && echo VALID
libyang err : Unexpected data state node "clients" found. (/example-wifi:wifi/network[ssid='Staff']/clients) (line 18)
YANGLINT[E]: Failed to parse input data file "wifi-clients.json".
[exit 1]
$ yanglint example-wifi.yang wifi-clients.json && echo VALID
VALID
~~~

Which datastore? The file I write (`wifi-good.json`, configuration only) belongs in a
configuration datastore: `<candidate>`, then `<running>` once committed. The device's answer, with
`clients` filled in, comes from `<operational>`, which holds the applied configuration plus state.

## Step 7: models change

I saved the first version in `old/`, then added revision `2026-12-18` and an optional leaf
`max-clients` (`uint16`):

~~~
$ mkdir -p old && cp example-wifi.yang old/
$ pyang --strict example-wifi.yang && echo CLEAN
CLEAN
$ diff -u old/example-wifi.yang example-wifi.yang
@@ -10,6 +10,11 @@
   description
     "Wi-Fi networks for Teras Hub, each carried on a VLAN from example-vlans.";
 
+  revision 2026-12-18 {
+    description
+      "Add max-clients.";
+  }
+
   revision 2026-12-17 {
     description
       "Initial revision.";
@@ -73,6 +78,11 @@
         description
           "True if the SSID is not broadcast.";
       }
+      leaf max-clients {
+        type uint16;
+        description
+          "The most devices this network accepts at once.";
+      }
       leaf clients {
         config false;
         type uint32;
$ pyang -P . --check-update-from old/example-wifi.yang example-wifi.yang && echo COMPATIBLE
COMPATIBLE
~~~

Then three breaking changes, one at a time. Each was made in its own copy (`/tmp/b1` to
`/tmp/b3`) of the new module, so the real `example-wifi.yang` was never changed and each change
was undone before the next:

~~~
### breaking change 1: passphrase mandatory
$ diff -u example-wifi.yang /tmp/b1/example-wifi.yang
@@ -59,6 +59,7 @@
         type string {
           length "8..63";
         }
+        mandatory true;
         description
$ pyang -P . --check-update-from old/example-wifi.yang /tmp/b1/example-wifi.yang && echo COMPATIBLE
/tmp/b1/example-wifi.yang:62: error: the mandatory 'true' is illegally added
[exit 1]

### breaking change 2: remove hidden
$ diff -u example-wifi.yang /tmp/b2/example-wifi.yang
@@ -72,12 +72,6 @@
-      leaf hidden {
-        type boolean;
-        default "false";
-        description
-          "True if the SSID is not broadcast.";
-      }
$ pyang -P . --check-update-from old/example-wifi.yang /tmp/b2/example-wifi.yang && echo COMPATIBLE
/tmp/b2/example-wifi.yang:26: error: the leaf 'hidden', defined at old/example-wifi.yang:70 is illegally removed
[exit 1]

### breaking change 3: passphrase narrowed to 12..63
$ diff -u example-wifi.yang /tmp/b3/example-wifi.yang
@@ -57,7 +57,7 @@
       leaf passphrase {
         type string {
-          length "8..63";
+          length "12..63";
         }
$ pyang -P . --check-update-from old/example-wifi.yang /tmp/b3/example-wifi.yang && echo COMPATIBLE
COMPATIBLE
[exit 0]
~~~

(The diff headers with file times are left out above.)

pyang caught changes 1 (mandatory added) and 2 (leaf removed), and passed change 3 as compatible.
The lecture's Part 6 table lists all three as breaking ("Making an existing leaf mandatory",
"Removing or renaming a node", "Narrowing a range or a length"), so it should have caught all
three. In this pyang version, the update check did not catch a narrowed `length`.

Change 3 does break existing data. A 10-character passphrase is valid under the old module and
rejected by the narrowed one:

~~~
$ grep passphrase /tmp/wifi-short-pass.json
        "passphrase": "ten-chars!",
$ yanglint -t config -p . old/example-wifi.yang /tmp/wifi-short-pass.json && echo VALID
VALID
$ cd /tmp/b3 && yanglint -t config example-wifi.yang /tmp/wifi-short-pass.json && echo VALID
libyang err : Unsatisfied length - string "ten-chars!" length is not allowed. (/example-wifi:wifi/network[ssid='Staff']/passphrase) (line 19)
libyang err : A secured network needs a passphrase. (/example-wifi:wifi/network[ssid='Staff'])
YANGLINT[E]: Failed to parse input data file "/tmp/wifi-short-pass.json".
[exit 1]
~~~

(`/tmp/wifi-short-pass.json` is `wifi-good.json` with the Staff passphrase replaced by
`ten-chars!`; `example-vlans.yang` was copied into `/tmp/b3` so yanglint could find it.)

## Wrap-up (DRAFT answers, to rewrite in my own words)

1. **Why is `type` an identityref, not an enumeration?** An enumeration is closed: adding a
   value means a new revision of the module that defines it. An identityref only names a base
   (`if:interface-type`, line 68 of ietf-interfaces), and any module can derive new identities from
   it. IANA keeps its own module, `iana-if-type`, and can add new interface types there (such as
   `ethernetCsmacd`, line 163) without changing or re-publishing `ietf-interfaces`. Step 3 showed
   that the check is still strict: `iana-if-type:ethernet` was rejected because no such identity exists.
2. **Why is IPv4 added by an augment in a separate module?** It keeps `ietf-interfaces` small
   and generic: not every interface has IPv4, and IP isn't the only thing that sits on an
   interface. `ietf-ip` (RFC 8344) adds `ipv4`/`ipv6` into the interface list from outside
   (`augment /if:interfaces/if:interface`), so the two can be published, revised and implemented
   separately. A device that has no IP support simply doesn't implement `ietf-ip`. The `ip:`
   prefix in the tree shows which nodes came from the augment.
3. **What does `interfaces.json` lack as a device's full data, and who supplies it?** The state
   leaves that the model makes mandatory in `<operational>`: `admin-status`, `oper-status`,
   `if-index` and `statistics/discontinuity-time` for each interface (Step 6). Only the device
   knows those values, so the device supplies them. A client can't set them, which is why the
   same file is valid as configuration.
4. **Which mistakes does `pyang --strict` find, and which only yanglint?** pyang checks the
   module itself: syntax, unknown statements, bad types or ranges in the schema, broken
   references between modules, and things like a missing key on a config list. yanglint checks data
   against the module: a value out of range (prefix length 33, VLAN 5000), a pattern mismatch
   (`Guest WiFi`), an unknown identity, a missing key, a failed `must`, a dangling leafref. pyang
   can't find the second kind because it never sees data: these errors are only about values,
   and a module can be correct while a data file is wrong.
5. **Which breaking change did `--check-update-from` miss, and what would catch it?** Narrowing
   `passphrase` from `8..63` to `12..63`. It came out as COMPATIBLE, although the lecture's table
   lists narrowing a length as breaking. Data catches it: keep a set of data files that were
   valid under the old revision and run them through yanglint against the new one. A 10-character
   passphrase passed the old module and failed the new one above. A reviewer reading the diff
   against the Part 6 table would also see it.
