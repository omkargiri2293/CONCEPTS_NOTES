# Structured Optocoupler Notes

**User:** Anonymous  
**Created:** 12/19/2026 20:31:13  
**Updated:** 12/21/2026 21:55:42  
**Exported:** 12/21/2026 21:56:55  
**Link:** [https://chatgpt.com/c/6b269c38-8588-83ec-8169-8170c5daba11](https://chatgpt.com/c/6b269c38-8588-83ec-8169-8170c5daba11)  

## Response:
12/21/2026, 9:54:55 PM · gpt-6

# BLDC vs PMSM Motors, Back EMF and Field-Oriented Control (FOC)

Detailed structured engineering notes &#124; Based on the supplied video transcript

## 1\. Introduction: What Is the Actual Difference Between BLDC and PMSM?

BLDC and PMSM motors are both permanent magnet synchronous motors. They have a stationary stator containing three-phase windings and a rotating rotor containing permanent magnets.

The main distinction traditionally used between them is the **shape of the back electromotive force (Back EMF)**\.

- **BLDC motor\:** Traditionally associated with trapezoidal back EMF and six-step, block-shaped current.
- **PMSM motor\:** Traditionally associated with sinusoidal back EMF and sinusoidal current.

However, these names are conventions, not strict descriptions of every motor's actual construction or waveform.

A motor labelled BLDC can operate using Field-Oriented Control (FOC), and a motor labelled PMSM can be operated using other control methods.

[![PMSM versus BLDC - Which motor powers your Electric Car better?](https://images.openai.com/static-rsc-4/6i8Duzdlp_l-U7VgL860lFOIij6UTsscR7DGtOQX5focE_UzyKAvl9Qrr-8p_rtEeKzQaVyBhqTMUR5-0PXrl_KlA7FDrl-DQqGGw5YJwd74hweQLh2PmjyvR_jpNIGfN0fPeXgQiv4FDxw28FUzIurgg0o_jxBVbzRxn6gy6sU7yQWAQhYoDsaUp5awmxrB?purpose=fullsize)](https://electricvehicleind.blogspot.com/2020/12/pmsm-versus-bldc-which-motor-powers.html)

**Central idea of the video\:**

The motor's magnets and winding design determine its back EMF waveform. The controller determines the current waveform. Together, these influence torque production, torque ripple, losses and noise.

---

## 2\. Basic Construction of a Three-Phase Permanent Magnet Motor

### 2.1 Stator

The stator is the stationary part of the motor.

It contains\:

- Laminated iron core.
- Three-phase windings.
- Slots that hold the windings.
- Electrical connections for phases A, B and C.

The stator windings produce a rotating magnetic field when supplied with three-phase currents.

### 2.2 Rotor

The rotor is the rotating part.

It contains permanent magnets that produce a magnetic field.

When the stator creates a rotating magnetic field, the rotor magnets interact with that field. Under normal synchronous operation, the rotor follows the rotating field.

### 2.3 Why is it called a synchronous motor?

The stator magnetic field rotates at a speed determined by the electrical frequency and the number of pole pairs.

The rotor follows this rotating field while operating synchronously.

The relationship between electrical frequency and mechanical speed is\:

$$
\boxed{n_s=\frac{60f_e}{p}}
$$

Where\:

- $n_s$ \= synchronous mechanical speed in RPM.
- $f_e$ \= electrical frequency in Hz.
- $p$ \= number of pole pairs.

For example, a motor with two pole pairs operating at an electrical frequency of 100 Hz has\:

$$
n_s=\frac{60\times100}{2}
$$

$$
\boxed{n_s=3000\ RPM}
$$

**Important\:** Electrical angle and mechanical angle are not always equal. A motor with $p$ pole pairs has\:

$$
\boxed{\theta_e=p\theta_m}
$$

Where $\theta_e$ is electrical angle and $\theta_m$ is mechanical angle.

## 3\. BLDC vs PMSM: Back EMF Is the Key Distinction

The transcript uses back EMF waveform as the main conventional distinction.

[![Learning the basics of motor control - Power Electronics News](https://images.openai.com/static-rsc-4/WpLKU__mKpm2MXnZZ-aV8TRUoOkRNh9wmo6P0g-g7BcgZDG1_925_Wk6Dk40zFmZBYhgZBePt1iuqxULv-LA6jqjWQLh8_Q3vDfSJzbx7zopr9XbiZmUjegQeLd6S1DrbfLuW7MvLGM1CKcxe9Bu8-H_PMy1zIU-BwgxOuav_cysL9Ebf812hwzu145p1pLG?purpose=fullsize)](https://www.powerelectronicsnews.com/learning-the-basics-of-motor-control/)

| Parameter | Traditional BLDC description | Traditional PMSM description |
|--------|--------|--------|
| Back EMF | Trapezoidal | Sinusoidal |
| Typical current | Block-shaped | Sinusoidal |
| Typical drive | Six-step commutation | Sinusoidal drive / FOC |
| Torque production | Depends on current and EMF matching | Depends on current and EMF matching |
| Rotor | Permanent magnets | Permanent magnets |
| Stator | Three-phase windings | Three-phase windings |
| Synchronism | Yes | Yes |

**Important engineering point\:** The label printed on a motor does not prove its actual back EMF waveform. The waveform should be measured or obtained from a reliable motor datasheet.

---

## 4\. What Is Back EMF?

### 4.1 Definition

Back EMF is the voltage generated in a motor winding when the rotor's magnetic field moves relative to the stator winding.

When another motor spins the shaft of an unpowered permanent magnet motor, the motor acts as a generator.

The generated voltage is called back EMF.

[![\[FAQ\] Trapezoidal Motors vs. Sinusoidal Motors - Motor drivers forum - Motor drivers - TI E2E support forums](https://images.openai.com/static-rsc-4/gz_5aikpVIsolDb9Vn0FJeCsgF9gjtlpZpMTYreJQ5nCoS_tMOI3JHY2lIvIdbsXtGzx2d97CBOVCOxK_oYQWa3H7Tw02es41UeHPvv1QMpCcM4Y6YWxkzVq3r8B-JCnz1DCuWqiYljH-MQ2AWh8hZ9U6XVL_WWetEFMG94GTe7ywGqBLch_zPemSUwIaA4v?purpose=fullsize)](https://e2e.ti.com/support/motor-drivers-group/motor-drivers/f/motor-drivers-forum/909911/faq-trapezoidal-motors-vs-sinusoidal-motors)

### 4.2 Why is it called back EMF?

When a motor is running, the voltage induced by the rotor's magnetic field opposes the applied voltage driving the motor.

This opposing induced voltage is called back EMF.

It is important because it influences the current drawn by the motor and is also used by some sensorless control algorithms to estimate rotor position.

### 4.3 Back EMF depends on the rate of change of flux linkage

The most important relationship is Faraday's law of electromagnetic induction.

$$
\boxed{e=-\frac{d\lambda}{dt}}
$$

Where\:

- $e$ \= induced EMF in volts.
- $\lambda$ \= flux linkage in weber-turns.
- $t$ \= time in seconds.
- Negative sign represents Lenz's law.

Flux linkage is the magnetic flux linked with the winding, summed over its turns.

$$
\lambda=N\Phi
$$

For a rotating rotor, flux linkage changes with rotor position\:

$$
\lambda=\lambda(\theta_e)
$$

Using the chain rule\:

$$
e=-\frac{d\lambda}{d\theta_e}
\frac{d\theta_e}{dt}
$$

Since\:

$$
\frac{d\theta_e}{dt}=\omega_e
$$

We obtain\:

$$
\boxed{e=-\omega_e\frac{d\lambda}{d\theta_e}}
$$

This is a fundamental equation for understanding motor back EMF.

### 4.4 Relationship between flux linkage and back EMF

The voltage depends on the slope of the flux-linkage curve, not simply its magnitude.

[![Magnetic Induction Notes — WJEC A-Level](https://images.openai.com/static-rsc-4/3Uy47gLHoGlfYvrxEFyhSfsClN_QRxVafGwwQM6Bz4CsrlPMKMzjf6uWRuh4t7XtjyuViQ_Pb8fLX4CFfQIKOHY0P27pMlvZt9YjYXD6EjlB2c0gpVyn0ojAMSgaK_SCYbb9ad3pe_jQkb9LTiO50fr-ux9EC9t2A6-xRHji5hhopkv_GzW7fq7DKsup0fxb?purpose=fullsize)](https://masterymind.co.uk/study-guides/physics-wjec-a-level-magnetic-induction)

For a sinusoidal flux linkage\:

$$
\lambda=\lambda_{max}\sin\theta_e
$$

Differentiating\:

$$
e=-\omega_e\lambda_{max}\cos\theta_e
$$

Therefore\:

- At the flux-linkage peak, the slope is zero and back EMF is zero.
- At the flux-linkage zero crossing, the slope is maximum and back EMF reaches its positive or negative peak.

**Key concept\:** Back EMF is proportional to the rate at which flux linkage changes.

---

## 5\. How Trapezoidal Back EMF Is Produced

The transcript explains trapezoidal back EMF using the relationship between magnet field shape and winding arrangement.

### 5.1 Idealized magnetic field

In the example, the magnet produces an approximately constant magnetic field over each pole.

The field reverses direction when moving from a north pole to a south pole.

One north pole and one south pole make one complete electrical cycle\:

$$
360^\circ \text{ electrical}
$$

Each pole therefore occupies\:

$$
\boxed{180^\circ \text{ electrical}}
$$

[![Analysing Electric Motor Designs With COMSOL Multiphysics - Mobility Outlook](https://images.openai.com/static-rsc-4/33lQOe8O1zS1ZqtElgBSxV2WFwaTz6pR7SuGYVWiryeY_Opd8GR_tRfPein4DylzBYWx_lR2DdADcTmh46j1lzll8UPascE7fFSEX-nETRP5vW9bPMVOl4IQ8lc7-IWh_y85WWjST5anikwlFw_f_lFWi2hnRX3KnPkPvMhcNL9u6s-UO1NAXwClmdlAGNgP?purpose=fullsize)](https://www.mobilityoutlook.com/features/analysing-electric-motor-designs-with-comsol-multiphysics/)

### 5.2 One coil and its two sides

A coil has two sides\:

- One side carries current into the page.
- The other side carries current out of the page.

In the transcript's simplified example, the two sides are separated by 180 electrical degrees.

When one side is under a north pole, the other is under a south pole.

Because both the magnetic field direction and conductor direction are reversed, the induced voltages add around the coil.

As a pole edge crosses the coil sides, the induced voltage changes direction.

In the idealized model, this produces a square-wave voltage for one coil.

### 5.3 Multiple coils per phase

A practical winding contains several coils distributed across the stator.

The transcript's example divides the electrical cycle into six bands\:

$$
\frac{360^\circ}{6}=60^\circ
$$

Each band occupies 60 electrical degrees.

As the rotor moves, the number of coils experiencing positive and negative induced voltage changes.

The combined voltage of all the coils produces a trapezoidal waveform.

### 5.4 How does the trapezoid form?
[![Week-7 Challenge: DC Motor Control](https://images.openai.com/static-rsc-4/DxecWNupslCnfbgEGEzBwJu35in2AJqjCvo07N_NGA2lKZRyHcFyrCT1xAV6xVT2x10n39MLsthnsdGOlyWwZSMZDODvSsNVNeBTvt9DHJeB6XtdL0kGpDjfC0JORSmxl5MBBx7S0_bwF1l1agKzkZ9ECLIwMXIWcGT8naolB_2dWnQF1L-0QfXOXXeIf4kg?purpose=fullsize)](https://skill-lync.com/student-projects/week-7-challenge-dc-motor-control-625)

The idealized waveform progresses as follows\:

| Rotor electrical position | Combined phase EMF |
|--------|--------|
| 0° | Zero |
| 15° | Approximately half positive |
| 30° | Full positive value |
| 30°-150° | Positive flat region |
| 180° | Zero |
| 210° | Full negative value |
| 210°-330° | Negative flat region |
| 360° | Returns to zero |

The flat region is\:

$$
180^\circ-60^\circ=120^\circ
$$

Thus, the idealized phase waveform has a 120° positive flat region and a 120° negative flat region.

The transitions occur over the remaining intervals.

**Important\:** These angles describe the specific idealized winding model used in the transcript. Actual motor waveforms depend on motor geometry and winding distribution.

---

## 6\. How Sinusoidal Back EMF Is Produced

The transcript then changes the magnetic field while keeping the winding arrangement the same.

Instead of an approximately constant magnetic field over each pole, the magnetic field varies smoothly with rotor position.

[![So lassen sich E-Motordesigns mit Multiphysik-Simulation analysieren](https://images.openai.com/static-rsc-4/Yx_veIg1rEh77Ma28K_gvMJOIU_dr815q2sztwlnejN4iwNi7uYRRfgW1wHfMyiPmBc081lAYYDXlsvgCOVCw6bMHdhbtSsqX2TEbLXqEei_j6iNfGc21Nk9paUsKEug82OLtXPqewJD9f-A4XkRyzP0zw1A5assifH8L9BdtqytMo_Qgfn0jEIoQgFyQZsn?purpose=fullsize)](https://www.all-electronics.de/e-mobility/so-lassen-sich-e-motordesigns-mit-multiphysik-simulation-analysieren/777126)

If the flux linkage is sinusoidal\:

$$
\lambda=\lambda_{max}\sin\theta_e
$$

Then\:

$$
e=-\omega_e\lambda_{max}\cos\theta_e
$$

The resulting back EMF is also sinusoidal.

The individual coil voltages have the same frequency but different phase shifts based on their physical positions.

When they are added together, the resulting phase voltage remains sinusoidal in this idealized model.

### 6.1 Magnet shaping

The video describes a magnet design where the magnet edges are made thinner.

This increases the air gap near the edges and weakens the magnetic field there.

The field therefore changes more gradually as the rotor moves past the stator.

The result is a smoother flux-linkage variation and a back EMF closer to a sine wave.

The transcript mentions finite-element simulations by Xia and Zhu as an example of this type of magnetic shaping.

**Engineering takeaway\:** Magnet geometry affects the spatial magnetic field, which influences flux linkage and back EMF.

## 7\. Coil Pitch and Its Effect on Back EMF

### 7.1 What is coil pitch?

Coil pitch is the electrical or mechanical angular distance between the two sides of a coil, depending on the convention being used.

In this transcript, coil pitch is discussed in electrical degrees.

A full-pitch coil has its two sides separated by\:

$$
\boxed{180^\circ \text{ electrical}}
$$

[![Synchronous Generators](https://images.openai.com/static-rsc-4/1Px9SI86qQvsGAc1dBc3CgVKCAZ25E0p-ML9ynY6TJ9Noix72trEmVllJHRY1nZIZS-zyXrYFXzxgiwFxGfC-FtGu9BsZgwnKRhcdVKE88ztKbHflYDaJCn9mq8rlI4v4PWXTrvSW4Bu5vZuU6d5csYmchiT2MsysKiPn8DYeUX_otMYLFkwElbBEJh16TmT?purpose=fullsize)](https://www.brainkart.com/article/Synchronous-Generators_12192/)

### 7.2 Full-pitch winding

When coil pitch is 180°\:

- The two coil sides are positioned under opposite magnetic poles.
- Their induced voltages add.
- In the ideal square-wave magnetic field model, the voltage changes abruptly when pole edges pass.

### 7.3 Short-pitch winding

When the coil pitch is shortened\:

- One coil side crosses a pole edge before the other.
- For part of the rotation, both sides are under the same magnetic pole.
- Their induced voltages oppose and partially cancel.
- The flat section of the combined back EMF becomes narrower.
- The rising and falling transitions become longer.

[![Figure 6 - from Design and Prototyping Methods for Brushless](https://images.openai.com/static-rsc-4/CsTCZl4Pu4CZEYte3Ey9EwiqwTtJoRYZ5mb9dfNib0mtPZzsB_HZpfeZTa3UFNQUvMvBQTMDw1i_PcnwgUWqTwKYtwgVCZWDJNCNUe8O72KyXHAWCebaIJNpkcgNaIqvTprmSb24F52-dZiRvBxgJ7D3RLruaZy_ONyPV5HxAjNZHSf5E4oX2jrP3P9buAmV?purpose=fullsize)](https://www.academia.edu/figures/372620/figure-6-ideal-sinusoidal-vs-trapezoidal-back-emf-waveforms)

### 7.4 Why is short pitching useful?

Short-pitch winding can reduce certain harmonic components of the generated voltage.

A real trapezoidal waveform contains a fundamental frequency and additional harmonics.

These harmonics can influence\:

- Torque ripple.
- Current waveform distortion.
- Losses.
- Acoustic noise.

The transcript describes prototypes studied by Chen and Nilson, in which the magnets and stator were kept the same while coil pitch was changed. Their measured back EMF showed that shorter coil pitches narrowed the flat top.

**Important takeaway\:** Back EMF shape is influenced by both magnet geometry and winding design.

---

## 8\. Why Real Back EMF Is Not a Perfect Trapezoid or Sine Wave

The ideal waveforms are mathematical models. Real motors contain manufacturing and electromagnetic effects that change the waveform.

### 8.1 Non-instantaneous magnetic field reversal

In an ideal model, the magnetic field reverses instantly at the boundary between north and south poles.

In a real motor, the field changes gradually.

Therefore, the corners of the ideal trapezoidal back EMF become rounded.

### 8.2 Stator slots and coil distribution

Real stator windings are placed in slots.

As a magnet pole edge passes individual coils, their voltages change at slightly different rotor positions.

This can produce small steps or irregularities in the back EMF waveform.

### 8.3 Skewing

Skew means slightly tilting the rotor magnets or stator slots relative to the motor axis.

[![Vibration characteristics of electric drive system considering rotor-step skewing - Dong Guo, Dongning Huang, Shuaishuai Ge, Yawen Wang, Qiping Shen, 2024](https://images.openai.com/static-rsc-4/T7Y_aEPjTroc7TnT4ytFGvO46LRIUG7xfKbhF8FXLMyfPIHY0IrliMN197QarVuWB2bKOKoqri51hIs7qsyStJyCHkK5p9CJXtd2ls_xOpXXGDiI3jNJBqXsqwmoIIZTvUgYFgKHgkxepddJYKFcqud_jxWdVF7bosqfFnTbuai3VJX9KRk4rYGsBnraqFWg?purpose=fullsize)](https://journals.sagepub.com/doi/10.1177/09544070231190975)

Skewing can help smooth waveform variations caused by slotting and reduce certain torque ripple components.

### 8.4 Slot opening effects

The openings of stator slots affect the air-gap magnetic field.

They can introduce small variations or ripple in regions that would otherwise be flat.

### 8.5 Experimental measurements

The transcript refers to measurements by Lu, Zhang and Chu on a BLDC motor at 1,300 RPM.

Their measured back EMF did not match the ideal trapezoid with a perfectly flat 120° top.

This demonstrates an important engineering principle\:

**An ideal waveform is a useful reference, but actual motor performance must be evaluated using measurements or validated simulations.**

---

## 9\. Phase Voltage vs Line-to-Line Voltage

This is one of the most important measurement concepts in the video.

A three-phase motor can be measured in different ways. The measured waveform depends on which terminals are used.

### 9.1 Star (Y) connection

In a Y-connected motor, one end of each phase winding connects to a common neutral point.

The three windings are\:

- Phase A
- Phase B
- Phase C

[![Motor Constants KV, Kt, Ke, Km explained  – source robotics](https://images.openai.com/static-rsc-4/nL2BtXeaTf7YXG6Jn1uD2VJmuDByik5Dza-AsBX7pZOgfmaLR0zx9TKUSmGQ-qZEVabyXNmy9Dih_pVj_Sgj7b0_p1vvKfc5X2Xu6d6d7iwy-VCOtTR1sPCPxBNZP_uhiIQI9xdRc8l3mT-okATFxjcsSvWbw9dHjvAfRhQWFeq32oWefGw6w1YBJyJwvrLV?purpose=fullsize)](https://source-robotics.com/blogs/blog/motor-constants-kv-kt-ke-km-explained?srsltid=AfmBOoqr5KlcYvLgc_ulbVJVnfJDdsJ2HYf9uSxK9IGgzffnvSdXvjzs)

If the neutral point is accessible, we can measure each phase voltage relative to neutral.

$$
V_{AN}=V_A-V_N
$$

$$
V_{BN}=V_B-V_N
$$

$$
V_{CN}=V_C-V_N
$$

These are phase-to-neutral voltages.

### 9.2 Line-to-line voltage

Most motors do not bring the neutral point outside the motor.

Instead, voltage is measured between two phase terminals.

For example\:

$$
\boxed{V_{AB}=V_A-V_B}
$$

Similarly\:

$$
V_{BC}=V_B-V_C
$$

$$
V_{CA}=V_C-V_A
$$

[![상전압과 선간전압 차이점 이해하기](https://images.openai.com/static-rsc-4/UxM6v0xpR-jS3RXkduvXbw1Jk-clTsEBziw2HjdZwbbUQCKqNdJT8nLCjBHUs2xNEjghBY3XM-fZdSldqys0DyUaCV3RbeoA-7GC2saGVOuWrJVdL-mHG5E_9UfENT1DvdOxpNXMLlS52IjfLRTTK4ZfdwtgObASsBTe-mYYyCFvx8WLUC00LwRHDixFgLKT?purpose=fullsize)](https://loofi93.tistory.com/44)

### 9.3 Why does the waveform change?

The three phase waveforms are separated by 120 electrical degrees.

When phase A is measured relative to neutral, its waveform has its own shape.

When phase B is subtracted from phase A, the resulting line-to-line waveform can have a different shape.

In the idealized trapezoidal example from the transcript\:

- A phase has a 120° flat region.
- B is shifted by 120°.
- Subtracting B from A changes the waveform.
- The overlapping flat region becomes 60°.

[![BLDC모터 수학적 분석](https://images.openai.com/static-rsc-4/iOYyvxkl6jjGQhlq5J1Pgvv_ic7Unkayigs5N51AayuBOteQQWBsL0DhlzbjKnrNdoY9H4YVE5fBLAuZ52V8ZcbkDM2Gb9-sbP1gtkYZIHCMyzyQtAva7UdhOPq72Txz1g0eon0owHT-zCrWzZltbpDvJfGsxqaXiyfLluBPD0ohrr3u7rAUdhdBU9xcrScb?purpose=fullsize)](https://ericlab.tistory.com/5)

**Important\:** A waveform that appears sinusoidal when measured line-to-line does not necessarily prove that each individual phase voltage is sinusoidal.

### 9.4 Third harmonic cancellation

A three-phase waveform may contain harmonic components.

The third harmonic has three times the fundamental frequency.

If the fundamental phase displacement is 120°\:

$$
3\times120^\circ=360^\circ
$$

A 360° displacement is equivalent to zero displacement.

Therefore, the third harmonics of all three phase voltages are in phase with each other.

When one phase is subtracted from another\:

$$
V_{AB}=V_A-V_B
$$

The common third-harmonic component cancels.

This means that third-harmonic content present in phase-to-neutral voltage may not be visible in line-to-line voltage.

**Practical lesson\:** Always check whether a motor datasheet specifies phase-to-neutral back EMF or line-to-line back EMF.

---

## 10\. Open-Circuit Back EMF vs Driven Motor Voltage

### 10.1 Open-circuit back EMF measurement

To measure the motor's generated back EMF\:

1. Disconnect the inverter from the motor.
2. Spin the shaft using an external motor.
3. Leave the motor terminals open.
4. Measure the generated voltage.
5. Record the waveform and rotational speed.

[![Back-emf, Counter electromotive force, Back-emf constant | NIDEC CORPORATION](https://images.openai.com/static-rsc-4/QkN-e8jsh5Ltq26RogrQu4yy-E6ZAwZVkVAbmhjUY20ETgjiZWIYzjgx98eG7CaaomBZ_0YamH85BC4SFbDrtSt42s6kERzbZk9-Gf16lEqhnuwQ7fCXiOWpQWdP6491fFLgw3s5fac7rnqw7JL1Hskm8dz0DIIgfRp4X5lyqJHnfIOuKH1IapiCoVXzzOzT?purpose=fullsize)](https://www.nidec.com/en/technology/motor/glossary/item/back-emf/)

With no current flowing, the measured voltage is approximately the generated back EMF, subject to measurement and connection details.

### 10.2 Voltage when the inverter is connected

When the inverter drives the motor, the terminal voltage is not simply the open-circuit back EMF.

The winding resistance, winding inductance and applied inverter voltage all affect the terminal behaviour.

For a simplified phase model\:

$$
\boxed{v=Ri+L\frac{di}{dt}+e}
$$

Where\:

- $v$ \= phase terminal voltage relative to the chosen reference.
- $R$ \= phase winding resistance.
- $i$ \= phase current.
- $L$ \= phase inductance in a simplified model.
- $e$ \= back EMF.

For a more complete motor model, mutual inductance and rotor-position-dependent effects may also need to be included.

The inverter additionally produces switching waveforms.

Therefore, an oscilloscope measurement with the inverter connected may contain\:

- PWM switching.
- Voltage drops across the winding.
- Inductive voltage.
- Back EMF.

**Measurement rule\:** Know exactly whether you are observing phase voltage, line-to-line voltage, phase current or open-circuit back EMF.

---

## 11\. Six-Step Commutation and Trapezoidal Back EMF

### 11.1 What is six-step commutation?

Six-step commutation is a common method of driving a three-phase BLDC motor.

At a given time, current flows into one phase and out of another phase, while the third phase is not actively driven in the idealized conduction pattern.

[![SLVAEG3 Application brief | TI.com](https://images.openai.com/static-rsc-4/evqA8ETx6UWZlRfzpqYteimtatnfi_zqNxwMP7Usa6Nh_uxOAegbQyrk0mEyh6q7HE_G0gW34M5erKqFGv4qOLMcl8sVRjT21Gr-D3d3uEse3MhxeZxeSO1ILsTUMzGwYPq0Fc_Ek35QJnmhGmhQtQGm8cCXjJw_U25F4-nHIgZjRDhF9jAcn024_ACYrUNg?purpose=fullsize)](https://www.ti.com/document-viewer/lit/html/slvaeg3)

The current path changes every 60 electrical degrees.

There are six switching states in one electrical cycle.

### 11.2 Example from the transcript

During one 60° interval\:

- Phase A has positive back EMF.
- Phase B has negative back EMF.
- Phase C contributes no current in the idealized example.
- Current flows into A and out of B.

Let\:

- $E$ \= magnitude of the flat-top back EMF.
- $I$ \= magnitude of the phase current.

The instantaneous electromagnetic power converted is\:

$$
P=e_Ai_A+e_Bi_B+e_Ci_C
$$

For the stated idealized conditions\:

$$
P=EI+(-E)(-I)+0
$$

$$
\boxed{P=2EI}
$$

The two products are positive because both voltage and current are negative in phase B.

### 11.3 Relationship between power and torque

Mechanical power is\:

$$
\boxed{P=T\omega_m}
$$

Where\:

- $P$ \= mechanical power in watts.
- $T$ \= torque in newton-metres.
- $\omega_m$ \= mechanical angular speed in rad/s.

Therefore\:

$$
\boxed{T=\frac{P}{\omega_m}}
$$

At constant speed, constant converted power corresponds to constant torque.

In the idealized trapezoidal back EMF and block-current example, six-step commutation keeps the power approximately constant as the conducting phase pair changes.

### 11.4 Why can torque ripple still occur in a real motor?

The ideal analysis assumes current can change instantly from one phase pair to another.

Real motor windings have inductance.

Inductance opposes sudden current changes\:

$$
v_L=L\frac{di}{dt}
$$

Therefore, the phase currents cannot change instantaneously.

This creates a transition period during commutation, which can cause torque variation.

This effect is called\:

(Commutation torque ripple)

It can cause\:

- Speed fluctuation.
- Mechanical vibration.
- Acoustic noise.
- Less smooth motor operation.

---

## 12\. Sinusoidal Back EMF with Block-Shaped Current

Now consider a motor with sinusoidal back EMF but driven using 120° block-shaped current.

[![Common industrial motors and how to drive them](https://images.openai.com/static-rsc-4/sr4MPYr08UDhrO7lC7b0dkfIG9HNCI-3qBUsD-q_UOWdlFYPib0wHuLEzmGQF333vfY_7Hy3y48eDavH1-vNCYGWEVm8_d9DSCYkn0NkKhBAT5DMhQAYIHyWLuk6KEd9Q25zLAc64in20v8_VM0xtIAFcKuOxqcPzC8tFhmtT71YItafn8CC3IIqqPeFvWcP?purpose=fullsize)](https://www.avnet.com/americas/resources/article/common-industrial-motors-and-how-to-drive-them/)

Even when the same two phases conduct, their back EMF values continue changing with rotor position.

The phase current remains approximately constant during the conduction interval, but the voltage changes.

Since\:

$$
P=e_Ai_A+e_Bi_B+e_Ci_C
$$

The total power changes as the rotor turns.

At constant mechanical speed\:

$$
T=\frac{P}{\omega_m}
$$

Therefore, torque also varies.

**Conclusion\:** Sinusoidal back EMF combined with block-shaped current can produce torque ripple.

This demonstrates that the back EMF waveform alone does not determine torque smoothness. The current waveform also matters.

---

## 13\. Sinusoidal Back EMF with Sinusoidal Current

This is the idealized operating condition associated with sinusoidal motor control and FOC.

[![FAQ: What is sinusoidal back EMF with sinusoidal current?](https://images.openai.com/static-rsc-4/zI764dsUV5o8dAmhHz8TrzE8G4TSm0S2lbPby0JaKzT73Oa66zfjZe21CoHCyCtVrK15UizLmTxcbm1a84hVgast2EJBuEhBOPxMu_gCauwNFaqXjwO0kaUa8VX5hDr0TttFcBD-to-_8UyH3ol7YSJTTnDwJPt1I9O4X0ySLe0QP9sKmglqjcFFShRSZXHs?purpose=fullsize)](https://www.motioncontroltips.com/faq-sinusoidal-emf-sinusoidal-current/)

### 13.1 Basic principle

When the phase current follows the phase back EMF, their product contributes positive electromagnetic power.

For one phase\:

$$
e=E_{max}\sin\theta
$$

$$
i=I_{max}\sin\theta
$$

Multiplying\:

$$
p=E_{max}I_{max}\sin^2\theta
$$

The instantaneous power of one phase rises and falls.

However, in a balanced three-phase system, the three phase powers add together.

### 13.2 Why does total power become constant?

The three phase currents and voltages are separated by 120 electrical degrees.

The total power is proportional to\:

$$
\sin^2\theta+
\sin^2(\theta-120^\circ)+
\sin^2(\theta+120^\circ)
$$

For balanced sinusoidal waveforms\:

$$
\boxed{
\sin^2\theta+
\sin^2(\theta-120^\circ)+
\sin^2(\theta+120^\circ)=\frac32
}
$$

Therefore, the total electromagnetic power is constant in the idealized case.

At constant speed, constant power means constant torque.

### 13.3 Important conditions

For this ideal result\:

- Back EMF should be sinusoidal.
- Current should be sinusoidal.
- Current should have the appropriate phase relationship with back EMF.
- The three-phase system should be balanced.
- The analysis assumes ideal waveforms and ignores practical losses and imperfections.

**Key takeaway\:** Matching sinusoidal current with sinusoidal back EMF can produce smooth, nearly constant torque.

---

## 14\. Trapezoidal Back EMF with Sinusoidal Current

The transcript also examines the opposite combination.

Here\:

- The motor has trapezoidal back EMF.
- The controller supplies sinusoidal current.
- The current is aligned with the fundamental component of the back EMF.

[![Field Oriented Control of Brushless DC Motors](https://images.openai.com/static-rsc-4/XzCUTAvke7Go-JcerNo9zDV9Scq_SbviOQX01qhi5NtZFCKMWhUSYt5jrCPtbRlnIiG2_mvjYn1kWUjPd7TwzZHJLQS2bgBokpHONCzTpuMsPuKpqzrQbRFRyDYg8gQQVYfo7uw4oH1HdGDq1xJliWqnbL5hfqRSHoDSu6DARSfl97unsJdHVp9ctoRXNEsy?purpose=fullsize)](https://www.powersystemsdesign.com/articles/field-oriented-control-of-brushless-dc-motors/30/19990)

### 14.1 Why does torque ripple occur?

A trapezoidal waveform contains a fundamental sinusoidal component plus higher-order harmonics.

When sinusoidal current interacts with this back EMF\:

- The fundamental component contributes average torque.
- The harmonic components produce additional variations in instantaneous power.
- The three-phase products do not necessarily add up to a constant.

The result is positive average torque but also torque ripple.

In the idealized example described in the transcript, the dominant ripple occurs six times per electrical cycle.

### 14.2 Can current shaping reduce this ripple?

Yes.

The current waveform can be modified to compensate for the harmonic components of the back EMF.

However, the optimal current shape depends on the motor design and control objectives.

**Important\:** Positive average torque does not automatically mean that the drive has achieved low torque ripple, low losses and low acoustic noise.

---

## 15\. Field-Oriented Control (FOC)

### 15.1 What is FOC?

Field-Oriented Control is an advanced method of controlling three-phase AC motors, including PMSM and BLDC motors.

It controls motor current by transforming the three-phase currents into two components\:

- **D-axis current ($I_d$\)\:** Controls the component of current along the rotor magnetic field.
- **Q-axis current ($I_q$\)\:** Controls the component perpendicular to the rotor magnetic field and is primarily responsible for producing torque in a surface-mounted PMSM.

[![Motor Control Algorithms | Renesas 瑞萨电子](https://images.openai.com/static-rsc-4/_rJvMScH51n8PhQwiLRC5MhQXr19iDGQANG3FsHRmx5BMCKkmz8ZKIlFYGvms2KHiTDxMUCfzKlVeHTDhvlAVPbe5xacyBI208OBGwxYHi06gQL0IdA4MCBEBDnHlO2ziNe0d3dA4F_m-2fXALKXzCYlmO59dF-qQZ144q2C420xlM-1rRLUpsEMIZ3U9qUL?purpose=fullsize)](https://www.renesas.cn/zh/key-technologies/motor-control/motor-algorithms)

### 15.2 Why are D and Q axes used?

The stator currents are originally represented in three stationary phases\:

$$
I_A,\ I_B,\ I_C
$$

These currents are sinusoidal and continuously change with time.

FOC transforms them into a rotating reference frame that follows the rotor.

In this rotating frame, balanced sinusoidal currents can be represented as approximately constant values during steady operation.

This makes motor control easier.

### 15.3 Clarke transformation

The Clarke transformation converts three-phase stationary currents into two-axis stationary components.

$$
I_A,I_B,I_C\rightarrow I_\alpha,I_\beta
$$

For a balanced three-phase system\:

$$
I_A+I_B+I_C=0
$$

A common amplitude-invariant form is\:

$$
I_\alpha=I_A
$$

$$
I_\beta=\frac{I_A+2I_B}{\sqrt3}
$$

The exact scaling depends on the transformation convention.

### 15.4 Park transformation

The Park transformation converts stationary $\alpha$\-$\beta$ components into rotating D-Q components.

$$
I_\alpha,I_\beta\rightarrow I_d,I_q
$$

One common convention is\:

$$
I_d=I_\alpha\cos\theta_e+I_\beta\sin\theta_e
$$

$$
I_q=-I_\alpha\sin\theta_e+I_\beta\cos\theta_e
$$

Where\:

- $\theta_e$ \= estimated or measured rotor electrical angle.
- $I_d$ \= direct-axis current.
- $I_q$ \= quadrature-axis current.

### 15.5 Torque production

For a PMSM, a commonly used torque equation is\:

$$
\boxed{
T_e=\frac32p[\lambda_m I_q+(L_d-L_q)I_dI_q]
}
$$

Where\:

- $T_e$ \= electromagnetic torque.
- $p$ \= number of pole pairs.
- $\lambda_m$ \= permanent magnet flux linkage.
- $L_d$ \= D-axis inductance.
- $L_q$ \= Q-axis inductance.
- $I_d,I_q$ \= D-Q currents.

For a surface-mounted PMSM, approximately\:

$$
L_d=L_q
$$

Therefore\:

$$
\boxed{T_e=\frac32p\lambda_m I_q}
$$

This shows why Q-axis current is the primary torque-producing current in this motor type.

### 15.6 Basic FOC operation

1. Measure the three-phase motor currents.
2. Convert them using the Clarke transformation.
3. Obtain the rotor electrical angle.
4. Apply the Park transformation.
5. Compare measured $I_d$ and $I_q$ with their reference values.
6. Use current controllers, commonly PI controllers, to generate voltage commands.
7. Transform the voltage commands back into three-phase quantities.
8. Use PWM or space-vector PWM to control the inverter.
9. Repeat the process continuously.

[![Field‐oriented vector control scheme of PMSM | Download Scientific Diagram](https://images.openai.com/static-rsc-4/nQ3KmwZXy_-NeHsk6Yjqkv4F4BUiPouH3eQU2wU359xw9Cp46AJRBVj1jd6ojHC2nteAEnADy4HRiJLpTFjSv3T-VZo-sEkIPKUvOa5AdLSpyJdfl7RZKVtvwtPtARQK50-jHeXBLKhUGRhEF1CpIjcVXWmYKwmDXRUypY2Z1PJvUC0VRGminH7qXl9LiGIP?purpose=fullsize)](https://www.researchgate.net/figure/Field-oriented-vector-control-scheme-of-PMSM_fig1_326817266)

**Most important concept\:** FOC requires an accurate rotor electrical angle because the D-Q reference frame must remain aligned with the rotor magnetic field.

---

## 16\. Sensor-Based vs Sensorless FOC

The transcript explains that FOC can operate with either measured rotor position or estimated rotor position.

### 16.1 Sensor-based FOC

In sensor-based control, the controller receives rotor-position information from a physical sensor.

Common position sensors include\:

- Hall-effect sensors.
- Incremental encoders.
- Absolute encoders.
- Resolvers.

The controller uses this information to calculate the rotor electrical angle.

### 16.2 Sensorless FOC

In sensorless FOC, the controller estimates rotor position using electrical measurements and a mathematical motor model.

Common information used includes\:

- Phase currents.
- Terminal voltages.
- Back EMF.
- Motor resistance.
- Motor inductance.
- Rotor speed estimates.

[![Sensorless Speed Control with Initial Rotor Position Estimation for Surface Mounted Permanent Magnet Synchronous Motor Drive in Electric Vehicles](https://images.openai.com/static-rsc-4/MOL48xoA7Wcq4XlMKMFmLAtQaSknOiaybaiUthqjRgCqR_hmcESCGtlSmbYE5nH6wstRr06xYdjV1xlA7pKp3pEgJT7UDGnc_ml6yfl8seXxyNaJjT6QmweHK2sct5PZfT95UE-NureC0O5i5FdPIDi9Qm__lcf-oQ9Xg0Qsm96BmBDi44Xi6sC3HRcVFK_n?purpose=fullsize)](https://www.mdpi.com/1996-1073/8/10/11030)

### 16.3 Why is back EMF useful?

The rotor magnets generate back EMF when the rotor moves.

Its voltage and phase information contain information about rotor position and speed.

A sensorless controller can use this information to estimate the rotor angle.

However, back-EMF-based estimation becomes difficult at very low speeds and at standstill because\:

$$
\boxed{E\propto\omega}
$$

When rotor speed approaches zero\:

$$
E\rightarrow0
$$

Therefore, there is little or no back EMF available for position estimation.

Sensorless systems may use startup alignment, open-loop acceleration or other estimation methods before transitioning to back-EMF-based estimation.

## 17\. Understanding the Failed Motor Startup

This is one of the most important demonstrations in the video.

The motor was being controlled with a sine-like phase current, but the shaft did not rotate.

A current probe still showed a sinusoidal current waveform.

### 17.1 What happened?

The controller initially regulated current at a set electrical frequency.

However, the rotor did not successfully follow the rotating magnetic field.

The controller had not yet switched to the estimated rotor angle.

The rotor fell behind and eventually stopped.

The current continued flowing until the protection system stopped the drive.

[![DRV10974: Questions for DRV10974 failed to startup issue - Motor drivers forum - Motor drivers - TI E2E support forums](https://images.openai.com/static-rsc-4/BRsB1nFizKUALloKCPT7JweBtCn3EsidgqpAFSQ2NQMAHMkITwlPC-3Zeh256jNmyiIZkFwdSUkeCMxbPZkPMUfvZuyTolF16GnQnhWsj_WH0-Zsu61SqFt3TVQtxRfrsUeIS_xD1WSfHlF031EnMweOsxNz4M6GJx-B5JqnQrYgjx8YJq2IxUsOC27jp3gu?purpose=fullsize)](https://e2e.ti.com/support/motor-drivers-group/motor-drivers/f/motor-drivers-forum/838553/drv10974-questions-for-drv10974-failed-to-startup-issue)

### 17.2 Why did the current waveform remain sinusoidal?

Because the controller was commanding sinusoidal current at a set frequency.

The current waveform represented what the inverter was producing, not the motor's open-circuit back EMF.

When the rotor was stationary\:

$$
\omega_m=0
$$

Therefore, the permanent magnets did not generate rotational back EMF.

$$
\boxed{E=0\quad\text{at standstill}}
$$

The current probe could still detect phase current because current was being driven by the inverter.

### 17.3 The critical distinction

| Measurement | What it tells us |
|--------|--------|
| Phase current | Current flowing through the motor winding |
| Open-circuit back EMF | Voltage generated by rotor motion |
| Phase terminal voltage | Applied and induced electrical behaviour relative to the chosen reference |
| Line-to-line voltage | Voltage difference between two phase terminals |

A sinusoidal current waveform does not prove that the motor has sinusoidal back EMF.

**Key lesson\:** Current waveform and back EMF waveform are different quantities. Never identify a motor's back EMF shape using only a phase-current measurement.

---

## 18\. Comparing Motor Drive Combinations

This table summarizes the four combinations discussed in the transcript.

| Back EMF | Current waveform | Expected torque behaviour in the idealized examples |
|--------|--------|--------|
| Trapezoidal | Block-shaped | Approximately constant torque with ideal six-step commutation |
| Sinusoidal | Block-shaped | Torque ripple |
| Sinusoidal | Sinusoidal | Approximately constant torque when correctly aligned |
| Trapezoidal | Sinusoidal | Positive average torque with harmonic-related ripple |

[![Optionen für das Ansteuern von BLDC-Motoren](https://images.openai.com/static-rsc-4/1iDPZdf8xu8rOvV1hDDGIrU84HMMm5dOpkSAAhpEbpvNiAOmjqSbefAApObXgsn3ipHm4zFL4YfMyMgCxN_rfah8pn2hA7GimOcn9zRCGFm52hEwN7yyFhtfdmAVXr-ADCGF6G0u8yngL3V7zpYDr3edx-rSUSehCUZRIHXBkjQfmGbj1FRua-EL5gTLLt4r?purpose=fullsize)](https://www.elektronikpraxis.de/optionen-fuer-das-ansteuernvon-bldc-motoren-a-9e8b0338036eb9ba20866234a428b679/)

### Important engineering conclusion

The motor name alone does not determine which control method is suitable.

The actual performance depends on\:

1. Back EMF shape.
2. Current waveform.
3. Rotor position information.
4. Current-to-back-EMF phase relationship.
5. Motor inductance and resistance.
6. Switching and commutation behaviour.
7. Control algorithm.

---

## 19\. Motor Selection: What Should You Check Before Buying?

The transcript gives a useful checklist for selecting a BLDC or PMSM motor.

### 19.1 Back EMF waveform

Check whether the datasheet provides\:

- Trapezoidal back EMF.
- Sinusoidal back EMF.
- A measured waveform.
- A simulation waveform.

Do not rely only on the motor's product label.

### 19.2 Phase or line-to-line measurement

Confirm whether the specified back EMF is\:

- Phase-to-neutral.
- Line-to-line.

These measurements are not necessarily identical in waveform or magnitude.

### 19.3 Peak or RMS value

A voltage specification can be given as peak, peak-to-peak or RMS.

For a sinusoidal voltage\:

$$
\boxed{V_{RMS}=\frac{V_{peak}}{\sqrt2}}
$$

And\:

$$
V_{peak-to-peak}=2V_{peak}
$$

Do not compare values without checking their measurement definitions.

For trapezoidal waveforms, the RMS value must be calculated using the actual waveform rather than automatically applying the sinusoidal formula.

### 19.4 Rated speed

Back EMF is proportional to rotational speed, assuming the same motor operating conditions.

$$
\boxed{E\propto\omega_m}
$$

A back EMF value without its corresponding RPM is incomplete for meaningful comparison.

### 19.5 Rotor position sensing

Find out whether the controller uses\:

- Hall sensors.
- Encoder.
- Resolver.
- Sensorless estimation.

This matters particularly for startup, low-speed control and position accuracy.

### 19.6 Torque ripple and losses

When comparing drive methods, compare them at the same\:

- Torque.
- Speed.
- Operating temperature.
- DC bus voltage, where relevant.

The transcript emphasizes that matching peak current alone is insufficient.

Block-shaped and sinusoidal currents with the same peak current can have different RMS values.

For a periodic current\:

$$
I_{RMS}=\sqrt{\frac1T\int_0^T i^2(t)\,dt}
$$

Copper loss is approximately\:

$$
\boxed{P_{Cu}=I_{RMS}^2R}
$$

For a balanced three-phase winding, the total copper loss depends on the RMS current in each phase and the winding resistance.

**Important\:** Two current waveforms with equal peaks can produce different heating because their RMS values differ.

---

## 20\. Complete Technical Comparison: BLDC vs PMSM vs FOC

| Parameter | Traditional BLDC | Traditional PMSM | FOC-controlled motor |
|--------|--------|--------|--------|
| Motor construction | Permanent magnet rotor, three-phase stator | Permanent magnet rotor, three-phase stator | Can be either BLDC-labelled or PMSM-labelled |
| Typical back EMF | Trapezoidal | Sinusoidal | Depends on motor design |
| Typical current | Block-shaped | Sinusoidal | Usually controlled in a rotor-oriented D-Q frame |
| Typical control | Six-step | Sinusoidal control | D-Q current control |
| Rotor position | Hall sensors or sensorless methods | Encoder, resolver or sensorless methods | Measured or estimated |
| Torque ripple | Depends on motor and drive | Depends on motor and drive | Can be reduced with suitable control |
| Main distinction | Conventional waveform/drive convention | Conventional waveform/drive convention | Control technique |

**Remember\:** FOC is a control method, not a motor construction type. A BLDC-labelled motor can be operated with FOC.

---

# 21\. Important Equations - Quick Revision

| Topic | Equation |
|--------|--------|
| Synchronous speed | $n_s=60f_e/p$ |
| Electrical angle | $\theta_e=p\theta_m$ |
| Faraday's law | $e=-d\lambda/dt$ |
| Rotating back EMF | $e=-\omega_e(d\lambda/d\theta_e)$ |
| Sinusoidal flux linkage | $\lambda=\lambda_{max}\sin\theta_e$ |
| Sinusoidal back EMF | $e=-\omega_e\lambda_{max}\cos\theta_e$ |
| Electrical power | $P=e_Ai_A+e_Bi_B+e_Ci_C$ |
| Mechanical power | $P=T\omega_m$ |
| Torque | $T=P/\omega_m$ |
| Inductor voltage | $v_L=L(di/dt)$ |
| Sinusoidal RMS voltage | $V_{RMS}=V_{peak}/\sqrt2$ |
| Copper loss | $P_{Cu}=I_{RMS}^2R$ |
| FOC torque equation | $T_e=\frac32p[\lambda_m I_q+(L_d-L_q)I_dI_q]$ |
| Surface PMSM torque | $T_e=\frac32p\lambda_m I_q$ |

---

# 22\. Practical Embedded Systems Connection: Implementing FOC on an STM32

The video concludes by mentioning an STM32-based sensorless FOC implementation. This is particularly useful when studying motor control in embedded firmware.

[![P-NUCLEO-IHM002 STM32 NucleoパックFOC - STMicro | Mouser](https://images.openai.com/static-rsc-4/wUkxu1cunAQGVMU4VLcxrxWCzkpAtj9xp4hgJ17kkQL3zncL5QKXPI4i9mRdTrNYaTQK2aE4dQIta7OkfOuSemOFOwfAHtyzLCOkqIu1fn410vhl6KNFEKuVyp9pfZQcRVjXEIVgVDz4sewl7STQOMnM6Pw62_K6Kuq-KrZCeZyhMdhnr3IHJRPNHzuCSPqe?purpose=fullsize)](https://www.mouser.jp/new/stmicroelectronics/stm-p-nucleo-ihm002/)

A practical FOC system generally contains these hardware and firmware blocks\:

| Hardware / firmware block | Purpose |
|--------|--------|
| STM32 MCU | Runs motor-control algorithm |
| Three-phase inverter | Supplies controlled power to motor |
| Gate driver | Drives MOSFET gates |
| Current sensors | Measure motor phase currents |
| DC bus voltage sensing | Monitors inverter supply |
| Rotor position sensor or estimator | Provides electrical angle |
| PWM timer | Generates switching signals |
| ADC | Samples current and voltage |
| Protection system | Detects overcurrent, undervoltage and faults |

### 22.1 Firmware execution sequence

A simplified FOC control loop\:

```text
Start motor controller
       |
       v
Initialize clocks, ADC, PWM and GPIO
       |
       v
Read phase currents
       |
       v
Clarke Transformation
       |
       v
Obtain rotor electrical angle
       |
       v
Park Transformation
       |
       v
Calculate Id and Iq errors
       |
       v
Run PI current controllers
       |
       v
Inverse Park Transformation
       |
       v
Space Vector PWM / PWM generation
       |
       v
Update inverter switching
       |
       v
Repeat control loop
```

### 22.2 STM32 peripherals involved

- **Timers\:** PWM generation and synchronized triggering.
- **ADC\:** Phase-current and DC-bus measurements.
- **DMA\:** Efficient ADC data transfer.
- **GPIO\:** Driver enable and fault signals.
- **Interrupts\:** Time-critical control-loop execution.
- **UART\:** Debugging and motor telemetry.

**Practical takeaway\:** FOC is a combination of motor physics, control theory, signal processing and real-time embedded firmware.

---

# 23\. Viva and Interview Questions

**Q1. What is the main difference between BLDC and PMSM motors?**

Conventionally, BLDC motors are associated with trapezoidal back EMF and block current, while PMSM motors are associated with sinusoidal back EMF and sinusoidal current.

**Q2. Can a BLDC motor run using FOC?**

Yes. FOC is a control method and can be applied to a BLDC-labelled permanent magnet motor.

**Q3. What is back EMF?**

It is the voltage induced in a motor winding due to relative motion between the rotor magnetic field and stator winding.

**Q4. Which law explains back EMF generation?**

Faraday's law of electromagnetic induction.

**Q5. Why does back EMF become zero at standstill?**

Because the rotor is not moving, so the flux linkage does not change with time.

**Q6. What determines the back EMF waveform?**

Magnet geometry, air-gap magnetic field distribution, winding distribution and coil pitch.

**Q7. What is coil pitch?**

It is the separation between the two sides of a coil, measured in electrical or mechanical degrees according to the specified convention.

**Q8. What is the effect of short-pitch winding?**

It can narrow the trapezoidal flat region and reduce selected harmonic components.

**Q9. Why does a real motor not generate a perfect trapezoidal waveform?**

Because of air-gap field variation, stator slots, coil distribution, skewing and other practical effects.

**Q10. What is the difference between phase voltage and line-to-line voltage?**

Phase voltage is measured between a phase and neutral. Line-to-line voltage is measured between two phase terminals.

**Q11. Why can third harmonics disappear in line-to-line measurement?**

The third harmonics of balanced three-phase phase voltages are in phase, so they cancel when one phase is subtracted from another.

**Q12. What is six-step commutation?**

It is a motor-driving method that changes the conducting phase pair every 60 electrical degrees.

**Q13. What is commutation torque ripple?**

Torque variation caused partly by the inability of inductive motor currents to change instantaneously during phase commutation.

**Q14. Why can sinusoidal current produce torque ripple in a BLDC motor?**

Because the trapezoidal back EMF contains harmonics that interact with the sinusoidal current.

**Q15. What is FOC?**

A motor-control technique that transforms three-phase currents into a rotor-oriented D-Q reference frame and independently controls the current components.

**Q16. What is the function of D-axis current?**

It controls the current component aligned with the rotor magnetic field.

**Q17. What is the function of Q-axis current?**

It primarily produces torque in a surface-mounted PMSM.

**Q18. Why does FOC require rotor position information?**

Because the Park transformation needs the rotor electrical angle to align the D-Q reference frame with the rotor magnetic field.

**Q19. What is sensorless FOC?**

FOC in which rotor position is estimated using electrical measurements and a motor model instead of a physical position sensor.

**Q20. Why is sensorless operation difficult at zero speed?**

Because back EMF is proportional to rotational speed and becomes zero at standstill.

**Q21. Can a sinusoidal phase current prove that a motor has sinusoidal back EMF?**

No. The current is determined by the controller and operating condition, while back EMF is generated by rotor motion and motor construction.

**Q22. Why should RMS current be considered when comparing motor drives?**

Because copper heating depends on RMS current squared, not simply peak current.

---

# 24\. Final Conceptual Summary

**The complete relationship**

**Magnet geometry + Winding design**

Determine magnetic flux distribution and flux linkage

**Back EMF waveform**

Trapezoidal, sinusoidal or a practical non-ideal waveform

**Controller + Current waveform**

Six-step, sinusoidal control or FOC

**Motor performance**

Torque, torque ripple, efficiency, heating and noise

The most important lessons from this transcript are\:

1. BLDC and PMSM are both permanent magnet synchronous motors.
2. Back EMF is determined by the rate of change of flux linkage.
3. Magnet geometry and winding design determine the generated waveform.
4. Phase voltage and line-to-line voltage can have different waveforms.
5. The current waveform does not tell you the motor's back EMF waveform.
6. Six-step commutation is traditionally associated with trapezoidal back EMF.
7. FOC controls current in the D-Q reference frame.
8. Sensorless FOC estimates rotor position rather than measuring it directly.
9. Back-EMF-based sensorless estimation is difficult at standstill.
10. Motor selection should consider waveform, speed, voltage measurement definition, position sensing and operating performance.

---

## 25\. Self-Assessment Checklist

**Motor-control learning progress**

# %

of  concepts completed

[Reset checklist]

**Suggested next practical step\:** Study the Clarke transformation, Park transformation, PI current controllers and SVPWM in detail, then implement a basic FOC current-control loop using an STM32 development board and a suitable three-phase motor driver.

fileciteturn4file0



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)