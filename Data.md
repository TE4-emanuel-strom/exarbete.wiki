
### Select Simple:
Den här operationen går ut på att hitta en entry baserad på en parameter som inte är primary key, i det här fallet user_name.

#### 100:
sample size: 10 200


sql: 0.00015382733170214732 ≈ 0.00015

nosql: 0.011792517266971602 ≈ 0.01



#### 10k:
sample size: 3 500


sql: 0.001122413499848335 ≈

nosql: 0.7127733497500157



#### 100k:
sample size: 1 250


sql: 0.008765207333897707 

nosql: 2.546432944666672 



### Select Primary:
Här ska man hämta en post sökande på primary key, user_id.

#### 100:
sample_size: 29 000


sql: 0.00029077105328557083

nosql: 0.00011814731345317947 



#### 10k:
sample size: 26 000


sql: 0.0003195402751756774

nosql: 0.00011892070002407612



#### 100k:
sample size: 26 000


sql: 0.00025044874996771495

nosql: 0.00011640006686454096



### Joined Select
En lite mer avanserad select, "Hitta namnet på alla kaffe sorter som användare med user_id har i sin cart"

#### 100:
sample size: 300 000


sql: 0.0001568927799751206 

nosql: 7.301071664570675e-05 



#### 10k:
sample size: 30 000


sql: 0.003684757600048518

nosql: 0.00010777430000792568 



#### 100k:
sample size: 11 000


sql: 0.04512250160000597

nosql: 0.00012326206649304367 



### Generate Database
Här handlar det om att generera hela databasen från färdig JSON data. 

#### 100:
sample size: 500


sql: 1.037311038000975

nosql: 0.08033270600251853



#### 10k:
sample size: 10


sql: 75.22304239999502

nosql: 1.5770356999826618



#### 100k: 
sample size: 5


sql: 887.1108325999696

nosql: 20.31180839999579



### Delete
Radera en post på primary key.

#### 100:
sample size: 56 000


sql: 7.190678092942108e-05

nosql: 5.525533558684401e-05



#### 10k:
sample size: 56 000


sql: 8.188441090926061e-05 

nosql: 6.666919080889784e-05



#### 100k:
sample size: 56 000


sql: 0.00012201049949740991

nosql: 0.00011731307932524942