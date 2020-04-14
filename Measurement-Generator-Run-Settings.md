The function uses the AC power flow analysis to generate measurement values. The standalone measurement generator receives inputs for measurement variances, and inputs for measurement sets, to produce measurement data and exports those in **h5-file** or **xlsx-file**. The settings should be given as input arguments of the function `runmg`.

Although the syntax is given in a certain order, for methodological reasons, only `DATA` must appear, and the order of other inputs is arbitrary, as well as their appearance.

### Syntax
```
runmg(DATA) 
runmg(DATA; ACCONTROL) 
runmg(DATA; ACCONTROL, SET)
runmg(DATA; ACCONTROL, SET, VARIANCE)
runmg(DATA; ACCONTROL, SET, VARIANCE, SAVE)
```

### Description
```
runmg(DATA) computes AC power flow problem
runmg(DATA; ACCONTROL) sets variables for the AC power flow
runmg(DATA; ACCONTROL, SET) defines the measurement set (active and inactive)
runmg(DATA; ACCONTROL, SET, VARIANCE) defines measurement values using predefined variances
runmg(DATA; ACCONTROL, SET, VARIANCE, SAVE) exports measurements and power system data
```

### Examples
```
rungen("case14.h5"; pmuset = "all", legacyset = "all", pmuvariance = ["all" 1e-5], legacyvariance = ["all" 1e-4])
rungen("case14.xlsx"; pmuset = "optimal", pmuvariance = ["random" 1e-5 1e-3])
rungen("case14.h5"; legacyset = ["redundancy" 3.1], legacyvariance = ["all" 1e-4])
```

<br>

### Input Variable Number of Arguments
</br>
DATA

 | Example| Description 
 | --- | --- |
 |`"case14.h5"`| loads the power system data from the package
 |`"case14.xlsx"`| loads the power system data from the package
 |`"C:/case14.xlsx"`| loads the power system data from a custom path

<br>
</br>
 LIMIT

  | Command | Description 
  | --- | --- |
  |`'reactive'`| forces reactive power constraints
  |`'voltage'`| forces voltage magnitude constraints 

<br>
</br>
 ATTACH

  | Command | Description 
  | --- | --- |
  |`'maxIter',value`| specifies the maximum number of iterations x for the Gauss-Newton algorithm <br> `value = x, default setting: 500`

<br>
</br>
SET

  | Command | Description 
  | --- | --- 
  |`'pmuOptimal'`| deploys phasor measurements according to the optimal PMU location, where the system is completely observable only by phasor measurements   
  |`'pmuRedundancy',value`| deploys random angle and magnitude measurements measured by PMUs according to the corresponding redundancy x <br> `value = x, default setting: maximum redundancy`
  |`'pmuDevice',value`| deploys phasor measurements according to the random selection of PMUs x placed on buses, where measurement set contains voltage and current phasor measurements associated with the corresponding PMU <br> `value = x, default setting: all PMUs are active`
  |`'legRedundancy',value`| deploys random selection of legacy measurements according the corresponding redundancy x <br> `value = x, default setting: maximum redundancy`
  |`'legDevice',value`| deploys legacy measurements according to the random selection of legacy devices placed on branches or buses, where measurement set contains power flow x, current magnitude y, power injection z and voltage magnitude v measurements  <br> `value = [x y z v], default setting: all devices are active`

<br>
</br>
VARIANCE

  | Command | Description 
  | --- | --- 
  |`'pmuUnique',value`| applies fixed-value variance x over all phasor measurements <br> `value = x,  default setting: 1e-12`
  |`'pmuRandom',value`| selects variances uniformly at random within limits x and y applied over all phasor measurements <br> `value = [x y],  default setting: [1e-12 1e-10]`
  |`'pmuType',value`| predefines variances over a given subset of angles and magnitudes measured by PMUs: current magnitude x, current angle y, voltage magnitude z and voltage angle v <br> `value = [x y z v],  default setting: [1e-10 1e-12 1e-10 1e-12]`  
  |`'legUnique',value`| applies fixed-value variance x over all legacy measurements <br> `value = x, default setting: value = 1e-8`
 |`'legRandom',value`| selects variances uniformly at random within limits x and y applied over all legacy measurements <br> `value = [x y], default setting: [1e-9 1e-8]`
  |`'legType',value`| predefines variances over a given subset of legacy measurements: active flow x, reactive flow y, current magnitude z, active injection v, reactive injection p and voltage magnitude q <br> `value = [x y z v p q], default setting: [1e-6 1e-8 1e-8 1e-6 1e-8 1e-8]` 

### Flowchart
The measurement generator flowchart depicts the algorithm process according to user settings.
<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/generator_chart.svg">
</p>