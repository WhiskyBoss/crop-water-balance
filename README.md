# 作物水分平衡 Crop Water Balance

FAO-56 Penman–Monteith ET₀ + stage-varying Kc driving a daily soil-water bucket model (TAW/RAW/Ks), with an irrigation-scheduling optimizer trading yield loss (Ky relation) against water use.

## Features
- ET₀ from temperature, humidity, wind, solar radiation (FAO-56 form)
- Four crops with ini/dev/mid/late Kc curves
- Daily depletion bucket, stress days, drainage, relative yield
- Threshold sweep + optimizer (yield − λ·water), Pareto-style table
- Canvas chart, zh-Hant UI, mobile-first, zero external dependencies

## Disclaimer
非營利教育用途，模型為教學示意，參數為示意值，非農業專業建議。
