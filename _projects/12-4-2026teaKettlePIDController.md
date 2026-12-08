---
layout: project
title: Tea Kettle PID Controller
description: Design of a PID controller for regulating a tea kettle's water temperature.
technologies:
  - MATLAB
image: /assets/images/tea-kettle-pid-controller.png
---

## Project Overview

This project develops and evaluates a PID controller for regulating the water temperature of a tea kettle. The team modeled the kettle as a thermal control system, analyzed its open-loop response and frequency-domain behavior, and tuned a feedback controller to heat the water efficiently while limiting temperature overshoot.

**Team:** Ari, Kate, Sam, and Annika

## System Modeling

The controller uses measured kettle temperature as feedback and adjusts the heating input to follow a target temperature. The team developed the system model with open-loop and PID feedback block diagrams, state-space representations, and transfer functions. MATLAB was used to analyze the model and evaluate the controller response.

Open-loop analysis produced the following performance measures:

| Performance measure | Value |
| --- | --- |
| Target temperature time | 186.64 s |
| Time to boil | 254.56 s |
| Rise time | 149.24 s |
| Temperature overshoot | 20 °C |
| Percent overshoot | 33.33% |
| Energy to target | 381.83 kJ |

## Controller Tuning

The final PID controller used the gains below:

| Controller term | Gain |
| --- | --- |
| Proportional, \(K_p\) | 148.514 |
| Integral, \(K_i\) | 2.5875 |
| Derivative, \(K_d\) | 20 |

The tuned response was characterized by a natural frequency of \(0.02425\) rad/s and a damping ratio of \(0.71\). The team used closed-loop simulation and open-loop/Bode analysis to assess stability and response performance before selecting the final gains.
