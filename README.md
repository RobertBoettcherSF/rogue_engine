# rogue_engine

One MIT-licensed Ada simulation of two linked play spaces: a human in a sealed bunker four floors below the surface, kept alive by tissue oxygenation, and a rover in a dust storm, kept alive by power, hull, and thermal, joined by a sealed double-door airlock, with bunker-rover and Titan-style flight-control starts carried as scenario data.

## Try it

GNAT and gprbuild are required. On Ubuntu or Debian:

```bash
sudo apt install gnat gprbuild
```

```bash
git clone https://github.com/RobertBoettcherSF/rogue_engine.git
cd rogue_engine
make test
make play
```

`make` is `make test`. There is no `demo` target. `make clean` runs `gprclean` and removes the binaries and `obj/`.

| Target | What it does |
|--------|----------------|
| `make` / `make test` | `gprbuild -p -P rogue_engine.gpr`, then `./tests`. Then `gnatmake -gnatwa -gnat2022 -D obj` for `tests_ops_scenario` and `tests_demo`, and runs each. Each program prints `PASS` lines and a summary. |
| `make play` | The same `gnatmake` line for `play.adb`, then `./play`. |

`./play` is a terminal on the 3×3 ops room. The frame is an ASCII map (`@` is you), a message of at most four lines, and a strip of `P_kPa`, `O2_kPa`, `g_eff`, and `uSv_h`. The first line lists the keys: WASD, `o` door, `u`/`U` suit, `M` messages, `n` phase, `f` field, `q` quit.

The project file is `rogue_engine.gpr` (Ada 2022, `-gnatwa`). This phase is plain Ada; SPARK Level 2–4 labels are the proof map for later.

## What's inside

| Package | Role |
|---------|------|
| `Game_Grid` | Points, terrain, chunks, line of sight |
| `Game_Actors` | Human oxygenation, hunger, thirst, fatigue, sleep, breathe; robot power, hull, thermal; action points |
| `Game_Items` | Hull and content mass, containers, sip and bite, tools, plasma |
| `Game_Atmosphere` | Tile air; oxygen partial pressure is absolute pressure times the oxygen fraction |
| `Game_ECLSS` | Cabin scrubber and oxygen make-up |
| `Game_Environment` | Bunker depth, airlock, storm, satellite still, aurora |
| `Game_Messages` | Incoming inbox: list, read, archive, delete (STORY, ANNOUNCEMENT, CAUTION, ALERT, GUIDANCE) |
| `Game_Dream_RSI` | Explore, construct a replay, dream policy weights, redeploy |
| `Game_Demo` | Walk, eat and drink, tick, sleep and dream, remote strider, wrist glance, passenger panel |
| `Game_Turn` | Turn clock, action-point grant, walk cost |
| `Game_Ops_Room` | 3×3 m room (9 m²), suit hook at 2000 mm, inner and outer doors |
| `Game_Story_Arc` | Phase to an SI profile; the passenger is P |
| `Game_Scenario` | Load a start; place the human and the linked outdoor machine |
| `Game_Strider` | Vehicle mass in kilograms and power; demo chassis and remote link |
| `Game_Suit` | Worn EMU (145 kg, 29.6 kPa oxygen) and the Orlan alternate |
| `Game_Passenger_Board` | NOMINAL, CAUTION, and FAIL from g, mission elapsed time, pressure, and cabin gases |

Programs next to those packages: `play.adb`, `tests.adb`, `tests_ops_scenario.adb`, `tests_demo.adb`. Labels are in [Packages](docs/wiki/Packages.md).

## Explore the design

| Page | What it covers |
|------|----------------|
| [Home](docs/wiki/Home.md) | Index of these pages |
| [Premise](docs/wiki/Premise.md) | Bunker human and outdoor rover, linked by the airlock |
| [Scenario](docs/wiki/Scenario.md) | Bunker-rover storm and Titan-style flight control as start data |
| [Story_Arc](docs/wiki/Story_Arc.md) | Bunker, pad, ascent, coast, and dock, each with an SI profile |
| [Worldbuilding](docs/wiki/Worldbuilding.md) | One polity, passenger P, g_eff, and the ASCII layout |
| [Suit](docs/wiki/Suit.md) | EMU-class suit, sealed oxygen loop, pierce, and the Armstrong limit |
| [Strider](docs/wiki/Strider.md) | Remote walker: full-class figures, and the demo chassis on 1 m tiles |
| [Wrist_Map](docs/wiki/Wrist_Map.md) | Terminal overmap and cuff; the same UI across world profiles |
| [Passenger_Board](docs/wiki/Passenger_Board.md) | Watchdog ladder: NOMINAL, ANNOUNCEMENT, CAUTION, FAIL |
| [SI_Units](docs/wiki/SI_Units.md) | Grams, kilograms, kPa, kelvin, kW or MW, ×g0, and seconds |
| [Physical_Data](docs/wiki/Physical_Data.md) | Passenger strip, g_eff, dose rate, and atmospheres by world |
| [Proof](docs/wiki/Proof.md) | Plain Ada now; packages labeled as SPARK Level 2–4 candidates |
| [Try_Locally](docs/wiki/Try_Locally.md) | Clone, `make test`, and `make play` |
| [Demo](docs/wiki/Demo.md) | Spec for walk, eat, breathe, sleep-dream, strider, and suited exit |
| [Packages](docs/wiki/Packages.md) | Package inventory and proof labels |
| [Environment](docs/wiki/Environment.md) | Four-floor bunker, airlock cycle, Mars-thin storm at 20 kPa |
| [Dream-RSI](docs/wiki/Dream-RSI.md) | Explore, construct, dream, redeploy |
| [Containers](docs/wiki/Containers.md) | Load as hull plus contents, matter state, and carry limits |
| [Messages](docs/wiki/Messages.md) | Communicator inbox; ALERT and CAUTION outrank STORY |

## Status

Last worked on 2026-09-20.

## License

[MIT](LICENSE). Copyright (c) 2026 Robert Boettcher.
