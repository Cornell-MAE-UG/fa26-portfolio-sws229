---
layout: project
title: Tea Kettle Temperature Control
description: Modeling and interactive PID control of an electric tea kettle.
technologies:
  - MATLAB
  - System Dynamics
  - PID Control
  - Numerical Modeling
  - JavaScript
image: /assets/images/tea-kettle-pid-controller.png
imagealt: Stainless steel electric kettle on its heating base
wide: true
---

<div class="kettle-report" markdown="1">

## MAE 3260 Final Group Project

### Exploring the Dynamics of a Conventional Kettle and a PID-Controlled Kettle

**Ari Lev Ben-Zvi, Katherine Evelyn Collard, Samuel William Smiley, and Annika Rose Terezakis**<br>
December 7, 2026

This project compares the temperature response of a conventional electric kettle with a kettle regulated by a proportional-integral-derivative (PID) controller. The goal is to examine how feedback control can improve temperature tracking and what tradeoffs it introduces.

**Explore the project:** [Block diagram](#block-diagram) · [Open-loop model](#open-loop-model) · [Closed-loop model](#closed-loop-model) · [Transfer functions](#transfer-functions) · [Open-loop response](#open-loop-response) · [PID analysis](#pid-analysis) · [Interactive tuning](#interactive-tuning) · [Summary](#summary)

### Team contributions

| Team member | Main contribution |
| --- | --- |
| Kate Collard | MATLAB PID controller and controller mathematics |
| Annika Terezakis | Conventional kettle model calculations |
| Ari Ben-Zvi | System block diagrams and transfer-function derivations |
| Sam Smiley | Feedback control law and state-space model |

## Block diagram

The conventional kettle applies heater power without measuring the water temperature. The feedback design compares the desired temperature with the measured temperature, then uses the resulting error to adjust heater power.

<div class="kettle-diagrams" role="group" aria-label="Kettle control system diagrams">
  <div class="kettle-diagram">
    <strong>Conventional kettle</strong>
    <div class="kettle-flow"><span>Heater power</span><b aria-hidden="true">→</b><span>Kettle + water</span><b aria-hidden="true">→</b><span>Water temperature</span></div>
    <p>Heat loss to the room acts as a disturbance. The heater shuts off at the boiling threshold.</p>
  </div>
  <div class="kettle-diagram">
    <strong>PID-controlled kettle</strong>
    <div class="kettle-flow"><span>Temperature target</span><b aria-hidden="true">→</b><span>PID controller</span><b aria-hidden="true">→</b><span>Heater + water</span></div>
    <p>A temperature sensor feeds the measured water temperature back to the controller.</p>
  </div>
</div>

## Open-loop model

For the conventional kettle, the thermal balance is modeled as

`C dT/dt = P_in - UA(T - T_a)`

where `T` is the water temperature, `T_a` is room temperature, `C` is the combined heat capacity of the water and kettle, `P_in` is heater power, and `UA` represents heat transfer to the surroundings. The baseline kettle runs at full power until the boiling threshold, then switches off.

The model's reported open-loop performance is:

| Performance measure | Result |
| --- | ---: |
| Time to target | 186.64 s |
| Time to boil | 254.56 s |
| Rise time | 149.24 s |
| Overshoot | 20.00 °C |
| Percent overshoot | 33.33% |
| Energy consumed | 381.83 kJ |

## Closed-loop model

The controller uses the temperature error `e(t) = Tset - T(t)` to adjust the heat input. Its proportional, integral, and derivative terms respond to present error, accumulated error, and the measured rate of temperature change. In practice, the heater power is limited to the kettle's available range.

The final gains reported by the team are:

| PID term | Gain |
| --- | ---: |
| Kp | 148.514 |
| Ki | 2.5875 |
| Kd | 20 |

The selected response was characterized by a natural frequency of 0.02425 rad/s and damping ratio of 0.71.

## Transfer functions

For the thermal balance above, the open-loop plant from heater power to water temperature is

`G(s) = T(s)/P_in(s) = 1/(Cs + UA)`

With feedback, the controller acts on the difference between the setpoint and sensor measurement. This changes the system from a fixed heater input to a temperature-dependent command; heater saturation and the kettle shutoff are nonlinear limits not represented by the basic transfer-function form.

## Open-loop response

The open-loop analysis uses a first-order thermal model based on a conventional electric kettle. The plots below show the model's frequency response and a simulated temperature response; they are numerical results, not experimental measurements.

<div class="kettle-embed kettle-embed-bode">
  <iframe title="Open-loop kettle frequency response" src="{{ '/assets/kettle-simulator.html?view=bode' | relative_url }}" loading="lazy"></iframe>
</div>

## PID analysis

Changing the controller gains affects both how quickly the kettle approaches its target and how much the response overshoots. A faster response is not always preferable: excessive overshoot or heater cycling can undermine temperature regulation. The interactive model makes the gain and thermal assumptions adjustable so their effects can be explored directly.

## Interactive tuning

The simulator starts with the report's final PID gains. Adjust the sliders to compare the conventional kettle with feedback control. Heater power, water mass, heat loss, target temperature, ambient temperature, and derivative filtering are also adjustable.

<div class="kettle-embed kettle-embed-tuning">
  <iframe title="Interactive tea kettle PID tuning simulator" src="{{ '/assets/kettle-simulator.html?view=tuning' | relative_url }}" loading="lazy"></iframe>
</div>

<p><a href="{{ '/assets/kettle-simulator.html?view=tuning' | relative_url }}" target="_blank" rel="noopener noreferrer"><strong>Open the full-screen interactive tuning model</strong></a></p>

## Summary

The project applies energy balances, block diagrams, transfer functions, state-space modeling, frequency-response analysis, and feedback control to a familiar heating system. The open-loop kettle provides a baseline; the PID model demonstrates how feedback can regulate temperature, while also introducing tuning and saturation tradeoffs.

<p><a class="back-arrow" href="{{ '/projects/' | relative_url }}">← Back to Projects</a></p>

</div>

<style>
.kettle-report { line-height: 1.65; }
.kettle-report h2 { margin-top: 2rem; }
.kettle-report h3 { margin-top: 1.5rem; }
.kettle-diagrams { display: grid; grid-template-columns: repeat(auto-fit, minmax(270px, 1fr)); gap: 1rem; margin: 1rem 0 1.5rem; }
.kettle-diagram { border: 1px solid #d5dfd1; border-radius: 10px; padding: 1rem; background: rgba(255,255,255,.55); }
.kettle-flow { display: flex; align-items: center; justify-content: center; flex-wrap: wrap; gap: .45rem; margin: .9rem 0; }
.kettle-flow span { border: 1px solid #8da7a4; border-radius: 7px; padding: .4rem .55rem; background: #fff; text-align: center; }
.kettle-flow b { color: #598392; }
.kettle-diagram p { margin-bottom: 0; font-size: .94rem; }
.kettle-embed { margin: 1rem 0 1.5rem; }
.kettle-embed iframe { display: block; width: 100%; border: 1px solid #d5dfd1; border-radius: 10px; background: #fff; }
.kettle-embed-bode iframe { height: 610px; }
.kettle-embed-tuning iframe { height: 1110px; }
@media (max-width: 600px) {
  .kettle-flow { flex-direction: column; }
  .kettle-flow b { transform: rotate(90deg); }
  .kettle-embed-bode iframe { height: 700px; }
  .kettle-embed-tuning iframe { height: 1700px; }
}
</style>
