# Smog readings: DHA Phase 6, Lahore

Monthly averages of daily smog and weather readings for DHA Phase 6, Lahore, from 1 October to 21 December 2026. Each month's folder has the day-by-day data, a written summary for every day, and a link to the Google Sheet.

## Monthly averages: air quality

| Month | Days | Avg PM2.5 (µg/m³) | × Pakistan limit (35) | Avg PM10 (µg/m³) | Avg US AQI | Smoggiest day | Cleanest day |
|---|---:|---:|---:|---:|---:|---|---|
| [October 2026](./October%202026%20%28Grade-10%29/SMOG%20data%20readings) | 31 | 67 | 1.9× | 88 | 154 | 21 Oct (115) | 15 Oct (36) |
| [November 2026](./November%202026%20%28Grade-10%29/SMOG%20data%20readings) | 30 | 118 | 3.4× | 127 | 199 | 30 Nov (208) | 16 Nov (49) |
| [December 2026 (1 to 21)](./December%202026%20%28Grade-10%29/SMOG%20data%20readings) | 21 | 110 | 3.1× | 115 | 195 | 3 Dec (237) | 10 Dec (50) |
| **All three months** | 82 | **97** | 2.8× | 109 | 181 | 3 Dec (237) | 15 Oct (36) |

## Days in each AQI band

| Month | Unhealthy for sensitive groups | Unhealthy | Very unhealthy | Hazardous |
|---|---:|---:|---:|---:|
| October 2026 | 12 | 19 | 0 | 0 |
| November 2026 | 2 | 15 | 13 | 0 |
| December 2026 (1 to 21) | 1 | 14 | 4 | 2 |
| All three months | 15 | 48 | 17 | 2 |

No day in the period reached the Good or Moderate bands.

## Monthly averages: weather

| Month | Avg max temp (°C) | Avg min temp (°C) | Avg humidity (%) | Total rain (mm) | Avg wind (km/h) |
|---|---:|---:|---:|---:|---:|
| October 2026 | 30.1 | 19.9 | 72 | 36.9 | 5.2 |
| November 2026 | 26.4 | 14.8 | 67 | 0.0 | 3.9 |
| December 2026 (1 to 21) | 18.8 | 10.0 | 79 | 9.6 | 4.4 |
| All three months | 25.8 | 15.5 | 72 | 46.5 | 4.5 |

## Average PM2.5 by month

```mermaid
xychart-beta
    title "Average PM2.5 by month (µg/m³)"
    x-axis ["October", "November", "December (1-21)"]
    y-axis "PM2.5 (µg/m³)" 0 --> 140
    bar [67, 118, 110]
```

November was the worst month on average. The single worst day was 3 December, during the early-December smog episode, and the cleanest was 15 October after rain.

## Folders

- [October 2026 (Grade-10) / SMOG data readings](./October%202026%20%28Grade-10%29/SMOG%20data%20readings)
- [November 2026 (Grade-10) / SMOG data readings](./November%202026%20%28Grade-10%29/SMOG%20data%20readings)
- [December 2026 (Grade-10) / SMOG data readings](./December%202026%20%28Grade-10%29/SMOG%20data%20readings)

## Source

Smog figures come from the CAMS atmospheric model via the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api), and weather from the [Open-Meteo Historical Forecast API](https://open-meteo.com/en/docs/historical-forecast-api), for 31.47° N, 74.46° E. These are model estimates, not sensor measurements: on the heaviest smog days they read lower than the Punjab EPA's DHA Phase 6 station. Pakistan's 24-hour PM2.5 limit is 35 µg/m³. December covers 1 to 21 December only, and 21 December is a partial day.
