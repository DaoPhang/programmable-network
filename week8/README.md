# Week 8: Give your intent a schema (YANG)

Student ID suffix: 6042 (NN = 42, block `10.42.0.0/16`)  
Date: 17 December 2026

[Course page, Lab and Assignment tabs](https://firdaussahran.github.io/wic2005/weeks/week-08/)

## Contents


| Path                                       | What it is                                                                                                                    |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| [wic2005-intent.yang](wic2005-intent.yang) | The model of my intent (revision 2, the submitted one)                                                                        |
| [intent.yaml](intent.yaml)                 | My Week 7 intent, with its rules written in the comments                                                                      |
| [validate.py](validate.py)                 | The gate: YAML to RFC 7951 JSON, then `yanglint` against the model                                                            |
| [sync.py](sync.py)                         | Week 7's sync, now calling `validate()` before anything else                                                                  |
| [run\_tests.sh](run_tests.sh)              | The course's test runner (unchanged)                                                                                          |
| [tests/](tests/)                           | `good.yaml`, `good-protocol-default.yaml` and 25 `bad-*.yaml`, each breaking one rule                                         |
| [old/](old/)                               | Revision 1 of the module, for the update check                                                                                |
| [scratch/](scratch/)                       | A copy with one breaking change (`src` renamed to `source`)                                                                   |
| [evidence/](evidence/)                     | Raw output: `tests.txt`, `gate.txt`, `dry-run.txt`, `update.txt`                                                              |
| [lab8/](lab8/)                             | The practice lab (Steps 0 to 7): [LAB-NOTES.md](lab8/LAB-NOTES.md), `example-wifi.yang` and its data, and Step 7's own `old/` |


## How to run it

Windows terminal, from `week8/`, once:

```
docker run -dit --name yanglab -v "${PWD}:/lab" -w /lab python:3.12
docker exec yanglab sh -c "pip install pyang pyyaml requests && apt-get update && apt-get install -y libyang3-tools"
```

Windows terminal, from `week7/`, to give `sync.py` an API (the network `apilab` may already exist):

```
docker network create apilab
docker rm -f api
docker run -d --name api --network apilab -v "${PWD}:/lab" -w /lab python:3.12 python3 labapi.py --id 6042
docker network connect apilab yanglab
```

In the `yanglab` container (`docker exec -it yanglab bash`), from `/lab`:

```
M=/usr/local/share/yang/modules
pyang --strict wic2005-intent.yang && echo CLEAN
python3 validate.py intent.yaml                          # VALID, or INVALID and why
python3 validate.py intent.yaml --emit-json intent.json  # also writes the JSON it checked
python3 validate.py tests/bad-no-deny.yaml               # one test
sh run_tests.sh                                          # all tests
export LAB_USERNAME=... LAB_PASSWORD=...                 # the lab's account, never in a file
python3 sync.py intent.yaml --dry-run
```

## G1: the model

```
module: wic2005-intent
  +--rw intent
     +--rw student_id_last4    string
     +--rw vlans* [id]
     |  +--rw id      vlan-id
     |  +--rw name    string
     +--rw acl* [description]
        +--rw description    string
        +--rw action         enumeration
        +--rw src            owner-prefix
        +--rw dst            owner-prefix
        +--rw protocol?      enumeration
        +--rw port?          inet:port-number
        +--rw log?           boolean
```

The node names are the keys of `intent.yaml`, so the YAML and the model read the same way and
`validate.py` translates without renaming anything. `pyang --strict` is clean (see
[update.txt](evidence/update.txt)).


| Rule (from `intent.yaml`'s comments)             | Where the model enforces it                                                                                 | Test                                                                       |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| VLAN ids from 2 to 4094                          | `typedef vlan-id`: `uint16 { range "2..4094"; }`                                                            | `bad-vlan-1`, `bad-vlan-4095`                                              |
| each VLAN id listed once                         | `list vlans { key "id"; }`: a key can't repeat                                                              | `bad-vlan-duplicate`                                                       |
| at least 6 VLANs                                 | `min-elements 6` on `vlans`                                                                                 | `bad-too-few-vlans`                                                        |
| names 1 to 32 letters, digits, `-` or `_`        | `length "1..32"`, `pattern '[A-Za-z0-9_-]+'`, `mandatory true`                                              | `bad-vlan-name-chars`, `-long`, `-empty`                                   |
| at least 4 ACL entries                           | `min-elements 4` on `acl`                                                                                   | `bad-too-few-acl`                                                          |
| every entry has a description, unique            | `list acl { key "description"; }`, and `length "1..max"` on it                                              | `bad-no-description`, `bad-description-empty`, `bad-duplicate-description` |
| addresses only from 10.42.0.0/16                 | `typedef owner-prefix`: `inet:ipv4-prefix` plus `pattern '10\.42\.[0-9]+\.[0-9]+/(1[6-9]\|2[0-9]\|3[0-2])'` | `bad-src-outside-block`, `bad-prefix-wider-than-block`                     |
| always a prefix, with a length                   | `inet:ipv4-prefix` requires the `/length`                                                                   | `bad-address-no-length`                                                    |
| at least one permit, one deny                    | `must "count(acl[action = 'permit']) >= 1"` and the same for `deny`, on `container intent`                  | `bad-no-permit`, `bad-no-deny`                                             |
| at least one entry with a port                   | `must "count(acl[port]) >= 1"` on `container intent`                                                        | `bad-no-port`                                                              |
| port only on tcp or udp                          | `when "../protocol = 'tcp' or ../protocol = 'udp'"` on `port`                                               | `bad-port-on-icmp`, `bad-port-on-any`, `bad-port-default-protocol`         |
| ports 1 to 65535                                 | `inet:port-number { range "1..65535"; }`                                                                    | `bad-port-0`, `bad-port-65536`                                             |
| protocol tcp, udp, icmp or any; any if not given | `enumeration` with `default "any"`                                                                          | `bad-protocol-unknown`, `good-protocol-default`                            |
| action permit or deny                            | `enumeration`, `mandatory true`                                                                             | `bad-action-unknown`                                                       |
| `student_id_last4` is 4 digits                   | `pattern '[0-9]{4}'`, `mandatory true`                                                                      | `bad-student-id`                                                           |


I keyed the ACL list by `description`. A configuration list must have a key, and the ACL entries
have no id of their own (the API assigns one). The description has to be present and unique
anyway, and a key enforces both.

The prefix length must be 16 to 32. `10.42.0.0/8` starts with `10.42.` but means `10.0.0.0/8`,
which reaches outside my block, so checking the first two octets isn't enough.

Every rule is in the model, and none needed Python. The model does accept a prefix with host bits
set (G5 question 1), but that isn't one of the listed rules.

## G2: the gate

- `validate.py`: `to_json()` returns `{"wic2005-intent:intent": <the YAML mapping>}`. It copies
every value as it is, even wrong ones, so a key the model doesn't know reaches yanglint and is rejected
there. The only change it makes is to write YAML dates (an unquoted `2026-12-17`) back as the same
text, because JSON has no date type. `--emit-json` writes the JSON before yanglint runs, so the file
exists even when the intent is invalid.
- `sync.py`: `main()` calls `validate()` before it creates the API client. An invalid intent prints
`INVALID`, yanglint's messages and `Stopped before any request to the API.`, then exits 1. The four
Python checks Week 7's `load_intent()` made are gone, because the model now makes them:
  - VLAN 1: the range starts at 2.
  - Duplicate VLAN: the list key.
  - A port without tcp or udp: the `when`.
  - A duplicate ACL entry: two identical entries would have the same description.


| Evidence                            | What it shows                                                                                                                                                                                                                                                                                                         |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [gate.txt](evidence/gate.txt)       | `bad-vlan-4095.yaml` stops at the model, with credentials set and again with `env -u LAB_USERNAME -u LAB_PASSWORD`. For contrast, the valid `intent.yaml` without credentials gets past the model and stops at the login. The API's log has 1 line (its start-up message) before and after, so no request reached it. |
| [dry-run.txt](evidence/dry-run.txt) | The valid intent, with credentials: `VALID`, then the same plan as Week 7 (4 VLAN PUTs, 5 ACL POSTs), and the API logged one login and two GETs.                                                                                                                                                                      |


## G3: the tests

27 tests: `good.yaml` (a copy of `intent.yaml`), `good-protocol-default.yaml` (protocol left
out on the deny entries), and 25 `bad-*.yaml` files. Each bad file is a copy of my intent with one
rule broken, and its first line says which rule. The table in G1 shows which tests cover each rule. In
[tests.txt](evidence/tests.txt) every test came out `ok`, followed by `All tests behaved as expected.`

## G4: changing the model

Revision 2 (`2026-12-18`) adds an optional `log` leaf (boolean, no default) to ACL entries.
`old/wic2005-intent.yang` is revision 1. In [update.txt](evidence/update.txt):

- `pyang -P $M/ietf --check-update-from old/wic2005-intent.yang wic2005-intent.yang`: `COMPATIBLE`.
- `scratch/wic2005-intent.yang` renames the leaf `src` to `source`. pyang reports
`the leaf 'src' ... is illegally removed` and `the mandatory node source is illegally added`.

After the change, `sh run_tests.sh` still passes every test against revision 2.

## G5: questions about my model

**1. Which rules could I not express in YANG, or only awkwardly? Where should they live?**

The one rule I couldn't express is "no host bits set", and two more only work in an awkward way.

With host bits, `10.42.40.5/24` should really be written `10.42.40.0/24`, but my model doesn't
catch it (see [hostbits.txt](evidence/hostbits.txt)):

```
$ python3 validate.py /tmp/hostbits.yaml --emit-json /tmp/hostbits.json
VALID: /tmp/hostbits.yaml matches wic2005-intent.yang
$ yanglint -t config -f json wic2005-intent.yang /tmp/hostbits.json | grep -n 10.42.40
64:        "src": "10.42.40.0/24",
$ python3 /tmp/post.py
422 {
  "error": "src must be a network in CIDR form, such as 10.0.10.0/24"
}
```

So the model says VALID, and libyang just changes the value to `10.42.40.0/24` without any
warning. The lab API refuses it with a 422, because it checks with Python's
`ipaddress.ip_network(..., strict=True)`. That means my gate lets the intent through, and then
`sync.py` fails halfway through applying it.

YANG can't catch this because XPath 1.0 has no bit operations, so it can't compare an address with
its mask. You could write a pattern for each prefix length, like "for `/24` the last octet must be
0". But `/17` to `/23` and `/25` to `/31` don't end on an octet, so that list of allowed values
gets really long.

So I think this check belongs in the API, which is the real authority and already refuses it, and
also in my client before it sends anything. For example, `sync.py` could send the canonical value
that yanglint prints, or `validate.py` could reject any value that libyang had to change. Rules
that depend on what's on the API right now, like "never delete VLAN 1", also stay in `sync.py`'s
plan (`DEFAULT_VLAN`), because a model of my intent file can't see the API.

The awkward ones: unique descriptions only work because I made `description` the list key, which
means changing a description is a delete plus an add, not an edit. And "at least one permit /
deny / port" are `must` statements with `count()`. That's basically XPath code. pyang checks the
module, but only yanglint runs those expressions on real data, so I needed test files like
`bad-no-deny.yaml` to know they actually work.

**2. How would one model shared by the whole class express "addresses from the owner's block"?**

I'd use the `student_id_last4` leaf as the hook, so the model gets NN from the data instead of
having `10.42` written into it. Right now my pattern says `10\.42\.`, which means every student
would need their own module.

In a shared model the pattern only checks the general shape (a prefix with a length of 16 to 32).
Then a `must` on each ACL entry checks that `src` and `dst` start with `10.NN.`, where NN is the
last two digits of `student_id_last4` as a number, so `07` becomes `7`:

```
must "starts-with(src, concat('10.', number(substring(/intent/student_id_last4, 3, 2)), '.'))"
   + " and starts-with(dst, concat('10.', number(substring(/intent/student_id_last4, 3, 2)), '.'))";
```

[shared-model.txt](evidence/shared-model.txt) has this version of my module. `pyang --strict` is
clean, my intent with `"6042"` is VALID, and the same intent with `"4207"` is rejected, because my
10.42 addresses aren't inside 10.7.0.0/16.

The problem is that the ID is now just part of the data, so anyone could claim any block by
changing those four digits. So who owns which block should come from somewhere the student can't
edit, like a list in the course's own module or the login on the server.

**3. In Week 7's lab API, which data would be `config false`?**

Anything the API makes or measures itself, because no client sets it. The device inventory is the
biggest one: 242 devices with `model`, `os_version` and `mgmt_ip`, which the API generates itself
from NN = 42. The `id` of each ACL entry is another, since the server gives it out when the POST
works. And the audit log (`/api/v1/lab/audit`) is just a record of what happened, so nobody
configures it either.

VLAN 1 `default` is kind of the same. Nobody configured it, the system created it, so in NMDA
terms it would show up in `<operational>` with origin `system`.

**4. If the API validated against my model, what would a 422 tell the client that it can't now?**

It would tell the client exactly which node broke which rule. Right now the 422 is just one
sentence the API wrote by hand about one request, like `id must be a VLAN number from 1 to 4094`.
With a model, the error could give the data path of the bad node, for example
`/wic2005-intent:intent/vlans[id='...']/id`, and the statement that failed (a range, a pattern,
or a `must` with its `error-message`). RESTCONF errors already have `error-path` and
`error-message` fields for this.

It also means the client could run the same check before sending anything, because it has the same
model. And the API could report rules about the whole intent, like "at least one deny" or "unique
descriptions", which it can't do now because it only sees one entry at a time.

Basically both sides would use the same rules. Right now they don't even agree: the API accepts
VLAN 1 to 4094, but my intent only allows 2 to 4094.

**5. Which change in G4 would break `sync.py` or someone else's client, and why didn't mine?**

Renaming `src` to `source` (my scratch change) would break it. My real change doesn't, because it
only adds something optional.

With the rename, every existing intent becomes invalid. In
[scratch-break.txt](evidence/scratch-break.txt) my intent passes revision 1 and revision 2, but
against the scratch module it fails with `Node "src" not found as a child of "acl" node.` Even if
it got past the gate, `sync.py` reads `src` in `acl_key()` and `apply_plan()`, so it would crash
with a `KeyError`. Any other client that reads or writes `src` breaks the same way.

My revision 2 only adds an optional `log` leaf with no default, so every revision-1 intent is
still valid and means the same thing, and `sync.py` just ignores a key it doesn't use. The one gap
is that `sync.py` builds the API request from a fixed list of fields, so `log: true` passes the
gate but never actually reaches the API.

**6. A measured value per entry, such as round-trip time: configuration or state?**

It's state, because nobody sets it. The network measures it and reports it. In YANG it's a leaf
with `config false`, for example `leaf rtt { config false; type uint32; units "milliseconds"; }`,
and the tree shows it as `+--ro`, same as `clients` in the lab's `example-wifi`.

It can't go in `<candidate>` or `<running>`, because `yanglint -t config` rejects state nodes
(Step 6 in [LAB-NOTES.md](lab8/LAB-NOTES.md)). So I'd read it from `<operational>`, which has
the applied config plus all the state.

## AI use

I used Claude Code (Anthropic's coding agent, in my terminal) for the lab and the assignment,
under Level 3 (Open). Claude Code wrote:

- `lab8/example-wifi.yang`, the wifi bad files and `lab8/LAB-NOTES.md`;
- `wic2005-intent.yang`;
- `to_json()` in `validate.py`;
- the gate in `sync.py`.

Claude Code also drafted my G5 answers, and ran the checks they point to (`hostbits.txt`,
`shared-model.txt` and `scratch-break.txt` in `evidence/`). Then it rewrote the answers in a
conversational style that I described to it, because I wanted them to sound like how I'd explain
it in class. I reviewed and edited them after that.
