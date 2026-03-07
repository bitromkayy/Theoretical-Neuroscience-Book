# Part 1.3: Time-dependent Neural Firing Pattern
## Part 1.3.1: Resonance in response to time-dependent noisy inputs
* Synchronous network rhythm $\Rightarrow$ reflect as frequency $f$. **Consider an input:**

$$
\boxed{ I_{app} = I_0 + I_1 \cos(2\pi ft) + I_{noise} } \quad 
$$

$$
\begin{cases}
I_0: \text{overall firing rate above } 0 \\
I_1: \text{amplitude of the sinusoidal input} \\
I_{noise}: \text{white noise}
\end{cases}
$$

* PSTH: Post-stimulus time histogram $\Rightarrow$ trial-averaged firing rate $r(t)$

$$
\boxed{ r(t) = \frac{\text{the number of spikes within a time window}}{\text{the time window size}} } \quad 
$$

* **Under the condition: $I_1 \ll I_0$**

$$
\boxed{ r(t) = r_0 + r_1(f) \cos(2\pi ft + \Phi(t)) } \quad 
$$

$\downarrow$
$\Phi(t)$: phase shift relative to the input current


## Part 1.3.2:
## Part 1.3.3: