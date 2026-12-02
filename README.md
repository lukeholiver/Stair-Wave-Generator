# Stair-Step Waveform Generator

# Introduction

In this Lab, I designed, laid out, simulated, built, and tested a
stair-step waveform generator using op-amps and timing circuits. The
stair-step wave will have a period of 1 second. The first 0.25 seconds
of the wave will be at $2.5V$, then $1.5V$ for $0.5$ seconds, and the
last $0.25$ seconds will be at $0.5V$. The Analog Discovery 2 will power
the $+5V$ and $-5V$ rails.

<p align="center">
  <img src="./images/KiCAD_Schematic.png" width="90%" /><br>
  <em>KiCAD Schematic</em>
</p>

📄 **Full report:** [Lab_Practical.pdf](./Lab_Practical___Fall_2026.pdf)

# Circuit Design

To create the stair-step wave, I combined multiple separate signals with
a summer. The component signals include a $1V$ signal with
$t_{on} = 0.75s$ starting at $t=0$, a $1V$ signal with $t_{on} = 0.25s$
starting at $t=0$, and a constant DC offset of $0.5V$. First, a 555
timer configured as an astable multivibrator will generate the $1V$
signal with $t_{on} = 0.75s$. Next, a one-shot 555 timer circuit will
generate the $1V$ signal with $t_{on} = 0.25s$. $V_{out}$ from the
multivibrator will connect to the gate of the one-shot's transistor,
synchronizing the outputs of both 555 timers. Finally, a summer will
combine the timers' outputs with a $0.5V$ DC offset. The output of the
summer is negative, so an inverting amplifier with a gain of $-1$ will
correct the output signal.

# Component Calculations

## Astable Multivibrator

The Astable Multivibrator has 2 resistors and 2 capacitors. $R_1$,
$R_2$, and $C_1$ control timing, while $C_2$ is a decoupling capacitor.
Calculating $R_1$, $R_2$, and $C_1$,

$$
T_{on} = 0.693(R_1+R_2)C_1
$$

$$
T_{off} = 0.693(R_2)C_1
$$

Where $T_{on} = 0.75s$ and $T_{off} = 0.25s$. I will pick an arbitrary
$C_1$ value, then solve for $R_1$ and $R_2$. Take $C_1 = 10\mu F$,

$$
T_{off} = 0.25 = 0.693(R_2)C_1 = 0.693(R_2)(10 \times 10^{-6})
$$

$$
R_2 = 36.07k
$$

Now we can plug $C_1$ and $R_2$ into the $T_{on}$ equation to solve for
$R_1$.

$$
T_{on} = 0.75 = 0.693(R_1+R_2)C_1 = 0.693(R_1 + 36075)(10 \times 10^{-6})
$$

$$
108225 = R_1 + 36075
$$

$$
R_1 = 72.15k
$$

Since $C_2$ is a decoupling capacitor connected to the control pin of
the 555 timer, we can set it to $0.1\mu F$. To conclude,

- $R_1 = 72.15k$
- $R_2 = 36.07k$
- $C_1 = 10\mu F$
- $C_2 = 0.1\mu F$

## One-Shot Configuration

The One-Shot has 3 resistors and 3 capacitors. $R_4$ and $C_3$ control
timing; $R_3$ is a pull-up resistor for the transistor; and $C_4$ is a
decoupling capacitor. A one-shot configuration uses a switch to short
the trigger pin of the 555 timer to ground. Pulsing the trigger drives
$V_{out2}$ high and releases the discharge pin, so $C_3$ charges until it
reaches a voltage of $\frac{2V_{CC}}{3}$. In replacement for a
push-button switch, I used a ZVN3306A transistor from my lab kit, which
allows current to flow between source and drain when
$V_{gate} > V_{threshold}$. $R_5$ and $C_5$ determine gate sensitivity
and timing for the MOSFET.

Starting with the timing components,

$$
t_{on} = 0.25 = 1.1R_4C_3
$$

Setting $C_3 = 10\mu F$,

$$
R_4 = 22.73k
$$

Since $C_4$ is a decoupling capacitor connected to the control pin of
the 555 timer, we can set it to $0.1\mu F$.

From the ZVN3306A datasheet, $V_{(th),min} = 0.8V$, which can be used to
find the maximum amount of time the MOSFET will allow current to pass.
If the MOSFET has $t_{on,max} > 0.25s$, then the trigger pin will still
be held low, keeping $V_{out2}$ at $3.96V$ past $0.25s$. Also from the
datasheet, $V_{(th),max} = 2.4V < V_{out1} = 3.96V$, so the MOSFET is
guaranteed to turn on.

Placing $C_5$ in series with the gate pin and pull down resistor ($R_5$)
between them creates a simple RC circuit used to control the MOSFET's
timing. The equation below describes how long the MOSFET allows current
to pass,

$$
t_{on,max} = R_5C_5\ln\left(\frac{V_{out1}}{V_{(th),min}}\right)
$$

I will arbitrarily pick $C_5 = 0.1\mu F$ and $R_5 = 10k$, checking how
$t_{on,max}$ compares to $0.25s$.

$$
t_{on,max} = (10k)(0.1\mu F)\ln\left(\frac{3.96}{0.8}\right) = 1.6ms
$$

$t_{on,max} = 1.6ms$, which is significantly less than $t_{on} = 0.25s$.
This creates a short pulse on the 555 timer's trigger pin, allowing
$V_{out2}$ to return to $0.0V$ after $0.25$ seconds pass. Thus,
$C_5 = 0.1\mu F$ and $R_5 = 10k$ are sufficient values.

Finally, $R_3$ is a pull up resistor connected to the MOSFET's drain
pin. From the ZVN3306A datasheet, $V_{th}$ is defined at $1mA$, so the
current through $R_3$ must be less than $1mA$. Let's arbitrarily pick
$R_3 = 10k$.

$$
I = \frac{V_{in}}{R_3} = \frac{5V}{10k} = 0.5mA
$$

$0.5mA$ is less than $1mA$, so this value is sufficient. To conclude,

- $R_3 = 10k$
- $R_4 = 22.73k$
- $R_5 = 10k$
- $C_3 = 10\mu F$
- $C_4 = 0.1\mu F$
- $C_5 = 0.1\mu F$

## Summer and Inverter

The summer and inverter has 6 resistors total. $R_6$, $R_7$, and $R_8$
set the weights for the summer's inputs while $R_9$ is the feedback
resistor. $R_{10}$ and $R_{11}$ are the resistors for the inverting
amplifier. Starting with the summing amplifier, the output voltage is,

$$
V_{out,summer} = -\left(\frac{R_9}{R_6}V_{out1} + \frac{R_9}{R_7}V_{out2} + \frac{R_9}{R_8}(5V)\right)
$$

Where,

$$
\frac{R_9}{R_6}V_{out1,high} = 1V
$$

$$
\frac{R_9}{R_7}V_{out2,high} = 1V
$$

$$
\frac{R_9}{R_8}(5V) = 0.5V
$$

From simulation, I determined $V_{out1} = V_{out2} = 3.96V$. Setting
$R_9 = 10k$, we can solve for $R_6$, $R_7$, and $R_8$.

$$
R_6 = R_7 = 39.60k, \quad R_8 = 100k
$$

Finally, the inverting amplifier needs a gain of $-1$. Using the gain
equation for an inverting amplifier,

$$
Gain = -1 = -\frac{R_{11}}{R_{10}} \implies R_{11} = R_{10}
$$

So we can pick an arbitrary value for $R_{10}$ and $R_{11}$. Let's
choose $10k$. To conclude,

- $R_6 = 39.60k$
- $R_7 = 39.60k$
- $R_8 = 100k$
- $R_9 = 10k$
- $R_{10} = 10k$
- $R_{11} = 10k$

# KiCAD Schematic and Simulation

<p align="center">
  <img src="./images/KiCAD_Schematic.png" width="90%" /><br>
  <em>KiCAD Schematic</em>
</p>

<p align="center">
  <img src="./images/KiCAD_Full.png" width="90%" /><br>
  <em>KiCAD Simulation</em>
</p>

<p align="center">
  <img src="./images/KiCAD_2.5V.png" width="90%" /><br>
  <em>2.5V Step</em>
</p>

<p align="center">
  <img src="./images/KiCAD_1.5V.png" width="90%" /><br>
  <em>1.5V Step</em>
</p>

<p align="center">
  <img src="./images/KiCAD_0.5V.png" width="90%" /><br>
  <em>0.5V Step</em>
</p>

# Experimental Verification

<p align="center">
  <img src="./images/Breadboard.png" width="90%" /><br>
  <em>Breadboard Circuit</em>
</p>

<p align="center">
  <img src="./images/Waveforms.png" width="90%" /><br>
  <em>Waveforms</em>
</p>

**Calculated and implemented component values**

| Component | Function | Calculated | Used | Difference |
|:--|:--|:--:|:--:|:--:|
| ***Astable Multivibrator*** | | | | |
| $R_1$ | Timing | 72.15 kΩ | 33k + 39k = 72.0 kΩ | −0.2% |
| $R_2$ | Timing | 36.07 kΩ | 33k + 2.7k = 35.7 kΩ | −1.0% |
| $C_1$ | Timing | 10 µF | 10 µF | 0% |
| $C_2$ | CV decoupling | 0.1 µF | 0.1 µF | 0% |
| ***One-Shot*** | | | | |
| $R_3$ | Trigger pull-up | 10 kΩ | 10 kΩ | 0% |
| $R_4$ | Timing | 22.73 kΩ | 20k + 2.2k = 22.2 kΩ | −2.3% |
| $R_5$ | Gate pull-down | 10 kΩ | 10 kΩ | 0% |
| $C_3$ | Timing | 10 µF | 10 µF | 0% |
| $C_4$ | CV decoupling | 0.1 µF | 0.1 µF | 0% |
| $C_5$ | Gate coupling | 0.1 µF | 0.1 µF | 0% |
| ***Summer and Inverter*** | | | | |
| $R_6$ | $V_{out1}$ weight | 39.6 kΩ | 39 kΩ | −1.5% |
| $R_7$ | $V_{out2}$ weight | 39.6 kΩ | 39 kΩ | −1.5% |
| $R_8$ | Offset weight | 100 kΩ | 100 kΩ | 0% |
| $R_9$ | Summer feedback | 10 kΩ | 10 kΩ | 0% |
| $R_{10}$ | Inverter input | 10 kΩ | 10 kΩ | 0% |
| $R_{11}$ | Inverter feedback | 10 kΩ | 10 kΩ | 0% |

# Discussion of Simulation and Analytical Differences

**Expected, simulated, and measured waveform parameters**

| Parameter | Expected | Simulated | Measured | Error (Sim / Meas) |
|:--|:--:|:--:|:--:|:--:|
| ***Voltage Levels*** | | | | |
| High step | 2.50 V | 2.51 V | 2.60 V | 0.4% / 4.0% |
| Middle step | 1.50 V | 1.50 V | 1.56 V | 0.0% / 4.1% |
| Low step | 0.50 V | 0.504 V | 0.510 V | 0.8% / 2.0% |
| ***Step Durations*** | | | | |
| High step | 0.250 s | 0.249 s | 0.184 s | −0.4% / −26.6% |
| Middle step | 0.500 s | 0.463 s | 0.227 s | −7.4% / −54.6% |
| Low step | 0.250 s | 0.219 s | 0.135 s | −12.4% / −45.9% |
| ***Period*** | 1.000 s | 0.943 s | 0.546 s | −5.7% / −45.4% |

My expected and simulated voltage levels are almost exact; however,
there is a timing discrepancy. The simulation wave has a total period of
$0.943$ seconds, giving an error of about 5%. The timing errors are
likely due to simulation errors with the uA555 model. It appears the
model triggers at about $1.87V$ and resets at about $3.4V$, which are
not exact ratios of $\frac{V_{cc}}{3}$ and $\frac{2V_{cc}}{3}$. The
voltage levels are so accurate because I used the simulation to find the
precise output voltage levels of the 555 timers to calculate my resistor
weights for the summer.

The measured circuit demonstrates some significant problems: my total
period was $0.546s$, giving a percent error of 45.4%. The component table
above shows the actual resistor values that I used. The measured voltage
levels are 2-4% too high, likely due to using $39k$ instead of $39.6k$
for $R_6$ and $R_7$, which raises each step's gain by about 1.5%. The
remaining error is likely due to resistor tolerance of ±5%. Solving the
timing equations with the measured times and implemented resistors gives
an effective capacitance of between $5-7\mu F$. This matches Professor
Barnes' note about our lab kit's $10\mu F$ capacitors acting like
$6\mu F$ capacitors. Since these capacitors' effective capacitance is
less than what I used for my calculated, they reached threshold voltages
much faster than anticipated, resulting in shorter timing cycles for
each phase.

Overall, I believe my differences between expected, simulated, and
measured values to be reasonable. My circuit produces the correct 3
level stair-step shape with voltage levels quite close to expected
values. With more time to measure capacitor values and replace them as
needed, the measured output would likely be closer to the expected
output.
