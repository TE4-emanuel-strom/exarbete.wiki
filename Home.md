## Welcome to the exarbete wiki!

### Frågeställning:
På vilka sätt kan en SQL relationsdatabas prestera annorlunda än en NoSQL Dokument databas när man ska läsa, skriva eller radera data?

### Verktyg:
* Språk:
    * Ruby, version 2.6.3
* Databaser:
    * SQLite
    * levelDB
* Version controll:
    * Git med Github


Jag tänker göra 9 olika databaser graderade utifrån två olika parametrar: 
* Storlek(antal poster)
* Komplexitet(Antal tabeller sammankopplade)

Storlek har stegen: 
1. 100 (100)
2. 10 000 (10k)
3. 100 000 (1m)


Komplexitet har stegen:
1. En tabell (Single)
2. Två tabeller (Double)
3. Tre tabeller (Tripple)


|          |100            |10k            |1M    |
|:--------:|:-------------:|:----------:|:-------:|
|**Single**|100_Single     |10k_Single  |1M_Single|
|**Double**|100_Single     |10k_Double  |1M_Double|
|**Triple**|100_Triple     |10k_Triple  |1M_Triple|


Alla tabeller ska innehålla fem kolumner