# Week 8: Give your intent a schema (YANG)

Student ID suffix: 6042 (NN = 42, block `10.42.0.0/16`)  
Date: 17 December 2026

[Course page, Lab and Assignment tabs](https://firdaussahran.github.io/wic2005/weeks/week-08/)

## Contents

| Path | What it is |
|---|---|
| [wic2005-intent.yang](wic2005-intent.yang) | The model of my intent (revision 2, the submitted one) |
| [intent.yaml](intent.yaml) | My Week 7 intent, with its rules written in the comments |
| [validate.py](validate.py) | The gate: YAML to RFC 7951 JSON, then `yanglint` against the model |
| [sync.py](sync.py) | Week 7's sync, now calling `validate()` before anything else |
| [run_tests.sh](run_tests.sh) | The course's test runner (unchanged) |
| [tests/](tests/) | `good.yaml`, `good-protocol-default.yaml` and 25 `bad-*.yaml`, each breaking one rule |
| [old/](old/) | Revision 1 of the module, for the update check |
| [scratch/](scratch/) | A copy with one breaking change (`src` renamed to `source`) |
| [evidence/](evidence/) | Raw output: `tests.txt`, `gate.txt`, `dry-run.txt`, `update.txt` |
| [lab8/](lab8/) | The practice lab (Steps 0 to 7): [LAB-NOTES.md](lab8/LAB-NOTES.md), `example-wifi.yang` and its data, and Step 7's own `old/` |

## How to run it

Windows terminal, from `week8/`, once:

~~~
docker run -dit --name yanglab -v "${PWD}:/lab" -w /lab python:3.12
docker exec yanglab sh -c "pip install pyang pyyaml requests && apt-get update && apt-get install -y libyang3-tools"
~~~

Windows terminal, from `week7/`, to give `sync.py` an API (the network `apilab` may already exist):

~~~
docker network create apilab
docker rm -f api
docker run -d --name api --network apilab -v "${PWD}:/lab" -w /lab python:3.12 python3 labapi.py --id 6042
docker network connect apilab yanglab
~~~

In the `yanglab` container (`docker exec -it yanglab bash`), from `/lab`:

~~~
M=/usr/local/share/yang/modules
pyang --strict wic2005-intent.yang && echo CLEAN
python3 validate.py intent.yaml                          # VALID, or INVALID and why
python3 validate.py intent.yaml --emit-json intent.json  # also writes the JSON it checked
python3 validate.py tests/bad-no-deny.yaml               # one test
sh run_tests.sh                                          # all tests
export LAB_USERNAME=... LAB_PASSWORD=...                 # the lab's account, never in a file
python3 sync.py intent.yaml --dry-run
~~~

## G1: the model

~~~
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
~~~

The node names are the keys of `intent.yaml`, so the YAML and the model read the same way and
`validate.py` translates without renaming anything. `pyang --strict` is clean (see
[update.txt](evidence/update.txt)).

| Rule (from `intent.yaml`'s comments) | Where the model enforces it | Test |
|---|---|---|
| VLAN ids from 2 to 4094 | `typedef vlan-id`: `uint16 { range "2..4094"; }` | `bad-vlan-1`, `bad-vlan-4095` |
| each VLAN id listed once | `list vlans { key "id"; }`: a key can't repeat | `bad-vlan-duplicate` |
| at least 6 VLANs | `min-elements 6` on `vlans` | `bad-too-few-vlans` |
| names 1 to 32 letters, digits, `-` or `_` | `length "1..32"`, `pattern '[A-Za-z0-9_-]+'`, `mandatory true` | `bad-vlan-name-chars`, `-long`, `-empty` |
| at least 4 ACL entries | `min-elements 4` on `acl` | `bad-too-few-acl` |
| every entry has a description, unique | `list acl { key "description"; }`, and `length "1..max"` on it | `bad-no-description`, `bad-description-empty`, `bad-duplicate-description` |
| addresses only from 10.42.0.0/16 | `typedef owner-prefix`: `inet:ipv4-prefix` plus `pattern '10\.42\.[0-9]+\.[0-9]+/(1[6-9]\|2[0-9]\|3[0-2])'` | `bad-src-outside-block`, `bad-prefix-wider-than-block` |
| always a prefix, with a length | `inet:ipv4-prefix` requires the `/length` | `bad-address-no-length` |
| at least one permit, one deny | `must "count(acl[action = 'permit']) >= 1"` and the same for `deny`, on `container intent` | `bad-no-permit`, `bad-no-deny` |
| at least one entry with a port | `must "count(acl[port]) >= 1"` on `container intent` | `bad-no-port` |
| port only on tcp or udp | `when "../protocol = 'tcp' or ../protocol = 'udp'"` on `port` | `bad-port-on-icmp`, `bad-port-on-any`, `bad-port-default-protocol` |
| ports 1 to 65535 | `inet:port-number { range "1..65535"; }` | `bad-port-0`, `bad-port-65536` |
| protocol tcp, udp, icmp or any; any if not given | `enumeration` with `default "any"` | `bad-protocol-unknown`, `good-protocol-default` |
| action permit or deny | `enumeration`, `mandatory true` | `bad-action-unknown` |
| `student_id_last4` is 4 digits | `pattern '[0-9]{4}'`, `mandatory true` | `bad-student-id` |

Two choices worth explaining:

- **The ACL list is keyed by `description`.** A configuration list must have a key, and the ACL
  entries have no id of their own (the API assigns one). The description has to be present and
  unique anyway, so making it the key enforces both rules with no extra statement.
- **The prefix length must be 16 to 32.** `10.42.0.0/8` starts with `10.42.` but means
  `10.0.0.0/8`, which reaches outside my block, so a pattern on the first two octets alone isn't enough.

All rules are in the model. None of them needed Python. The one thing I tried that the model
doesn't reject is a prefix with host bits set (G5 question 1), and that isn't one of the listed rules.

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

| Evidence | What it shows |
|---|---|
| [gate.txt](evidence/gate.txt) | `bad-vlan-4095.yaml` stops at the model, with credentials set and again with `env -u LAB_USERNAME -u LAB_PASSWORD`. For contrast, the valid `intent.yaml` without credentials gets past the model and stops at the login. The API's log has 1 line (its start-up message) before and after, so no request reached it. |
| [dry-run.txt](evidence/dry-run.txt) | The valid intent, with credentials: `VALID`, then the same plan as Week 7 (4 VLAN PUTs, 5 ACL POSTs), and the API logged one login and two GETs. |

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

> **DRAFT — these answers were drafted by Claude Code from my own runs. I still need to rewrite
> them in my own words before submitting.**

**1. Which rules could I not express in YANG, or only awkwardly? Where should they live?**

*Draft.* Every rule in the comments is in the model, but some only awkwardly:

- **"Unique description"** became the list key. That works, but changing a description now means a
  different entry (a delete and an add), not an edit.
- **"At least one permit / deny / port"** are `must` expressions with `count()`. These are XPath
  code that yanglint only checks when data is validated, and pyang can't test them.

The rule I couldn't express is "no host bits set". I tried `10.42.40.5/24`:

~~~
$ python3 validate.py /tmp/hostbits.yaml --emit-json /tmp/hostbits.json
VALID: /tmp/hostbits.yaml matches wic2005-intent.yang
$ yanglint -t config -f json wic2005-intent.yang /tmp/hostbits.json | grep -n 10.42.40
64:        "src": "10.42.40.0/24",
$ python3 /tmp/post.py        # POST /api/v1/acl/entries with src 10.42.40.5/24
422 {
  "error": "src must be a network in CIDR form, such as 10.0.10.0/24"
}
~~~

My model accepts it, and libyang quietly turns it into the canonical `10.42.40.0/24`. The lab
API rejects it, because it checks with Python's `ipaddress.ip_network(..., strict=True)`. So the
gate passes an intent that `sync.py` would then fail to apply, halfway through, with a 422.

- **Why YANG can't catch it:** XPath 1.0 has no bit operations, so YANG can't compare an address
  with its mask. A pattern per prefix length could do it (for `/24`, the last octet is `0`), but
  lengths that don't fall on an octet boundary (`/17` to `/23`, `/25` to `/31`) would need a long
  list of allowed values.
- **Where it should live:** in the API, which is the authority and already refuses it, and in the
  client before it sends anything. `sync.py` could send the canonical value that yanglint prints,
  or `validate.py` could reject a value that changed when libyang canonicalised it. Rules that need
  the API's current state, such as "never delete VLAN 1", belong in `sync.py`'s plan, as Week 7's
  `DEFAULT_VLAN` does, because a model of the intent file can't see the API.

**2. How would one model shared by the whole class express "addresses from the owner's block"?**

*Draft.* My module hard-codes `10\.42\.` in a pattern, so each student would need a different
module. A shared model can use the `student_id_last4` leaf as the hook. The pattern keeps only the
generic form (a prefix with a length of 16 to 32), and a `must` on each ACL entry ties the
address to the owner's digits. NN is the last two digits as a number, so `07` becomes `7`:

~~~
must "starts-with(src, concat('10.', number(substring(/intent/student_id_last4, 3, 2)), '.'))"
   + " and starts-with(dst, concat('10.', number(substring(/intent/student_id_last4, 3, 2)), '.'))";
~~~

I tried this in a copy of the module in `/tmp`. `pyang --strict` was clean, my intent with
`"6042"` was `VALID`, and the same intent with `"4207"` was rejected with `src and dst must be
inside 10.NN.0.0/16, NN taken from student_id_last4.` The catch is that the owner's digits are
now part of the data, so anyone can claim any block by changing them. Who owns which block would have to
come from somewhere the student can't edit, such as a list in the course's own module or the
server's login.

**3. In Week 7's lab API, which data would be `config false`?**

*Draft.* Things the API reports but no client sets:

- **the device inventory** (242 devices with `model`, `os_version` and `mgmt_ip`), which is
  discovered, not configured;
- **the `id` of each ACL entry**, assigned by the server when the POST succeeds;
- **the audit log** (`/api/v1/lab/audit`), a record of what happened.

VLAN 1 `default` is similar: the system created it and no one configured it. In NMDA terms it
would appear in `<operational>` with origin `system`.

**4. If the API validated against my model, what would a 422 tell the client that it can't now?**

*Draft.* Today the 422 is a sentence the API wrote by hand (`id must be a VLAN number from 1 to
4094`) about one request. With a model:

- **Exact location:** the error can name the failing node by its data path, such as
  `/wic2005-intent:intent/vlans[id='...']/id`, and the statement that failed (a range, a pattern, a
  `must` with its `error-message`). RESTCONF has fields for this: `error-path` and `error-message`.
- **Same rules on both sides:** the client can run the same check before it sends anything,
  because it has the same model.
- **Whole-intent rules:** errors about the intent as a whole, such as "at least one deny" or
  "unique descriptions", can't be reported today, because the API only ever sees one entry at a time.

The model also makes the rules agree. Today the API accepts VLAN 1 to 4094, while my intent
allows only 2 to 4094.

**5. Which change in G4 would break `sync.py` or someone else's client, and why didn't mine?**

*Draft.* The scratch change, renaming `src` to `source`, breaks everyone:

- **Data:** every existing intent becomes invalid. Checked against the scratch module, my emitted
  JSON gives `Node "src" not found as a child of "acl" node.`
- **Code:** `sync.py` reads `e["src"]` in `acl_key()` and `apply_plan()`, so even past the gate
  it would fail with a `KeyError`.
- **Other clients:** anyone else who writes or reads `src` breaks the same way.

My revision 2 only adds an optional `log` leaf with no default. Every revision-1 intent is still
valid and means the same thing, so all 27 tests still pass, and `sync.py` ignores a key it doesn't
use. One honest catch: `sync.py` builds the API request from a fixed list of fields, so a
`log: true` in the intent passes the gate but never reaches the API.

**6. A measured value per entry, such as round-trip time: configuration or state?**

*Draft.* State. Nobody sets it; the network measures and reports it. In YANG it's a leaf with
`config false` (for example `leaf rtt { config false; type uint32; units "milliseconds"; }`),
shown as `+--ro` in the tree, like `clients` in the lab's `example-wifi`. It can't appear in
`<candidate>` or `<running>`: `yanglint -t config` rejects state nodes, as Step 6 showed. I would
read it from the `<operational>` datastore, which holds the applied configuration and all state.

## AI use

I used **Claude Code** (Anthropic's coding agent, in my terminal), at Level 3 (Open), for the
lab and the assignment. Claude Code made the commits under my git identity, so they carry no
co-author line. This section is where its part is declared.

What Claude Code did:

- **Read the course page.** It read the Lab and Assignment tabs, inspected my `week7/`, and
  proposed the plan. I made the decisions it asked me about:
  - model `student_id_last4` as a mandatory 4-digit leaf;
  - put the lab files in `lab8/`;
  - start the API from `week7/`;
  - allow one dry run with the lab's public account.
- **Ran every command.** It ran all the commands in my `yanglab` and `api` containers itself.
  The lab notes and every file in `evidence/` are that real output, saved with `tee` and never
  edited by hand.
- **Wrote the code and models:**
  - `lab8/example-wifi.yang`, the wifi bad files and `lab8/LAB-NOTES.md`;
  - `wic2005-intent.yang`;
  - `to_json()` in `validate.py`;
  - the gate in `sync.py`;
  - the 27 test files (generated from `intent.yaml` by a small script);
  - revision 2 and the scratch change.
- **Drafted the answers.** It drafted the lab wrap-up answers and the G5 answers above, which are
  marked as drafts for me to rewrite.
- **Checked for secrets.** It checked the evidence for passwords and tokens before saving it. The
  credentials were only ever passed as environment variables to the container.

> **TODO before submitting:** read the model, the code and the answers until I can explain and
> defend them, rewrite the G5 drafts in my own words, then delete this note.
