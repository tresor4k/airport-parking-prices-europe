# What airport parking costs in Europe: 13 airports compared

A week in a car park serving a European airport cost a median of **40.45 EUR in Palma de Mallorca** and
**95.75 EUR in Eindhoven** in October 2026. This dataset gives the lowest, median and highest public price for stays of 3, 7 and
14 days at 13 airports, from 75 car parks whose public prices were read on 11 and 12 October 2026.

## Median price by airport, in euros

| Airport | 3 days | 7 days | 14 days | Lowest and highest, 7 days | Prices read (7 days) |
|---|---|---|---|---|---|
| [Palma de Mallorca](https://parkandkeep.com/en/airport-parking/palma-de-mallorca) (PMI) | 25.95 | **40.45** | 73.56 | 34 to 56 | 5 |
| [Bordeaux](https://parkandkeep.com/en/airport-parking/bordeaux) (BOD) | 28 | **45.5** | 72.94 | 42 to 82 | 6 |
| [Brussels Zaventem](https://parkandkeep.com/en/airport-parking/brussels-zaventem) (BRU) | 33 | **46** | 87 | 32.91 to 75 | 9 |
| [Nuremberg](https://parkandkeep.com/en/airport-parking/nuremberg) (NUE) | 49 | **49** | 78 | 49 to 79 | 3 |
| [Charleroi](https://parkandkeep.com/en/airport-parking/charleroi) (CRL) | 36 | **50** | 66 | 30 to 65 | 8 |
| [Málaga](https://parkandkeep.com/en/airport-parking/malaga) (AGP) | 36.5 | **64.5** | 72 | 40.5 to 89 | 6 |
| [Bologna](https://parkandkeep.com/en/airport-parking/bologna) (BLQ) | 41 | **66** | 117.5 | 46.9 to 79 | 7 |
| [Paris Orly](https://parkandkeep.com/en/airport-parking/orly) (ORY) | 51 | **69** | 105 | 51 to 90 | 5 |
| [Stuttgart](https://parkandkeep.com/en/airport-parking/stuttgart) (STR) | 63 | **77.5** | 117.5 | 54 to 90 | 4 |
| [Amsterdam Schiphol](https://parkandkeep.com/en/airport-parking/amsterdam-schiphol) (AMS) | 54.48 | **87.48** | 150.99 | 51.99 to 137.49 | 6 |
| [Eindhoven](https://parkandkeep.com/en/airport-parking/eindhoven) (EIN) | 74.75 | **95.75** | 134.22 | 73 to 109.95 | 4 |

## Median price by airport, in Swiss francs

| Airport | 3 days | 7 days | 14 days | Lowest and highest, 7 days | Prices read (7 days) |
|---|---|---|---|---|---|
| [Geneva](https://parkandkeep.com/en/airport-parking/geneva) (GVA) | 62 | **108.1** | 180 | 70 to 195 | 5 |
| [Zurich](https://parkandkeep.com/en/airport-parking/zurich) (ZRH) | 100 | **156** | 245 | 120 to 159 | 5 |

Swiss prices stay in francs: converting them would add an exchange rate that no operator charges.

## What the figures show

- **A second week usually costs less than the first.** Of the 66 car parks with a price for both stays, 58 charge less than twice their 7-day price for 14 days.
- **The choice of car park can matter as much as the airport.** At Geneva, the dearest car park we read costs 2.8 times the cheapest for the same 7 days.

## How the prices were read

Each price is the public price of a 3, 7 or 14-day stay on the operator's own website: a quote for a stay in November 2026, or the published rate card. An airport
appears only when at least 3 prices exist for the same length of stay and the same currency.
[Full method and field dictionary](https://parkandkeep.com/en/data/airport-parking-index), [how car parks are ranked](https://parkandkeep.com/en/airport-parking/how-we-rank).

## Limits

- One survey, on two days. It does not show whether prices rise in summer.
- Not every operator publishes all three stay lengths, so the medians for 3, 7 and 14 days can rest on slightly different car parks.
- Between 3 and 9 prices per airport: a sample, not the whole market. It includes some official airport car parks, for example those of Aena in Spain.
- Prices move with demand and promotions. No operator is bound by these figures.

## Files

- `data/airport-parking-prices.csv`: one row per airport and length of stay (minimum, median, maximum, number of prices, dates read).
- The 521 car parks of 46 airports behind these figures, with their services and distance: [airport-parking-index](https://github.com/tresor4k/airport-parking-index).

## Licence

CC BY 4.0. Credit: Park & Keep, https://parkandkeep.com/en/data/airport-parking-index
