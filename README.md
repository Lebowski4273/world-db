English | [Deutsch](README.de.md)

# world database with current data (December 2026)

This is the MySQL sample database world (`world-db.tar.gz` from
downloads.mysql.com) with new data. The figures in the original are about 30
years old. Population, life expectancy, GDP, heads of state, cities and
languages have been researched again, as of 9 December 2026.

The tables and column names are the same as in the original, so existing SQL
exercises still run. There are two extra columns:

- `country.HeadOfGovernment`: the head of government, next to the head of state
  (Germany: Frank-Walter Steinmeier is head of state, Friedrich Merz heads the
  government).
- `city.LocalName`: the name of the city in the local language, for example
  `München`, `Москва` or `北京`.

Where no source gives a language share, `countrylanguage.Percentage` is `NULL`
instead of `0.0`.

The data come from open sources such as Wikidata and the CIA World Factbook.
You may use the database freely ([CC0](#license)).

The new version was generated entirely by AI. Claude (Opus 5.5) was used. The following prompt was used:

```text
The world database included as an example with MySQL is outdated. Read the 
database and research the updated content. Only use free available content 
(CC0). 
Some countries have a head of state who does not currently conduct the business 
of government (e.g., in Germany, the Chancellor is the Federal Chancellor, but 
the President is the head of state). Add another column listing these 
individuals. Add a column with the name of the city in the local language. Then
 create an SQL file that can be used with MariaDB, MySQL, and 
SQLite. The original database is attached.
```

## Import

| System | Command |
|---|---|
| MySQL 8.0.16+ | `mysql -u root -p < world.sql` |
| SQLite 3 | `sqlite3 world.db < world.sql` |

Like the original script, it drops an existing MySQL database `world` before
recreating it.

For SQLite there is also the ready-made database file `world.db`. It was built
from `world.sql` and opens without an import.

## Contents

| Table | Rows |
|---|---|
| `country` | 250 |
| `city` | 4,136 |
| `countrylanguage` | 892 |

## Schema

Relational schema (primary key underlined, foreign key marked with ↑):

- country(<u>Code</u>, Name, Continent, Region, SurfaceArea, IndepYear, Population, LifeExpectancy, GNP, GNPOld, LocalName, GovernmentForm, HeadOfState, HeadOfGovernment, ↑Capital, Code2)
- city(<u>ID</u>, Name, LocalName, ↑CountryCode, District, Population)
- countrylanguage(<u>↑CountryCode</u>, <u>Language</u>, IsOfficial, Percentage)

Relationships:

- `city.CountryCode` references `country.Code`: every city belongs to one country, a country has many cities.
- `countrylanguage.CountryCode` references `country.Code`: a country has many languages.
- `country.Capital` references `city.ID`. The database does not enforce this key (as in the original), because `country` and `city` reference each other.

### country

| Column | Type | NULL | Key | Meaning |
|---|---|---|---|---|
| Code | CHAR(3) | no | PK | ISO 3166 alpha-3 code (Kosovo: `XKX`) |
| Name | CHAR(52) | no | | English name |
| Continent | VARCHAR(13) | no | | Asia, Europe, North America, Africa, Oceania, Antarctica or South America |
| Region | CHAR(26) | no | | UN M49 sub-region |
| SurfaceArea | DECIMAL(10,2) | no | | Area in km² |
| IndepYear | SMALLINT | yes | | Year of independence |
| Population | INT | no | | Inhabitants |
| LifeExpectancy | DECIMAL(3,1) | yes | | Life expectancy in years |
| GNP | DECIMAL(10,2) | yes | | GDP in million US$, latest year |
| GNPOld | DECIMAL(10,2) | yes | | GDP in million US$, an earlier year |
| LocalName | CHAR(60) | no | | Name in the local language |
| GovernmentForm | VARCHAR(100) | no | | Form of government |
| HeadOfState | CHAR(60) | yes | | Head of state |
| HeadOfGovernment | CHAR(60) | yes | | Head of government (new) |
| Capital | INT | yes | FK → city.ID | Capital city |
| Code2 | CHAR(2) | no | | ISO 3166 alpha-2 code |

### city

| Column | Type | NULL | Key | Meaning |
|---|---|---|---|---|
| ID | INTEGER | no | PK | Number of the city (AUTO_INCREMENT in MySQL) |
| Name | CHAR(35) | no | | English name of the city |
| LocalName | VARCHAR(50) | no | | Name in the local language, e.g. `München`, `Москва`, `北京` |
| CountryCode | CHAR(3) | no | FK → country.Code | Country |
| District | VARCHAR(100) | no | | State, province or region (first administrative level) |
| Population | INT | no | | Inhabitants |

### countrylanguage

| Column | Type | NULL | Key | Meaning |
|---|---|---|---|---|
| CountryCode | CHAR(3) | no | PK, FK → country.Code | Country |
| Language | CHAR(30) | no | PK | Language |
| IsOfficial | CHAR(1) | no | | `T` = official language, `F` = not official |
| Percentage | DECIMAL(4,1) | yes | | Share of speakers in percent (`NULL` = unknown) |

SQLite stores these types by affinity: `CHAR`/`VARCHAR` as TEXT, `INT`/`SMALLINT` as INTEGER, `DECIMAL` as NUMERIC.

## Changes compared to the original

- `city.LocalName` comes right after `Name`. For 2,211 cities the two names are
  the same, for example `Berlin` or `Chicago`.
- `country.HeadOfGovernment` comes right after `HeadOfState`. In presidential
  systems such as the USA, both columns name the same person. For Switzerland it
  says "Federal Council", since the council governs collectively.
- `Continent` and `IsOfficial` were `ENUM` columns. SQLite has no `ENUM` type, so
  they are now `CHAR`/`VARCHAR` with a `CHECK` constraint. The one difference in
  queries: `ORDER BY Continent` sorts alphabetically instead of in ENUM order.
- Some columns are longer: `city.District` and `country.GovernmentForm` are
  `VARCHAR(100)`, `country.LocalName` is `CHAR(60)`.
- Missing values are `NULL` instead of `0.00`, also in
  `countrylanguage.Percentage` (the original had `NOT NULL DEFAULT 0.0`). Use
  `WHERE Percentage IS NULL` to find languages without a known share. `SUM` and
  `AVG` skip these rows.
- The cities have new IDs.
- `SELECT *` returns the two new columns as well, and an `INSERT` without a
  column list needs values for them.

## How the data were compiled

Countries: the 249 entries of ISO 3166-1 plus Kosovo.

- `Name`, `Code`: Wikidata. `Code2`, `Continent`, `Region`: UN M49.
- `Population`: the newer of the two estimates from the CIA World Factbook
  (mostly 2024 or 2025) and Wikidata.
- `LifeExpectancy`, `SurfaceArea`, `IndepYear`, `GovernmentForm`, `LocalName`:
  CIA World Factbook; Wikidata where the Factbook has no entry.
- `GNP`: nominal GDP in million US$ from the Factbook (mostly 2024) or Wikidata,
  whichever is newer. `GNPOld`: an earlier year from Wikidata.
- `HeadOfState`, `HeadOfGovernment`: researched one by one, as of 7 to 9
  December 2026.
- `Capital`: Wikidata. Where Wikidata names several capitals, the seat of
  government was chosen (Bolivia: La Paz, South Africa: Pretoria).

Cities: all capitals, and every place that Wikidata classifies as a city
(class Q515 or a subclass, plus the US city classes) with at least 100,000
inhabitants. Population: the latest figure in Wikidata. About 70 % of the
figures are from 2020 or later. District: the first administrative level above
the city, for example the German federal state or the US state.
LocalName: Wikidata's "native label" (P1705), otherwise the Wikidata label in
the country's official language. In multilingual countries the native label
comes first, which puts Mumbai in Marathi, Chennai in Tamil and
Barcelona in Catalan. Chinese, Japanese and Korean names are given without the
administrative suffix (`北京`, not `北京市`).

Languages: parsed from the "Languages" entries of the CIA World Factbook. For
eleven large countries without percentages in the Factbook, shares were taken
from the English Wikipedia articles "Languages of …" (Germany, Brazil, China,
Türkiye, Iran, Indonesia, United Kingdom, Vietnam, Egypt, India, Philippines).

## Known limitations

- The city selection follows Wikidata's classification. Countries where Wikidata
  rarely uses the class "city" have fewer cities than expected (for example
  Mexico or Nigeria). Some places that Wikidata counts as cities are large
  municipalities: Chongqing has over 30 million inhabitants because it includes
  the surrounding countryside.
- `LocalName` uses the script of the language: Arabic, Cyrillic, Chinese,
  Devanagari and so on. The file must be read as UTF-8. Where Wikidata has no
  native label, the label in the first official language is used, which is not
  always the language spoken in that region (several Indian cities have a
  Hindi name instead of the regional language).
- Population figures of cities come from different years and count the city
  proper or the municipality, depending on the country.
- For 127 countries and territories there are no language percentages, 15 of
  them (mostly uninhabited) have no language entries at all. Where a language
  is listed without a share, `Percentage` is `NULL` (379 entries in 121
  countries). That only means the sources give no figure. English in Ireland,
  for example, has no share, although almost everyone there speaks it.
- The Factbook was discontinued in 2026. Its figures are mostly estimates for
  2024 and 2025.
- Aruba's prime minister has announced his resignation for 1 January 2027, and
  the Swiss President of the Confederation changes every year, so these two
  entries will soon be out of date.

## Sources

| Data | Source | Terms |
|---|---|---|
| Countries, cities, city populations, districts, local city names, capitals, partly GDP and population | [Wikidata](https://www.wikidata.org/) via the [Query Service](https://query.wikidata.org/) | CC0 |
| Population, life expectancy, GDP, area, independence, government form, local names, languages | [CIA World Factbook](https://www.cia.gov/the-world-factbook/), JSON edition [factbook/factbook.json](https://github.com/factbook/factbook.json) | public domain (work of the US government) |
| Continent, region, ISO alpha-2 codes | [UN M49 standard](https://unstats.un.org/unsd/methodology/m49/overview/) | statistical standard (facts) |
| Heads of state and government | [Wikipedia: List of current heads of state and government](https://en.wikipedia.org/wiki/List_of_current_heads_of_state_and_government), checked one by one for recent changes | facts |
| Language shares of eleven large countries | Wikipedia articles "Languages of …" | facts |

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, Martin Schulte has waived all copyright and
related or neighboring rights to this database (`world.sql`, `world.db`) and to
these README files. This work is published from Germany. See [LICENSE](LICENSE).

You may copy, modify and use the data for any purpose without asking
permission and without naming the source. A mention is welcome but not
required.

The database contains no data from the original. All values come from the
sources listed above, which are public domain, CC0 or plain facts; see
[NOTICE](NOTICE).
