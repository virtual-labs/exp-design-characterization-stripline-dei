
## Theory

### 1. Introduction

A **stripline** is a planar microwave transmission line consisting of a conducting strip embedded in a dielectric material between two parallel conducting ground planes. It is used to carry high-frequency signals in microwave circuits, printed circuit boards (PCBs), and RF systems.

Unlike a microstrip, whose conducting trace is exposed to air on one side, a stripline has its signal conductor surrounded by a nearly uniform dielectric medium. An ideal, uniform stripline therefore supports **transverse electromagnetic (TEM) propagation**. Its electromagnetic fields are largely confined between the ground planes, which helps reduce external coupling and unwanted radiation.

The purpose of this experiment is to design a symmetric stripline and study how its geometry and material properties affect characteristic impedance, guided wavelength, reflection, transmission, losses, and electromagnetic fields.

### 2. Construction of a Symmetric Stripline

A symmetric stripline contains:

- **Center conductor:** A metallic strip of width **W** that carries the signal.
- **Ground planes:** Two conducting planes located above and below the signal strip.
- **Dielectric:** A homogeneous insulating material of relative permittivity **εr** between the ground planes.
- **Ground-plane separation (b):** The distance between the inner faces of the ground planes.
- **Physical length (L):** The distance over which the signal travels along the line.

In a *symmetric* stripline, the center conductor lies midway between the ground planes. The upper and lower dielectric regions have equal thickness in the ideal zero-thickness model.

The electric field extends between the signal conductor and the two ground planes. The magnetic field circulates around the signal-current path, with return currents flowing on the ground planes.

### 3. TEM Propagation and Its Significance

In TEM propagation, the electric field (**E**) and magnetic field (**H**) are transverse to the direction of wave travel. The propagation direction is along the length of the stripline.

For an ideal, homogeneous and non-dispersive dielectric:

$$
\varepsilon_{\mathrm{eff}}=\varepsilon_r
$$

The phase velocity is

$$
v_p=\frac{c_0}{\sqrt{\varepsilon_r}}
$$

where $c_0=299\,792\,458\ \mathrm{m/s}$ is the speed of light in vacuum.

The signal travels more slowly in the dielectric than in free space. Because the ideal dielectric fills the entire field region, the TEM phase velocity does not depend on trace width. Real materials can still exhibit frequency-dependent dielectric properties and losses.

### 4. Characteristic Impedance and Stripline Design

The **characteristic impedance**, denoted by $Z_c$ (or $Z_0$), describes the voltage-to-current ratio of a single travelling wave on the transmission line. It depends mainly on the strip geometry and the dielectric constant.

For a symmetric stripline with negligible conductor thickness, the approximate design equation used in this simulation is

$$
Z_c=\frac{30\pi}{\sqrt{\varepsilon_r}}\,
\frac{1}{\left(W_e/b\right)+0.441}\quad\Omega
$$

where $W_e$ is the effective strip width. The correction is

$$
\frac{W_e}{b}=\begin{cases}
\dfrac{W}{b}-\left(0.35-\dfrac{W}{b}\right)^2,&\dfrac{W}{b}<0.35\\[5pt]
\dfrac{W}{b},&\dfrac{W}{b}\geq0.35
\end{cases}
$$

This is a *thin-strip analytical approximation*, not a full-wave electromagnetic solution. The simulation restricts its design/analysis calculation to a supported geometry range of approximately $0.1\leq W/b\leq10$.

**Effect of design parameters:**

- Increasing **W** while keeping $b$ and $\varepsilon_r$ constant generally **reduces** $Z_c$.
- Increasing **b** while keeping $W$ and $\varepsilon_r$ constant generally **increases** $Z_c$.
- Increasing **$\varepsilon_r$** while keeping the geometry constant **reduces** $Z_c$.

The simulation provides two calculation modes:

- **Design mode:** Enter a target impedance; the required strip width is calculated.
- **Analysis mode:** Enter the strip width; the resulting characteristic impedance is calculated.

A value of **50 Ω** is commonly used because many microwave instruments, ports, cables and components are standardized around 50 Ω. However, a stripline does **not** have to be 50 Ω; other impedance values may be appropriate for a particular design.

### 5. Guided Wavelength and Electrical Length

The **guided wavelength** is the physical distance along the stripline over which the travelling-wave phase changes by $360^\circ$.

$$
\lambda_g=\frac{v_p}{f}=\frac{c_0}{f\sqrt{\varepsilon_r}}
$$

Here, $f$ is frequency in hertz, and $\lambda_g$ is in metres. Two useful reference lengths are

$$
L_{\lambda/4}=\frac{\lambda_g}{4},\qquad
L_{\lambda/2}=\frac{\lambda_g}{2}
$$

The **phase constant** and **electrical length** are

$$
\beta=\frac{2\pi}{\lambda_g}\quad\mathrm{rad/m}
$$

$$
\theta=\beta L\;\text{(radians)}
=360^\circ\frac{L}{\lambda_g}
$$

The one-way **propagation delay** is

$$
t_d=\frac{L}{v_p}
$$

**Important:** Physical length $L$ and guided wavelength $\lambda_g$ are different quantities. They are equal only when the line is deliberately made one full guided wavelength long at the chosen frequency.

### 6. Losses and Propagation Constant

In a practical stripline, signal amplitude decreases along the line because of conductor and dielectric losses.

The complex propagation constant is

$$
\gamma=\alpha+j\beta
$$

where $\alpha$ is the attenuation constant (Np/m) and $\beta$ is the phase constant (rad/m).

For the low-loss model used in this experiment:

$$
\alpha=\alpha_c+\alpha_d
$$

The **dielectric-loss** contribution is approximated by

$$
\alpha_d\approx\frac{\beta\tan\delta}{2}
$$

where $\tan\delta$ is the dielectric loss tangent. Higher loss tangent generally produces greater attenuation.

The **conductor-loss** contribution, $\alpha_c$, arises from finite conductivity and skin effect. For a good conductor, its surface resistance is

$$
R_s=\sqrt{\frac{\pi f\mu_0}{\sigma}}
$$

where $\sigma$ is conductivity and $\mu_0$ is the permeability of free space. The simulation uses a documented stripline conductor-loss approximation that also accounts for conductor thickness and geometry; this approximation has a restricted validity range.

The simulation offers three loss settings:

| Loss model | Included effects |
| --- | --- |
| **Lossless (ideal)** | No conductor or dielectric attenuation |
| **Dielectric only** | Dielectric attenuation $\alpha_d$ |
| **Dielectric + conductor** | Both $\alpha_d$ and $\alpha_c$ |

A matched but lossy stripline can still have small reflections while exhibiting transmission loss.

### 7. Distributed RLGC Equivalent Circuit

A transmission line is a **distributed-parameter system**. Its electrical behavior is represented by resistance, inductance, conductance and capacitance **per unit length**:

| Parameter | Meaning | Unit |
| --- | --- | --- |
| $R'$ | Series conductor resistance | Ω/m |
| $L'$ | Series inductance | H/m |
| $G'$ | Shunt dielectric conductance | S/m |
| $C'$ | Shunt capacitance | F/m |

For a short length $\Delta z$, the corresponding circuit elements are $R'\Delta z$ and $L'\Delta z$ **in series**, and $G'\Delta z$ and $C'\Delta z$ **in parallel between signal and return**.

For an ideal or low-loss line:

$$
Z_c\approx\sqrt{\frac{L'}{C'}}
$$

$$
v_p\approx\frac{1}{\sqrt{L'C'}}
$$

The attenuation is approximately related to the distributed losses by

$$
\alpha\approx\frac{R'}{2Z_c}+\frac{G'Z_c}{2}
$$

The Equivalent Circuit tab displays an illustrative short RLGC section and calculated per-unit-length quantities. **The simulation calculates the full-line response using a continuous transmission-line model, not by cascading the illustrated finite lumped sections.**

### 8. S-Parameters and Microwave Characterization

Scattering parameters (**S-parameters**) describe how incident microwave waves are reflected and transmitted at a network's ports.

For a two-port stripline:

- **$S_{11}$:** Input reflection coefficient when the other port is terminated in its reference impedance.
- **$S_{21}$:** Forward transmission coefficient from Port 1 to Port 2.

The simulation uses **50 Ω reference impedance at both ports**, regardless of the separate load impedance entered for termination analysis.

For a uniform line of length $L$, its transmission (ABCD) matrix is

$$
\begin{bmatrix}A&B\\
C&D\end{bmatrix} =
\begin{bmatrix}
\cosh(\gamma L)&Z_c\sinh(\gamma L)\\
\dfrac{\sinh(\gamma L)}{Z_c}&\cosh(\gamma L)
\end{bmatrix}
$$

With equal reference impedances $Z_{\mathrm{ref}}=50\ \Omega$:

$$
\Delta=A+\frac{B}{Z_{\mathrm{ref}}}+CZ_{\mathrm{ref}}+D
$$

$$
S_{11}=\frac{A+B/Z_{\mathrm{ref}}-CZ_{\mathrm{ref}}-D}{\Delta},
\qquad S_{21}=\frac{2}{\Delta}
$$

The graphs display $20\log_{10}|S_{11}|$ and $20\log_{10}|S_{21}|$ in dB. The commonly used positive-loss quantities are

$$
\text{Return loss}=-20\log_{10}|S_{11}|
$$

$$
\text{Insertion loss}=-20\log_{10}|S_{21}|
$$

For an ideal, lossless 50 Ω line connected to 50 Ω reference ports, $|S_{11}|=0$ and $|S_{21}|=1$. This corresponds to no reflection and 0 dB insertion loss. In a lossy but matched line, the transmitted magnitude falls below unity.

### 9. Load Impedance, Reflection and VSWR

If the line terminates in a complex load

$$
Z_L=R_L+jX_L,
$$

reflection can occur when $Z_L$ differs from the characteristic impedance $Z_c$.

The load-plane reflection coefficient referenced to $Z_c$ is

$$
\Gamma_L=\frac{Z_L-Z_c}{Z_L+Z_c}
$$

The input impedance is calculated using the transmission-line ABCD parameters:

$$
Z_{\mathrm{in}}=\frac{AZ_L+B}{CZ_L+D}
$$

For a lossless line, the voltage standing-wave ratio is

$$
\mathrm{VSWR}=\frac{1+|\Gamma|}{1-|\Gamma|},\qquad |\Gamma|<1
$$

A matched termination gives $\Gamma_L=0$ and VSWR = 1. An ideal open or short circuit produces total reflection at the load and an infinite ideal VSWR.

The **Smith Chart** is a graphical representation of complex reflection coefficient and normalized impedance. It helps visualize matching and how the input reflection coefficient changes with frequency and line length.

**Note:** The two-port $S_{11}$ is referenced to 50 Ω under standard two-port conditions, whereas the load-plane $\Gamma_L$ is referenced to $Z_c$. They should not be confused.

### 10. Standing Waves and Electromagnetic Fields

When a travelling wave reaches a mismatched load, part of it is reflected. The combination of forward and reflected waves produces a standing-wave pattern.

In a lossless line:

- A **matched load** produces no reflection and a constant voltage/current magnitude envelope.
- A **short circuit** requires voltage to be zero at the load; current can be nonzero.
- An **open circuit** requires current to be zero at the load; voltage can be nonzero.

The **Field Distribution** view illustrates the transverse TEM fields:

- **E-field:** Related to the local instantaneous voltage between the strip and ground planes.
- **H-field:** Related to local instantaneous current and its magnetic circulation.
- **Combined E + H:** Shows both relationships together.

Changing **frequency** modifies the phase progression, changing **position** selects a point along the line, and changing **time phase** shows how the instantaneous field direction reverses during an RF cycle.

The field drawings are **normalized educational illustrations** driven by the transmission-line voltage and current phasors. They are **not** numerical two-dimensional full-wave field maps and do not provide absolute values in V/m or A/m.

### 11. Example: Design of a 50 Ω Stripline at 3 GHz

Consider the simulation's default design values:

| Design quantity | Value |
| --- | ---: |
| Operating frequency $f$ | 3 GHz |
| Target characteristic impedance $Z_c$ | 50 Ω |
| Relative permittivity $\varepsilon_r$ | 2.2 |
| Ground-plane separation $b$ | 3.2 mm |
| Physical length $L$ | 30 mm |

Using the thin-strip design formula, the required width is approximately

$$
W\approx2.6555\ \mathrm{mm}
$$

The TEM propagation relationships then give:

| Calculated quantity | Result |
| --- | ---: |
| Guided wavelength $\lambda_g$ | 67.37 mm |
| Quarter wavelength $\lambda_g/4$ | 16.84 mm |
| Half wavelength $\lambda_g/2$ | 33.69 mm |
| Electrical length $\theta$ | 160.30° |
| Phase velocity $v_p$ | $2.021\times10^8$ m/s |
| Propagation delay $t_d$ | 148.43 ps |

This example shows that the **physical line length (30 mm) is not the same as the guided wavelength (67.37 mm)**. Its phase shift at 3 GHz is approximately 160.30°.

### 12. Model Assumptions and Limitations

The simulation is intended for **learning and first-order stripline design**, not for replacing PCB fabrication rules or a full-wave electromagnetic solver.

Its principal assumptions are:

1. The stripline is symmetric, uniform and filled with a homogeneous dielectric.
2. Characteristic impedance is calculated using a thin, approximately zero-thickness conductor model.
3. Propagation is treated as single-mode TEM with a real, low-loss characteristic impedance approximation.
4. Conductor and dielectric attenuation are calculated using low-loss approximations and validated input ranges.
5. The supported frequency sweep is limited using an **estimated** higher-order-mode cutoff; that estimate is not an exact full-wave boundary.
6. Connector transitions, bends, discontinuities, radiation from practical imperfections, surface roughness and dielectric dispersion are not simulated.
7. E/H-field cross-sections illustrate field direction and relative amplitude, not exact spatial field strength.

### 13. Conclusion

A stripline carries microwave signals on a center conductor embedded between two ground planes. Its characteristic impedance is controlled mainly by **strip width, ground spacing and dielectric constant**, while frequency and dielectric constant determine the guided wavelength and phase progression in the ideal TEM model. Real conductor and dielectric losses reduce signal transmission. S-parameters, impedance, Smith Charts, standing waves, RLGC parameters and E/H-field illustrations provide complementary ways to characterize the same transmission line.
 
