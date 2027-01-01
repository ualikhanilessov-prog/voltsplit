# VoltSplit

A single-file DC voltage divider calculator. Download [index.html](index.html) and open it in a browser. No installation or network connection required.

Enter the supply voltage in volts and both resistances in kΩ. R1 connects the supply to the output. R2 connects the output to ground. The calculator assumes no external load.

- Output voltage = Vin × R2 / (R1 + R2)
- Current in mA = Vin / (R1 + R2)

For 12 V, 10 kΩ and 5 kΩ, expect **4 V** and **0.8 mA**. Change R2 to 10 kΩ for 6 V, or press Reset example to restore the defaults.

[MIT License](LICENSE)
