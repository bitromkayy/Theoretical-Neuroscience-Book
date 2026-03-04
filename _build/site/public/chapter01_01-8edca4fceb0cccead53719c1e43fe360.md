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
### 1.1.2.1: Neuronal Membrane as an RC circuit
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
$$ (unit: $nA$)

$V_{rev}$ depends on the selective permeability of an ion channel and the intracellular and extracellular concentrations of ions that pass through the channel.

* When a channel is permeable for **a single type of ions** -> **Nernst Equation:**
$$
\boxed{V_{rev} = \frac{RT}{Fz}\ln(\frac{[C_{out}]}{[C_{in}]})}
$$
where, $R$: the universal gas constant

$F$: Faraday constant

$T$: Temperature

$z$: the charge of an ion

$[C_{out}]$ and $[C_{in}]$: extracellular and intracellular ionic concentrations

* $K^{+}$: **inside > outside** -> $V_{K} < 0 \, (\approx-80mV)$ 
* $Ca^{2+}$, $Na^{+}$: **inside < outside** -> $V_{Ca} > 0 \, (\approx+120mV)$, $V_{Na} > 0 \, (\approx+50mV)$ 

* The combined effects of various ion types yield a net reversal potential given by:
**Goldman-Hodgkin-Kats Equation:**
$$
\boxed{V_m = \frac{RT}{F}\ln(\frac{\sum(P_{ion})(C_{ion,out})}{\sum(P_{ion})(C_{ion,in})}) \approx 61\ln(\frac{P_{K^{+}}C_{K^{+},out}+P_{Na^{+}}C_{Na^{+},out}}{P_{K^{+}}C_{K^{+},in}+P_{Na^{+}}C_{Na^{+},in}})}
$$
where, $P$: permeability

* For a neuron is *'at rest'* -> voltage: **inside < outside** -> $V\approx-70mV$, it can be modelled by a "leak" current:
$$
\boxed {I_L = G_L(V-V_L)}
$$
where, $G_L$ is a constant

$V_L = -70mV$ 

### 1.1.2.2: A minimal model for a passive neuronal membrane
This model can be described by an RC circuit with:
* $R = \frac{1}{G_L}$
* $C$ associated with the membrane's lipid bilayer
* $I_{app}$: an external current injected into the membrane, then **Kirchhoff's circuit equation**:
$$
\boxed{C_m\frac{dV}{dt}= -G_L(V-V_L)+I_{app}}
$$

rewrite the above equation:

$$
\boxed{\frac{dV}{dt}=\frac{V_{ss} - V}{\tau{_m}}}
$$
with:
$$
\boxed{V_{ss} = V_L + \frac{I_{app}}{G_L}}
$$

$$
\boxed{\tau{_m} = \frac{C_m}{G_L} = RC_m}
$$
where, $V_{ss}$: steady-state voltage

$\tau{_m}$: membrane time constant (unit: $ms$)

For an initial condition $V(t=0)=V_0$, the general solution for Equ(9) is:
$$
\boxed {V(t) = V_{ss} + (V_0 - V_{ss})\exp(\frac{-t}{\tau{_m}})}
$$

Neurons have **many active channels** -> **conductances are not fixed**:
**a general version of Kirchhoff's circuit equation:**
$$
\boxed{C_m\frac{dV}{dt}=-\sum{_j}I_{ion,j}+I_{app}}
$$

$$
\boxed {I_{ion,j} = g_j(V-V_{rev,j})}
$$

## 1.1.3: Leaky Integrate-and-Fire (LIF) Model
* assume the generation of a spike as a "point event" in time whenever $V$ exceeds a preset voltage threshold $V_{th}$
* if $V$ reaches $V_{th}$ at time t -> **a spike is discharged with the spike time t**
* $V$ is **instantanously reset to $V_{th}$ and stays there for a refractory period of time $\tau{_{ref}}$
* $V_{th}$, $V_{rest}$, and $\tau{_{ref}}$ can be determined by physiological measurements for a particular type of neurons
* the **behaviour of LIF** depends on **the intensity of $I_{app}$**: 

Small $I_{app}$ -> $V_{ss}$ below $V_{th}$

Large $I_{app}$ (exceed a threshold $I_c$) -> $V_{ss}$ exceeds $V_{th}$ -> when $V$ crosses $V_{th}$, $V$ will be reset to $V_{rest}$ -> $V$ rises and reaches $V_{th}$ again -> **repetitive firing of spikes**

$$
\boxed{I_C = G_L(V_{th} - V_L)}, where \, \, V_{ss} = V_{th}
$$

* with a fixed $I_{app}$, the firing rate is **regular** in time, characterized by a constant period $T$ or **Inter-Spike Internal (ISI)** and **firing rate** $r = \frac{1}{T}$

* according to Equ(13), $V$ will reach $V_{th}$ at $t = T - \tau{_{ref}}$. By solving the equation:
$$
\boxed{
r = 
\begin{cases} 
\frac{1}{\tau{_{ref}}+\frac{C_m}{G_L}\ln[1+\frac{G_L\Delta{V}}{I_{app}-I_C}]}, & \text{if } I_{app} > I_{C} \\
0, & \text{otherwise}
\end{cases}
}
$$ 

where $\Delta{V} = V_{th} - V_{reset}$

**Specially, when $V_L=V_{reset}$:**
$$
r = \frac{1}{\tau{_{ref}}+\tau{_m}\ln[1+\frac{I_C}{I_{app}-I_C}]}
$$

---

**Derivation:**

$$
\begin{aligned}
V(t) &= V_{ss} + (V_{reset} - V_{ss})\exp(-t/\tau_m) \\
\\
\text{When } V &= V_{reset}, \quad t = 0 \\
\text{When } V &= V_{th}, \quad t = T - \tau_{ref} \\
\\
V_{th} &= V_{ss} + (V_{reset} - V_{ss})\exp\left(-\frac{T - \tau_{ref}}{\tau_m}\right) \\
\ln \frac{V_{th} - V_{ss}}{V_{reset} - V_{ss}} &= -\frac{T - \tau_{ref}}{\tau_m} \\
\\
T &= -\tau_m \ln \frac{V_{th} - V_{ss}}{V_{reset} - V_{ss}} + \tau_{ref} \\
&= -\tau_m \ln \frac{V_{th} - V_L - \frac{I_{app}}{G_L}}{V_{reset} - V_L - \frac{I_{app}}{G_L}} + \tau_{ref} \\
&= -\frac{C_m}{G_L} \ln \frac{G_L(V_{th} - V_L) - I_{app}}{G_L(V_{reset} - V_L) - I_{app}} + \tau_{ref} \\
&= \frac{C_m}{G_L} \ln \frac{G_L(V_{reset} - V_L) - I_{app}}{G_L(V_{th} - V_L) - I_{app}} + \tau_{ref} \\
&= \frac{C_m}{G_L} \ln \frac{[G_L(V_{th} - V_L) - I_{app}] - G_L(V_{th} - V_{reset})}{[G_L(V_{th} - V_L) - I_{app}]} + \tau_{ref} \\
&= \frac{C_m}{G_L} \ln \left( 1 + \frac{G_L(V_{th} - V_{reset})}{I_{app} - I_C} \right) + \tau_{ref} \\
\\
r &= \frac{1}{T} = \frac{1}{\tau_{ref} + \frac{C_m}{G_L}\ln\left[1+\frac{G_L\Delta V}{I_{app}-I_C}\right]}
\end{aligned}
$$
---
* Neuronal input-output transfer function -> the frequency-current relationship (f-I curve) -> fundamental concept describing a neuron's mapping from **an input current** into **an output firing rate**


---
* **When the input current is well above the $I_c$ ($I_{app} \gg I_c$):**
  * The firing rate $r$ is approximately linear with $I_{app}$.
  * The slope of this linear region is given by $\frac{1}{C_m \Delta V}$.
* **When the input current is extremely large ($I_{app} \to \infty$):**
  * The firing rate approaches a saturation point, forming a plateau.
  * The maximum firing rate is entirely determined by the absolute refractory period, i.e., $r \to \frac{1}{\tau_{ref}}$.

---

**Derivation:**

* According to the Taylor series expansion, the natural logarithm can be expressed as $\ln(1+x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \dots$
* For $x \ll 1$, we can take the first-order approximation: $\ln(1+x) \approx x$.
* When $I_{app} \gg I_c$, we can assume $I_{app} - I_c \approx I_{app}$. Therefore, the term $\frac{G_L \Delta V}{I_{app} - I_c}$ becomes a very small value.
* Substituting this approximation into the firing rate equation:

$$
\begin{aligned}
\ln \left( 1 + \frac{G_L \Delta V}{I_{app} - I_c} \right) &\approx \frac{G_L \Delta V}{I_{app}} \\
\\
r &= \frac{1}{\tau_{ref} + \frac{C_m}{G_L} \ln \left[ 1 + \frac{G_L \Delta V}{I_{app} - I_c} \right]} \\
&\approx \frac{1}{\tau_{ref} + \frac{C_m}{G_L} \left( \frac{G_L \Delta V}{I_{app}} \right)} \\
&= \frac{1}{\tau_{ref} + \frac{C_m \Delta V}{I_{app}}}
\end{aligned}
$$

* In this regime, if we ignore the relatively small refractory period $\tau_{ref}$, the firing rate becomes approximately proportional to $I_{app}$:

$$
\begin{aligned}
r \approx \frac{I_{app}}{C_m \Delta V}
\end{aligned}
$$

---

## 1.1.4 Spiking Variability & Stochastic Spike Firing Model
* **For a periodic spike train -> ISI is a constant**
* **For a stochostic point process -> ISI is a random variable**
* The **stochasticity** of a spike train can qualified in two ways:

1. The **Coefficient of Variation (CV)** of ISIs

$$
\boxed{\begin{aligned}
CV &= \frac{\text{Std}(ISI)}{\text{Mean}(ISI)} \\
&= \frac{\langle (ISI - \langle ISI \rangle)^2 \rangle^{1/2}}{\langle ISI \rangle}
\end{aligned}}
$$
where $\langle x \rangle = \int p(x)dx \Rightarrow$ average of $x$

2. **Fano Factor** of Spike Count $N(T)$

     * measure the variability of the spike count $N(T)$, which is defined as the number of spikes occurring within a specific time window $T$.

$$
\boxed{\begin{aligned}
F(T) &= \frac{\text{Variance}(N(T))}{\text{Mean}(N(T))}
\end{aligned}}
$$

* For a regular periodic spike train -> $CV = 0$ and $F(T) = 0$
* For a **Poisson** spike train -> $CV = 1$ and $F(T) = 1$

***My Insight:** Draw **variance-mean plot** to find the characteristic of spike train*

---

* To capture stochastic spike firing in an Integrate-and-Fire model -> **Introduce a noise $\eta(t)$ into $I_{app}$ :**

$$
\boxed{ C_m \frac{dV}{dt} = -G_L(V - V_L) + \mu + \sigma \eta(t) } \quad 
$$

$\mu$ is the mean of $I_{app}$ , $\sigma$ is the noise level

* if with a leak and white noise $\Rightarrow$ Ornstein-Uhlenbeck process $\star$

---

* The simplest kind of noise $\rightarrow$ no temporal correlation and a Gaussian probability density of $\eta$ of zero mean and unit variance:
$$
\boxed{ p(\eta) = \frac{1}{\sqrt{2\pi}} e^{\left(-\frac{\eta^2}{2}\right)} } \quad 
$$
"White Noise" $\rightarrow$ because its power spectrum is constant and therefore completely devoid of dependence on frequencies

---

* The absence of temporal correlation in math is described by:
$$
\boxed{ \langle \eta(t)\eta(t') \rangle = \delta(t-t') } \quad 
$$

where the delta function $\delta(t)$ is infinity when $t=0$ and zero otherwise

---

* When $\mu$ is below $I_C \Rightarrow$ the deterministic steady-state $V_{ss}$ is below $V_{th} \Rightarrow$ but $V$ is **driven by noise** and **may still reach $V_{th}$ through fluctuations**

* ISIs are statistically independent of each other, since each time a spike is fired, $V$ is reset to $V_{reset}$ and memory about the past is lost

---

**Stochastic Spike Firing Model:**

Starting at $V_{reset} \Rightarrow$ the time it takes for **$V$ to reach $V_{th}$ for the first time** is mathematically called "first passage time"

$\Downarrow$

an ISI is the first passage time $+ \tau_{ref}$

$\downarrow$

$$
\boxed{ \text{ISI: } T = t_{\text{first\_passage}} + \tau_{ref} } \quad \text{Equ 2.17}
$$

The statistics of ISIs can be analysed by the theory of first passage times of an Ornstein-Uhlenbeck process
$\downarrow$
In particular, the average $\langle ISI \rangle \propto \frac{1}{r}$ , the input-output function is:

$$
\boxed{ \frac{1}{r} = \tau_{ref} + \tau_m \sqrt{\pi} \int_{\frac{C_m(V_{reset}-V_{ss})}{\sqrt{\tau_m}\sigma}}^{\frac{C_m(V_{th}-V_{ss})}{\sqrt{\tau_m}\sigma}} e^{x^2} (1+\text{erf}(x)) dx } \quad \text{Equ 2.18}
$$

where $\text{erf}(x) = \frac{2}{\sqrt{\pi}} \int_0^x \exp(-x'^2) dx' \Rightarrow$ error function

CV is given by:
$$
\boxed{ CV^2 = 2\pi r^2 \int_{\frac{C_m(V_{reset}-V_{ss})}{\sqrt{\tau_m}\sigma}}^{\frac{C_m(V_{th}-V_{ss})}{\sqrt{\tau_m}\sigma}} e^{x^2} \left[ \int_{-\infty}^x e^{y^2} (1+\text{erf}(y)) dy \right] dx } \quad \text{Equ 2.19}
$$