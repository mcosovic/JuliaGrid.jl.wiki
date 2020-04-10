The default input data is located in the data directory as the **h5-file** or **xlsx-file**, with variables bus, generator, branch, and basePower.  

The minimum amount of information within an instance of the data structure required to run the module requires a bus branch. 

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

Transmission line data are located in `data.system.line` with the structure:

| Column | Description | Unit
| --- | --- | --- |
|1| from bus number| 
|2| to bus number|
|3| resistance| per-unit 
|4| reactance| per-unit
|5| total charging susceptance| per-unit
|6| on/off status| 

<br>
</br>

In-phase transformer data are located in `data.system.inTransformer` with the structure:

| Column | Description | Unit
| --- | --- | --- |
|1| from bus number|
|2| to bus number| 
|3| resistance| per-unit 
|4| reactance| per-unit
|5| total charging susceptance| per-unit 
|6| turns ratio| 
|7| on/off status| 

<br>
</br>

Phase-shifting transformer data are located in `data.system.shiftTransformer` with the structure:

| Column | Description | Unit
| --- | --- | --- |
|1| from bus number| 
|2| to bus number|
|3| resistance| per-unit  
|4| reactance| per-unit  
|5| total charging susceptance| per-unit  
|6| turns ratio| 
|7| shift angle| degree
|8| on/off status|   