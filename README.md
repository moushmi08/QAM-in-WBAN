# QAM in WBAN - 16-QAM Modulator Circuit Design

A discrete analog circuit that implements 16-QAM modulation, done for the
**Communication Theory and Systems 2** course, aimed at Wireless Body Area
Network (WBAN) applications.

## Team

- Swathy Krishna Sajeev (B210055EC)
- T K Sreevatsa Murthy (B210656EC)
- Thondepu Moushmi (B210745EC)

## About the Project

Instead of building 16-QAM from four separate QPSK circuits like the
textbook approach, we modified a single QPSK circuit to get there directly splitting a 4-bit input into Inphase and Quadrature halves, running each
through its own 2-bit R-2R DAC, and using an analog switch to flip the
sign based on the MSB. Both components get multiplied with a 1 kHz carrier
(one with the carrier itself, the other with a 90°-shifted version made
using an all-pass filter), and finally combined with a summing amplifier
to get the modulated output.

Working out the phase-shift filter values was probably the trickiest part
— getting exactly 90° at 1 kHz meant solving for the right RC combination
by hand.

The report PDF in this repo has the full block diagram, the bit-to-voltage
mapping table, the constellation diagram, and the hand-drawn circuit
schematics with all the calculations.

## Tools Used

- Op-amp based analog design (summing amplifier, all-pass filter, analog switches)
- R-2R DAC
