## Procedure

1. Click the  **Concept** tab to review the structure, key concepts, and model limitations. Read the explanation of impedance matching in **Why 50 Ω?** tab, then select **Design and Simulation**.

2. In **Design Parameters**, select **Design · target Z₀**. Set the design frequency to 3 GHz, target impedance to 50 Ω, dielectric constant to 2.2, ground spacing to 3.2 mm, and physical length to 30 mm.

3. Under **Termination**, set load resistance to 50 Ω and load reactance to 0 Ω. Under **Frequency Sweep**, set Start frequency to 0.5 GHz, Stop frequency to 6 GHz and Number of points to 201. Under **Loss Settings**, keep **Dielectric + conductor**, tan δ = 0.0009, conductor thickness = 35 µm and conductivity = 58 MS/m.

4. Click **Run Simulation**. Record the required strip width, characteristic impedance, guided wavelength and electrical length. Expand **Secondary results** to observe quarter wavelength, half wavelength, phase velocity and propagation delay.

5. In **Geometry preview**, explore **3D View**, **Top View** and **Cross-section**. Identify the signal conductor, dielectric and two ground planes. In 3D View, drag to rotate the geometry; in Cross-section, toggle the **E-field overlay**.

6. Select **Analysis · enter W**, use the strip width obtained in Step 4 and click **Run Simulation**. Compare the characteristic impedance with the Design mode result. Click **Reset** to restore the default inputs, then click **Run Simulation** again.

7. Under **Results & analysis**, open **S-Parameters**. Examine the S₁₁ and S₂₁ plots and record return loss and insertion loss at the design frequency. Hover over the curves to inspect values at other frequencies.

8. Open **Load & Impedance**. Observe load impedance, input impedance, reflection coefficients and VSWR for the matched load. Set load resistance to 100 Ω and reactance to 0 Ω in **Termination**, then click **Run Simulation** and compare the results. Try the **Short (0 Ω)** and **Open (10⁹ Ω)** presets.

9. Restore the 100 Ω resistive load and run again. Open **Smith Chart** and inspect the two-port S₁₁ and terminated-line Γin traces. Compare **Reference 50 Ω** and **Reference Zc**. Repeat with a matched load to observe the trace near the chart centre.

10. Open **Standing Waves** and adjust the **Frequency** slider. Compare the normalized voltage and current distributions for matched and mismatched loads, rerunning after each manual input change.

11. Open **Equivalent circuit** and identify the distributed RLGC section. Record R′, L′, G′ and C′ at the design frequency. Select **Lossless (ideal)** under **Loss Settings**, run again and compare the circuit and transmission losses with the lossy case.

12. Restore the desired load and loss settings and run again. Open **Field distribution** and select **Electric (E)**, **Magnetic (H)** or **Combined E + H**. Adjust **Frequency**, **Position** and **Time phase**, or use **Play**, **Pause** and **Reset** to observe the illustrative fields. Record your observations.



