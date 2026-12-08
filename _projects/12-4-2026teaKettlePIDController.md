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

<figure class="kettle-figure">
  <img src="{{ '/assets/images/kettle/block-diagrams.png' | relative_url }}" alt="Original open-loop and PID-controlled kettle block diagrams, including the heater, heat-loss disturbance, thermal plant, temperature sensor, and feedback path">
  <figcaption>Open-loop and PID-controlled closed-loop block diagrams from the group report.</figcaption>
</figure>

## Open-loop model

The report's governing heat balance is

<div class="kettle-equation">\[
m c_p \frac{dT}{dt} = \frac{dQ_{\mathrm{in}}}{dt} - \frac{dQ_{\mathrm{out}}}{dt}
\]</div>

For the conventional kettle, the input heat rate is set by the heater power. Heat loss to the surroundings is modeled with Newton's law of cooling:

<div class="kettle-equation">\[
\dot Q_{\mathrm{out}} = h A_s \bigl(T(t)-T_\infty\bigr)
\]</div>

Here, &#92;(m&#92;) is the water mass, &#92;(c_p&#92;) is its specific heat, &#92;(h&#92;) is the heat-transfer coefficient, &#92;(A_s&#92;) is the heated surface area, and &#92;(T_\infty&#92;) is ambient temperature.

The open-loop state is the water temperature, &#92;(x_1=T(t)&#92;). The lumped thermal model used by the interactive simulation is

<div class="kettle-equation">\[
C_{\mathrm{th}}\frac{dT}{dt}=P_{\mathrm{in}}-UA\bigl(T-T_a\bigr)
\]</div>

where &#92;(C_{\mathrm{th}}&#92;) is the combined heat capacity of the water and kettle and &#92;(UA&#92;) is the overall heat-loss coefficient.

<figure class="kettle-figure">
  <img src="{{ '/assets/images/kettle/conventional-response.png' | relative_url }}" alt="Conventional kettle temperature response from the report, rising to the boiling shutoff temperature before cooling">
  <figcaption>Conventional kettle temperature response from the report.</figcaption>
</figure>

<figure class="kettle-figure">
  <img src="{{ '/assets/images/kettle/water-volume-response.png' | relative_url }}" alt="Heating response comparison for 0.5, 1.0, and 1.7 liters of water">
  <figcaption>Effect of water volume on the heating response.</figcaption>
</figure>

The baseline kettle runs at full power until the boiling threshold, then switches off.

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

The controller uses the temperature error &#92;(e(t)=T_{\mathrm{desired}}-T(t)&#92;) to adjust the heat input. Its proportional, integral, and derivative terms respond to present error, accumulated error, and the rate of temperature change:

<div class="kettle-equation">\[
u(t)=-K_pT(t)+K_i\int_0^t e(\tau)\,d\tau-K_d\frac{dT}{dt}
\]</div>

In the report's closed-loop state-space model, &#92;(x_1=e(t)&#92;), &#92;(x_2=\int_0^t e(\tau)\,d\tau&#92;), and the output is &#92;(y=T_{\mathrm{desired}}-x_1&#92;). In practice, heater power is limited to the kettle's available range.

The final gains reported by the team are:

| PID term | Gain |
| --- | ---: |
| Kp | 148.514 |
| Ki | 2.5875 |
| Kd | 20 |

The selected response was characterized by a natural frequency of 0.02425 rad/s and damping ratio of 0.71.

<figure class="kettle-figure">
  <img src="{{ '/assets/images/kettle/gain-effects.png' | relative_url }}" alt="Report plots showing the effects of proportional, integral, derivative, and heater-power gains on kettle temperature">
  <figcaption>Temperature response as the proportional, integral, derivative, and heater-power gains change.</figcaption>
</figure>

<figure class="kettle-figure">
  <img src="{{ '/assets/images/kettle/damping-frequency-effects.png' | relative_url }}" alt="Report plots showing the effects of damping ratio and natural frequency on kettle temperature">
  <figcaption>Response changes with damping ratio and natural frequency.</figcaption>
</figure>

## Transfer functions

The report derives the open-loop plant and the PID-controlled closed-loop transfer function. The baseline kettle plant is

<div class="kettle-equation">\[
G(s)=\frac{T(s)}{P_{\mathrm{in}}(s)}=\frac{1500}{4380s+3}
\]</div>

The closed-loop transfer function in the report is

<div class="kettle-equation">\[
G_{\mathrm{CL}}(s)=
\frac{K K_d s^2+K K_p s+K K_i}
{(C_{\mathrm{th}}+K K_d)s^2+(hA+K K_p)s+K K_i}
\]</div>

The handwritten derivation from the report is included below for reference.

<figure class="kettle-figure kettle-figure-narrow">
  <img src="{{ '/assets/images/kettle/transfer-functions.png' | relative_url }}" alt="Handwritten open-loop and PID closed-loop transfer-function derivations from the report">
  <figcaption>Original transfer-function derivation.</figcaption>
</figure>

With feedback, the controller acts on the difference between the setpoint and sensor measurement. Heater saturation and the kettle shutoff are nonlinear limits not represented by the basic transfer-function form.

## Open-loop response

The report's open-loop frequency response is shown below. These are modeled results, not experimental measurements.

<figure class="kettle-figure">
  <img src="{{ '/assets/images/kettle/bode-response.png' | relative_url }}" alt="Open-loop Bode plot showing kettle thermal plant magnitude and phase versus frequency">
  <figcaption>Open-loop Bode plot of the thermal plant.</figcaption>
</figure>

<div class="kettle-embed kettle-embed-bode">
  <iframe title="Interactive open-loop kettle frequency response" src="{{ '/assets/kettle-simulator.html?view=bode' | relative_url }}" loading="lazy"></iframe>
</div>

## PID analysis

Changing the controller gains affects both how quickly the kettle approaches its target and how much the response overshoots. A faster response is not always preferable: excessive overshoot or heater cycling can undermine temperature regulation. The interactive model makes the gain and thermal assumptions adjustable so their effects can be explored directly.

For the second-order approximation, the report relates natural frequency and damping ratio to the model coefficients:

<div class="kettle-equation">\[
\omega_n=\sqrt{\frac{K K_i}{C_{\mathrm{th}}+K K_d}},
\qquad
\zeta=\frac{hA+K K_p}{2\sqrt{K K_i(C_{\mathrm{th}}+K K_d)}}
\]</div>

The report estimates the 2% settling time as &#92;(t_s\approx 4/(\zeta\omega_n)&#92;), with percent overshoot &#92;(e^{-\pi\zeta/\sqrt{1-\zeta^2}}\times100\%&#92;).

## Interactive tuning

The simulator starts with the report's final PID gains. Adjust the sliders to compare the conventional kettle with feedback control. Heater power, water mass, heat loss, target temperature, ambient temperature, and derivative filtering are also adjustable.

<figure class="kettle-figure kettle-figure-narrow">
  <img src="{{ '/assets/images/kettle/tuned-response.png' | relative_url }}" alt="Report comparison of open-loop kettle temperature and the tuned PID response">
  <figcaption>Original comparison of the open-loop kettle and tuned PID response.</figcaption>
</figure>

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
.kettle-figure { margin: 1.25rem 0 1.75rem; }
.kettle-figure img { display: block; width: 100%; height: auto; margin: 0 auto; }
.kettle-figure figcaption { margin-top: .45rem; text-align: center; color: #59656a; font-size: .9rem; }
.kettle-figure-narrow img { max-width: 700px; }
.kettle-equation { margin: 1rem 0; overflow-x: auto; text-align: center; }
.kettle-embed { margin: 1rem 0 1.5rem; }
.kettle-embed iframe { display: block; width: 100%; border: 1px solid #d5dfd1; border-radius: 10px; background: #fff; }
.kettle-embed-bode iframe { height: 610px; }
.kettle-embed-tuning iframe { height: 1110px; }
@media (max-width: 600px) {
  .kettle-embed-bode iframe { height: 700px; }
  .kettle-embed-tuning iframe { height: 1700px; }
}
</style>

<script>
window.MathJax = {
  tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] },
  options: { renderActions: { addMenu: [] } }
};
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>
