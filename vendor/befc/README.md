# BeFC

Two single-use enzymatic biofuel cells (glucose and oxygen, carbon electrodes, gel electrolyte) are runnable source approximations. Each directory contains `catalog.json`, `part.json` and `characterization.json`. The figures come from BeFC's one-page datasheet "0.75V Cell (1S)", revision 2026.07_v1, identified by SHA-256 in each characterization record. The datasheet is not redistributed and had no public download link when reviewed; the product pages state no electrical figures.

| Model | Outline | Active area | Capacity | Model voltage | Continuous power | Life claimed |
| --- | --- | --- | --- | --- | --- | --- |
| [Label](label-biofuel-cell/part.json) | 80 × 70 mm | 10 cm² | 20 mAh | 0.53 V | 50 µW | 21 days |
| [Wearable](wearable-biofuel-cell/part.json) | 53.4 × 30 mm | 2.5 cm² (estimated) | 5 mAh | 0.53 V | 12.5 µW | 14 days |

The engine's cell model holds one fixed voltage, a charge capacity, a current limit and an optional life. That shapes four choices:

- **Voltage.** The cells are nominally 0.75 V, but the typical 10 kΩ discharge (IEC 60086) falls from 0.69 V to 0.335 V over 400 h. The model uses its mean, 0.53 V, so that 20 mAh carries the 10.6 mWh the curve delivers; 0.75 V would overstate the energy by about 40%. The wearable sheet has no curve, so it takes the label cell's mean.
- **Active area.** The datasheet's power and energy densities are per active area, not per outline. The label sheet states 10 cm² in its refrigerated chart, and its cell table agrees (15 mW peak, 20 mAh). The wearable's active area is not stated; 2.5 cm² follows from its 5 mAh.
- **Power.** A harvesting chip is offered the constant power density only: 5 µW/cm². The short peaks (100 µW/cm² for 5 min, 1.5 mW/cm² for 5 s) are not modeled.
- **Life.** The sheets give an operational lifespan of at least 21 days (label, BLE with temperature every 10 minutes) and 14 days (wearable, every minute). Life after activation at lighter loads is not stated, so the model never claims more than those figures. This is a modeling limit, not a manufacturer rating.

Not modeled: voltage against load and state of charge, internal resistance, temperature and humidity (the label sheet shows 4.4 mAh at −15 °C and 16 mAh at 5 °C), activation, and capacity lost in storage (typical < 10% after > 3 months at 20–25 °C).

Connected to the ONiO.zero harvesting input, the model voltage and the end of the discharge curve both sit above the chip's 250 mV input minimum. Whether the chip cold-starts from an empty store at these voltages is not characterized.
