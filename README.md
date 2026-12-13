# 3d-cost-calculator

Price a 3D print from filament, electricity, printer wear, a failure buffer, labour and margin.

Live: https://ttsvetkoff.github.io/3d-cost-calculator/

## How it works

- filament = grams × spool price ÷ spool grams (use slicer weight incl. purge/prime tower)
- power = hours × watts ÷ 1000 × price per kWh
- wear = hours × (printer price ÷ life hours + parts per hour)
- failure buffer = (filament + power + wear) × failure %
- labour = hands-on minutes ÷ 60 × hourly rate
- price = (cost) × (1 + margin %), then min price and round-up

Settings are saved in the browser (localStorage). Single static file, no build.
