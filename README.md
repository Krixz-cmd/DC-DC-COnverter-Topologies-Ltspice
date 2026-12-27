# DC-DC-COnverter-Topologies-Ltspice
A basic student level LTspice simulation of a 100 kHz open-loop boost converter (12 V input), with waveforms and component stress analysis
# Open-Loop DC-DC Boost Converter (LTspice)

An LTspice simulation of a non-synchronous boost converter that steps 12 V up to about 46 V into a 24 Ω load, switching at 100 kHz.

This is a simulation study. **The selected MOSFET and diode are underrated for this operating point**, so do not build it as is (see [Known limitations](#known-limitations)).

## Circuit

| Ref | Part / value | Role |
|-----|--------------|------|
| V1 | 12 V DC | Input supply |
| L1 | 470 µH | Boost inductor |
| M1 | BSZ0905NS | Low-side switch |
| D1 | MBRS140 | Schottky rectifier |
| C1 | 22 µF | Output capacitor |
| R1 | 24 Ω | Load |
| V2 | `PULSE(0 12 0 0 0 7u 10u)` | Gate drive |

Analysis: `.tran 5m`

## Operating point

| Quantity | Value |
|----------|-------|
| Switching frequency | 100 kHz |
| Programmed on-time | 7 µs (D = 0.70) |
| Ideal output at D = 0.70, V_out = V_in / (1 − D) | 40 V |
| Simulated load current | ≈ 1.93 A |
| Output voltage (from I × R) | ≈ 46 V |
| Output power | ≈ 90 W |

The output is higher than the 40 V ideal. The likely cause is that LTspice applies non-zero default edge times when rise and fall are set to 0, which lengthens the effective on-time to roughly 0.74–0.75.

## Results

### Load current
![Load current](images/load_current.png)

Starts near 0.5 A, overshoots to about 2.3 A at 1.4 ms, and settles near 1.93 A.

### Switch node voltage
![Switch node voltage](images/switch_node.png)

The first 1.6 ms of start-up. Peaks reach about 56 V during the overshoot.

### Diode current
![Diode current](images/diode_current.png)

Pulses peak near 11 A during start-up and about 8 A in steady state.

## How to run

1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html).
2. Open `boost_converter.asc`.
3. Run the simulation.
4. Probe `I(R1)`, `I(D1)` and the switch node.

## Known limitations

- **MOSFET voltage:** BSZ0905NS is a 30 V part, while the switch node sees about 47 V in steady state and 56 V at start-up. The simulation model does not show the failure.
- **Diode ratings:** MBRS140 is rated 40 V and 1 A average. The circuit needs about 46 V blocking (56 V at start-up) and 1.9 A average.
- **Inductor current:** L1 carries about 7.5 A average, so a real part needs a saturation rating well above that, including start-up.
- **Open loop:** there is no feedback, so output varies with load and input.
- **No soft start:** this contributes to the start-up overshoot.

## Next steps

- [ ] Use a MOSFET rated 80–100 V
- [ ] Use a Schottky diode rated at least 80 V and 5 A
- [ ] Set explicit gate rise and fall times
- [ ] Add closed-loop voltage control and soft start
- [ ] Measure efficiency and output ripple
