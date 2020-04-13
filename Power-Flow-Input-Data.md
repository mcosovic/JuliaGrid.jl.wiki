### The Data Structure

The JuliaGrid works with **h5** or **xlsx** extensions as input files, with variables `bus`, `generator`, `branch`, and `basePower`. JuliaGrid is using the same data format as Matpower, with the exception of the first column in the `branch` data.

The minimum amount of information within an instance of the data structure required to run the module requires a `bus` and `branch` data. 

First, the system base power is defined in (MVA) using `basePower`, and in the following, we describe the structure of other variables involved in the input file. 

<br>
</br>

The bus data structure:

| Column | Description | Type | Unit
| --- | --- | --- | --- |
| 1 | bus number | positive integer
| 2 | bus type | pq(1), pv(2), slack(3)
| 3  | demand | active power | MW
| 4  | demand | reactive power | MVAr 
| 5  | shunt conductance | active power| MW
| 6  | shunt susceptance | reactive power| MVAr 
| 7 | area | positive integer 
| 8  | initial voltage | magnitude | per-unit
| 9  | initial voltage | angle | deg
| 10  | base voltage | magnitude | kV
| 11  | loss zone| positive integer 
| 12 | minimum voltage | magnitude | per-unit 
| 13 | maximum voltage | magnitude | per-unit 

<br>
</br>

The generator data structure:

| Column | Description | Type | Unit
| --- | --- | --- | --- |
| 1 | bus number | positive integer 
| 2 | generation | active power | MW
| 3 | generation | reactive power | MVAr
| 4 | maximum generation| reactive power | MVAr 
| 5 | minimum generation | reactive power | MVAr
| 6 | voltage | magnitude | per-unit
| 7 | base | power | MVA
| 8 | status | positive integer 
| 9 | maximum generation | active power | MW
| 10 | minimum generation | active power | MW 
| 11 | lower of pq curve | active power | MW
| 12 | upper of pq curve | active power | MW
| 13 | minimum at pc1 | reactive power | MVAr
| 14 | maximum at pc1 | reactive power | MVAr
| 15 | minimum at pc2 | reactive power | MVAr
| 16 | maximum at pc2 | reactive power | MVAr
| 17 | ramp rate acg | active power per minut | MW/min
| 18 | ramp rate 10 | active power | MW
| 19 | ramp rate 30 | active power | MW
| 20 | ramp rate Q | reactive power per minut | MVAr/min
| 21 | area factor | positive integer 

<br>
</br>

The branch data structure:

| Column | Description | Type | Unit
| --- | --- | --- | --- |
| 1 | branch number | positive integer 
| 2 | from bus number | positive integer 
| 3 | to bus number | positive integer 
| 4 | series parameter | resistance | per-unit 
| 5 | series parameter | reactance | per-unit 
| 6 | charging parameter | susceptance | per-unit  
| 7 | long term rate | power | MVA
| 8 | short term rate | power | MVA
| 9 | emergency rate | power | MVA 
| 10 | transformer | turns ratio
| 11 | transformer | shift angle | deg 
| 12 | status| positive integer 
| 13 | minimum voltage difference | angle | deg
| 14 | maximum voltage difference | angle | deg

<br>
</br>

### Use Cases

The predefined cases are located in the `src/data` as the **h5-file** or **xlsx-file**.

| Case | Grid | Buses | Shunts | Generators | Branches | Transformers
| --- | --- | --- | --- |--- |--- |--- |
| case_ieee30 | transmission | 30 | 2 | 6 | 41 | 4
| 2 | from bus number | positive integer 
| 3 | to bus number | positive integer 
| 4 | series parameter | resistance | per-unit 
| 5 | series parameter | reactance | per-unit 
| 6 | charging parameter | susceptance | per-unit  
| 7 | long term rate | power | MVA
| 8 | short term rate | power | MVA
| 9 | emergency rate | power | MVA 
| 10 | transformer | turns ratio
| 11 | transformer | shift angle | deg 
| 12 | status| positive integer 
| 13 | minimum voltage difference | angle | deg
| 14 | maximum voltage difference | angle | deg
