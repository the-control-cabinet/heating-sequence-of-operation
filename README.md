# Sequence of Operation: Heating and Hot Water Plant (As-Is and To-Be)

**A formal, written sequence of operation for the house's heating and DHW plant, in the structured style used for commercial BMS specifications: system description, operating modes, setpoints, control logic, interlocks, alarms and fail-safes, for both the current (Evohome on/off) system and the target (supervisory optimum start/stop + OpenTherm) system. It's the document a controls engineer programmes from and a commissioning engineer tests against.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-sequence%20of%20operation-blue)
![Status](https://img.shields.io/badge/Status-Design%20stage-yellow)

> **The short version:**
> - **As-is:** two Evohome controllers, four BDR91s switching the boiler's switched live, zone valves, two cylinders, UFH mixing.
> - **To-be:** supervisory optimum start/stop over RAMSES-II + an OpenTherm master with weather compensation, PID trim, DHW priority, anti-cycling and an interlocked changeover.
> - **Format:** numbered clauses per mode (occupied, unoccupied, preheat, DHW priority, frost, fault, manual override) with setpoint tables and a points-list reference.
> - **Traceability:** every clause maps to a test in the commissioning plans.

**Portfolio position:** Management level · specification. Specifies: [optimum start/stop](https://github.com/the-control-cabinet/optimum-start-stop-supervisory) · [OpenTherm control](https://github.com/the-control-cabinet/opentherm-boiler-control-esphome). Tested by: their commissioning plans

---

## Status at a glance

| Item | Status |
|---|---|
| System description | ✅ Written ([doc 01](docs/01-system-description.md)) |
| **As-is sequence** (Evohome on/off), verified against the October 2026 junction box survey | ✅ Written ([doc 02](docs/02-as-is-sequence.md)) |
| **To-be sequence** (supervisory + OpenTherm), clauses 3.1-3.11 | 📐 Draft ([doc 03](docs/03-to-be-sequence.md)); frost clause to decide |
| Setpoints and alarms | 📐 Draft values to tune ([doc 04](docs/04-setpoints-and-alarms.md)) |
| As-is clauses revised for the November findings (table below) | ⏳ To do |
| Every clause cross-referenced to a commissioning test | ⏳ To do |

## Why a formal sequence of operation

On a commercial project, the sequence of operation is the contract between the designer, the controls engineer and the commissioning engineer: every mode, setpoint, interlock and fail-safe written as a numbered clause, so it can be built, tested and argued about. Writing one for a house exposes the same things it exposes on site: here, it surfaced a **missing automatic bypass**, a **timer still gating hot water**, and **zone valves latched in manual override**.

## The plant

```mermaid
flowchart LR
    B["System boiler<br/>(integral pump)"] --> V1["Radiator zone valve 1<br/>(latched open)"]
    B --> V2["Radiator zone valve 2<br/>(latched open)"]
    B --> V3["UFH zone valve<br/>→ mixing valve + pump"]
    B --> V4["Cylinder L valve"]
    B --> V5["Cylinder R valve"]
    E1["Evohome: upper floors<br/>(HR92 radiator heads)"] -->|"BDR91"| B
    E2["Evohome: ground floor<br/>(HCC80R UFH)"] -->|"BDR91 → UF valve"| V3
    E1 -->|"2 × hot-water BDR91<br/>(via the timer)"| V4
    E1 --> V5
```

## As-is: the key clauses (summary)

| Clause | Behaviour |
|---|---|
| 2.1 Heating demand | Radiator relay energises the boiler switched live **directly**; UFH relay drives the UF valve, whose end switch fires the boiler. Boiler fires to its own dial setpoint |
| 2.2 Zone valves | Radiator valve heads electrically disconnected, **latched in manual override**; rooms controlled by HR92 heads |
| 2.3 DHW enable | The TS715Si timer output feeds both hot-water relays: **with the timer off, no cylinder can heat** |
| 2.3a DHW demand | Cylinder relay → stat + manual-reset overheat cut-out → cylinder valve → end switch → boiler |
| 2.4 Cycling | TPI by Evohome |
| 2.4a Overrun | 2 min pump overrun; **no automatic bypass fitted** (the boiler manual requires one) |
| 2.5 Safety | Boiler internal limits; cylinder high limits verified in series with each valve motor |

## As-is: what the November data added

Measured on the live plant since the survey; the as-is clauses ([doc 02](docs/02-as-is-sequence.md)) are to be revised to match:

| Behaviour | Evidence |
|---|---|
| The upstairs radiator BDR91 is bound as the controller's **boiler relay** (on with the left hot water relay, off 5 min before it, never under 5 min); the underfloor BDR91 is a **zone valve** giving 48 s pulses near setpoint | [Evohome B12](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B12-hub-settings-and-change-log.md#relay-roles-and-the-binding-plan-26-nov-2026) |
| Opto input IN8 is the boiler switched live from **any** circuit (the radiator relay joint is linked until Stage 2) | [Plant doc 16 §11](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/16-boiler-states-short-cycling-and-v3.md#11-fix-and-findings-20-22-nov) |
| Hot water: **60 °C** on both controllers, 5 K differential, upstairs hot water priority off; windows 06:00-08:30 and 18:30-21:00 | [Evohome B12](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B12-hub-settings-and-change-log.md) |
| Underfloor: advanced load scaling **off** (17 Nov): the relay's morning run 96 → 195 min, rooms finished warmer | [Evohome B9](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B9-ufh-and-radiator-behaviour.md#addendum-17-18-nov-2026-als-off-and-the-hcc80r-bindings) |
| Boiler: pump minimum speed P1 (100 %), flow 65 °C, no anti-cycle setting, cut-out at 72-73 °C with a fixed 86-120 s wait | [Plant doc 16](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/16-boiler-states-short-cycling-and-v3.md) |
| No automatic bypass; the Master En-suite towel rail left open as the interim flow path | [Plant doc 18](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/18-bypass-trials-open-loads.md) |
| Guest Bedroom, Guest Bathroom and Studio on permanent 12 °C overrides (unused rooms); the Play Room kept heated as a buffer for the Dining Room below | [Evohome B12](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B12-hub-settings-and-change-log.md#zone-heat-demand-12-29-nov-2026-from-long-term-statistics) |

## To-be: modes

| Mode | Clause (summary) |
|---|---|
| 3.1 Unoccupied | Zones at the setback baseline (Evohome schedule) |
| 3.2 Preheat | Supervisor raises each zone at its calculated optimum start; OpenTherm preheat boost |
| 3.3 Occupied | Flow setpoint = weather compensation + PID trim, clamped 30-70 °C |
| 3.4 Optimum stop | Zones set back at their calculated stop time |
| 3.5 DHW priority | Any cylinder call: flow setpoint to the DHW value until satisfied |
| 3.6 Anti-cycling | Minimum burn 10 min, minimum off 5 min (except DHW) |
| 3.8 Fault / fall-back | Interlocked changeover to Mode A (Evohome on/off); alarms raised |
| 3.9 Manual override | Changeover switch to Mode A; supervisor kill switch disables plant writes |
| 3.10 Heating/cooling interlock | A room heats **or** cools, never both; ≥ 2 °C dead band; shading first |
| 3.11 Outdoor temperature | Validated source (local station cross-checked against online) |

## Setpoints (draft)

| Setpoint | Value |
|---|---|
| Weather-compensation curve | −3 °C → 65 °C; +16 °C → 35 °C (to tune) |
| CH flow clamp | 30-70 °C |
| DHW flow setpoint | 70 °C (to tune) |
| Maximum preheat | 2 h radiators, 6 h UFH |

**Evidence for the to-be design:** the boiler currently runs a 65-72 °C flow and short-cycles at low load (4-8 minute cycles), with returns above 55 °C late in long runs, so it isn't condensing ([FDD F1/F4](https://github.com/the-control-cabinet/fdd-rules-heating-plant)). Weather compensation and anti-cycling clauses 3.3 and 3.6 address exactly that.

## Documents

| Doc | Contents |
|---|---|
| [01 System description](docs/01-system-description.md) | Plant, controls and points reference |
| [02 As-is sequence (Evohome on/off)](docs/02-as-is-sequence.md) | Current operation, clause by clause |
| [03 To-be sequence (supervisory + OpenTherm)](docs/03-to-be-sequence.md) | Target operation by mode |
| [04 Setpoints and alarms](docs/04-setpoints-and-alarms.md) | Tables referenced by the clauses |

## Roadmap
- [ ] Review the as-is clauses against the real system
- [ ] Finalise the to-be values after tuning
- [ ] Cross-reference every clause to a commissioning test

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| Specification writing | Structured sequence of operation by mode |
| Control philosophy | Modes, interlocks, fail-safes |
| Traceability | Clauses mapped to commissioning tests |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
