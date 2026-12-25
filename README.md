# 2-bit flash ADC in eSim

**23EVC31 · Mixed Signal IC Laboratory · Experiment 3** · [All 7 eSim projects and results](https://github.com/aadhivlsi-cell/Exp3_ADC/blob/main/eSim-Mixed-Signal-IC-Lab.md)

Three comparators and a priority encoder convert a 0–4 V ramp to two bits. Read Q1 first. The output changes from 00 to 01, 10 and 11 at 1, 2 and 3 V.

[Download project ZIP](https://github.com/aadhivlsi-cell/Exp3_ADC/archive/refs/heads/main.zip) · [Circuit, waveforms and results](Exp3_Results.pdf) · [Simulation data](Waveforms.csv)

## Run the simulation

1. Extract the ZIP. Rename the folder containing `Exp3_ADC.proj` to `Exp3_ADC` so the folder and project names match.
2. In FOSSEE eSim, choose **Open Project** and select that folder.
3. Select the project in the sidebar and click **Simulation**. The Ngspice netlist is ready, so skip KiNg for the first run.
4. Select `vin`, `q1`, `q0` and click **Plot**.

Compare the reference ladder taps with the switching points. The comparator outputs are d1, d2 and d3.

[Editable KiCad schematic](Exp3_ADC.kicad_sch) · [Ngspice netlist](Exp3_ADC.cir.out) · [Setup and model notes](README.txt)

## More eSim experiments

- 4 · [4-bit binary-weighted DAC](https://github.com/aadhivlsi-cell/Exp4_DAC)
- 5 · [LM741 voltage follower](https://github.com/aadhivlsi-cell/Exp5_LM741)
- 6 · [Non-inverting Schmitt trigger](https://github.com/aadhivlsi-cell/Exp6_Schmitt)
- 7 · [Sample and hold circuit](https://github.com/aadhivlsi-cell/Exp7_SampleHold)
- 8 · [Waveform sampling and reconstruction](https://github.com/aadhivlsi-cell/Exp8_Sampling)
- 9 · [PWM LED dimmer](https://github.com/aadhivlsi-cell/Exp9_PWM)
