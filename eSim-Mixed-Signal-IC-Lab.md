# Mixed Signal IC Laboratory in eSim

**23EVC31 · Experiments 3–9** · [@aadhivlsi-cell](https://github.com/aadhivlsi-cell)

Choose a circuit below. Each ZIP includes an editable KiCad schematic, device models, the Ngspice netlist and saved simulation data. Open the PDF to preview the circuit, waveforms and readings before downloading.

| No. | eSim project | What to look for | Download | Results |
| --- | --- | --- | --- | --- |
| 3 | [2-bit flash ADC](https://github.com/aadhivlsi-cell/Exp3_ADC) | Watch the code change at 1, 2 and 3 V. | [ZIP](https://github.com/aadhivlsi-cell/Exp3_ADC/archive/refs/heads/main.zip) | [PDF](https://github.com/aadhivlsi-cell/Exp3_ADC/blob/main/Exp3_Results.pdf) |
| 4 | [4-bit binary-weighted DAC](https://github.com/aadhivlsi-cell/Exp4_DAC) | Check all 16 levels and the 0.625 V step. | [ZIP](https://github.com/aadhivlsi-cell/Exp4_DAC/archive/refs/heads/main.zip) | [PDF](https://github.com/aadhivlsi-cell/Exp4_DAC/blob/main/Exp4_Results.pdf) |
| 5 | [LM741 voltage follower](https://github.com/aadhivlsi-cell/Exp5_LM741) | Compare the amplitude of the input and output. | [ZIP](https://github.com/aadhivlsi-cell/Exp5_LM741/archive/refs/heads/main.zip) | [PDF](https://github.com/aadhivlsi-cell/Exp5_LM741/blob/main/Exp5_Results.pdf) |
| 6 | [Schmitt trigger](https://github.com/aadhivlsi-cell/Exp6_Schmitt) | Find both switching thresholds on a sine wave. | [ZIP](https://github.com/aadhivlsi-cell/Exp6_Schmitt/archive/refs/heads/main.zip) | [PDF](https://github.com/aadhivlsi-cell/Exp6_Schmitt/blob/main/Exp6_Results.pdf) |
| 7 | [Sample and hold](https://github.com/aadhivlsi-cell/Exp7_SampleHold) | See the capacitor hold a sample between clock pulses. | [ZIP](https://github.com/aadhivlsi-cell/Exp7_SampleHold/archive/refs/heads/main.zip) | [PDF](https://github.com/aadhivlsi-cell/Exp7_SampleHold/blob/main/Exp7_Results.pdf) |
| 8 | [Sampling and reconstruction](https://github.com/aadhivlsi-cell/Exp8_Sampling) | Compare the original sine wave with the recovered signal. | [ZIP](https://github.com/aadhivlsi-cell/Exp8_Sampling/archive/refs/heads/main.zip) | [PDF](https://github.com/aadhivlsi-cell/Exp8_Sampling/blob/main/Exp8_Results.pdf) |
| 9 | [PWM LED dimmer](https://github.com/aadhivlsi-cell/Exp9_PWM) | Measure mean LED current as duty cycle rises from 10% to 90%. | [ZIP](https://github.com/aadhivlsi-cell/Exp9_PWM/archive/refs/heads/main.zip) | [PDF](https://github.com/aadhivlsi-cell/Exp9_PWM/blob/main/Exp9_Results.pdf) |

## Which experiment should I start with?

- **First time using eSim** — Start with the [voltage follower](https://github.com/aadhivlsi-cell/Exp5_LM741). Plot `vin` and `vout` separately if they appear to form a single line.
- **Data conversion** — Compare the [analog-to-digital converter](https://github.com/aadhivlsi-cell/Exp3_ADC) with the [digital-to-analog converter](https://github.com/aadhivlsi-cell/Exp4_DAC). The first turns a ramp into two bits. The second turns four bits into a staircase.
- **Sampling** — Run [sample and hold](https://github.com/aadhivlsi-cell/Exp7_SampleHold) before [waveform reconstruction](https://github.com/aadhivlsi-cell/Exp8_Sampling). Both use a 10 kHz clock and a 1 kHz input.
- **Switching and control** — Try the [Schmitt trigger](https://github.com/aadhivlsi-cell/Exp6_Schmitt) to study hysteresis or the [LED dimmer](https://github.com/aadhivlsi-cell/Exp9_PWM) to explore pulse-width modulation.

## Run a project in FOSSEE eSim

1. Extract the ZIP. Remove the `-main` suffix from the folder containing the `.proj` file. For example, rename `Exp3_ADC-main` to `Exp3_ADC`.
2. Choose **Open Project** and select that folder. Keep the models in their original subfolders.
3. Select the project in the sidebar and click **Simulation**. The converted netlist is included, so skip KiNg on the first run.
4. Select the signals listed in the project's README and click **Plot**. Compare your traces with the PDF.

If you edit the schematic and see a **TSTEP** error after conversion, check the transient step and stop time in the project's `README.txt`. Choose the units in their dropdowns and use a positive step.
