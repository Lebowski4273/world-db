[English](README.md) | Deutsch

# world-Datenbank mit aktuellen Daten (Dezember 2026)

Dies ist die MySQL-Beispieldatenbank world (`world-db.tar.gz` von
downloads.mysql.com) mit neuen Daten. Die Zahlen im Original sind rund 30 Jahre
alt. In dieser sind Einwohner, Lebenserwartung, BIP, Staatsoberhäupter, Städte 
und Sprachen neu recherchiert. (Stand 9. Dezember 2026)

Tabellen und Spaltennamen sind dieselben wie im Original, vorhandene
SQL-Aufgaben laufen also weiter. Dazu kommen zwei Spalten:

- `country.HeadOfGovernment`: der Regierungschef, zusätzlich zum Staatsoberhaupt
  (Deutschland: Staatsoberhaupt ist Frank-Walter Steinmeier, die Regierung führt
  Friedrich Merz).
- `city.LocalName`: der Name der Stadt in der Landessprache, zum Beispiel
  `München`, `Москва` oder `北京`.

Wo keine Quelle einen Sprachanteil nennt, steht in `countrylanguage.Percentage`
`NULL` statt `0.0`.

Die Daten stammen aus offenen Quellen wie Wikidata und dem CIA World Factbook.
Die Datenbank darf frei verwendet werden ([CC0](#lizenz)).

Die neue Version wurde vollständig KI generiert. Benutzt wurde claude 
(Opus 5.5). Es wurde der folgende Prompt verwendet:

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

| System | Befehl |
|---|---|
| MySQL 8.0.16+ | `mysql -u root -p < world.sql` |
| SQLite 3 | `sqlite3 world.db < world.sql` |

Wie das Original-Skript löscht es in MySQL eine vorhandene Datenbank `world`
und legt sie neu an.

Für SQLite gibt es außerdem die fertige Datenbankdatei `world.db`. Sie ist aus
`world.sql` erzeugt und kann ohne Import geöffnet werden.

## Inhalt

| Tabelle | Zeilen |
|---|---|
| `country` | 250 |
| `city` | 4.136 |
| `countrylanguage` | 892 |

## Schema

Relationenschema (Primärschlüssel unterstrichen, Fremdschlüssel mit ↑ markiert):

- country(<u>Code</u>, Name, Continent, Region, SurfaceArea, IndepYear, Population, LifeExpectancy, GNP, GNPOld, LocalName, GovernmentForm, HeadOfState, HeadOfGovernment, ↑Capital, Code2)
- city(<u>ID</u>, Name, LocalName, ↑CountryCode, District, Population)
- countrylanguage(<u>↑CountryCode</u>, <u>Language</u>, IsOfficial, Percentage)

Beziehungen:

- `city.CountryCode` verweist auf `country.Code`: Jede Stadt gehört zu einem Land, ein Land hat viele Städte.
- `countrylanguage.CountryCode` verweist auf `country.Code`: Ein Land hat viele Sprachen.
- `country.Capital` verweist auf `city.ID`. Die Datenbank prüft diesen Schlüssel wie im Original nicht, weil `country` und `city` gegenseitig aufeinander verweisen.

### country

| Spalte | Typ | NULL | Schlüssel | Bedeutung |
|---|---|---|---|---|
| Code | CHAR(3) | nein | PK | ISO-3166-Code mit drei Buchstaben (Kosovo: `XKX`) |
| Name | CHAR(52) | nein | | Englischer Name |
| Continent | VARCHAR(13) | nein | | Asia, Europe, North America, Africa, Oceania, Antarctica oder South America |
| Region | CHAR(26) | nein | | Teilregion nach UN M49 |
| SurfaceArea | DECIMAL(10,2) | nein | | Fläche in km² |
| IndepYear | SMALLINT | ja | | Jahr der Unabhängigkeit |
| Population | INT | nein | | Einwohner |
| LifeExpectancy | DECIMAL(3,1) | ja | | Lebenserwartung in Jahren |
| GNP | DECIMAL(10,2) | ja | | BIP in Mio. US-$, neuestes Jahr |
| GNPOld | DECIMAL(10,2) | ja | | BIP in Mio. US-$, ein früheres Jahr |
| LocalName | CHAR(60) | nein | | Name in der Landessprache |
| GovernmentForm | VARCHAR(100) | nein | | Regierungsform |
| HeadOfState | CHAR(60) | ja | | Staatsoberhaupt |
| HeadOfGovernment | CHAR(60) | ja | | Regierungschef (neu) |
| Capital | INT | ja | FK → city.ID | Hauptstadt |
| Code2 | CHAR(2) | nein | | ISO-3166-Code mit zwei Buchstaben |

### city

| Spalte | Typ | NULL | Schlüssel | Bedeutung |
|---|---|---|---|---|
| ID | INTEGER | nein | PK | Nummer der Stadt (in MySQL AUTO_INCREMENT) |
| Name | CHAR(35) | nein | | Englischer Name der Stadt |
| LocalName | VARCHAR(50) | nein | | Name in der Landessprache, z. B. `München`, `Москва`, `北京` |
| CountryCode | CHAR(3) | nein | FK → country.Code | Land |
| District | VARCHAR(100) | nein | | Bundesland, Provinz oder Region (erste Verwaltungsebene) |
| Population | INT | nein | | Einwohner |

### countrylanguage

| Spalte | Typ | NULL | Schlüssel | Bedeutung |
|---|---|---|---|---|
| CountryCode | CHAR(3) | nein | PK, FK → country.Code | Land |
| Language | CHAR(30) | nein | PK | Sprache |
| IsOfficial | CHAR(1) | nein | | `T` = Amtssprache, `F` = keine Amtssprache |
| Percentage | DECIMAL(4,1) | ja | | Anteil der Sprecher in Prozent (`NULL` = unbekannt) |

SQLite speichert diese Typen nach ihrer Affinität: `CHAR`/`VARCHAR` als TEXT, `INT`/`SMALLINT` als INTEGER, `DECIMAL` als NUMERIC.

## Änderungen gegenüber dem Original

- `city.LocalName` steht direkt nach `Name`. Bei 2.211 Städten sind beide
  Namen gleich, etwa bei `Berlin` oder `Chicago`.
- `country.HeadOfGovernment` steht direkt nach `HeadOfState`. In
  Präsidialsystemen wie den USA steht in beiden Spalten dieselbe Person. Für die
  Schweiz steht hier „Federal Council“, weil der Bundesrat gemeinsam regiert.
- `Continent` und `IsOfficial` waren `ENUM`-Spalten. SQLite kennt kein `ENUM`,
  deshalb sind sie jetzt `CHAR`/`VARCHAR` mit einer `CHECK`-Bedingung. Einziger
  Unterschied bei Abfragen: `ORDER BY Continent` sortiert alphabetisch statt in
  der ENUM-Reihenfolge.
- Einige Spalten sind länger: `city.District` und `country.GovernmentForm` sind
  `VARCHAR(100)`, `country.LocalName` ist `CHAR(60)`.
- Fehlende Werte sind `NULL` statt `0.00`, auch in
  `countrylanguage.Percentage` (im Original `NOT NULL DEFAULT 0.0`). Sprachen
  ohne bekannten Anteil findet man mit `WHERE Percentage IS NULL`. `SUM` und
  `AVG` lassen diese Zeilen aus.
- Die Städte haben neue IDs.
- `SELECT *` liefert die zwei neuen Spalten mit, und ein `INSERT` ohne
  Spaltenliste braucht auch für sie Werte.

## So wurden die Daten zusammengestellt

Länder: die 249 Einträge von ISO 3166-1 und zusätzlich Kosovo.

- `Name`, `Code`: Wikidata. `Code2`, `Continent`, `Region`: UN M49.
- `Population`: die neuere der beiden Schätzungen aus dem CIA World Factbook
  (meist 2024 oder 2025) und aus Wikidata.
- `LifeExpectancy`, `SurfaceArea`, `IndepYear`, `GovernmentForm`, `LocalName`:
  CIA World Factbook; Wikidata, wo das Factbook keinen Eintrag hat.
- `GNP`: nominales BIP in Mio. US-$ aus dem Factbook (meist 2024) oder aus
  Wikidata, je nachdem, welcher Wert neuer ist. `GNPOld`: ein früheres Jahr aus
  Wikidata.
- `HeadOfState`, `HeadOfGovernment`: einzeln recherchiert, Stand 7. bis
  9. Dezember 2026.
- `Capital`: Wikidata. Wo Wikidata mehrere Hauptstädte nennt, ist der
  Regierungssitz gewählt (Bolivien: La Paz, Südafrika: Pretoria).

Städte: alle Hauptstädte und jeder Ort, den Wikidata als Stadt einordnet
(Klasse Q515 oder eine Unterklasse, dazu die US-Städteklassen), mit mindestens
100.000 Einwohnern. Einwohnerzahl: die neueste Angabe in Wikidata. Etwa 70 %
der Zahlen stammen aus 2020 oder später. Bezirk: die erste Verwaltungsebene
über der Stadt, zum Beispiel das Bundesland oder der US-Bundesstaat.
LocalName: der „Name in Amtssprache“ aus Wikidata (P1705), sonst die
Wikidata-Bezeichnung in der Amtssprache des Landes. In mehrsprachigen Ländern
hat der Name in Amtssprache Vorrang. Deshalb steht Mumbai auf Marathi,
Chennai auf Tamil und Barcelona auf Katalanisch. Chinesische, japanische und
koreanische Namen stehen ohne Verwaltungszusatz (`北京` statt `北京市`).

Sprachen: aus den „Languages“-Angaben des CIA World Factbook ausgelesen. Für elf
große Länder, für die das Factbook keine Prozente angibt, stammen die Anteile
aus den englischen Wikipedia-Artikeln „Languages of …“ (Deutschland, Brasilien,
China, Türkei, Iran, Indonesien, Vereinigtes Königreich, Vietnam, Ägypten,
Indien, Philippinen).

## Bekannte Einschränkungen

- Die Auswahl der Städte folgt der Einordnung in Wikidata. Länder, in denen
  Wikidata die Klasse „Stadt“ selten verwendet, haben weniger Städte als
  erwartet (zum Beispiel Mexiko oder Nigeria). Manche Orte, die Wikidata als
  Stadt führt, sind große Verwaltungseinheiten: Chongqing hat über 30 Millionen
  Einwohner, weil das Umland mitgezählt wird.
- `LocalName` steht in der Schrift der Sprache: Arabisch, Kyrillisch,
  Chinesisch, Devanagari usw. Die Datei muss als UTF-8 gelesen werden. Wo
  Wikidata keinen Namen in Amtssprache hat, steht die Bezeichnung in der ersten
  Amtssprache. Das ist nicht immer die Sprache der Region (einige indische
  Städte haben einen Hindi-Namen statt der Regionalsprache).
- Die Einwohnerzahlen der Städte stammen aus verschiedenen Jahren und zählen je
  nach Land die Stadt selbst oder die Gemeinde.
- Für 127 Länder und Gebiete gibt es keine Sprachanteile, 15 davon (meist
  unbewohnt) haben gar keine Spracheinträge. Wo eine Sprache ohne Anteil
  steht, ist `Percentage` gleich `NULL` (379 Einträge in 121 Ländern). Das
  heißt nur, dass die Quellen keine Zahl nennen. Englisch in Irland hat zum
  Beispiel keinen Anteil, obwohl dort fast alle Englisch sprechen.
- Das Factbook wurde 2026 eingestellt. Seine Zahlen sind meist Schätzungen für
  2024 und 2025.
- Arubas Premierminister hat seinen Rücktritt zum 1. Januar 2027 angekündigt,
  und der Schweizer Bundespräsident wechselt jedes Jahr. Diese beiden Einträge
  sind also bald veraltet.

## Quellen

| Daten | Quelle | Bedingungen |
|---|---|---|
| Länder, Städte, Einwohner der Städte, Bezirke, Städtenamen in Landessprache, Hauptstädte, teils BIP und Einwohner | [Wikidata](https://www.wikidata.org/) über den [Query Service](https://query.wikidata.org/) | CC0 |
| Einwohner, Lebenserwartung, BIP, Fläche, Unabhängigkeit, Regierungsform, Landesnamen, Sprachen | [CIA World Factbook](https://www.cia.gov/the-world-factbook/), JSON-Fassung [factbook/factbook.json](https://github.com/factbook/factbook.json) | gemeinfrei (Werk der US-Regierung) |
| Kontinent, Region, ISO-Codes mit zwei Buchstaben | [UN-M49-Standard](https://unstats.un.org/unsd/methodology/m49/overview/) | statistischer Standard (Fakten) |
| Staatsoberhäupter und Regierungschefs | [Wikipedia: List of current heads of state and government](https://en.wikipedia.org/wiki/List_of_current_heads_of_state_and_government), neuere Wechsel einzeln nachgeprüft | Fakten |
| Sprachanteile von elf großen Ländern | Wikipedia-Artikel „Languages of …“ | Fakten |

## Lizenz

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/deed.de)

Soweit gesetzlich möglich, verzichtet Martin Schulte auf alle Urheber- und
verwandten Schutzrechte an dieser Datenbank (`world.sql`, `world.db`) und an
diesen README-Dateien. Veröffentlicht in Deutschland. Siehe [LICENSE](LICENSE).

Die Daten dürfen ohne Erlaubnis und ohne Quellenangabe kopiert, verändert und
für jeden Zweck genutzt werden. Ein Hinweis auf die Herkunft ist willkommen,
aber nicht nötig.

Die Datenbank enthält keine Daten aus dem Original. Alle Werte stammen aus den
oben genannten Quellen, die gemeinfrei, CC0 oder reine Fakten sind; siehe
[NOTICE](NOTICE).
