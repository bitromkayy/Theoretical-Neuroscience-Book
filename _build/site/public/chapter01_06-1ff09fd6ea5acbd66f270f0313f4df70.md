# 1.6: Short-Term Synaptic Plasticity
```{prf:definition} Synaptic Plasticity
:label: def-sra

**refer to the phenomenon that synaptic transmission between two neurons is *not static*, but can either *decrease* or *increase* depending on the history of the presynaptic neuron's firing activity**
```

## 1.6.1: Short-term synaptic depression
* **sensitive to input but not its steady-state**

$N$: readily releasable vesicles of neurotransmitters

$N_0$: total releasable vesicles of neurotransmitters

* **Let** $\displaystyle D = \frac{N}{N_0}$ **after each release in average** $\rightarrow$ **release probability** $(1-P_{rel})D$
$$
\boxed{ \frac{dD}{dt} = -P_{rel} D \sum_j \delta(t-t_j) + \frac{(1-D)}{\tau_D} } \quad
$$
where $D$ multiplying $\delta(t-t_j) \rightarrow$ take the value $D^-$ evaluated immediately before the spikes at $t_j$

* **the update by a spike:**
$$
\boxed{
\begin{aligned}
& D^+ - D^- = -P_{rel}D^- \\
& D^+ = (1-P_{rel})D^-
\end{aligned}
} \quad 
$$

* **For a Poisson spike train at rate $r$** -> approximate the presynaptic spike train $\sum_j \delta(t-t_j)$ by its rate $r$:
$$
\boxed{ \frac{dD}{dt} = -P_{rel} r D + \frac{1-D}{\tau_D} } \quad 
$$

* **The steady-state** $\Rightarrow \frac{dD}{dt} = 0$:
$$
\boxed{ D_{ss} = \frac{1}{1 + P_{rel} r \tau_D} } \quad 
$$


## 1.6.2: Short-term synaptic facilitation