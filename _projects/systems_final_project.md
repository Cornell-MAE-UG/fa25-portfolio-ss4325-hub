---
layout: project
title: Systems Final Project Dissection
description: 
technologies: MATLAB, State-Space Modeling, Linearization, Transfer Functions, Stability Analysis, Frequency Response Analysis, and Feedback Control 
image: assets/images/sphero-dissection.png
---

## Project Overview

For our MAE 3260 (System Dynamics) final project, we dissected and developed a dynamic model of a Sphero SPRK+ spherical robot. Our goal was to understand its internal driving mechanism, characterize its open-loop response, and develop a feedback controller to improve its performance.

## Full Project Report

<iframe
  src="{{ site.baseurl }}assets/images/MAE3260_Final_Report.docx_(1).pdf"
  width="100%"
  height="800px"
  style="border: 1px solid #ddd;">
</iframe>

---

## <a id="Dissection"></a>Mechanical Dissection

The Sphero consists of a spherical outer shell and an internal two-wheeled carriage. Two DC motors drive the wheels against the inner surface of the shell, causing the robot to roll. The offset center of mass of the carriage produces a gravitational restoring torque, resulting in pendulum-like dynamics.

![Sphero Dissection]({{ site.baseurl }}/assets/images/sphero-dissection.png)

---

## <a id="Modeling"></a>System Modeling

My primary responsibility was implementing the linearized governing equations in MATLAB and analyzing the open-loop dynamic response of the Sphero.

Using measurements obtained from the dissection and estimated motor properties, I developed a state-space model relating motor input voltage to the robot's position, velocity, and internal carriage angle.

| Parameter | Value |
|---|---:|
| Shell mass | 42 g |
| Carriage mass | 139 g |
| Shell radius | 36.5 mm |
| Gear reduction | 5.429 |
| Carriage COM offset | 0.01 m |
| Carriage inertia | 6.52 × 10⁻⁵ kg·m² |
| Motor resistance | 5.825 Ω |
| Motor torque constant | 0.00737 Nm/A |
| Back-EMF constant | 0.00737 Vs/rad |
| Motor inductance | 0.1 mH |

Since the Sphero was nonfunctional, the electrical parameters were estimated using the datasheet of a comparable brushed DC motor. Mechanical damping was neglected in the initial model, with damping introduced through motor back-EMF.

---

## <a id="StepResponse"></a>Open-Loop Step Response

I applied a 0.1 V step input to both motors to investigate the transient and steady-state behavior while maintaining the small-angle approximation.

![Open Loop Step Response]({{ site.baseurl }}/assets/images/sphero-step-response.png)

The internal carriage initially oscillates between approximately ±4 degrees before returning to its equilibrium position. The robot eventually reaches a constant velocity, while its position continues to increase.

| Performance Metric | Result |
|---|---:|
| Input voltage | 0.1 V |
| Steady-state velocity | 0.0279 m/s |
| Velocity overshoot | 59% |
| Settling time | 3.94 s |
| Dominant time constant | 1.08 s |

---

## <a id="Stability"></a>Stability and Pole Analysis

I calculated the eigenvalues of the state-space matrix and plotted the system poles using the MATLAB Control System Toolbox.

![Pole Zero Map]({{ site.baseurl }}/assets/images/sphero-poles.png)

| Pole | Time Constant (s) |
|---|---:|
| 0 | ∞ |
| -0.929 ± 7.37j | 1.08 |
| -75.7 | 0.0132 |
| -5.82 × 10⁴ | 1.72 × 10⁻⁵ |

The dominant complex conjugate poles correspond to a natural frequency of 7.43 rad/s and a damping ratio of 0.125, confirming that the carriage behaves like a lightly damped pendulum.

All nonzero poles have negative real components, indicating that the velocity and carriage oscillations decay over time. The pole at the origin corresponds to the integration of velocity into position.

---

## <a id="FrequencyResponse"></a>Frequency Response

I generated Bode plots to investigate the relationship between motor input frequency, translational position, and carriage angle.

![Frequency Response]({{ site.baseurl }}/assets/images/sphero-bode.png)

The position response exhibits larger displacements at lower frequencies, with a sharp drop in magnitude near 22 rad/s. The carriage response peaks near 7.4 rad/s, consistent with the natural frequency obtained from the pole analysis.

---

## <a id="FeedbackControl"></a>Feedback Control

Using the open-loop results, our team developed a PID velocity controller through pole matching to improve speed tracking and reduce carriage oscillations.

![Open vs Closed Loop Response]({{ site.baseurl }}/assets/images/sphero-closed-loop.png)

| Performance Metric | Open Loop | Closed Loop |
|---|---:|---:|
| Velocity settling time | 3.94 s | 1.4 s |
| Maximum carriage inclination | Approximately 4° | Approximately 2° |

The simulated controller reduced the settling time by approximately 64% and significantly reduced carriage oscillations.

---

## <a id="Reflection"></a>Reflection

Through this project, I gained experience translating governing equations into a computational model and using step responses, pole analysis, and frequency responses to characterize a physical system. It was particularly interesting to see how the mechanical design of the internal carriage directly influenced the dynamic response and control requirements.

Since the robot was nonfunctional, the model could not be experimentally validated. Further work would involve measuring the actual motor parameters and comparing the simulated response with experimental results.

---

## References

- [Mabuchi Motor – FF-130SH-14230 Motor Specifications](https://product.mabuchi-motor.com/detail.html?id=25)
- [MATLAB Control System Toolbox Documentation](https://www.mathworks.com/help/control/)