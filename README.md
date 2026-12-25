# NetCascade

What happens when part of a network fails? NetCascade models a network as a graph of PCs, switches, routers and servers. You can fail any device or link, see who loses their connection, and find the parts the network can't do without.


## Features

- Build a network by dragging devices onto a canvas and linking them, with undo and redo
- Fail a device or link and see the affected PCs, lost connections and backup routes
- Rank every device and link by how many PCs its failure cuts off
- List the single points of failure
- Save failure scenarios, run them again and compare two side by side
- Run the same analysis from the command line, or export diagrams as PNG files

## Quick start

You need Python 3.10 or newer.

```bash
git clone https://github.com/anuskaavinashsingh2025-ship-it/NetCascade.git
cd NetCascade
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m backend
```

Open http://127.0.0.1:5001. On Windows, activate the environment with `.venv\Scripts\activate`.

The app has no login, so run it on your own computer and don't put it on a public server.

## How the score works

Every PC needs to reach every server, unless you choose specific servers for it.

**Impact score** = PCs that lose a server they need ÷ all PCs × 100

| Score | Severity |
| --- | --- |
| 0 to 24.99 | Low |
| 25 to 49.99 | Medium |
| 50 to 74.99 | High |
| 75 to 100 | Critical |

A **single point of failure** is a device or link whose failure cuts off a PC that is still working. Each simulation runs on a copy, so your saved network never changes.

## Sample networks

| Name | What it shows |
| --- | --- |
| `basic` | One switch and one router, so either failure cuts off everyone |
| `redundant` | Two switches and two routers, so losing a router cuts off no one |
| `campus` | A larger network with core, distribution and access layers |

`basic` and `redundant` are in the web app. `campus` is available from the command line and the API.

![When router CORE1 fails in the campus network, traffic moves to CORE2 and no PCs are cut off](images/campus_device_CORE1_failure.png)

## Command line

```bash
python -m netcascade.simulate basic --device R1          # fail a device
python -m netcascade.simulate redundant --link SW1 R1    # fail a link
python -m netcascade.simulate campus --rank              # rank every component
python -m netcascade.simulate campus --spof              # list single points of failure
python -m netcascade.visualize                           # redraw the PNG files in images/
```

## Tests

```bash
python -m pytest
```

329 tests cover the graph rules, simulations, API and command line.

## Tech stack

Python, NetworkX, Flask, Matplotlib, pytest, and plain HTML, CSS and JavaScript with no build step.

## Project layout

```text
netcascade/   Graph model, sample networks, simulation and diagrams
backend/      Flask API and saved scenarios
frontend/     Web app
images/       Exported diagrams
tests/        pytest suite
```

See the [API reference](docs/api.md) for every endpoint and the input rules.
