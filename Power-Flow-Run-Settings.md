The power flow settings should be given as input arguments of the function `runpf`. Although the syntax is given in a certain order, for methodological reasons, only ``DATA`` must appear, and the order of other inputs is arbitrary, as well as their appearance.

### Syntax:
```
runpf(DATA, METHOD);
runpf(DATA, METHOD, DISPLAY);
runpf(DATA, METHOD, DISPLAY; MAX, STOP);
runpf(DATA, METHOD, DISPLAY; MAX, STOP, REACTIVE);
runpf(DATA, METHOD, DISPLAY; MAX, STOP, REACTIVE, SOLVE);
runpf(DATA, METHOD, DISPLAY; MAX, STOP, REACTIVE, SOLVE, SAVE);
```

### Description:
```
runpf(DATA, METHOD) computes power flow problem
runpf(DATA, METHOD, DISPLAY) shows results in the terminal
runpf(DATA, METHOD, DISPLAY; MAX) sets the maximum number of iterations
runpf(DATA, METHOD, DISPLAY; MAX, STOP) sets the stopping criteria
runpf(DATA, METHOD, DISPLAY; MAX, STOP, REACTIVE) sets the reactive power constraints
runpf(DATA, METHOD, DISPLAY; MAX, STOP, REACTIVE, SOLVE) sets the methods of solving
runpf(DATA, METHOD, DISPLAY; MAX, STOP, REACTIVE, SOLVE, SAVE) exports results
```

### Output:
```
bus, branch, generator = runpf(...) returns results of the power flow analysis
```

###  Examples:
```
runpf("case14.h5", "nr", "main", "flow", "generator");
runpf("case14.h5", "nr", "main"; max = 10, stop = 1.0e-8);
runpf("case14.h5", "gs", "main"; max = 10, stop = 1.0e-8, reactive = 1);
runpf("case14.h5", "dc", "main"; solve = "lu", save = "D:/case14results.xlsx");
```

<br>

### Input Variable Number of Arguments:
</br>
DATA

  | Example| Description 
  | --- | --- |
  |`"case14.h5"`| loads the power system data from the package
 |`"case14.xlsx"`| loads the power system data from the package
 |`"C:/case14.xlsx"`| loads the power system data from a custom path 

<br>
</br>
METHOD

  | Command | Description 
  | --- | --- |
  |`"nr"`| runs the AC power flow analysis using Newton-Raphson algorithm
  |`"gs"`| runs the AC power flow analysis using Gauss-Seidel algorithm
  |`"fnrxb"`| runs the AC power flow analysis using XB fast Newton-Raphson algorithm 
  |`"fnrxb"`| runs the AC power flow analysis using BX fast Newton-Raphson algorithm 
  |`"dc"`| runs the DC power flow analysis
 
<br>
</br>
 DISPLAY

  | Command | Description 
  | --- | --- |
  |`"main"`| shows main bus data display
  |`"flow"`| shows power flow data display
  |`"generator"`| shows generator data display

 
<br>

### Input Keyword Arguments:
</br>
 MAX

  | Command | Description 
  | --- | --- |
  |`max = value`| specifies the maximum number of iterations for the AC power flow <br>  `default setting: 100`

<br>
</br>
 STOP

  | Command | Description 
  | --- | --- |
  |`stop = value`| specifies the stopping criteria for the AC power flow <br> `default setting: 1.0e-8`


<br>
</br>
 REACTIVE

  | Command | Description 
  | --- | --- |
  |`reactive = 1`| forces reactive power constraints <br>  `default setting: 0`

<br>
</br>
 SOLVE

  | Command | Description 
  | --- | --- |
  |`solve = "mldivide"`| mldivide linear system solver, `default setting`
  |`solve = "lu"`| LU linear system solver

<br>
</br>
 SAVE

  | Command | Description 
  | --- | --- |
  |`save = "path"`| saves results


### Flowchart
The power flow flowchart depicts the algorithm process according to user settings.
<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_flow_chart.svg">
</p>

