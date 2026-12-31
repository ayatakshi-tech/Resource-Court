# Resource Court
DUNESDAY, Track 2 (Arrakis Pulse). Finds missing water and spice, warns of sandworms and storms, and plans who gets what.

## Run
Open `resource-court.html` in a browser. No install or server is needed. All data is simulated.

## How it works
| Part | Method |
|---|---|
| Leak and theft detection | Rule: measured water more than 8% above reported is flagged. A spice gap in the same settlement suggests theft |
| Sandworm risk | Logistic regression (vibration, sand heat, past sightings), trained in the browser on 800 simulated records, tested on 200 |
| Storm planning | Days of water and fuel compared with storm arrival plus length |
| Rationing | Search for a plan that keeps homes as high as possible, then mining, within safe sectors. Hospitals stay at 100% |

## Demo (about 2 minutes)
1. Show that the reported figures look safe.
2. "Judge: tamper secretly", and a judge taps a settlement.
3. "Hold Court": suspect, deadline, plan.
4. Move the appeal sliders to show the cost of each choice.
5. Move the storm sliders, then take new sensor readings.

## Limits
Simulated data only. The storm forecast is entered by hand. Only one suspect is flagged per case. A flagged gap needs inspection before any penalty.
