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
runmg(DATA; ACCONTROL, SET) defines the measurement set (in-service and out-service)
runmg(DATA; ACCONTROL, SET, VARIANCE) defines measurement values using predefined variances
runmg(DATA; ACCONTROL, SET, VARIANCE, SAVE) exports measurements and power system data
```

### Examples
```
rungen("case14.h5"; pmuset = "all", legacyset = "all", pmuvariance = ["all" 1e-5], legacyvariance = ["all" 1e-4])
rungen("case14.xlsx"; pmuset = "optimal")
rungen("case14.xlsx"; pmuset = ["optimal" "Gurobi"])
rungen("case14.xlsx"; pmuset = ["Iij" 5, "Vi" 2])
rungen("case14.xlsx"; pmuset = ["Iij" 5, "Vi" 2], legacyset = ["Pij" 4, "Qi" 8])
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

### Input Keyword Arguments
</br>
 ACCONTROL

  | Command | Description 
  | --- | --- |
  |`max = value`| specifies the maximum number of iterations for the AC power flow <br>  `default setting: 100`
  |`stop = value`| specifies the stopping criteria for the AC power flow <br> `default setting: 1.0e-8`
  |`reactive = 1`| forces reactive power constraints <br>  `default setting: 0`
  |`solve = "mldivide"`| mldivide linear system solver, `default setting`
  |`solve = "lu"`| LU linear system solver

<br>
</br>
SET (phasor measurements)

  | Command / Description 
  | --- | 
|`pmuset = "all"` <br> all phasor measurements are in-service |
|`pmuset = ["optimal" solver]` <br> deploys phasor measurements according to the optimal PMU location using `"GLPK"` or `"Gurobi"` solver, where the system is completely observable only by phasor measurements, `default setting: "GLPK"` |
|`pmuset = ["redundancy " value]` <br> deploys random angle and magnitude measurements measured by PMUs according to the corresponding redundancy |
|`pmuset = ["device" value]` <br> deploys phasor measurements according to the random selection of PMUs placed on buses, where measurement set contains voltage and current phasor measurements associated with the corresponding PMU |
 |`pmuset = ["Iij" value, "Dij" value, "Vi" value, "Ti" value]` <br> deploys phasor measurements according to the random selection of measurement types, where complete measurement set contains current magnitude Iij, current angle Dij, voltage magnitude Vi and voltage angle Ti measurements |

<br>
</br>
SET (legacy measurements)

  | Command / Description 
  | --- | 
|`legacyset = "all"` <br> all legacy measurements are in-service |
|`legacyset = ["redundancy " value]` <br> deploys random selection of legacy measurements according the corresponding redundancy |
 |`legacyset = ["Pij" value, "Qij" value, "Iij" value, "Pi" value, "Qi" value, "Vi" value]` <br> deploys legacy measurements according to the random selection of measurement types, where complete measurement set contains active power flow Pij, reactive power flow Qij, current magnitude Iij, active power injection Pi, reactive power injection Qi and voltage magnitude Vi measurements |

