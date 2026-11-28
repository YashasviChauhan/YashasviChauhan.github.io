---
title: "Research Projects"
permalink: /research/
layout: single
author_profile: true
classes: wide
---

## High-energy laser beam control: pointing and wavefront correction using a fast steering mirror and a deformable mirror.
Since August 2026, I have been working as a PostDoctral Research Associate-I at the Indian Institute of Science (IISc), Bangalore, on a DRDO-sponsored project focused on high-energy laser (HEL) beam pointing and wavefront correction. This project established the coupled beam-control plant—incorporating Fast Steering Mirror (FSM) tip/tilt dynamics, deformable-mirror influence functions, sensor and actuator bandwidth limits, and atmospheric disturbance inputs. To reject beam jitter and maintain line-of-sight pointing accuracy within tight budgets, I designed an LQG controller (combining an LQR regulator with Kalman state estimation) for the FSM inner loop, alongside an adaptive wavefront-control law for the deformable-mirror loop to compensate for turbulence-induced aberrations over long-range propagation. Both loops are currently validated through MATLAB/Simulink simulations, with experimental testing planned next.

## Stability and Synchronization of Complex Networked Systems in Various Coupling Topologies
My doctoral research develops unified, contraction-based frameworks for the stability and synchronization of complex networked systems across diverse topologies. Using contraction and partial contraction theory, I established exponential convergence guarantees for linear, nonlinear, and chaotic networks—spanning strict-feedback systems with parametric uncertainties, dynamic leader-follower architectures, and time-delayed networks. I extended these results to the cooperative control of multi-robot Lagrangian systems and introduced a pinning impulsive control strategy for cluster synchronization under switching dynamics and coupling delays. Finally, I generalized the framework to discrete-time nonlinear networks, providing rigorous synchronization conditions for modern digital and hybrid control systems.
<div style="display: flex; flex-wrap: wrap; gap: 1.5em; justify-content: center; align-items: flex-start;">

  <figure style="flex: 1 1 320px; max-width: 48%; margin: 0;">
    <img src="{{ '/assets/images/NS.png' | relative_url }}" alt="Network with ring, all-to-all, and star topologies" style="width: 100%;">
    <figcaption style="text-align: center;">Figure 1: Configuration of network with different topologies.</figcaption>
  </figure>

  <figure style="flex: 1 1 320px; max-width: 48%; margin: 0;">
    <img src="{{ '/assets/images/PL.png' | relative_url }}" alt="Delayed interconnected network with leader node 0" style="width: 100%;">
    <figcaption style="text-align: center;">Figure 2: Complex delay dynamical network with power leader.</figcaption>
  </figure>

</div>
<div style="display: flex; flex-wrap: wrap; gap: 1.5em; justify-content: center; align-items: flex-start;">

  <figure style="flex: 1 1 320px; max-width: 48%; margin: 0;">
    <img src="{{ '/assets/images/SWN.png' | relative_url }}" alt="Network with ring, all-to-all, and star topologies" style="width: 100%;">
    <figcaption style="text-align: center;">Figure 1: 30-Node small-world network structure.</figcaption>
  </figure>

  <figure style="flex: 1 1 320px; max-width: 48%; margin: 0;">
    <img src="{{ '/assets/images/sync.png' | relative_url }}" alt="Delayed interconnected network with leader node 0" style="width: 100%;">
    <figcaption style="text-align: center;">Figure 4: State evolution of 30 discrete-time FitzHugh-Nagumo systems.</figcaption>
  </figure>

</div>
<figure class="align-center">
  <img src="{{ '/assets/images/NS.png' | relative_url }}" alt="" style="width: 50%;">
  <figcaption>Figure 1: Configuration of network with different topologies.</figcaption>
</figure>
<figure class="align-center">
  <img src="{{ '/assets/images/PL.png' | relative_url }}" alt="" style="width: 50%;">
  <figcaption>Figure 1: Complex delay dynamical network with power leader.</figcaption>
</figure>
<figure class="align-center">
  <img src="{{ '/assets/images/SWN.png' | relative_url }}" alt="" style="width: 50%;">
  <figcaption>Figure 1: Complex delay dynamical network with power leader.</figcaption>
</figure>
<figure class="align-center">
  <img src="{{ '/assets/images/sync.png' | relative_url }}" alt="" style="width: 50%;">
  <figcaption>Figure 1: Complex delay dynamical network with power leader.</figcaption>
</figure>
## Publications
- Chauhan, Y., & Sharma, B. B. (2025). Cluster synchronisation for a class of switched complex dynamical networks with multiple
time-varying delays using pinning impulsive control strategy. Applied Mathematics and Computation, 513.
-  Chauhan, Y., & Sharma, B. B. (2023). Synchronisation of interconnected network of nonlinear systems with Lipschitz nonlinear
coupling using contraction approach. Journal of Control and Decision, 1–15.
-  Chauhan, Y., & Sharma, B. B. Cluster synchronization in switched complex dynamical networks using delayed pinning impulsive
control. Iranian Journal of Science and Technology, Transactions of Electrical Engineering, 1–22.
- Chauhan, Y., & Sharma, B. B. (2022). Synchronisation results for an interconnected network of nonlinear systems with diffusive
nonlinear coupling using contraction. Journal of Applied Nonlinear Dynamics, 11(2), 1–19.
- Chauhan, Y., & Sharma, B. B. Robust synchronization of multi-agent systems via contraction theory with time delays and uncer-
tainties. Journal of Mathematical Analysis and Applications. (Under Review)
## Peer-Reviewed Conference Proceedings
- Chauhan, Y., & Sharma, B. B. (2025). Global synchronization of delayed discrete-time networks using discrete contraction
approach. TENCON 2025 — IEEE Region 10 Conference, Malaysia.
- Chauhan, Y., & Sharma, B. B. (2023, December). Pinning impulsive synchronisation of complex delayed dynamical network
with power leader. 2023 Ninth Indian Control Conference (ICC), 150–155. IEEE.
- Chauhan, Y., & Sharma, B. B. (2023, October). Contraction based synchronisation of complex delayed dynamical network with
power leader. TENCON 2023 — IEEE Region 10 Conference, 426–431. IEEE.
- Jaiswal, A. K., Chauhan, Y., & Sharma, B. B. (2023, April). Cluster synchronization conditions for coupled network of a class of
nonlinear systems using partial contraction. 2023 International Conference on Power, Instrumentation, Control and Computing
(PICC), 1–6. IEEE.
- Chauhan, Y., Sharma, B. B., & Ranjan, R. K. (2021, December). Synchronization of nonlinear systems in chain network configu-
ration with parametric uncertainty. 2021 IEEE 18th India Council International Conference (INDICON), 1–6. IEEE.
- Ranjan, R. K., Sharma, B. B., & Chauhan, Y. (2021, December). Stabilization of a class of chaotic systems with uncertainty using
output feedback control methodology. 2021 IEEE 6th International Conference on Computing, Communication and Automation
(ICCCA), 533–538. IEEE.
- Chauhan, Y., & Sharma, B. B. (2020, October). Design of coupling function for synchronization of linear & nonlinear systems
in chain formation using contraction based approach. 2020 IEEE 5th International Conference on Computing, Communication
and Automation (ICCCA), 203–209. IEEE.
## Solid State Transformer (SST) Technology for Electric Mobility and DC Micro-grids
From August 2023 to September 2024, I worked as a Research Associate-I at NIT Hamirpur on an ANRF-sponsored project developing Solid State Transformer (SST) technology for electric mobility and DC micro-grids. We developed a functional SST prototype featuring a dedicated DC interface port for electric vehicle charging. To overcome the losses and safety limitations of conventional non-isolated, hard-switched topologies, I designed a bi-directional, isolated, soft-switched converter tailored for automotive and traction applications. By integrating wide-bandgap semiconductor devices with high-frequency magnetics, the design delivered higher efficiency, improved power density, and greater system reliability.




## Reliability analysis of new-technology-based intelligent transmitters for nuclear power plant instrumentation
Nuclear power plant instrumentation demands rigorous safety and reliability validation under extreme operating conditions. As a Senior Research Fellow at the Bhabha Atomic Research Centre (BARC), Mumbai (Mar 2017 – Sep 2019), In this project we evaluated the reliability of intelligent smart pressure transmitters through accelerated life testing under thermal, radiation, and humidity stress. We quantified the Safe Failure Fraction (SFF%) using FMEA and MIL-HDBK-217 Plus methodologies, and developed a Bayesian model that unifies failure-rate models, failure mechanisms, and operating criteria into an overall transmitter failure rate.
## Publications
- Chauhan, Y., Shrestha, N. B., Santhosh, T. V., Shrivastava, V., Ramteke, P. K., & Vinod, G. (2020). Performance of smart pres-
sure transmitters under radiation ageing environment in NPPs. International Journal of System Assurance Engineering and
Management, 11, 282–288.
- Chauhan, Y., Shrestha, N. B., Santhosh, T. V., Shrivastava, V., Ramteke, P. K., Vinod, G., & Chattopadhyay, J. (2018, August). Accelerated life testing and performance evaluation of smart pressure transmitters for use in nuclear power plants. In 2018 7th International Conference on Reliability, Infocom Technologies and Optimization (Trends and Future Directions)(ICRITO) (pp. 156-161). IEEE.
Full list to be added.
