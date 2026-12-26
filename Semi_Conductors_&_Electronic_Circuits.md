
# Semiconductors and Electronic Circuits
## From Semiconductor Physics to Transistors, Logic Gates, Integrated Circuits and Computer Hardware

**Objective:** Understand how semiconductor materials control electrical current, how electronic components form circuits, and how these circuits become the foundation of modern computing devices.

---

# 1. Introduction to Semiconductor Engineering

Modern electronics depend on the ability to control the movement of electrical charge.

Your:
- CPU
- GPU
- RAM
- SSD controller
- Smartphone processor
- Motherboard
- Network interface
- Embedded systems

All rely on electronic components and semiconductor technology.

A semiconductor is a material whose electrical conductivity can be controlled through factors such as doping, electric fields, temperature and illumination.

The most important semiconductor material in modern electronics is silicon.

## Why silicon?

Silicon is widely used because:

- It is abundant in Earth's crust.
- It has useful semiconductor properties.
- Its oxide, silicon dioxide, is an excellent insulating material.
- It can be processed using highly developed manufacturing techniques.
- It supports the fabrication of extremely small electronic components.

---

# 2. Understanding Electrical Fundamentals

Before understanding semiconductor devices, learn the basic electrical quantities.

| Quantity | Symbol | Unit | Meaning |
|---|---|---|---|
| Voltage | V | Volt | Electrical potential difference |
| Current | I | Ampere | Rate of electrical charge flow |
| Resistance | R | Ohm | Opposition to current |
| Power | P | Watt | Rate of energy transfer |
| Charge | Q | Coulomb | Quantity of electric charge |
| Capacitance | C | Farad | Ability to store electric charge |

## 2.1 Voltage

Voltage is the electrical potential difference between two points.

It represents the energy transferred per unit charge.

\[
V=\frac{W}{Q}
\]

Where:

- \(V\) = Voltage
- \(W\) = Energy transferred
- \(Q\) = Electric charge

A voltage difference can drive current through a suitable circuit.

## 2.2 Current

Electric current is the rate at which electric charge passes through a point.

\[
I=\frac{Q}{t}
\]

Where:

- \(I\) = Current
- \(Q\) = Charge
- \(t\) = Time

The SI unit is the ampere.

## 2.3 Resistance

Resistance describes how strongly a component opposes current flow.

Its unit is the ohm.

## 2.4 Ohm's Law

For an ohmic component under constant physical conditions:

\[
V=IR
\]

Example:

A resistor has a resistance of 100 ohms and a current of 0.02 amperes.

\[
V=100\times0.02
\]

\[
V=2V
\]

The voltage across the resistor is 2 volts.

## 2.5 Electrical Power

Electrical power is the rate at which electrical energy is transferred.

\[
P=VI
\]

Using Ohm's Law:

\[
P=I^2R
\]

\[
P=\frac{V^2}{R}
\]

Example:

A circuit operates at 5 volts and draws 0.2 amperes.

\[
P=5\times0.2=1W
\]

The circuit consumes 1 watt of electrical power.

---

# 3. Conductors, Insulators and Semiconductors

Materials can be classified according to their electrical behaviour.

<image-placeholder>
</image-placeholder>

| Material | Electrical behaviour | Examples |
|---|---|---|
| Conductor | Allows charge to move relatively easily | Copper, aluminium |
| Insulator | Strongly restricts charge movement | Glass, rubber |
| Semiconductor | Has controllable electrical conductivity | Silicon, germanium |

## 3.1 Conductors

Conductors contain charge carriers that can move relatively freely.

Copper is widely used in electrical wiring because it has high electrical conductivity.

## 3.2 Insulators

Insulators strongly resist electrical conduction.

They are used to prevent unwanted current flow and electrical contact.

Examples:
- Rubber.
- Glass.
- Ceramic.
- Certain plastics.

## 3.3 Semiconductors

Semiconductors have electrical properties between those of conductors and insulators.

Their conductivity can be modified through:

- Doping.
- Temperature.
- Applied electric fields.
- Light exposure.

This controllability makes semiconductors useful for electronic switching and signal processing.

---

# 4. Atomic Structure and Semiconductor Physics

To understand semiconductors, we need to understand atoms.

An atom consists of:

- Protons.
- Neutrons.
- Electrons.

Electrons occupy quantum states around the atomic nucleus.

In solid materials, the allowed electron energies form energy bands.

Two important bands are:

1. Valence band.
2. Conduction band.

## 4.1 Valence Band

The valence band contains electrons associated with bonding in the material.

## 4.2 Conduction Band

Electrons in the conduction band can contribute to electrical conduction.

## 4.3 Band Gap

The band gap is the energy difference between the valence-band maximum and conduction-band minimum.

\[
E_g=E_C-E_V
\]

Where:

- \(E_g\) = Band gap.
- \(E_C\) = Conduction-band edge.
- \(E_V\) = Valence-band edge.

Silicon has a band gap of approximately 1.12 eV at room temperature.

### Why does the band gap matter?

It influences how easily electrons can become available for conduction.

Different materials have different band gaps, making them suitable for different electronic applications.

---

# 5. Intrinsic and Extrinsic Semiconductors

## 5.1 Intrinsic Semiconductor

An intrinsic semiconductor is a semiconductor in its pure form, without intentional impurity doping.

In intrinsic silicon:

- Thermal energy can generate electron-hole pairs.
- Electrons can enter the conduction band.
- Holes are left in the valence band.
- Electron and hole concentrations are equal at thermal equilibrium.

\[
n=p=n_i
\]

Where:

- \(n\) = Electron concentration.
- \(p\) = Hole concentration.
- \(n_i\) = Intrinsic carrier concentration.

## 5.2 What is a Hole?

When an electron leaves a bonding state, it leaves an available state called a hole.

A hole behaves as a positive charge carrier.

It is not a separate positively charged particle like a proton. It is a useful representation of missing electron occupancy in the semiconductor's electronic structure.

## 5.3 Extrinsic Semiconductor

An extrinsic semiconductor is intentionally doped with impurity atoms to modify its electrical properties.

Two main types exist:

- N-type semiconductor.
- P-type semiconductor.

---

# 6. N-Type and P-Type Semiconductors

## 6.1 N-Type Semiconductor

N-type silicon is produced by doping silicon with donor impurities, commonly phosphorus.

Silicon has four valence electrons.

Phosphorus has five valence electrons.

Four electrons participate in bonding with neighbouring silicon atoms, while the fifth electron can become available for conduction.

Therefore:

- Electrons are majority carriers.
- Holes are minority carriers.

## 6.2 P-Type Semiconductor

P-type silicon is commonly created using acceptor impurities such as boron.

Boron has three valence electrons.

When introduced into a silicon crystal, it creates an acceptor state that can accept an electron from a neighbouring bond.

This results in hole conduction.

Therefore:

- Holes are majority carriers.
- Electrons are minority carriers.

### Comparison

| Feature | N-Type | P-Type |
|---|---|---|
| Dopant example | Phosphorus | Boron |
| Dopant category | Donor | Acceptor |
| Majority carrier | Electrons | Holes |
| Minority carrier | Holes | Electrons |

**Important:** N-type and P-type materials are both electrically neutral overall. The labels describe their majority mobile charge carriers, not their net electrical charge.

---

# 7. PN Junction Diode

A PN junction is formed when P-type and N-type semiconductor regions are joined.

It is the foundation of a basic semiconductor diode.

<image-placeholder>
</image-placeholder>

## 7.1 Depletion Region

When the two regions are joined:

1. Electrons diffuse from the N-side towards the P-side.
2. Holes diffuse from the P-side towards the N-side.
3. Electrons and holes recombine near the junction.
4. Fixed ionised dopant atoms remain.
5. An electric field develops in the depletion region.

This region has very few mobile charge carriers compared with the surrounding material.

## 7.2 Forward Bias

A diode is forward biased when:

- The P-side is connected to the positive supply.
- The N-side is connected to the negative supply.

Forward bias reduces the junction barrier and allows substantial current to flow once the diode conducts.

For a typical silicon diode, a forward voltage around 0.7 V is often used as a simplified approximation.

The actual voltage depends on current, temperature and diode characteristics.

## 7.3 Reverse Bias

A diode is reverse biased when:

- The P-side is connected to the negative supply.
- The N-side is connected to the positive supply.

The depletion region widens, and only a small reverse leakage current normally flows until breakdown conditions are reached.

## 7.4 Applications

- AC-to-DC rectification.
- Reverse-polarity protection.
- Signal detection.
- Voltage regulation using Zener diodes.
- LED lighting.

---

# 8. Different Types of Diodes

| Diode | Purpose |
|---|---|
| PN junction diode | One-directional current conduction |
| Zener diode | Voltage regulation in reverse breakdown |
| LED | Produces light through electroluminescence |
| Photodiode | Detects light |
| Schottky diode | Uses a metal-semiconductor junction |
| Laser diode | Produces coherent light |

### Practical example: LED circuit

An LED must generally have a current-limiting resistor.

\[
R=\frac{V_S-V_F}{I}
\]

Where:

- \(V_S\) = Supply voltage.
- \(V_F\) = LED forward voltage.
- \(I\) = Desired current.

Example:

Supply voltage = 5 V.

LED forward voltage = 2 V.

Desired current = 10 mA = 0.01 A.

\[
R=\frac{5-2}{0.01}
\]

\[
R=300\Omega
\]

A 330-ohm resistor is a reasonable standard value for this illustrative circuit.

---

# 9. Transistors: The Foundation of Modern Computing

A transistor is a semiconductor device that can control electrical current.

Transistors can function as:

- Electronic switches.
- Amplifiers.
- Signal-control devices.
- Building blocks for logic circuits.

Modern processors contain billions of transistors.

Two important transistor families are:

1. Bipolar Junction Transistors (BJT).
2. Field Effect Transistors (FET).

## 9.1 Bipolar Junction Transistor

A BJT has three semiconductor regions and three terminals.

The terminals are:

- Emitter.
- Base.
- Collector.

Two common types:

- NPN.
- PNP.

### NPN transistor

A small base current controls a larger collector current in its active operating region.

For a simplified common-emitter model:

\[
I_C\approx\beta I_B
\]

Where:

- \(I_C\) = Collector current.
- \(I_B\) = Base current.
- \(\beta\) = Current gain.

This is an approximate relationship, not an unlimited guarantee. The transistor must operate within its electrical limits.

## 9.2 Field Effect Transistor

A FET controls current through an electric field.

Important terminals include:

- Gate.
- Source.
- Drain.

MOSFET stands for Metal-Oxide-Semiconductor Field-Effect Transistor.

MOSFETs are extremely important in modern digital electronics.

---

# 10. MOSFET: The Key to Modern Processors

A MOSFET controls current through a semiconductor channel using an electric field created by the gate voltage.

### Main terminals

| Terminal | Purpose |
|---|---|
| Gate | Controls the channel |
| Source | Supplies carriers to the channel |
| Drain | Receives carriers from the channel |
| Body | Semiconductor substrate connection |

In a simplified n-channel enhancement MOSFET:

- Below the threshold condition, the channel is normally off.
- Applying sufficient positive gate-to-source voltage creates an inversion channel.
- The channel allows current to flow between drain and source under suitable conditions.

### Why are MOSFETs important?

They are:
- Small.
- Efficient as electronic switches.
- Suitable for dense integration.
- Capable of operating at high switching speeds.
- Fundamental to CMOS technology.

Modern CPUs and GPUs rely heavily on MOSFET-based integrated circuits.

---

# 11. Integrated Circuits (ICs)

An integrated circuit is a collection of electronic components fabricated together on a semiconductor substrate.

Instead of connecting individual transistors, resistors and other components separately, manufacturers fabricate complex electronic systems on semiconductor chips.

Examples include:
- Microprocessors.
- Memory chips.
- Voltage regulators.
- Audio processors.
- Communication controllers.
- Sensor interfaces.

### Types of integrated circuits

| Type | Purpose |
|---|---|
| Analog IC | Processes continuous electrical signals |
| Digital IC | Processes digital information |
| Mixed-signal IC | Combines analog and digital functions |
| Microprocessor | Executes general-purpose instructions |
| Microcontroller | Combines processing, memory and peripherals |
| Memory IC | Stores digital information |

---

# 12. Logic Gates: How Electronics Understand Binary

Digital circuits operate using logical states represented by binary values.

A simplified digital system represents these states as:

- 0: LOW.
- 1: HIGH.

Actual voltage ranges depend on the circuit's logic family and supply voltage.

## 12.1 AND Gate

Output is 1 only when both inputs are 1.

\[
Y=A\cdot B
\]

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## 12.2 OR Gate

Output is 1 when at least one input is 1.

\[
Y=A+B
\]

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

## 12.3 NOT Gate

Output is the opposite of its input.

\[
Y=\overline A
\]

| A | Y |
|---|---|
| 0 | 1 |
| 1 | 0 |

## 12.4 NAND and NOR Gates

NAND is the opposite of AND.

NOR is the opposite of OR.

These are universal gates because any Boolean function can be implemented using only NAND gates or only NOR gates.

### Why does this matter?

Logic gates combine to create:
- Adders.
- Multiplexers.
- Registers.
- Counters.
- Arithmetic Logic Units.
- Control circuits.

These components eventually become parts of processors and digital systems.

---

# 13. CMOS Technology

CMOS stands for Complementary Metal-Oxide-Semiconductor.

It uses complementary networks of NMOS and PMOS transistors.

A CMOS inverter is a simple example.

### How it works

- When input is LOW, the PMOS transistor pulls the output HIGH.
- When input is HIGH, the NMOS transistor pulls the output LOW.

Ideally, static current consumption is very low, apart from leakage and other non-ideal effects.

During switching, power is consumed.

A simplified dynamic power relationship is:

\[
P_{dynamic}=\alpha C V^2 f
\]

Where:

- \(\alpha\) = Switching activity factor.
- \(C\) = Effective switched capacitance.
- \(V\) = Supply voltage.
- \(f\) = Switching frequency.

This equation helps explain why voltage, capacitance and switching frequency influence processor power consumption.

---

# 14. Memory and Semiconductor Technology

Computer memory depends on semiconductor circuits.

Two major categories are SRAM and DRAM.

## 14.1 SRAM

Static Random Access Memory.

Characteristics:
- Uses transistor-based storage cells.
- Does not require periodic refresh while powered.
- Very fast.
- More expensive per bit than DRAM.
- Commonly used for processor caches.

## 14.2 DRAM

Dynamic Random Access Memory.

Characteristics:
- Stores information using capacitors and access transistors.
- Requires periodic refreshing.
- High storage density.
- Commonly used for system RAM.

### Comparison

| Feature | SRAM | DRAM |
|---|---|---|
| Storage mechanism | Typically a multi-transistor latch | Capacitor and access transistor |
| Refresh | Not required periodically | Required |
| Speed | Generally faster | Generally slower |
| Density | Lower | Higher |
| Cost per bit | Higher | Lower |
| Common use | CPU cache | Main memory |

### What about SSDs?

SSDs use NAND flash memory.

NAND flash stores information using charge-storage structures, commonly floating-gate or charge-trap cells.

Unlike RAM, NAND flash is non-volatile: it retains stored information without continuous power.

---

# 15. Semiconductor Manufacturing

Manufacturing a semiconductor chip is a complex process involving materials science, physics, chemistry and precision engineering.

Important processes include:

1. Silicon wafer preparation.
2. Oxidation.
3. Photolithography.
4. Deposition.
5. Etching.
6. Doping.
7. Ion implantation.
8. Chemical-mechanical planarisation.
9. Interconnect formation.
10. Wafer testing.
11. Dicing and packaging.

## 15.1 Photolithography

Photolithography transfers patterns onto a wafer using light-sensitive materials called photoresists.

It helps define extremely small structures on a semiconductor chip.

## 15.2 Etching

Etching selectively removes material to create desired patterns.

## 15.3 Doping

Doping introduces controlled impurity atoms into semiconductor regions to modify their electrical properties.

## 15.4 Packaging

After fabrication and testing, individual dies are packaged to provide:
- Electrical connections.
- Mechanical protection.
- Thermal management.
- Physical integration with circuit boards.

### Important concept: Process node

Terms such as 7 nm, 5 nm and 3 nm describe semiconductor manufacturing technology generations.

They should not be interpreted as the exact physical length of every transistor feature.

Modern process-node naming is not a single universal geometric measurement.

---

# 16. Electronic Circuit Components

Semiconductor devices are only part of electronics engineering.

Other components help regulate, store, filter and transfer electrical energy.

| Component | Symbol / Unit | Purpose |
|---|---|---|
| Resistor | Ω | Limits current and divides voltage |
| Capacitor | F | Stores electrical energy in an electric field |
| Inductor | H | Stores energy in a magnetic field |
| Diode | V, A | Controls current direction |
| Transistor | V, A | Switches or amplifies signals |
| Transformer | V, A | Transfers energy through magnetic coupling |
| Relay | Switching device | Electrically controlled switching |
| Crystal oscillator | Frequency | Provides a stable timing reference |

## 16.1 Resistor

A resistor limits current.

Example:

A 1 kΩ resistor connected across 5 V draws approximately:

\[
I=\frac{5}{1000}=0.005A
\]

That is 5 mA.

## 16.2 Capacitor

A capacitor stores electrical energy in an electric field.

\[
Q=CV
\]

Where:
- \(Q\) = Charge.
- \(C\) = Capacitance.
- \(V\) = Voltage.

Applications:
- Power supply filtering.
- Decoupling.
- Timing circuits.
- Signal coupling.

## 16.3 Inductor

An inductor stores energy in a magnetic field.

\[
V=L\frac{dI}{dt}
\]

Where:
- \(V\) = Inductor voltage.
- \(L\) = Inductance.
- \(dI/dt\) = Rate of change of current.

Applications:
- Switching regulators.
- Filters.
- Power converters.
- Radio-frequency circuits.

---

# 17. How Computer Hardware Uses These Components

Let's connect semiconductor physics to real computing hardware.

## CPU

A CPU contains:
- Logic gates.
- Registers.
- Arithmetic Logic Units.
- Control circuits.
- Cache memory.
- Clock distribution networks.

These circuits are fabricated using semiconductor technology.

## GPU

A GPU contains many processing units designed for parallel workloads.

It uses:
- Large transistor arrays.
- Arithmetic circuits.
- Memory controllers.
- High-speed interconnects.

## RAM

RAM stores data and instructions temporarily.

DRAM is commonly used as system memory, while SRAM is commonly used for processor caches.

## SSD

An SSD uses NAND flash memory and a controller to manage:
- Data storage.
- Error correction.
- Wear levelling.
- Garbage collection.
- Logical-to-physical address translation.

## Motherboard

A motherboard connects and powers components.

It includes:
- PCB copper traces.
- Power delivery circuits.
- Voltage regulators.
- Capacitors.
- Connectors.
- Chipsets and controllers.

---

# 18. Practical Electronics Tools and Testing

Learning electronics requires practical experimentation.

### Essential tools

| Tool | Purpose |
|---|---|
| Digital multimeter | Measures voltage, current and resistance |
| Breadboard | Builds temporary circuits |
| Oscilloscope | Displays voltage waveforms |
| Bench power supply | Provides controlled DC power |
| Soldering iron | Joins electronic components |
| Logic analyser | Examines digital signals |
| Component tester | Helps identify component characteristics |

### Software simulation tools

- LTspice: Circuit simulation.
- Falstad Circuit Simulator: Interactive circuit learning.
- KiCad: Electronic schematic and PCB design.
- Logisim Evolution: Digital logic design.
- Wokwi: Microcontroller and electronics simulation.

Official resources:
- https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html
- https://www.falstad.com/circuit/
- https://www.kicad.org/
- https://github.com/logisim-evolution/logisim-evolution
- https://wokwi.com/

---

# 19. Practical Experiments

Start with low-voltage, battery-powered circuits.

**Safety:** Never experiment directly with household mains electricity. Capacitors can retain dangerous charge even after power is disconnected. Avoid opening power supplies or working on live mains-connected equipment.

## Experiment 1: Ohm's Law

Components:
- 5 V DC supply.
- 1 kΩ resistor.
- Multimeter.
- Breadboard.

Calculate the expected current:

\[
I=\frac{5}{1000}=5mA
\]

Measure the actual voltage and current.

Compare your observations with the calculation.

## Experiment 2: LED Circuit

Components:
- LED.
- 330 Ω resistor.
- 5 V supply.
- Breadboard.

Connect the resistor in series with the LED.

Observe:
- LED polarity.
- Forward voltage.
- Current.
- Effect of changing resistance.

## Experiment 3: Capacitor Charging

Use a low-voltage RC circuit.

The time constant is:

\[
\tau=RC
\]

For:

\[
R=10k\Omega
\]

\[
C=100\mu F
\]

Then:

\[
\tau=10000\times0.0001=1s
\]

For an ideal RC charging circuit, the capacitor reaches approximately 63.2% of its final voltage after one time constant.

## Experiment 4: Logic Gates

Use a logic simulator to build:
- AND gate.
- OR gate.
- NOT gate.
- NAND gate.
- XOR gate.

Create truth tables and verify their outputs.

## Experiment 5: Transistor as a Switch

Use a suitable low-voltage NPN transistor circuit to control an LED.

Investigate:
- Base resistor.
- Base current.
- Collector current.
- Cutoff.
- Saturation.

Use a component datasheet to determine safe operating limits.

---

# 20. Troubleshooting Electronic Circuits

When a circuit does not work, do not randomly replace components.

Use a systematic process.

1. Verify the power supply.
2. Check circuit connections.
3. Confirm component polarity.
4. Measure voltage at important nodes.
5. Check continuity where appropriate.
6. Inspect for short circuits.
7. Compare measured values with expected values.
8. Consult component datasheets.
9. Isolate the faulty section.
10. Retest after correcting the issue.

### Common problems

| Problem | Possible cause |
|---|---|
| LED does not illuminate | Reverse polarity, missing supply or faulty LED |
| IC becomes hot | Incorrect wiring or excessive current |
| Circuit behaves unpredictably | Floating input or poor grounding |
| Voltage is unstable | Insufficient filtering or unstable supply |
| Transistor does not switch | Incorrect pinout or insufficient drive |
| Microcontroller resets | Supply instability or excessive load |

Always check the exact component datasheet. Two components in similar packages can have different pin arrangements.

---

# 21. Learning Roadmap

Follow this sequence to develop electronics knowledge progressively.

### Stage 1: Electrical foundations
- Voltage.
- Current.
- Resistance.
- Power.
- Ohm's Law.
- Kirchhoff's Laws.

### Stage 2: Semiconductor physics
- Atomic structure.
- Energy bands.
- Band gaps.
- Electron-hole pairs.
- Doping.
- PN junctions.

### Stage 3: Semiconductor components
- Diodes.
- BJTs.
- MOSFETs.
- LEDs.
- Photodiodes.
- Integrated circuits.

### Stage 4: Circuit engineering
- Resistors.
- Capacitors.
- Inductors.
- Filters.
- Rectifiers.
- Voltage regulators.
- Amplifiers.

### Stage 5: Digital electronics
- Binary logic.
- Logic gates.
- Boolean algebra.
- Flip-flops.
- Registers.
- Counters.
- Multiplexers.
- Arithmetic Logic Units.

### Stage 6: Computer hardware
- CPU architecture.
- RAM.
- Cache.
- SSD.
- GPU.
- Motherboard.
- Power delivery.

### Stage 7: Advanced engineering
- VLSI design.
- CMOS fabrication.
- PCB design.
- Embedded systems.
- Microcontrollers.
- FPGA development.
- Semiconductor manufacturing.

---

# 22. Knowledge Assessment

Try answering these without looking at your notes.

1. Why is silicon useful in semiconductor manufacturing?
2. What is the difference between a conductor, insulator and semiconductor?
3. What is an energy band gap?
4. Why does doping change semiconductor conductivity?
5. What are majority and minority charge carriers?
6. How does a PN junction work?
7. What is the difference between forward and reverse bias?
8. How does a transistor control current?
9. Why are MOSFETs important in modern processors?
10. What is the difference between SRAM and DRAM?
11. Why does DRAM require refreshing?
12. What is CMOS technology?
13. How do logic gates form an ALU?
14. Why does a CPU need a clock?
15. How does semiconductor manufacturing create billions of transistors on a chip?

---

# 23. Recommended References

### Books

1. *Electronic Devices and Circuit Theory* — Robert L. Boylestad and Louis Nashelsky.
2. *Microelectronic Circuits* — Adel S. Sedra and Kenneth C. Smith.
3. *The Art of Electronics* — Paul Horowitz and Winfield Hill.
4. *Digital Design* — M. Morris Mano and Michael D. Ciletti.

### Online learning

- All About Circuits: https://www.allaboutcircuits.com/
- Electronics Tutorials: https://www.electronics-tutorials.ws/
- MIT OpenCourseWare: https://ocw.mit.edu/
- Texas Instruments: https://www.ti.com/
- Analog Devices: https://www.analog.com/
- NPTEL: https://nptel.ac.in/

### Datasheets

Learn to read semiconductor datasheets.

Pay attention to:
- Absolute maximum ratings.
- Operating voltage.
- Current limits.
- Threshold voltage.
- Pin configuration.
- Power dissipation.
- Thermal characteristics.
- Electrical characteristics.

A datasheet is not merely a specification sheet. It is an engineering document that tells you how to use a component safely and correctly.

---

# Final Engineering Principle

A computer is not magic.

It is a highly organised system of physical components, electrical signals, semiconductor devices and logical operations.

An electron's behaviour in a semiconductor contributes to transistor operation. Transistors form logic circuits. Logic circuits form processors and memory. Those components form the computing systems that run our software.

**Understand the physics. Understand the component. Understand the circuit. Understand the system. Then build something of your own.**
