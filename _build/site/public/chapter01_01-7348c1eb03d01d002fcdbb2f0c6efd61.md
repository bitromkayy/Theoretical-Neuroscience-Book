# Part 1.1: Integrate-and-Fire Neuron
## 1.1.1: From neuron anatomy to computational modelling
According to projections and protein expressions, there are three distinct inhibitory neuron cells (+ a fourth major type):
1. **PV**
* (1) target the perisomatic region of pyramidal cells and act to **control spiking output of excitatory neurons**
* (2) Soma-targeting Cells (STCs) express the calcium binding protein parvalbumin (PV)
2. **SST/CB**
* (1) either express somatostatin (SST) or the calcium-binding protein calbindin (CB)
* (2) target pyramidal dendrites
* (3) **control inputs onto excitatory neurons**
3. **VIP**
* (1) express either vasoactive intestinal peptide (VIP) or the calcium-binding protein calretinin (CR)
* (2) target SST/CB inhibitory neurons
4. **The fourth major type of inhibitory neurons**
* (1) not express PV, SST or VIP
* (2) constitute 90% of interneurons in layer 1 with various firing patterns
* (3) in other layers, either express neuropeptide Y and mediate GABA_B receptor-dependent slow inhibition, or express peptide CCK and underline the cannabinoid action in the brain

**Four type of major cells to be modelled: excitatory pyramidal cells and 3 inhibitory subclasses (PV, SST/CB, VIP).**

## 1.1.2: Neuronal Membrane as an RC circuit (Integrate-and-Fire Model) 
* Neuronal Membrame -> a fatty lipid bilayer -> not permeable to charged molecules -> we can see it as a capacitor with a capacitance *C*:
* Charge stored in capacitor:
$$
Q = CV
$$
* Capacitive current:
$$
\frac{dQ}{dt} = C \frac{dV}{dt}
$$
* Opening an ion channel leads to a current:
$$
\boxed{I = g(V-V_{rev})}
$$
(unit: $\mu\text{A}/c{m}^2$)

where, $g$ is a conductance $\frac{1}{R}$ per unit area (unit: $\mu\text{S}/c{m}^2$).

$V_{rev}$ is a reversal potential.

* Given a membrane with area A
$$
G = gA
$$

$$
I = G(V-V_{rev})
$$
(unit: $nA$)
