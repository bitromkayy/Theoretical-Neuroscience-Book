# Part 1.2: Conductance-based Models of Single Neurons
## Part 1.2.1: Hodgkin-Huxley Model (Hodgkin-Huxley Formalism of Action Potential)
* In **Hodgkin-Huxley model**, an action potential is produced by **an interplay of voltage-gated $Na^{+}$ and $K^{+}$ ion currents ($I_{Na}$ and $I_K$)**
    * **$I_{Na}$: Inward | depolarize**
    * **$I_{K}$: Outward | hyperpolarize**
$$
\boxed{
\begin{aligned}
I_{Na} &= g_{Na}(V - V_{Na}) \\
I_K &= g_K(V - V_K)
\end{aligned}
} \quad 
$$
with reversal potentials $V_{Na}$ and $V_K$

Unlike passive leak conductance, ***the conductances $g_{Na}$ and $g_K$ are not constant but "gated" by membrane potential V***

---

* Specifically, **the $K^+$ conductance $g_K$ becomes $\boxed{g_Kn^4}$**, where $n$ is the activation gating variable 

$\hookrightarrow$ ***$K^{+}$ ion channel is controlled by 4 independent and same gates***
> The idea is that $n$ represents the "fraction" of "gates" in an open state, and $1-n$ is the fraction of gates in a closed state
* The gating variable $n$ obeys a dynamical equation according to **a first-order chemical kinetics**:

$$
\boxed{ \frac{dn}{dt} = \alpha_n (1-n) - \beta_n n } \quad 
$$

$$
\begin{cases}
\alpha_n \text{: opening rates} \\
\beta_n \text{: closing rates}
\end{cases}
\Rightarrow \star \text{ dependent on V}
$$

**rewrite equation (2):**
$$
\boxed{ \frac{dn}{dt} = \frac{n_{\infty} - n}{\tau_n} } \quad 
$$

$$
\boxed{
\begin{aligned}
\text{with the steady-state } n_{\infty} &= \frac{\alpha_n}{\alpha_n + \beta_n} \\
\\
\text{and constant } \tau_n &= \frac{1}{\alpha_n + \beta_n}
\end{aligned}
}
$$

---
**Derivation: (from equation (2) to (4))**
$$
\begin{aligned}
\frac{dn}{dt} &= \frac{n_{\infty} - n}{\tau_n} \\
\\
&= \frac{\frac{\alpha_n}{\alpha_n + \beta_n} - n}{\frac{1}{\alpha_n + \beta_n}} \\
\\
&= \alpha_n - n(\alpha_n + \beta_n) \\
\\
&= \alpha_n(1 - n) - \beta_n n
\end{aligned}
$$

---

$$
g_{Na} \text{ has } 
\begin{cases} 
\text{an activation gating variable } m \\ 
\text{an inactivation gating variable } h 
\end{cases} 
\longrightarrow 
\boxed{ g_{Na} \text{ becomes } g_{Na} m^3 h }
$$
$\hookrightarrow$ ***$Na^{+}$ ion channel controlled by 3 activation gates + 1 inactivation gate***

---

**$\boxed{\text{Supplied Knowledge}}$ chemical kinetic equation**

| Reaction order | Differential Rate Law | Integrated Rate Law | |
| :--- | :--- | :--- | :--- |
| zero | $\frac{-d[A]}{dt} = k$ | $[A] = [A_0] - kt$ | $[A_0] - [A] = kt$ |
| first $\star$ | $\boxed{ \frac{-d[A]}{dt} = k[A] }$ | $[A] = [A_0] e^{-kt}$ | $\ln[A_0] - \ln[A] = kt$ |
| second | $\frac{-d[A]}{dt} = k[A]^2$ | $[A] = \frac{[A_0]}{1 + kt[A_0]}$ | $\frac{1}{[A]} - \frac{1}{[A_0]} = kt$ |

---

### Hodgkin-Huxley Model:
Four differential equations in Hodgkin-Huxley model:

$$
\boxed{
\begin{aligned}
C_m \frac{dV}{dt} &= -g_L(V-V_L) - g_{Na}m^3h(V-V_{Na}) - g_K n^4(V-V_K) + I_{app} &\quad  \\
\\
\frac{dm}{dt} &= \Phi_m (\alpha_m(V)(1-m) - \beta_m(V)m) = \frac{(m_{\infty}(V) - m)}{\tau_m(V)} &\quad  \\
\\
\frac{dh}{dt} &= \Phi_h (\alpha_h(V)(1-h) - \beta_h(V)h) = \frac{(h_{\infty}(V) - h)}{\tau_h(V)} &\quad  \\
\\
\frac{dn}{dt} &= \Phi_n (\alpha_n(V)(1-n) - \beta_n(V)n) = \frac{(n_{\infty}(V) - n)}{\tau_n(V)} &\quad 
\end{aligned}
}
$$

where:
   * $I_{app}$ is the injected current (unit: $\mu\text{A/cm}^2$)
   * $\Phi_x$ are the **temperature factors** (equals to 1 in the original Hodgkin-Huxley model)
   
   $\hookrightarrow$ ***Higher temperature, higher $\Phi_x$***

* Hodgkin-Huxley model is **a highly nonlinear coupled system**

---

**Quantitative Dependence of rates on V:**

$\hookrightarrow$ ***Relationship between $\alpha_m, \beta_m, \alpha_h, \beta_h, \alpha_n, \beta_n$ and $V$***

* **Idea:** ***"voltage-clamp"*** $\rightarrow$ hold $V$ at a constant level in time $\rightarrow$ $\alpha$ and $\beta$ are mere numbers $\rightarrow$ measure $I_{Na}$ and $I_K \rightarrow$ calculate conductance $\frac{I}{V-V_{Na}}$, $\frac{I}{V-V_K}$ with a fixed $V \Rightarrow$ deduce $\alpha$ and $\beta$ values for each $V$

* **Equations:**
$$
\boxed{
\begin{aligned}
\alpha_m(V) &= -0.1(V+40) / (\exp(-0.1(V+40)) - 1) &\quad  \\
\\
\beta_m(V) &= 4\exp(-(V+65)/18) &\quad  \\
\\
\alpha_h(V) &= 0.07\exp(-0.05(V+65)) &\quad  \\
\\
\beta_h(V) &= 1 / (1+\exp(-0.1(V+35))) &\quad  \\
\\
\alpha_n(V) &= -0.01(V+55) / (\exp(-0.1(V+55)) - 1) &\quad  \\
\\
\beta_n(V) &= 0.125\exp(-(V+65)/80) &\quad 
\end{aligned}
}
$$

* **Other important parameter values of classic Hodgkin-Huxley model:**

$$
\boxed{
\begin{aligned}
&C_m = 1 \, \mu\text{F/cm}^2 \\
\\
&\underline{\text{the maximum conductance:}} \quad g_{Na} = 120, \; g_K = 36, \; g_L = 0.3 \quad \text{(unit: mS/cm}^2\text{)} \\
\\
&\underline{\text{the reversal potentials:}} \quad V_{Na} = +50, \; V_K = -77, \; V_L = -54.4 \quad \text{(unit: mV)} \\
\\
&\underline{\text{the passive time constant:}} \quad \tau_m = C_m / g_L \approx 3.3 \text{ ms}
\end{aligned}
}
$$

---




## Part 1.2.2: Type I and Type II Neurons
### ***Type I Neurons:***
* **1.** A continuous frequency-current curve.
* **2.** Starting from zero firing rate.
* **3.** The firing rate can be as high as a few hundred Hz.





---

***Quantitative changes of parameters from original H-H model gives rise to Type I neuron:***

* **1.** Shift the activation and inactivation curves of $I_{Na}$ and $I_K$ to more depolarized membrane potential (a few mV for $m_{\infty}$ and $h_{\infty}$ and $\ge 20\text{ mV}$ for $n_{\infty}$).

  $\downarrow$

  As a result, the voltage-dependent conductances **are no longer significant** at $\sim -60\text{ mV}$.
* **2.** Because the activation of $I_K$ requires a lot more depolarization compared to $I_{Na}$, activated the fast positive feedback (mediated by $I_{Na}$) inevitably produces sufficient depolarization for the generation of an action potential.
* **3.** Therefore, subthreshold oscillation is no longer possible.
* **4.** Spike firing starts at $0\text{ Hz}$.
* **5.** The gating kinetics of $I_{Na}$ and $I_K$ speed up $\Rightarrow$ a broad range of firing rate.

* The ion channel model of type I neuron can be captured by a modified integrate-and-fire model.

* An exponential term into the LIF equation that describes the positive feedback underlying action potential.

* **The Exponential Integrate-and-Fire (EIF) model** obey:

$$
\boxed{ C_m \frac{dV}{dt} = -g_L(V-V_L) + \Delta \cdot \exp \left( \frac{V-V_{th}}{\Delta} \right) + I_{app} } \quad 
$$

where:
$$
\begin{aligned}
\begin{cases}
V_{th} : \text{the voltage firing threshold} \\
\\
\Delta : \text{measures the sharpness of the action potential upstroke}
\end{cases}
\end{aligned}
$$

* when $V$ approaches $V_{th}$, the inward current grows exponentially with $V \longrightarrow$ providing a rapid and powerful positive feedback

* when $V$ reaches $V_{th}$, a spike is triggered, $V$ is reset to $V_{reset}$ for a time $\tau_{spike}$ (duration of an action potential) + $\tau_{ref}$
  
In absence of noise, for input current near firing threshold value $I_c$:

**the firing rate is predicted to behave as:**

$$
\boxed{
\begin{aligned}
r = \sqrt{\beta(I_{app} - I_c)}
\end{aligned}
} 
$$

with $\beta = 38 \text{ Hz}/((\mu\text{A})^{1/2}/\text{cm})$




### ***Type II Neurons:***
* **1.** Contrary to LIF, in the Hodgkin-Huxley model the firing rate of action potentials is not zero but finite ($\sim 45\text{ Hz}$) at the threshold input current.
* **2.** The range of possible firing rates is rather limited.
* **3.** A finite minimum firing rate at the onset of repetitive spike firing (a characteristic of the current-frequency curve of type II neurons).
* **4.** The minimum firing rate $\sim 45\text{ Hz} \Rightarrow$ reflects **an intrinsic oscillatory frequency** even when $V$ is subthreshold.
* **5.** When the input current $I_{app}$ is near the firing threshold $\Rightarrow$ the membrane potential displays **damped** temporal oscillations around its steady-state ($V_{ss} \approx -60\text{ mV}$).
* **6.** The damped oscillation is *again* produced by the interplay between fast positive feedback and slow negative feedback.
* **7.** When the input current is not sufficiently strong to drive $V$ above the threshold, oscillations are subthreshold and occur on a small scale of membrane potential variations around $-60\text{ mV}$.
* **8.** The "gap" in the frequency-current curve $\Rightarrow$ the time constants of the activation of $I_K$ and inactivation of $I_{Na}$ are $\sim 5-10\text{ ms}$, yielding a periodicity of $\sim 20\text{ ms}$ in agreement with a frequency of $45\text{ Hz}$.
  * $\hookrightarrow$ This intrinsic frequency sets a minimum for the firing rate of action potentials when the input current exceeds the spiking threshold.