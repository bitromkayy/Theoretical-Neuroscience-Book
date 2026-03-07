# 1.4: Burst Firing
## 1.4.1: Ping-Pong interplay
* **Key components of dendrites (Interaction between components j & k):**

$$
\left\{
\begin{aligned}
&\text{axial resistance } R_{jk} \\
&\text{voltage } V_j, V_k
\end{aligned}
\right.
\notag
$$

*$R_{jk}$ depends on the physical properties (e.g., the radius and length of each cylinder-shaped compartment)*

* **Dendrites properties:**
  * **1.** Not passive.
  * **2.** Endowed with various types of active ion channels
  * **3.** Show a rich repertoire of electroresponsiveness

* ***The Mechanism of Burst Firing***

$$
\begin{aligned}
&\text{Voltage-dependent ion channels at dendrite sites} \\
&\quad \downarrow \text{ activated} \\
&\text{Plateau potential} \\
&\quad \downarrow \\
&\text{A depolarizing drive during a burst firing} \\
&\quad \Downarrow \\
&\text{Hodgkin-Huxley-type } Na^+ \text{ and } K^+ \text{ currents on the dendrite} \\
&\quad \downarrow \\
&\text{Action potential (initiated at the initial segment of axon, near the soma)} \\
&\quad \downarrow \text{ propagate back into the dendrite}
\end{aligned}
$$

* A Soma-Dendrite "Ping Pong" Interplay
  * **1.** An action potential **backpropagates** and depolarizes dendritic membrane potential.
  * **2.** This **activates** dendritic voltage-gated channels and **prolongs** dendritic depolarization.
  * **3.** This in turn **produces more spikes** at the soma.

---

### ***A simplified model of burst firing***

* **The somatic voltage $V_s$ obeys:**

$$
\boxed{ C_m A_s \frac{dV_s}{dt} = -A_s(I_L + I_{Na} + I_K + I_s) - \frac{1}{R_c}(V_s - V_d) } \quad 
$$

* **Dendritic voltage $V_d$ obeys:**

$$
\boxed{ C_m A_d \frac{dV_d}{dt} = -A_d(I_L + I_{Ca-L} + I_{K-C} + I_{KCa} + I_d) - \frac{1}{R_c}(V_d - V_s) } \quad 
$$

where:
$$
\begin{aligned}
&C_m \approx 1 \mu F/cm^2 \\
&A_s, A_d : \text{Membrane surface areas } (\mu m^2) \\
&R_c : \text{axial resistance (resistive coupling) } (M\Omega) \\
&I_{Na}, I_K : \text{H-H-type spike-generating currents} \\
&I_{Ca-L} : \text{voltage-gated L-type calcium current } I_{Ca-L} \\
&I_{KCa} : \text{calcium-activated } K^+ \text{ current} \\
&I_{K-C} : \text{another } K^+ \text{ current} \rightarrow \text{depends on both dendritic voltage and intracellular } Ca^{2+} \\
&I_s, I_d : \text{the injected currents to the perisomatic and dendritic compartments}
\end{aligned}
$$

* **Total membrane area:** $\boxed{A_{tot} = A_s + A_d}$
* **The fractional area for the perisomatic membrane:** $\boxed{p = \frac{A_s}{A_{tot}}}$
* we can rewrite as:
$$
\boxed{ C_m \frac{dV_s}{dt} = -(I_L + I_{Na} + I_K + I_s) - \frac{g_c}{p}(V_s - V_d) } \quad 
$$

$$
\boxed{ C_m \frac{dV_d}{dt} = -(I_L + I_{Ca-L} + I_{K-C} + I_{KCa} + I_d) - \frac{g_c}{1-p}(V_d - V_s) } \quad 
$$

where $\displaystyle g_c = \frac{1}{R_c \cdot A_{tot}}$ (in $mS/cm^2$)
* **The resistive coupling ($\frac{g_c}{p}(V_s - V_d)$ and $\frac{g_c}{1-p}(V_d - V_s)$)** acts to equalize $V_s$ and $V_d$.

* **The soma-dendritic interaction is not symmetrical:**
  * If dendritic compartment is **larger** than somatic compartment:

$$
p < 0.5 \implies \frac{g_c}{p} > \frac{g_c}{1-p}
$$
  * **Reflect the intuition that:** there is a **stronger influence** of the larger dendritic compartments to smaller somatic compartment than in the opposite direction.

***Potential Research Topic: Modelling of dendrites (from two-compartment model to multiple mechanisms)***

---

## 1.4.2: Postinhibitory rebound
* **Another kind of burst firing** -> rely on a **low-threshold (T-type) $Ca^{2+}$ current** $I_{Ca-T}$, rather than a high-threshold $Ca^{2+}$ current $I_{Ca-L}$
    * $\hookrightarrow$ Thus can be activated at membrane potentials **below** the spiking threshold

* **$I_{Ca-T}$ is conditioned on a prolonged membrane hyperpolarization:**
    * Its activation variable (h-gate):
        * **Steady state:** virtually zero near or above the resting membrane potential
        * **When $V$ is hyperpolarized** (with a time constant $\sim 100\text{ ms}$): $h \uparrow$ (removes inactivation)
        * **With moderate depolarization:** become significant

* ***Dual-firing-mode:***
   * Firing Modes modulated by $I_{Ca-T}$
   * **1. Tonic mode:** When a neuron is endowed with a **large $I_{Ca-T}$** -> Depolarization from **resting-state** leads to repetitive spikes.
   * **2. Burst mode (Postinhibitory Rebound):** Upon release from a **sufficiently long hyperpolarization**: -> $I_{Ca-T}$ is activated to underlie a "depolarization wave" (**postinhibitory rebound**) with a burst of spikes riding on top of it.
   * **Examples of the phenomenon:**
     * **1.** Thalamic neurons (relay information)
     * **2.** Thalamus (pacemaker of synchronous brain oscillations)
     * **3.** Wakefulness (control the sleep-wake transition)

---

### ***Computational formulas for postinhibitory rebound***

-> **Produce the salient tonic and burst mode**

* **An extension of LIF model to incorporate postinhibitory rebound:**

$$
\boxed{ C_m \frac{dV}{dt} = -g_L(V-V_L) - g_{Ca-T} m_{\infty}(V) h (V-V_{Ca}) + I_{app} } \quad 
$$

* **The dynamics of its slow inactivation:**

$$
\boxed{
\frac{dh}{dt} = 
\begin{cases} 
-\frac{h}{\tau_h^-} & \text{if } V > V_h \\
\\
\frac{1-h}{\tau_h^+} & \text{if } V < V_h
\end{cases}
} \quad 
$$

where: 

$$
\begin{aligned}
&V_{Ca} = 120\text{ mV} : \text{reversal potential of Ca ion channel} \\
&V_h = -60\text{ mV} : \text{activation threshold}
\end{aligned}
$$

***For simplifying:*** the fast activation variable $m$ is replaced by its steady-state ($m_{\infty}$):

$$
m_{\infty} = 
\begin{cases} 
0 & V < V_h \\
1 & V > V_h 
\end{cases}
\quad (h \text{ is the inactivation variable})
$$

$$
\begin{aligned}
&\tau_h^+ = 100\text{ ms} : \text{controls the timescale of hyperpolarization needed for postinhibitory rebound} \\
&\tau_h^- = 20\text{ ms} : \text{determines the duration of depolarization underlying rebound burst}
\end{aligned}
$$

--- 

## 1.4.3: Clustered and Irregular Spiking
* **The regular repetition of spiking clusters is in range of \underline{theta oscillations}**
    * **theta oscillations**: a prominent rhythm in the hippocampus:
        * **1.** An animal's spatial navigation
        * **2.** Depends on inputs from the **medial septum**

* **The medial septum contains two major cell types:**
    * **1. Cholinergic cells** $\Rightarrow$ release acetylcholine -> regulate excitability
    * **2. GABAergic cells** $\Rightarrow$ act on a faster timescale -> entrain hippocampal neurons at theta oscillations

* Such pacemaker activity of single neurons is captured by a H-H-type model endowed with a **slowly inactivating potassium current $I_{KS}$**

* **The mechanism relies on two assumptions:**
    * **1.** A low-threshold $K^+$ current $I_{Ks}$ should be transient and **inactivate slowly** during depolarization
    * **2.** The neuronal spike **afterhyperpolarization** is strong: The averaged membrane potential is **lower** during spikes than during sub-threshold epochs

* When the neuron fires a cluster of spikes, the **de-inactivation** of $I_{Ks}$ slowly builds up during spike afterhyperpolarization -> the amplitude of $I_{Ks}$ **increases gradually** and eventually becomes large enough to **terminate** a spiking episode

* **Three types of Ion Channels**
    * **1. Non-inactivating potassium current $I_{Kd}$:**
        * $\Rightarrow$ Described in H-H-model
        * $\rightarrow$ Determine the **width** of an action potential
    * **2. An inactivation potassium current $I_A$**
    * **3. A voltage- and calcium-activated potassium current $I_{BK-KNa}$**

* **Important Cell Types Classification**
    * **Three major cell types:**
        1. Glutamatergic
        2. GABAergic
        3. Non-neuronal cells
    * **23 cell subclasses**

***My Insight: Modelling different cell types to fully mimick the firing patterns of the brain. We have now merely modelled the major cell types***