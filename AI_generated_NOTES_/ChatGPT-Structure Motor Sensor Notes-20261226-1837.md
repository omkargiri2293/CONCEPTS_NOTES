# Structure Motor Sensor Notes

**User:** Anonymous  
**Created:** 12/26/2026 18:34:04  
**Updated:** 12/26/2026 18:36:21  
**Exported:** 12/26/2026 18:37:52  
**Link:** [https://chatgpt.com/c/6b2fbb43-76d4-83ec-a2c4-8e0a064edd47](https://chatgpt.com/c/6b2fbb43-76d4-83ec-a2c4-8e0a064edd47)  

## Response:
12/26/2026, 6:34:24 PM · gpt-6

(Embedded systems study notes) (Detailed technical guide)

# Motor Position Sensors: Hall Sensors, Encoders &amp; Resolvers

Detailed, structured notes for Embedded Systems, Motor Control, PMSM, BLDC and Field-Oriented Control (FOC).

[![Motor-Resolver erklärt: Wie variable Reluktanz-Rückkopplung die Effizienz bürstenloser Motoren in Elektrofahrzeugen, Drohnen und Robotik maximiert – Yuhang Power](https://images.openai.com/static-rsc-4/WNyHvlkjEMWOQsppORA-Si_4Co3n1pvK8LQ4wyGhqzKSruA8Cl-yMGOgOPRtTuvgd7_kVErk9BfFZyMOeii-v7iBbuqj5puatK4gQdlPUOe9D3t2Dpou5ph3kvu5jx9q53i-HSSCc5-U7A6flAVHc5oTJdM-kvo5eEZPCxF2YtUCiFIofnIejTSUkU4wffur?purpose=fullsize)](https://www.yuhangmotor.com/de/motor-resolvers-explained-how-variable-reluctance-feedback-maximizes-brushless-motor-efficiency-in-evs-drones-and-robotics.html)

## 1\. Introduction

Motor control systems need information about the rotor's position, direction and speed to control motor torque accurately.

Three commonly used rotor-position sensors are\:

1. Hall-effect sensors
2. Rotary encoders
3. Resolvers

Each sensor measures rotor position differently and has different advantages in terms of resolution, accuracy, operating environment, cost and complexity.

### Why is rotor position important?

In a motor controller, the MCU needs to know the rotor's angular position to determine how the stator windings should be energized.

Position information is particularly important in\:

- Six-step BLDC motor commutation.
- Field-Oriented Control (FOC).
- Electric vehicle traction motors.
- Robotics and servo systems.
- Industrial automation.

### Two fundamental questions when selecting a position sensor

| Parameter | Meaning |
|--------|--------|
| Standstill position detection | Can the sensor determine rotor position when the motor is not moving? |
| Resolution | How finely can the sensor divide one mechanical or electrical revolution? |

**Important distinction\:** Resolution is the smallest measurable position increment. Accuracy is how close the measured position is to the actual position.

---

## 2\. Hall-Effect Sensors
[![ブラシレスモーターとESCのしくみ](https://images.openai.com/static-rsc-4/4WTBQ4mFW8y-fJ_b59E341ig4mKuGqLYP2Sfk6L2nB3Xarj4yl39LxnlZKiQVhym5tih9g2E9K13JWUYnh6l8PAUkgRwpKCb845rzPTBEVbJk14JlbYF7WiDB5ySfF5EepHmWDqHfAU3itxempXWYcB-uzN-R55PVSfdFNBa9yfk09S4zBhBPIIZtwGiGJEf?purpose=fullsize)](https://ja.mfgrobots.com/mfg/it/1007020702.html)

### 2.1 Working principle

Hall sensors are positioned inside a motor, close to the rotor magnets.

They detect the magnetic polarity passing in front of them.

- North pole → logic 1
- South pole → logic 0

A single Hall sensor identifies magnetic polarity, but cannot provide detailed rotor position.

Therefore, BLDC motors commonly use **three Hall sensors** spaced 120 electrical degrees apart.

### 2.2 Electrical angle

One complete electrical cycle represents 360 electrical degrees.

When the rotor moves from one north pole to the next north pole, one electrical cycle is completed.

For a rotor with one north pole and one south pole, one electrical cycle corresponds to one mechanical revolution.

For motors with multiple pole pairs, electrical and mechanical angles differ.

$$
\theta_e=P\theta_m
$$

Where\:

- $\theta_e$ \= electrical angle
- $\theta_m$ \= mechanical angle
- $P$ \= number of pole pairs

### 2.3 Three Hall sensors and six-step commutation

Three Hall sensors produce three digital outputs.

Every 60 electrical degrees, one sensor output changes, producing six valid combinations over one electrical cycle.

Each combination identifies a 60° electrical rotor sector.

| Hall state | Position information |
|--------|--------|
| 3-bit combination | Identifies a rotor sector |
| Sector width | 60 electrical degrees |
| Combinations per electrical cycle | 6 |

[![SLVAEG3 Application brief | TI.com](https://images.openai.com/static-rsc-4/evqA8ETx6UWZlRfzpqYteimtatnfi_zqNxwMP7Usa6Nh_uxOAegbQyrk0mEyh6q7HE_G0gW34M5erKqFGv4qOLMcl8sVRjT21Gr-D3d3uEse3MhxeZxeSO1ILsTUMzGwYPq0Fc_Ek35QJnmhGmhQtQGm8cCXjJw_U25F4-nHIgZjRDhF9jAcn024_ACYrUNg?purpose=fullsize)](https://www.ti.com/document-viewer/lit/html/slvaeg3)

### 2.4 Why are Hall sensors sufficient for six-step control?

Six-step commutation changes the energized motor phases once every 60 electrical degrees.

Hall sensors provide exactly the sector information required for this switching strategy.

They can also detect the rotor sector immediately at standstill.

### 2.5 Limitations in FOC

FOC requires a continuously changing rotor angle to control the current vector smoothly.

Hall sensors only identify a 60° sector.

They cannot determine the exact position inside that sector.

When the motor is running, the controller can\:

1. Measure the time taken by the previous sector.
2. Estimate rotor speed.
3. Interpolate the rotor angle until the next Hall transition.

At startup, however, speed is not yet available.

Assuming the rotor is at the center of the sector can produce an error of up to ±30 electrical degrees.

**Key takeaway\:** Hall sensors are inexpensive and useful for six-step BLDC control, but their coarse position information limits their usefulness for precise FOC.

---

## 3\. Rotary Encoders

An encoder measures shaft rotation and provides finer position information than Hall sensors.

There are two main types\:

- Incremental encoder
- Absolute encoder

### 3.1 Incremental encoder
[![The encoder resolution design principles](https://images.openai.com/static-rsc-4/VBRr9N8tf34aL1JmnsMAGpi1gfUesK0YL02CQKB3qopo9VX9IajzZSb0bASp4lfDM7wf5Q6X1cy3vt55EUFhebAGNi-XiKVQvnvj14abupRJLjtmgM3fA3y0PaSstwTRDfzxUS7Ha1bTmprNbrzrKNIgq0FiNe0py6w7nBhD9NXfwGJ8x93f6Np-QkIWFnY_?purpose=fullsize)](https://www.linkedin.com/pulse/encoder-resolution-design-principles-%E8%83%9C%E8%BE%89-%E4%B8%A5-6wkwc)

**Construction and working**

An incremental optical encoder consists of\:

- A rotating disk connected to the motor shaft.
- Equally spaced slots in the disk.
- A light source.
- Optical detectors.

As the disk rotates\:

- Light passes through a slot.
- The detector receives light.
- An electrical pulse is generated.
- When the disk blocks the light, the output changes.

Counting these pulses provides information about shaft movement.

### 3.2 Quadrature signals: A and B

A single output signal can measure movement, but it cannot independently identify rotation direction.

To determine direction, incremental encoders use two signals\:

- Channel A
- Channel B

These signals have a 90° phase difference.

[![Sensores digitales, codificadores y contadores | Dewesoft](https://images.openai.com/static-rsc-4/81rSU4u7sSMOJV-0n-w77H-9DUAruRw4Hr1LieRHKMki0WvOCJeiEzJBxKlT7THqlxR1hMBH1kP-_XRTeNbriaVSqifppWTeAk6flP8znOsY_hrAecFcjQSvcD9rirb4vnKSzHro7-fYkkJ8CWHHH8kgWzJ84HSvGNFFuBHlKtIk_i5ZvDdf3oOMfHwT7k07?purpose=fullsize)](https://dewesoft.com/es/blog/medicion-de-rpm-con-sensores-digitales-y-contadores)

**Direction detection**

| Signal sequence | Direction |
|--------|--------|
| A rises before B | Counterclockwise |
| B rises before A | Clockwise |

The exact clockwise/counterclockwise convention depends on the encoder's wiring and viewing direction.

### 3.3 PPR versus CPR

These terms are extremely important when configuring MCU timers.

**PPR - Pulses Per Revolution**

Number of output pulses produced by one channel during one mechanical revolution.

**CPR - Counts Per Revolution**

Number of counts obtained by the decoding method.

When using x4 quadrature decoding, the MCU counts\:

- A rising edge
- A falling edge
- B rising edge
- B falling edge

Therefore\:

$$
CPR=4\times PPR
$$

**Example\:**

Suppose an incremental encoder has 1,000 PPR.

$$
CPR=4\times1000=4000
$$

The MCU timer obtains 4,000 counts per revolution if all four edges are counted.

### 3.4 Angular resolution calculation

Angular resolution is\:

$$
\Delta\theta=\frac{360^\circ}{CPR}
$$

For a 1,000 PPR encoder\:

$$
\Delta\theta=\frac{360^\circ}{4000}
$$

$$
\boxed{\Delta\theta=0.09^\circ}
$$

This means each count represents 0.09 mechanical degrees.

**Important datasheet warning\:** CPR can also mean *Cycles Per Revolution*, in which case it may be equivalent to PPR. Never assume the two terms mean the same thing without checking the manufacturer's definition and decoding convention.

### 3.5 Z or index signal

Many incremental encoders also provide a Z signal.

- It generates one pulse per revolution.
- It identifies a reference position.
- It can be used for homing or position calibration.

However, the encoder must rotate past the index position before the reference is available.

### 3.6 Startup problem

Incremental encoders only measure movement.

When power is removed, the controller loses its accumulated position count.

When power returns, it does not automatically know the absolute shaft position.

One possible motor startup procedure is\:

1. Apply current in a fixed direction.
2. Align the rotor's north pole with the applied magnetic field.
3. Establish a known starting reference.
4. Start counting encoder movement.

This process can physically move the shaft.

It is unsuitable for applications where the shaft must remain stationary during startup.

**Key takeaway\:** Incremental encoders offer fine position measurement and direction detection, but they require a reference or homing procedure after startup.

---

## 4\. Absolute Encoders
[![PPT - Sensors PowerPoint Presentation, free download - ID:1946852](https://images.openai.com/static-rsc-4/utOdx9K1w5gmSvVGiR8r_xzp9QTERBt7ajPr1K-RtnQgYNhd5tzdrLB3eiMP_pu_7uDdZQVDmR-1hIs2b9oZxGnwXG9rB_StAQ3TMM486RqJFOcSlCdWtlfbvJUanwj_8Qy3JzAE7dcUE45iKXK6SqZECcwy1Ht-L-n1KnENA8K0reKXHIxPAivWOQ13KHBD?purpose=fullsize)](https://www.slideserve.com/oren/sensors)

### 4.1 Working principle

Unlike incremental encoders, absolute encoders provide a unique digital code for each shaft position.

In a traditional optical absolute encoder\:

- The disk contains multiple tracks.
- Each track represents one binary bit.
- The combination of bits identifies the shaft position.

### 4.2 Resolution and number of tracks

Each additional track doubles the number of possible position codes.

$$
\text{Positions}=2^n
$$

Where $n$ is the number of tracks or bits.

| Bits | Positions per revolution |
|--------|--------|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 8 | 256 |
| 10 | 1,024 |
| 12 | 4,096 |
| 14 | 16,384 |

With three tracks, one revolution is divided into eight distinguishable positions.

### 4.3 Why Gray code is used

Ordinary binary encoding has a problem at position boundaries.

Example\:

$$
011\rightarrow100
$$

All three bits change simultaneously.

In real hardware, these transitions do not happen at exactly the same instant.

If the MCU reads the code during a transition, it may receive an incorrect combination such as 111.

**Solution: Gray code**

Gray code ensures that only one bit changes between adjacent positions.

[![Lecture5 Chapter1- Binary Codes.pdf](https://images.openai.com/static-rsc-4/JQ5NPb2Omt-E_BnKt3q9aQ_Cg4BE-LBq1c_ia3FylTySajTlXBoDeYWgebFiiK-MSgZg5S5Vm5xXCa-GJO63HxTEL74OnrDZYgmGP8NQGKdwRsKFntSdJps8WV4z2kw4bG0fSm0Svd7940-10YdGhKnSiEFdIL2bPNXg7jh5OqERB0--yGZuBZDHZ8FJaaNP?purpose=fullsize)](https://www.slideshare.net/slideshow/lecture5-chapter1-binary-codespdf/254843168)

Advantages\:

- Reduces ambiguity during transitions.
- Prevents large incorrect position jumps caused by multiple simultaneous bit changes.
- Improves reliability when reading position boundaries.

### 4.4 Magnetic absolute encoders

Modern absolute encoders may use\:

- A small magnet mounted at the end of the shaft.
- A magnetic sensor IC that measures the magnetic field direction.

The field direction changes with shaft rotation.

This allows the IC to calculate absolute angular position.

### 4.5 Example: 14-bit magnetic encoder

A 14-bit encoder provides\:

$$
2^{14}=16,384\text{ positions}
$$

Angular resolution\:

$$
\Delta\theta=\frac{360^\circ}{16,384}
$$

$$
\boxed{\Delta\theta\approx0.02197^\circ}
$$

Approximately 0.02° per step.

### 4.6 Resolution versus accuracy

A very important engineering distinction\:

- Resolution tells us the size of the smallest reported increment.
- Accuracy tells us how close the reported angle is to the actual angle.

For example, a 14-bit encoder can report very small increments, but if its magnet is mounted off-center, actual position errors may be significantly larger.

Always check both resolution and accuracy in the datasheet.

**Key takeaway\:** Absolute encoders provide position immediately after power-up, making them suitable for robotics, servo systems and machines that must know their position without moving first.

---

## 5\. Resolver - Position Sensor for Electric Vehicles
[![Rotation angle sensor (resolver) for EV/HEV drive motor - MinebeaMitsumi](https://images.openai.com/static-rsc-4/k6DoOY_CfJ0qfdGgYgNPBKRS0Gk5ENRI-Vb7Yo9qPF33W1RCfUa225AC-_JJ1fjJFXFjK3GMcNjvj-eKJOsrQQqExjGn6pgH3-n47EK8vW_jIJntVZtg7bzeHcVKK05kLGM9onDI02Sn3U2kEhB-DmgJE-26v5eLYMRVaiFoj3mF0CfSrm3dnB3YfRY7-hXq?purpose=fullsize)](https://www.minebeamitsumi.com/english/strengths/column/resolver/)

### 5.1 Why are resolvers used in electric cars?

An electric vehicle's motor position sensor must satisfy two important requirements\:

1. Determine rotor position even when the motor is stopped.
2. Survive harsh conditions inside the motor.

These conditions include\:

- High temperature.
- Mechanical vibration.
- Cooling oil in some motor designs.

An encoder contains semiconductor electronics, which have operating temperature limits.

A resolver is an electromechanical device made primarily of a steel core and windings. It is therefore well suited to high-temperature and high-vibration environments.

### 5.2 Resolver construction
[![Motor-Resolver erklärt: Wie variable Reluktanz-Rückkopplung die Effizienz bürstenloser Motoren in Elektrofahrzeugen, Drohnen und Robotik maximiert – Yuhang Power](https://images.openai.com/static-rsc-4/3qj4vMCX6nk8jKyEtT_vGleIs60PcMz_DYBC64nyqEqNiidzn9-J_lxXpnABB4Qz7-onYZGqevBZm4OnQN6Klh1JiC5GuYUGljgsITcxP_ZXzXu-GEu893hk44gn1UY6ZabHrVRZSA4QGNDrsJgMJ8yAxbpWMbqA7d1v-JL1_bTPhBzMNEYqpXorZpTEjLuO?purpose=fullsize)](https://www.yuhangmotor.com/de/motor-resolvers-explained-how-variable-reluctance-feedback-maximizes-brushless-motor-efficiency-in-evs-drones-and-robotics.html)

A resolver consists of\:

| Component | Function |
|--------|--------|
| Rotor | Rotates with the motor shaft |
| Stator | Fixed to the motor end cover |
| Excitation winding | Produces magnetic flux |
| Sine winding | Produces sine-related output |
| Cosine winding | Produces cosine-related output |

The transcript describes a **variable reluctance resolver**\.

Its rotor\:

- Has no permanent magnet.
- Has no rotor winding.
- Uses stacked thin steel sheets.
- Has four lobes.

### 5.3 Variable reluctance principle

Reluctance is the opposition offered by a magnetic circuit to magnetic flux.

The air gap between rotor and stator teeth changes as the rotor rotates.

- Smaller air gap → lower magnetic reluctance → more flux.
- Larger air gap → higher magnetic reluctance → less flux.

This changing magnetic reluctance produces position-dependent output voltages in the stator windings.

### 5.4 Excitation signal

The excitation winding receives an AC voltage, usually around\:

$$
\boxed{f_{exc}=10\,kHz}
$$

This alternating voltage creates changing magnetic flux.

The flux induces voltages in the sine and cosine output windings.

### 5.5 Sine and cosine outputs
[![Resolver](https://images.openai.com/static-rsc-4/x6XKUIHH8TxZXuHmB6NtU1NDabaJn8IUo2VCWz345UvSn3Q8Gb1bQPoGMhdFIfujQrovCcUGy3kh7TcfZNu8nIaZf8pSMAKhNBjEptSvIyxLevNx1rDJS-DJZYrybfodF-Ls2bRyM-hC3bk8Duzg6J6aSTzuP4x9P2nQPRaMuBGGviE2g4uz18O1M-3eVtJc?purpose=fullsize)](https://doku.amk-motion.com/en/Subsystems/PDK_027859_Motorgeber_en/Content/Projekt/Encoder/Allgemeines/Messverfahren/Resolver.htm)

The resolver produces two position-dependent signals\:

- Sine output
- Cosine output

These signals contain a high-frequency excitation carrier whose amplitude depends on rotor position.

The two windings are arranged so that their outputs are in quadrature.

### Why are the coils wound in opposite directions?

Consider two coils in the sine winding.

1. One coil faces a smaller air gap and produces a larger induced voltage.
2. The other faces a larger air gap and produces a smaller voltage.
3. The coils are connected in opposition.
4. Their difference determines output magnitude and phase.

When the two gaps are equal, their voltages cancel.

The output becomes zero.

As the rotor continues turning, the relative voltage difference changes sign, causing the excitation carrier's phase to flip.

The cosine winding is positioned between the sine winding teeth.

When the sine output is zero, the cosine output is at its maximum magnitude.

### 5.6 Why does the resolver work at zero speed?

The excitation voltage is an AC signal.

Even when the rotor is stationary, the excitation produces changing magnetic flux.

Therefore, sine and cosine output voltages are still generated.

This allows the resolver to provide rotor-position information at standstill.

---

## 6\. Resolver Signal Demodulation and Angle Calculation

### 6.1 Removing the high-frequency carrier

The sine and cosine outputs contain a high-frequency carrier, typically around 10 kHz.

To recover the position information, the outputs are sampled at the positive peak of the excitation signal.

These sampled values form slowly varying envelopes\:

$$
S=K\sin\theta
$$

$$
C=K\cos\theta
$$

Where\:

- $S$ \= sine envelope
- $C$ \= cosine envelope
- $K$ \= signal amplitude scaling factor
- $\theta$ \= resolver electrical angle

Because the carrier's phase can flip, the envelope readings can also be negative.

### 6.2 Why are two signals necessary?

Suppose\:

$$
\sin\theta=0.5
$$

There are two possible angles in one revolution\:

$$
\theta=30^\circ
$$

or

$$
\theta=150^\circ
$$

The sine value alone cannot distinguish them.

The cosine resolves the ambiguity\:

| Angle | Sine | Cosine |
|--------|--------|--------|
| 30° | \+0.5 | \+0.866 |
| 150° | \+0.5 | \-0.866 |

Both signals together identify the correct quadrant.

### 6.3 Angle calculation

The basic angle equation is\:

$$
\boxed{\theta=\operatorname{atan2}(S,C)}
$$

The two-argument arctangent function determines the correct quadrant using both input signs.

It returns the angle over a complete 360° range, subject to the chosen coordinate convention.

### 6.4 Compensation against amplitude variation

Suppose temperature changes cause both output signals to become smaller by the same ratio.

$$
S=K\sin\theta
$$

$$
C=K\cos\theta
$$

Taking their ratio\:

$$
\frac{S}{C}
=
\frac{K\sin\theta}{K\cos\theta}
$$

$$
\frac{S}{C}=\tan\theta
$$

The common amplitude factor cancels.

This is why proportional changes in both signal amplitudes do not necessarily affect the calculated angle.

**Important\:** This cancellation assumes both channels are affected similarly. Unequal gain changes or other channel-specific errors can still cause angle errors.

---

## 7\. Resolver-to-Digital Converter (RDC)
[![SSZTA98 Technical article | TI.com](https://images.openai.com/static-rsc-4/jR1k_rJuKVbK5PL1eNp0NdcgkOs5FMqexwGmTeU7k7PYX41elMbEpM6TVpivRKlPtuwgs_Fpj_814yRzW2VLhMUEqLnRXv-smZngkESdbqVWW68pZGwmZf_UN3hwBVfLxn-CHzv2fhz2rsHuwJ9ADriDJM7uFD23CT9iXKDxb2q0cmmI7ibpAEdLL5BAvmLE?purpose=fullsize)](https://www.ti.com/document-viewer/lit/html/sszta98)

An RDC is a dedicated integrated circuit used to convert resolver signals into digital position and speed information.

### Main functions

1. Generates the resolver excitation reference.
2. Processes sine and cosine inputs.
3. Calculates rotor angle.
4. Estimates rotor speed.
5. Detects missing or weak signals.
6. Sends digital information to the MCU.

Communication commonly uses SPI.

### Why not simply calculate arctangent?

Directly calculating arctangent at every sampling instant is sensitive to noise.

In motor drives, inverter switching can introduce electrical noise into resolver signals.

If the noisy angle is differentiated to calculate speed, noise becomes even more significant.

Therefore, many RDCs use an **Angle Tracking Observer (ATO)**\.

---

## 8\. Angle Tracking Observer (ATO)
[![11. HPM5300_RDC — HPMicro Software Development Kit  documentation](https://images.openai.com/static-rsc-4/rK_W1UzD4yNYhiLCz6NsYCHBNKzF4WrsE48-cIlYspCGJZudxhoH_I76kSxiHSCi2uHUriTsPmKloyPFDpW7TK_dHSVJ6du9zbvtvNKQG6yBvlGUaW1bPivKACJ8MECPnGUdMMufm_wT5oGmUz8HN-qn4U9DUDXG2lst9LyTEW8l-oVa82OUG7R_xuPseClt?purpose=fullsize)](https://hpm-apps.readthedocs.io/en/latest/apps/rdc53_2.0/README_en.html)

### 8.1 What is an ATO?

An Angle Tracking Observer is a feedback-based estimation system.

It continuously estimates rotor angle and adjusts its estimate to follow the actual rotor position.

Instead of calculating angle independently from every noisy sample, it uses the previous estimate and corrects it using the incoming resolver signals.

### 8.2 Basic operating principle

- If the estimated angle falls behind the actual angle, the observer increases estimated speed.
- If the estimated angle moves ahead, the observer decreases estimated speed.
- The estimated speed is integrated to obtain estimated angle.
- The process repeats continuously.

### 8.3 Deriving the position error

Assume\:

- Actual rotor angle = 50°
- Estimated angle = 40°

Therefore\:

$$
e_\theta=50^\circ-40^\circ=10^\circ
$$

The actual resolver signals are\:

$$
S=\sin\theta
$$

$$
C=\cos\theta
$$

The observer knows its estimated angle $\hat{\theta}$\.

It calculates\:

$$
e=C_{\hat{}}\sin\theta-S_{\hat{}}\cos\theta
$$

Using the trigonometric identity\:

$$
\sin(A-B)=\sin A\cos B-\cos A\sin B
$$

We obtain\:

$$
\boxed{e=\sin(\theta-\hat{\theta})}
$$

For small angular differences\:

$$
\sin(e_\theta)\approx e_\theta
$$

Therefore, the calculated value is approximately proportional to angular error.

### 8.4 PI controller and integration
[![Motor position sensor MPC5604P - NXP Community](https://images.openai.com/static-rsc-4/dzEjAclYBQ2W6wWDDAUiwjK5lQyR9Rk7WLKKpodaQQ9XDGi2QL6xB4nY_DYjXgrgrNF9mgEm3Cgc-CSE_2W1cNibwTudkMweF5ip2D7vvIs4iV1r2a8FqIFIbQgesm9Qa8DIrGpKItN_o5hQaL14ma3PYhT1ukEnYEzSLu2R7O7XZFTxeDKQEOYXyzm_wDV5?purpose=fullsize)](https://community.nxp.com/t5/MPC5xxx/Motor-position-sensor-MPC5604P/m-p/878029)

The ATO uses a PI controller.

**Proportional part (P)\:**

- Responds to current position error.
- Adjusts estimated speed according to the size of the error.

**Integral part (I)\:**

- Accumulates error over time.
- Helps maintain the estimated speed.
- Eliminates steady tracking lag under constant-speed conditions.

The estimated speed is integrated\:

$$
\hat{\theta}(t)=\int\hat{\omega}(t)\,dt
$$

The estimated angle is fed back to calculate the next error.

### 8.5 Why ATO is better than direct arctangent differentiation

| Direct arctangent method | ATO method |
|--------|--------|
| Sensitive to instantaneous noise | Uses continuous feedback |
| Angle noise affects speed calculation | Produces smoother speed estimates |
| Differentiation amplifies noise | Observer estimates speed through a tracking loop |
| Filtering may introduce lag | PI loop can track constant speed without the same fixed lag |

### 8.6 ATO bandwidth trade-off

Bandwidth determines how quickly the estimated angle follows the actual rotor angle.

| Low bandwidth | High bandwidth |
|--------|--------|
| Less noise passes through | More noise passes through |
| Slower response | Faster response |
| May lag during rapid acceleration | Better tracking during rapid acceleration |

The designer must balance noise rejection and dynamic response.

**Engineering takeaway\:** An ATO is not simply a low-pass filter. It is a closed-loop angle and speed estimation system.

---

## 9\. RDC-Less Resolver Design

### 9.1 What does RDC-less mean?

To reduce component cost and PCB space, some electric vehicle motor drives eliminate the dedicated RDC chip.

The resolver remains in the motor, but the MCU performs the signal-processing operations.

[![Resolver](https://images.openai.com/static-rsc-4/MFprgGAGJbKXnd0RI9da_mgMhti2rLh5VvTilFyWjfMzwyWTkseBW3dGMZIV8a-o5VZY0l4rURf7l6yf3bjg2CNk1bnBHkZzYePpI3A0u6Gj6dF-DZkjlShZJcwTs_WKf_1piSRvScIBA88IUmIOaLp6tpCEZl75M--jJ4W55-hYBfDOKSPfY93nZitx4p6T?purpose=fullsize)](https://download.sew-eurodrive.com/download/html/31974465/en-EN/136585370745219971211.html)

### 9.2 Main hardware blocks

| Hardware | Function |
|--------|--------|
| MCU PWM/DAC or signal generator | Generates excitation reference |
| Amplifier | Drives resolver excitation winding |
| Op-amps | Scale and condition sine/cosine outputs |
| ADC | Samples both resolver signals |
| MCU firmware | Executes ATO and fault detection |

### 9.3 Simultaneous ADC sampling

Both sine and cosine signals must be sampled at the same time.

Why?

If the ADC samples sine first and cosine later, the motor may rotate between the two measurements.

The controller would then combine two values belonging to different rotor angles.

This produces an incorrect angle estimate.

Therefore, simultaneous sampling is preferred.

### 9.4 Sampling at the correct point

The idealized explanation samples at the positive excitation peak.

Real circuits introduce phase shifts due to\:

- Resolver characteristics.
- Signal conditioning circuits.
- Analog filters.

Therefore, the ADC sampling point must be adjusted to the peak of the returning signals.

Sampling away from the peak reduces signal magnitude and makes noise more significant relative to the measured value.

### 9.5 Firmware fault detection

The MCU must also detect resolver signal failures.

Normalize the sine and cosine signals\:

$$
S=\sin\theta
$$

$$
C=\cos\theta
$$

Using the identity\:

$$
\sin^2\theta+\cos^2\theta=1
$$

Therefore\:

$$
\boxed{S^2+C^2=1}
$$

### 9.6 Geometrical interpretation

Plot\:

- Cosine on the horizontal axis.
- Sine on the vertical axis.

The signal point should move around a circle.

[![Enhancing Reliability in Redundant Homogeneous Sensor Arrays with Self-X and Multidimensional Mapping | MDPI](https://images.openai.com/static-rsc-4/Seg5KYF29ee7SJAg8s-IIJLs74XWpiOdBGYX1KGvKHIvvHm7Y7ANdRseWOJBulsGRRLu3Yr-aCEaR6xrqoeZGTGmdxIbQkZOzxShBSdLVpGZeb1IUaSh52F0umGHBIy8ohXdgIveMQog7iEe1eNW_Kf1bDwSkCmU8QxCgiVN4dbu_oZ7F6IjiY1fqEoo-hr2?purpose=fullsize)](https://www.mdpi.com/1424-8220/25/13/3841)

Different faults produce different patterns.

| Fault | Expected pattern |
|--------|--------|
| Both signals disappear | Point moves to the center |
| Sine signal disappears | Point moves along horizontal axis |
| Cosine signal disappears | Point moves along vertical axis |
| Both signals healthy | Point follows approximately a circle |

Firmware checks whether\:

$$
L<(S^2+C^2)<H
$$

Where $L$ and $H$ are acceptable limits.

If the value falls outside the allowed range, the firmware reports a fault and stops trusting the measured angle.

In a real implementation, the limits must account for gain tolerance, noise, offset and calibration.

---

## 10\. Converting Sensor Angle into FOC Electrical Angle

Obtaining a rotor angle is not the final step. The controller must prepare it for FOC.

There are three important corrections\:

1. Pole-pair conversion.
2. Sensor offset compensation.
3. Measurement and processing delay compensation.

### 10.1 Mechanical angle versus electrical angle

An eight-pole motor contains four pole pairs.

$$
P=\frac{8}{2}=4
$$

Therefore, one mechanical revolution produces four electrical revolutions.

$$
\boxed{\theta_e=P\theta_m}
$$

For an encoder, the MCU normally multiplies the measured mechanical angle by the number of pole pairs.

### 10.2 Special case: 4X resolver

The resolver in the transcript has four rotor lobes.

Its sine and cosine signals repeat four times during one mechanical shaft revolution.

This is called a 4X resolver.

In an eight-pole motor with four pole pairs, the resolver's four signal cycles per revolution correspond directly to the motor's four electrical cycles.

Therefore, the resolver angle can be used as the electrical angle without another pole-pair multiplication, provided the resolver and motor pole-pair relationship is correctly matched.

### 10.3 Sensor offset compensation

When mounting a position sensor, its zero reference may not align exactly with the motor's rotor north-pole reference.

This difference is called sensor electrical offset.

The controller must\:

1. Calibrate the sensor against the rotor reference.
2. Determine the angular difference.
3. Store the offset.
4. Compensate for it in firmware.

$$
\boxed{\theta_{FOC}=\theta_{measured}-\theta_{offset}}
$$

If the offset is incorrect\:

- The current vector points in the wrong direction.
- Torque production becomes less efficient.
- The motor may produce less torque for the same current.

### 10.4 Time-delay compensation

The motor continues rotating while the controller\:

- Measures sensor signals.
- Calculates rotor angle.
- Executes FOC calculations.
- Applies the voltage command.

Therefore, the measured angle is already slightly outdated when the voltage is applied.

Approximate compensation\:

$$
\boxed{\theta_{comp}=\theta_e+\omega_eT_d}
$$

Where\:

- $\theta_e$ \= measured electrical angle
- $\omega_e$ \= electrical angular velocity
- $T_d$ \= total effective delay

### 10.5 Example: 8-pole motor at 3,000 RPM

Given\:

- Pole pairs = 4
- Mechanical speed = 3,000 RPM
- Delay = 100 µs

Mechanical angular speed\:

$$
\omega_m=3000\times\frac{360^\circ}{60}
$$

$$
\omega_m=18,000^\circ/s
$$

Electrical angular speed\:

$$
\omega_e=4\times18,000
$$

$$
\omega_e=72,000^\circ/s
$$

Angular movement during 100 µs\:

$$
\Delta\theta=72,000\times100\times10^{-6}
$$

$$
\boxed{\Delta\theta=7.2^\circ}
$$

The controller needs approximately 7.2 electrical degrees of forward angle compensation.

**Key takeaway\:** Accurate FOC requires not only a good position sensor, but also correct electrical-angle conversion, offset calibration and delay compensation.

---

## 11\. Sensorless Motor Control

Sensorless control means operating the motor without a dedicated rotor-position sensor.

A common method uses back EMF.

### What is back EMF?

Back electromotive force is the voltage generated by the rotating motor magnets.

As the rotor turns, it induces voltage in the stator windings.

This voltage provides information about rotor movement and position.

### Main limitation

At standstill\:

$$
\boxed{\text{Back EMF}=0}
$$

Therefore, conventional back-EMF-based position estimation cannot directly determine rotor position at zero speed.

This is a problem for applications requiring high starting torque.

Consequently, many applications retain a position sensor.

---

## 12\. Complete Sensor Comparison

| Parameter | Hall sensor | Incremental encoder | Absolute encoder | Resolver |
|--------|--------|--------|--------|--------|
| Output | Digital sectors | A/B pulses | Position code | Sine/cosine |
| Direction detection | From sequence of Hall states | Quadrature | Depends on interface | From changing angle |
| Position at standstill | Yes, sector only | No absolute position after power loss | Yes | Yes |
| Resolution | 60° electrical sectors with 3 sensors | Fine | Fine | Depends on resolver and processing |
| Startup reference | Immediate sector | Requires homing/reference | Immediate absolute position | Immediate angle |
| Harsh environment | Depends on sensor rating | Depends on construction | Depends on construction | Excellent suitability for heat and vibration |
| Electronics | Simple | Moderate | Moderate | Requires excitation and signal processing |
| Typical application | Six-step BLDC | Position/speed measurement | Robotics and servo systems | EV traction motors |

## 13\. Which Sensor Should You Choose?

[![volt-X / Latching Hall Effect Sensors in BLDC Motors: Commutation & Encoders | Volt X](https://images.openai.com/static-rsc-4/POumiRGbTZWw5tVZDVbgr124Y_cLRM-tk7zCx69sXBZS_Y1MscEDDAp1XnIQSm7JCYpxiCdvKo-QaFYtFjFuZkq3zfxG9gOMZzRQsalsRaKJWBseZr-sQKLpkXvk23IQiLOl-WhpdlikaCLF7nV07GwdVXyyn7UIvEAdRzvIF0rrAyuOEmonYIzl73JMJ7tj?purpose=fullsize)](https://www.volt-x.dev/content/latching-hall-effect-sensor-bldc)

**Hall sensors**

Choose when cost is important and six-step commutation is sufficient. Common in scooters and simpler BLDC drives.

---

[![360 PPR 2-Phase Incremental Optical Rotary Encoder | Robodo](https://images.openai.com/static-rsc-4/lF1FIXBsRGIAKNKs5vb3me-YkykKr5UljZMfSJ9vlMFbsvFH-Src44CmqiPN-69nUCWTOkBaEwpRu7RVwC_DXtw90n7D_OfXMGx9nByr-fnW-WYAc_IjdHKj-eHexqnPHLeauTvbRF7b0tBygQIqPeDuVysQrjrlNZYzJOc0E89qkHD8JU2aUW0eMbT2-nj7?purpose=fullsize)](https://robodo.in/products/360-ppr-2-phase-incremental-optical-rotary-encoder)

**Incremental encoder**

Choose when fine position measurement is required and startup homing is acceptable.

---

[![派启科技-精密运动测控伙伴](https://images.openai.com/static-rsc-4/uFLgdJLCX4CHZ_3V0jW2C5l_7i8PKU6ulpkP39bdIeO00EAmG6cgS7kMsMHB-Hh0BddDuRkMAWUkp5xSIztGojeP6n05GC4iNrtJ4LM-TgTEBWBHGNS1dENBZQ7WOZ3rQYak2LtI8eLIkR_hshPzp7jraKKjGHHJAXSCvDY6-ycvdlyUdALv6HbD9V-U53r1?purpose=fullsize)](https://www.palkitech.com/Product/Info/10555)

**Absolute encoder**

Choose when the system needs its exact position immediately after power-up, such as robotics.

---

[![MinebeaMitsumi to Exhibit at The Battery Show | NMB Technologies](https://images.openai.com/static-rsc-4/dEwz7w2bbwIHU-3Ax9a0cR_qUexeC1IeqmLg4twQHAXFrMK8hqfdTfH6uJcxAaQawX1EmiLsq-Xi-70I5HyJtKO1nyeaK5hXo3sdGiRxkMsdmV2jVuhxrFcqGY6T6ZFpkhxoOZVusKuCoPtxbNhcYV1QFysoir8ni5EOfMryqBtZQJxC7638mYsUQbObZ5dj?purpose=fullsize)](https://nmbtc.com/featured-products/minebeamitsumi-to-exhibit-at-the-battery-show/)

**Resolver**

Choose for demanding motor environments involving high temperatures and vibration, particularly EV traction motors.

### Important sensor selection sequence

Do not select a sensor only by its resolution.

Evaluate\:

1. Is position required at zero speed?
2. What resolution and accuracy are required?
3. What are the temperature and vibration conditions?
4. What is the total hardware and processing cost?
5. Is additional excitation or signal-conditioning circuitry required?
6. Does the system need startup homing?

---

## 14\. Important Formulas - Quick Revision

| Concept | Formula |
|--------|--------|
| Electrical angle | $\theta_e=P\theta_m$ |
| Pole pairs | $P=\frac{\text{Number of poles}}{2}$ |
| Quadrature x4 counts | $CPR=4PPR$ |
| Encoder resolution | $\frac{360^\circ}{CPR}$ |
| Absolute encoder positions | $2^n$ |
| Absolute encoder resolution | $\frac{360^\circ}{2^n}$ |
| Resolver sine | $S=K\sin\theta$ |
| Resolver cosine | $C=K\cos\theta$ |
| Resolver angle | $\theta=\operatorname{atan2}(S,C)$ |
| Resolver fault check | $S^2+C^2\approx1$ |
| ATO error | $e=\sin(\theta-\hat\theta)$ |
| Delay compensation | $\Delta\theta=\omega_eT_d$ |
| Mechanical angular speed | $\omega_m=RPM\times\frac{360^\circ}{60}$ |
| Electrical angular speed | $\omega_e=P\omega_m$ |

## 15\. Practical Embedded Firmware Perspective

The following concepts connect the theory to MCU firmware development.

| Sensor | MCU peripheral / firmware requirement |
|--------|--------|
| Hall sensors | GPIO inputs, EXTI interrupts, timer capture |
| Incremental encoder | Timer encoder interface, quadrature decoding |
| Absolute encoder | SPI, SSI or other supported digital interface |
| Resolver with RDC | SPI communication with RDC |
| RDC-less resolver | PWM/DAC, ADC, synchronized sampling, PI-based ATO |
| Sensorless control | ADC, PWM synchronization and estimation algorithms |

### Practical project ideas

**Project 1 - Hall-based BLDC position monitor**

- Interface three Hall sensors to an STM32.
- Detect the six Hall states.
- Calculate rotor speed using timer capture.
- Display direction and speed over UART.

**Project 2 - Incremental encoder interface**

- Interface a quadrature encoder.
- Count A/B transitions.
- Determine direction.
- Calculate RPM and angular position.
- Compare x1, x2 and x4 decoding.

**Project 3 - Absolute encoder interface**

- Interface a magnetic absolute encoder through SPI.
- Read angle immediately after power-up.
- Implement angle conversion and offset calibration.

**Project 4 - Resolver signal-processing simulation**

- Generate simulated sine and cosine signals.
- Add noise to the signals.
- Implement direct arctangent angle estimation.
- Implement an ATO with a PI controller.
- Compare angle and speed estimation performance.

**Project 5 - FOC angle compensation**

- Convert mechanical angle to electrical angle.
- Calibrate sensor offset.
- Calculate delay compensation.
- Observe how incorrect angle information affects motor torque.

---

## 16\. Interview and Viva Questions

**Q1. Why are three Hall sensors used in a BLDC motor?**

They provide six distinct rotor sectors per electrical cycle, allowing six-step commutation.

**Q2. Why are Hall sensors less suitable for high-performance FOC?**

Their outputs only identify 60° electrical sectors and cannot directly provide continuous rotor position.

**Q3. What is the difference between PPR and CPR?**

PPR is the number of pulses per revolution. CPR is the number of decoded counts per revolution. In x4 decoding, CPR is four times PPR, when the datasheet defines PPR as channel cycles/pulses.

**Q4. Why are A and B signals 90° apart?**

Their phase relationship allows the controller to determine rotation direction.

**Q5. What is the purpose of the Z signal?**

It provides one index pulse per revolution for position referencing.

**Q6. Why is an incremental encoder unable to provide absolute position after power-up?**

It measures relative movement, and its accumulated count is lost when the controller loses power.

**Q7. Why is Gray code preferred in absolute encoders?**

Only one bit changes between adjacent positions, reducing errors during code transitions.

**Q8. What is the difference between resolution and accuracy?**

Resolution is the smallest position increment. Accuracy is how close the measurement is to the actual position.

**Q9. Why are resolvers preferred in EV traction motors?**

They tolerate high temperatures and vibration and can provide position information at standstill.

**Q10. Why does a resolver require excitation?**

AC excitation generates changing magnetic flux, inducing position-dependent sine and cosine output voltages.

**Q11. Why are sine and cosine outputs both necessary?**

Together, they identify the correct angular quadrant and provide a complete position estimate.

**Q12. What is an RDC?**

A resolver-to-digital converter processes resolver excitation and output signals and produces digital angle and speed information.

**Q13. Why is an ATO used?**

It reduces the effect of measurement noise and produces smoother angle and speed estimates through closed-loop tracking.

**Q14. Why should sine and cosine signals be sampled simultaneously?**

To ensure that both values represent the same rotor position.

**Q15. How can resolver signal failure be detected?**

Check whether normalized sine-squared plus cosine-squared remains within an acceptable range around one.

**Q16. Why is electrical offset compensation necessary?**

The sensor's zero reference may not match the motor's magnetic reference. Incorrect alignment causes the current vector to point in the wrong direction.

**Q17. Why is delay compensation necessary?**

The rotor continues rotating during measurement and control processing, so the angle must be advanced to estimate its position when the control voltage takes effect.

**Q18. What is the main limitation of conventional back-EMF sensorless control?**

Back EMF is unavailable at standstill, making zero-speed position estimation difficult.

---

## 17\. Final Conceptual Summary

**Remember these four fundamental differences\:**

- Hall sensor → identifies the rotor sector.
- Incremental encoder → counts relative shaft movement.
- Absolute encoder → identifies shaft position immediately.
- Resolver → obtains position from excitation-based sine and cosine signals and is well suited to harsh motor environments.

**For FOC\:** Position information must be converted into the correct electrical angle, calibrated for sensor offset and compensated for processing delay.

**The central engineering lesson\:** The best position sensor is not necessarily the one with the highest resolution. It is the one that provides the required position information at the required speed, survives the operating environment and fits the cost and complexity constraints.

[Share study notes]

Source: Your uploaded motor-position-sensor transcript. The notes preserve its technical explanations, examples and calculations, with obvious transcription errors normalized.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)