23EVC31   /   Experiment 3   /   2-bit flash ADC

1. Extract All to Exp3_ADC. Keep the circuit and models together.
2. In eSim choose Open Project, then the folder containing Exp3_ADC.proj.
3. Select Exp3_ADC. Click Simulation directly. Skip KiNg on this run.
4. Plot vin, q1 and q0 on separate axes. Read q1 first. A high output
   is 5 V and a low output is 0 V. Plot d3, d2 and d1 for the comparators.
5. Compare the four codes to Exp3_Results.pdf. The staircase is calculated
   from the two logic bits. For voltages in volts use (2*V(q1)+V(q0))/5.
   Waveforms.csv and Observations.csv are saved results of this run.

Manual pp. 24-27
The comparator polarity on page 24 is reversed relative to the rising
codes on page 26. VIN connects to IN+ and the references to IN- here.
I used four equal 10k resistors with a 4 V reference, 100k output loads,
generic behavioral comparator models with 5 V supply and an ideal priority
encoder. D0 is grounded. D3 has highest priority. Unspecified X entries
in the manual are shown at their simulated values in the PDF.
The ramp crosses 1, 2 and 3 V at 1.25, 2.50 and 3.75 ms. Read away
from the transitions. Resolution is 1 V per code.

Only if reconverting after changes
Transient start 0 sec, step 10 us, stop 5 ms.
V1 PWL field is 0 0 5m 4. V2 is 4 V and V3 is 5 V.
Use the adc_cmp folder for xu1, xu2 and xu3, and priority for xu4.
