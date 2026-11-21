# Programmable Network

WIC2005 coursework for student ID suffix **6042**, organised by week.
IPv4 block `10.42.0.0/16`, IPv6 block `fd00:6042::/32`.

## Contents

| Location | Purpose |
|---|---|
| [week2/](week2/) | Three switches, six dual-stack hosts: topology, validation, webpage generator, evidence and guides |
| [week3/](week3/) | Three routers, three hosts: static routing experiments and write-up |
| [week4/](week4/) | One Open vSwitch switch, three hosts: control plane separation and OpenFlow rules |
| [week5/](week5/) | P4 tunnel practical (BMv2): staged programs, runner, evidence, answers and assignment report |
| [week6/](week6/) | Linux namespaces, VXLAN overlay, MTU, containers; overlay assignment and generated page |
| [week7/](week7/) | REST API lab: status codes, idempotency, retries, inventory and the `intent.yaml` sync assignment |
| [docs/](docs/) | Generated GitHub Pages sites: `index.html` (Week 2) and `week6/index.html` (Week 6) |
| [archive/](archive/) | Historical Week 1 and Week 2 logs and the earlier duplicate-address example |
| [.github/workflows/compile.yml](.github/workflows/compile.yml) | CI check that compiles `week5/tunnel.p4` with `p4c-bm2-ss` on every push and pull request |
| [start-lab-wsl.sh](start-lab-wsl.sh) | WSL launcher for the shared lab container |

## Weekly summary

| Week | Topic | Main files | Write-up |
|---|---|---|---|
| 2 | Mininet topology from YAML, address validation, generated webpage | `build_topo.py`, `topology.yaml`, `make_page.py`, `page.yaml`, `bad.yaml`, `evidence/` | [guides/ASSIGNMENT-REPORT.md](week2/guides/ASSIGNMENT-REPORT.md), [guides/START-HERE.md](week2/guides/START-HERE.md) |
| 3 | Forwarding, static routes, longest-prefix match, loops, IPv6 | `routers.py` | [README.md](week3/README.md), [6042_Lab3_Writeup.md](week3/6042_Lab3_Writeup.md) |
| 4 | Empty switch, hub, manual flow rules in OpenFlow | `evidence/session.log` | [README.md](week4/README.md) |
| 5 | P4 tunnel parser, deparser and forwarding | `tunnel.p4`, `stages/`, `topo.py`, `send.py`, `receive.py`, `run_practical.py`, `p4cli`, `evidence/practical/` | [README.md](week5/README.md), [RESULTS.md](week5/RESULTS.md), [LAB-ANSWERS.md](week5/LAB-ANSWERS.md), [assignment/REPORT.md](week5/assignment/REPORT.md) |
| 6 | Namespaces, VXLAN, MTU black holes, containers, tenant overlay | `build_overlay.py`, `overlay.yaml`, `mtu_a.yaml`, `mtu_b.yaml`, `blackhole.yaml`, `make_page6.py`, `page6.yaml`, `practical/`, `evidence6/` | [README.md](week6/README.md) |
| 7 | REST, status codes, idempotency, retries, token expiry, intent sync | `labapi.py`, `retry_naive.py`, `retry_safe.py`, `inventory.py`, `sync.py`, `intent.yaml`, `devices.json`, `lab7/`, `evidence/` | [README.md](week7/README.md) |

## Start from VS Code PowerShell

Start Docker Desktop. Open the repository root in VS Code and run:

~~~powershell
docker version
docker run -it --rm --privileged -v "$($PWD.Path):/lab" -w /lab firdaussahran/netlab-mininet:1.0
~~~

Docker supplies the Linux container; PowerShell is a valid host terminal.
Use Linux commands after reaching the container shell.

Week 5 uses a different image, `ghcr.io/firdaussahran/p4-lab:1.0`; see
[week5/START-HERE.md](week5/START-HERE.md). Week 7 runs the API and a client in
two `python:3.12` containers on a Docker network named `apilab`; see
[week7/README.md](week7/README.md).

## Optional WSL workflow

From the repository root in WSL:

~~~bash
bash start-lab-wsl.sh
~~~

Then use the same container commands as above.

## Running the labs

Run these inside the lab container shell.

Week 2:

~~~bash
cd /lab/week2
python3 build_topo.py topology.yaml
~~~

At `mininet>`, run `pingall`; six hosts should produce 30/30 received. Type
`exit` to return to the container shell. To regenerate the website:

~~~bash
python3 make_page.py topology.yaml
~~~

The generator writes `docs/index.html`. Keep GitHub Pages configured for
`main` and `/docs`. `bad.yaml` is a deliberately broken input.

Week 3:

~~~bash
cd /lab/week3
python3 routers.py --id 6042
~~~

Week 4:

~~~bash
mn --topo single,3 --mac --switch ovs,datapath=user --controller none --ipbase 10.42.0.0/24
~~~

Week 6 (from `week6/`):

~~~bash
python3 build_overlay.py overlay.yaml
python3 make_page6.py overlay.yaml
~~~

`make_page6.py` writes `docs/week6/index.html`. `blackhole.yaml` is built with
`--force` to demonstrate an MTU black hole.

Week 7 (inside the `client` container, from `/lab`):

~~~bash
python3 sync.py intent.yaml --dry-run
python3 sync.py intent.yaml
~~~

## Evidence

Raw terminal output and logs are kept next to each week's work:
`week2/evidence/`, `week4/evidence/`, `week5/evidence/practical/`,
`week6/practical/` and `week6/evidence6/`, `week7/evidence/` and `week7/lab7/`.
`archive/` holds the older Week 1 and Week 2 logs.

Course: [course site](https://firdaussahran.github.io/wic2005/).
