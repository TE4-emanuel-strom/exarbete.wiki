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


## Data:

### Select Simple:
Den här opperationen går ut på att hitta en entry baserad på en parameter som inte är primary key, i det här fallet user_name.

#### 100:
sample size: 10 200

sql: 0.00015382733170214732
nosql: 0.011792517266971602 


#### 10k:
sample size: 3 500

sql: 0.001122413499848335 
nosql: 0.7127733497500157


#### 100k:
sample size: 1 250

sql: 0.008765207333897707 
nosql: 2.546432944666672 

