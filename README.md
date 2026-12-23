China has about 400 kg of vegetables per person a year. That is more than three times as much as the United States, and nine times what China had in 1970. This dataset gives the fruit and vegetables available per person in about 180 countries and territories, 140 of them back to 1961.

## What stands out

- **China has the most vegetables of any country,** at 398 kg a person in 2024, just ahead of Albania. The world average is 146 kg.
- **China's fruit has grown even faster.** It went from 4 kg a person in 1970 to 115 kg in 2024.
- **The world has more than twice as much of both as in 1961.** Vegetables went from 64 kg to 146 kg a person, and fruit from 38 kg to 86 kg.
- **Japan has less fruit than it used to.** It had 63 kg a person in 1972 and 40 kg in 2024.

## Data

`data/fruit-and-vegetables-per-person.csv` has one row per country or region, year and series, in kilograms per person per year.

- `all_vegetables_kg` and `all_fruit_kg`: the totals.
- Vegetables are split into tomatoes, onions and all others. Fruit is split into eleven kinds, from apples to plantains.
- `area_type`: `country`, or `group` for the world, regions and FAO's other groups.
- `series`: `2010 onwards` is FAO's current series. `1961 to 2013` is its older one. We keep both, and they overlap from 2010 to 2013.

"China" is mainland China. Hong Kong, Macao and Taiwan have their own rows, and there is a group row for all four.

## Caveats

- **China's figure is what its farms report growing, not what people report eating.** Household surveys in China record far less.
- **Melons count as vegetables here.** FAO puts watermelons and other melons with vegetables, not fruit. They are about 45 kg of China's 398.
- **Croatia's vegetables look wrong from 2016.** They jump from 130 kg a person in 2015 to 318 the next year, apparently because FAO starts counting a large crop of green maize as sweetcorn eaten.
- **This is food available, not food eaten.** FAO takes what is grown, adds imports, subtracts exports and other uses, and divides by population. It includes peel, stalks and what shops and homes throw away, so people eat well under these amounts.
- **Don't join the two series without checking.** For vegetables in China, India and the world they agree closely. In the United States the current series is about a tenth higher for vegetables and a fifth higher for fruit. For more than half of countries the vegetable figures differ by more than a tenth in 2012. Britain's jump from 89 kg in 2009 to 158 kg in 2010 is the change of method, not a change of diet.
- **Potatoes and dry beans, peas and lentils are not counted.** Green beans, green peas and sweetcorn are. Fruit juice is counted as fruit, and wine is not.
- FAO flags all of these per-person figures as estimates, and revises recent years.
- For meat and fish, see [meat per person](https://datahub.io/core/meat-consumption-by-country) and [fish per person](https://datahub.io/core/fish-consumption-by-country).

## Source and licence

Food and Agriculture Organization of the United Nations (FAO), licensed under [Creative Commons Attribution 4.0](https://www.fao.org/contact-us/terms/db-terms-of-use/en/). FAO's page adds further terms, among them that the data may not be used to promote a commercial product. We shortened some country names. FAO does not endorse this dataset.

- FAO. 2026. FAOSTAT: Food Balances (2010-). Accessed on 23 December 2026. https://www.fao.org/faostat/en/#data/FBS. Licence: CC-BY-4.0.
- FAO. 2023. FAOSTAT: Food Balances (-2013, old methodology and population). Accessed on 23 December 2026. https://www.fao.org/faostat/en/#data/FBSH. Licence: CC-BY-4.0.

## Upkeep

Updated annually, when FAO revises its food balances. A GitHub Actions job looks every quarter, runs `python3 scripts/build.py` and a data check, and commits if the figures changed. The figures above are from FAO's release of 21 December 2026.
