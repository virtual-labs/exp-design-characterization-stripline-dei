## Procedure

1. In **Design parameters** select **Design · target Z₀** and enter: frequency **3 GHz**, target impedance **50 Ω**, dielectric constant **2.2**, ground spacing **3.2 mm**, physical length **30 mm**, and load **50 + j0 Ω**.

2. Click **Update design** and note the calculated strip width **W**, characteristic impedance **Zc**, guided wavelength **λg**, and electrical length from the result cards.

3. Select **Analysis · enter W**, enter the calculated strip width, and observe the resulting characteristic impedance. Compare it with the Design mode value.

4. Explore **Cross-section** and **Top view** under **Stripline geometry**. Identify the conductor, dielectric, ground planes, and dimensions; switch the **E-field overlay** on and off.

5. In **Simulation and characterization**, set **Start = 0.5 GHz**, **Stop = 6 GHz**, and **Points = 201**. Keep **Dielectric + conductor** as the loss model with **tan δ = 0.0009**, **t = 35 µm**, and **σ = 58 MS/m**.

6. Click **Run simulation** to generate the results. Correct any highlighted inputs if a validation message appears.

7. Open **S-Parameters** and examine the **S₁₁** and **S₂₁** plots, return loss, and insertion loss. Compare the results using different loss models if required.

8. Open **Load & Impedance** and observe **ZL**, **Zin**, reflection coefficients, and **VSWR**. Compare matched, short-circuit, and open-circuit approximation settings.

9. Open **Smith Chart** and inspect the reflection-coefficient traces and design-frequency marker for different load conditions.

10. Open **Standing Waves** and change the frequency to observe the normalized voltage and current distributions along the stripline.

11. Open **Equivalent circuit** and identify the distributed transmission-line representation and its **R′, L′, G′, C′** parameters and RLGC section.

12. Open **Field distribution**; select **E-field**, **H-field**, or **Combined E + H**. Adjust frequency, position, and time phase (or use **Play/Pause/Reset**) to observe the field behaviour, and record your observations.
