---
layout: post
title: "Five Coding Agents, One LNG Simulator"
lang: en
date: 2026-12-06 00:00:00 +0300
permalink: /five-coding-agents-one-lng-simulator/
description: "Claude, Codex, Gemini, GLM, and SWE-2.1 repaired a marine fuel simulator. A common pressure measurement changed how two of their results read."
excerpt: "Claude and Codex appeared to disagree on a pressure limit. With the same measurement, both showed a startup transient."
---

Codex reported that a simulated ship exceeded its pressure-rate limit. Claude reported a tenfold margin. In a follow-up run using the same measurement for both implementations, the pressure change peaked at **0.103 and 0.105 bar/s**, respectively, against a limit of **0.1 bar/s**. Both peaks occurred 0.2 seconds into the run. When I let the same simulators settle before applying the same load ramp, both measured **0.010 bar/s**.

I compared five coding agents on this task: Claude, Codex, Gemini, GLM, and SWE-2.1. All five passed the tests included with their submissions. The differences showed up in the defects they investigated, the conditions their tests exercised, and the conclusions they drew from their measurements.

## The simulation task

A ship is running on gas. A pump sends liquefied natural gas (LNG) at −163 °C into two branches, one feeding the main engine and the other feeding the generators. In each branch, LNG flows through a tube bundle and warm glycol circulates around the tubes. Controllers regulate pressure and temperature.

The test raises main-engine fuel demand from 1,460 to 2,158 kg/h over 50 seconds. Pressure must stay within ±0.6 bar of its starting value, its absolute rate of change must stay at or below 0.1 bar/s, and the system must avoid a shutdown. The task called for a physically consistent vaporizer and initial state, followed by a demonstration of the ramp with the existing proportional–integral (PI) gains.

The original simulator tripped before it could run the test. It predicted gas at 108 °C leaving a vaporizer heated by glycol at 50 °C.

## Two defects outside the brief

### The two fuel branches

The liquid network represented both branches as one equivalent resistance with a single outlet pressure. High pressure in one branch could cut off flow in the other. In the original simulation, stopping the main engine starved the generators and produced a calculated generator-vaporizer outlet temperature of 746 °C.

| Agent | Change to the liquid network |
|---|---|
| Claude | Gave each branch its own resistance and back pressure, then solved for the shared pump head. |
| Codex | Solved the pump curve against the two branches and tracked generator flow separately. |
| Gemini | Prevented one branch’s pressure from blocking the other within the existing network formulation. |
| GLM | Identified the need for a nodal hydraulic calculation and recorded it as follow-up work. |
| SWE-2.1 | Opened a bypass during main-engine restart so that the restart scenario could complete. |

Claude and Codex were the two submissions that replaced the shared outlet-pressure calculation with a branch-by-branch solution.

### Emergency shutdown and valve control

The simulator applied the emergency shutdown logic first and ran the controllers second. If both wrote a target for the same valve in one simulation step, the controller’s target took effect.

Claude tested an emergency shutdown with a valve initially closed and required the valve to open within its five-second travel time, as specified by the cause-and-effect matrix. Its fix suppressed controller writes to four affected valves while the relevant matrix column was active. Gemini triggered a shutdown partway through the load ramp, while a controller was active. It moved protection logic after the controllers throughout the simulator.

The shutdown test in the GLM, SWE-2.1, and Codex submissions started with the valve already open. The test could pass without either command having to override the other, and all three implementations retained the original update order.

## Pressure measurements at startup

Codex’s test measured 0.103 bar/s and recorded an expected failure against the 0.1 bar/s limit. Claude’s report gave 0.01 bar/s for both a one-second window and a single integration step. Its own test measured **0.090 bar/s** per step. The figure near 0.01 belonged to the one-second window.

I compared the two unchanged implementations using unrounded main-engine pressure and the absolute difference between consecutive samples, divided by the 0.1-second sample interval.

| Run | Codex, bar/s | Claude, bar/s |
|---|---:|---:|
| Constant demand, first second | 0.075 at 0.3 s | 0.111 at 0.3 s |
| Constant demand, after the first second | 0.0002 | ≈0 |
| Ramp starting immediately | 0.103 at 0.2 s | 0.105 at 0.2 s |
| Ramp after 100 seconds at constant demand | 0.010 | 0.010 |

With demand held fixed, the simulated pressure dipped by about 9 mbar in Codex and 11 mbar in Claude within the first 0.3 seconds. Codex’s equilibrium check covered the first 0.1 seconds. Claude’s check compared states over a longer interval and missed the brief dip. Claude’s own ramp test also used a pressure tag rounded to the nearest millibar, and its ramp timing differed by one tick. Those details were enough to put its measured peak below the limit.

The immediate-start runs exceeded the limit under the common measurement. Both runs after 100 seconds of settling passed. Holding demand fixed exposed the transient that the immediate-start ramp combined with the system’s response to rising demand.

## Initial conditions and failure cases

Claude and Codex built analytical initial states and rejected infeasible balances. Gemini also calculated its starting state analytically. A common run still measured a first-second pressure-rate peak of 0.067 bar/s for Gemini at constant demand. SWE-2.1 ran the simulator for 120 seconds to construct its initial state and checked convergence in a test. In the common run, its gas temperature began near 53 °C against a 45 °C setpoint.

GLM also used a settling run, anchored the glycol loop analytically, and checked for drift in the constructor. When I corrected the vaporizer’s thermal mass, the measured drift rose from 0.014 to 0.051 against a tolerance of 0.05, and the model refused to start. An experimental run with a tolerance of 0.2 then produced pressure results close to the other implementations. The default configuration with corrected mass still had an initialization failure.

The agents also used different failure cases to check what their ramp tests could detect.

| Agent | Failure case |
|---|---|
| Claude | A two-second ramp and deliberate faults in newly added model logic. |
| Codex | A pump drive running 3.5 percentage points below the controller command, with the fuel supply still running. |
| Gemini | A two-second ramp, increased vaporizer flow resistance, and an emergency shutdown. |
| GLM | A two-second ramp and deliberate faults in model logic. |
| SWE-2.1 | A complete loss of power to the LNG pump. |

The Codex test isolated a loss of pressure regulation with the pump still running. The SWE-2.1 test exercised the loss of the entire operating mode.

## Vaporizer wall mass

An earlier task had specified that two heat-exchanger weights should be added. For the main-engine vaporizer, the data sheet gives an empty unit weight of 430 kg, a water-filled weight of 560 kg, and a removable bundle weight of 190 kg. The 130 kg difference between the empty and filled weights corresponds to about 0.13 m³ of water, consistent with the unit’s documented internal volume. The 190 kg bundle is already included in the 430 kg empty weight. Adding the two counts it twice.

Claude used the bundle mass for the main-engine vaporizer wall based on which metal the two fluids touch. A glycol heater in the same submission still used the double-counted total. The other four submissions followed the earlier instruction for the vaporizer.

In a shared run with 100 seconds of settling, the original configurations showed maximum pressure deviations of 0.392–0.397 bar and peak pressure rates of about 0.010–0.012 bar/s at 0.1-second resolution. After the mass correction, those measurements remained close in the runs that could initialize. The result is consistent with the hydraulic setup. The pump holds its discharge pressure near 15.5 bar and the main-engine branch loses more pressure as flow increases.

## Reporting the ramp result

For this simulator, a ramp result needs the starting conditions and the measurement interval alongside the peak. The same 50-second ramp yielded a different verdict depending on whether the ramp began during the startup transient. The constant-demand trace made that difference visible.
