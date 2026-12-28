# Airport to city centre fares

What it costs to get from the airport to the city centre: 41 airports, 86 fares, each one read on an official page (operator, airport, transport authority or city) and linked to it.

Compare them for your own group size on **[cematlas.com/tools/airport-fares](https://cematlas.com/tools/airport-fares)** ([version française](https://cematlas.com/fr/tools/airport-fares)).

Last check: 2026-12-26.

## What is in the file

[`airport-city-fares.csv`](airport-city-fares.csv), UTF-8, one line per option.

| Column | Meaning |
|---|---|
| `iata`, `airport`, `city`, `country` | the airport |
| `option` | `cheapest`, `fastest` (or the direct link) or `taxi` |
| `mode`, `name`, `to` | what you take and where it drops you |
| `currency`, `price`, `price_max` | standard adult single, per person; per car for taxis. `price_max` is the peak, night or far-zone price |
| `price_eur` | converted with the European Commission's monthly rates (InforEuro, December 2026) |
| `next_price`, `next_price_from` | a price already announced officially |
| `minutes` | journey time, when an official page gives it |
| `taxi_fare` | `flat` (regulated) or `estimate` (published by the airport or the city) |
| `note`, `source`, `source_url`, `checked` | conditions, page and date of the last check |

## Rules we follow

- No fare without an official page. If we could not read one, the line is missing.
- No passes, no online promotions, no private transfer companies.
- A taxi appears only with a regulated flat fare or an official estimate.
- "Cheapest" means the cheapest fare we could confirm. A coach whose price is not published officially may cost less.

## The table

| Code | City | Cheapest | Price | Fastest or direct | Taxi, per car |
|---|---|---|---|---|---|
| IST | Istanbul | Metro M11 | TRY 42.34 to 47.89 (€0.76) | TRY 470 (€8.45) |  |
| BKK | Bangkok | Airport Rail Link | THB 45 (€1.21) |  |  |
| DXB | Dubai | Metro Red Line | AED 5 to 6 (€1.24) |  |  |
| MAD | Madrid | EMT bus 200 | EUR 1.5 | EUR 4.5 to 5 | EUR 33 |
| SIN | Singapore | MRT (change at Tanah Merah) | SGD 2.37 (€1.68) |  | SGD 25 to 45 (€17.69) |
| NCE | Nice | Tram line 2 | EUR 1.7 |  | EUR 32 |
| HND | Tokyo | Keikyu Airport Line | JPY 330 (€1.89) |  | JPY 7600 to 9000 (€43.48) |
| LIS | Lisbon | Metro Red Line | EUR 1.92 |  | EUR 19 to 23 |
| DUB | Dublin | Dublin Bus 16 and 41 | EUR 2 to 2.6 |  | EUR 30 to 45 |
| PRG | Prague | Trolleybus 59 + metro line A | CZK 50 to 55 (€2.05) | CZK 200 (€8.18) | CZK 800 (€32.74) |
| LYS | Lyon | TCL bus 248 + tram T3 | EUR 2.1 to 2.5 | EUR 17.4 | EUR 70 to 95 |
| BUD | Budapest | Bus 200E + metro line M3 | HUF 850 (€2.30) | HUF 2500 (€6.76) |  |
| OPO | Porto | Metro line E | EUR 2.3 |  |  |
| MAN | Manchester | Bee Network bus | GBP 2 (€2.40) | GBP 5.2 to 6.2 (€6.23) |  |
| RAK | Marrakech | Bus 19 | MAD 30 (€2.73) |  | MAD 70 to 100 (€6.37) |
| BCN | Barcelona | TMB bus 46 | EUR 2.9 | EUR 7.75 |  |
| GVA | Geneva | SBB / Léman Express train | CHF 3 (€3.28) |  | CHF 50 to 60 (€54.60) |
| ARN | Stockholm | Bus 583 + commuter train from Märsta | SEK 43 (€3.84) | SEK 349 (€31.14) | SEK 825 (€73.61) |
| CPH | Copenhagen | Metro line M2 | DKK 30 (€4.01) | DKK 30 (€4.01) | DKK 250 to 400 (€33.45) |
| BER | Berlin | S-Bahn S9 | EUR 5 | EUR 5 | EUR 58 to 63 |
| CMN | Casablanca | ONCF airport train | MAD 60 (€5.46) |  |  |
| AMS | Amsterdam | NS Sprinter | EUR 5.5 |  |  |
| ATH | Athens | Express bus X95 | EUR 5.5 | EUR 9 | EUR 50 to 65 |
| VIE | Vienna | Railjet / REX7 | EUR 5.5 |  |  |
| NRT | Tokyo | Keisei Main Line (Limited Express) | JPY 1060 (€6.06) | JPY 2580 (€14.76) | JPY 29000 to 31000 (€165.89) |
| FRA | Frankfurt | S-Bahn S8 / S9 | EUR 6.9 |  |  |
| LHR | London | Piccadilly line | GBP 5.9 (€7.07) | GBP 26 (€31.14) | GBP 70 to 120 (€83.83) |
| EDI | Edinburgh | Airlink 100 | GBP 6 (€7.19) | GBP 7.9 (€9.46) |  |
| BRU | Brussels | STIB-MIVB bus 12 (Airport Line) | EUR 7.9 to 8.4 |  | EUR 50 |
| FCO | Rome | FL1 regional train | EUR 8 | EUR 14 | EUR 55 |
| ZRH | Zurich | S-Bahn / SBB train | CHF 7.4 (€8.08) |  | CHF 65 (€70.98) |
| MXP | Milan | Malpensa Shuttle | EUR 10 | EUR 15 | EUR 114 |
| VCE | Venice | ACTV Aerobus line 5 | EUR 10 |  |  |
| JFK | New York | AirTrain + subway (line E) | USD 11.75 (€10.72) | USD 14 to 16 (€12.78) | USD 70 (€63.89) |
| LGW | London | Southern | GBP 10.7 to 19.2 (€12.81) | GBP 24 (€28.74) |  |
| MUC | Munich | Lufthansa Express Bus | EUR 13.5 | EUR 15.1 | EUR 96 |
| CDG | Paris | RER B | EUR 14 |  | EUR 56 to 65 |
| ORY | Paris | Metro line 14 | EUR 14 to 14.8 |  | EUR 36 to 45 |
| MRS | Marseille | Airport coach A1 | EUR 15 |  | EUR 60 to 70 |
| LTN | London | Thameslink + Luton DART | GBP 17.2 to 21.5 (€20.60) | GBP 24.1 (€28.86) |  |
| STN | London | Stansted Express | GBP 21 to 23 (€25.15) |  |  |

## Spotted a fare that changed?

Open an issue with a link to the official page.

## See also

[City break prices](https://github.com/mimzyflow/city-break-prices): transit tickets and main sights in 70 cities, same rules.

## Licence

[Creative Commons Attribution 4.0](LICENSE). You may reuse the data, including commercially, if you credit **CEMAtlas** with a link to https://cematlas.com/tools/airport-fares.
