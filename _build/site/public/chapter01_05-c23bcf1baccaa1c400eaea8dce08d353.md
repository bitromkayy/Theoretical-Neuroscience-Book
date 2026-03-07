# 1.5: Single Synapse Models
## 1.5.1: Basic concepts and computational formulas in single synapse models
* Neuronal communication requires a combination of ***electrical signals*** and ***chemical substances***

* In CNN, a given neuron only synthesizes ***either glutamate or GABA***
* Therefore, its action on all its connected postsynaptic neurons is uniformly ***depolarizing*** or ***hyperpolarizing***

* ***"Dale's Law"***
```{prf:definition} Dale's Law
:label: def-sra

a neuron is either "excitatory" or "inhibitory". ***not both***
```
* **The focus of synapse model:** the impact of a presynaptic spike onto a postsynaptic neuronal membrane

* **Transmission latency $\Delta_L$** -> the time taken by all the intermediate step of synapse transmission

---

**Two major respects differentiate various models of single synapses:**

**1. A distinction must be made between *current-based* and *conductance-based* synapse models**

* describe a synaptic current similarly to any other ionic current:
$$
\boxed{ I_{syn} = g_{syn} s (V - V_{syn}) } \quad 
$$
where:
* $g_{syn}$: the maximum conductance
* $s$: a synaptic gating variable that is not activated unless a presynaptic spike

* $V_{syn}$: the reversal potential determines whether a current is depolarizing or hyperpolarizing

* $V_E = 0\text{ mV}$ for synaptic excitatory mediated by AMPA and NMDA receptors of the transmitter glutamate
* $V_I = -70\text{ mV}$ and $-80\text{ mV}$ for synaptic inhibition mediated by the GABA$_A$ and GABA$_B$ receptors of the transmitter GABA


## 1.5.2: Kick synapses
## 1.5.3: Filter and kinetic models of synaptic transmission
## 1.5.4: NMDA receptor-mediated synaptic excitation