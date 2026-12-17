# Week 9: Same change three ways (NETCONF, RESTCONF, gNMI)

Lab page: https://firdaussahran.github.io/wic2005/weeks/week-09/ (Lab section).

The change: VLAN 30 "cameras" with port eth3 in it, made over NETCONF, RESTCONF and gNMI against two lab
switches, then made on both switches at once.

## Contents

- `labdevice.py`, `nc_vlan.py`, `rc_vlan.py`, `gn_vlan.py`, `two_switches.py`: course files, unchanged.
- `two_switches_safe.py`: course file with the four TODO functions (`prepare`, `discard`,
  `commit_confirmed`, `confirm`) filled in.
- `lab9/notes.md`: answers to the lab's questions, each pointing to evidence.
- `lab9/compare.md`: the NETCONF / RESTCONF / gNMI comparison, with measured message and byte counts.
- `lab9/safe-1.txt`, `safe-2.txt`, `safe-3.txt`: the three `two_switches_safe.py` runs.
- `lab9/runs/`: raw output of every experiment (`mN-*.txt`), with the switch log lines for that run
  (`*-swlog.txt`) and state checks (`m6-state-*.txt`).

## How to run it

From `week9/` in a laptop terminal:

```
docker run -it --name nlab -v "${PWD}:/lab" -w /lab python:3.12 bash
```

In the container:

```
pip install ncclient requests pygnmi
printf '127.0.0.11 sw1\n127.0.0.12 sw2\n' >> /etc/hosts
python3 labdevice.py --name sw1 --addr 127.0.0.11 > sw1.log 2>&1 &
python3 labdevice.py --name sw2 --addr 127.0.0.12 > sw2.log 2>&1 &
```

Then `python3 nc_vlan.py`, `python3 rc_vlan.py`, `python3 gn_vlan.py`, `python3 two_switches_safe.py`.
gNMI needs `export GRPC_DNS_RESOLVER=native` first: gRPC's default resolver ignored the `/etc/hosts` names
here (`lab9/runs/m0-portcheck.txt`). Stop with `docker stop nlab`.

## AI use

I used Claude Code (Anthropic's coding agent, in my terminal) for this lab. Claude Code:

- downloaded the course files, started the container and switches, and ran every experiment, saving the raw
  output in `lab9/runs/` and `lab9/safe-*.txt`;
- found the gNMI name-resolution problem and the `GRPC_DNS_RESOLVER=native` workaround;
- wrote the four functions in `two_switches_safe.py`;
- drafted `lab9/compare.md` and `lab9/notes.md` from the saved output, as drafts for me to check and rewrite.
