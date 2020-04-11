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
runpf(DATA, METHOD, DISPLAY) shows results in terminal
runpf(DATA, METHOD, DISPLAY; MAX) sets the maximum number of iterations
runpf(DATA, METHOD, DISPLAY; MAX, STOP) sets the stopping criteria
runpf(DATA, METHOD, DISPLAY; MAX, STOP, REACTIVE, SOLVE) sets the methods of solving
runpf(DATA, METHOD, DISPLAY; MAX, STOP, REACTIVE, SOLVE, SAVE) exports results
```

### Output:
```
bus, branch, generator = runpf(...) returns results of the power flow analysis and DATA input
```

###  Examples:
```
runpf("case14.h5", "nr", "main", "flow", "generator");
runpf("case14.h5", "nr", "main"; max = 10, stop = 1.0e-8);
runpf("case14.h5", "gs", "main"; max = 10, stop = 1.0e-8, reactive = 1);
runpf("case14.h5", "dc", "main"; solve = "lu", save = "D:/case14results.xlsx");
```

### Input Arguments:

</br>
DATA

  | Example| Description 
  | --- | --- |
  |`'ieee30_41'`| loads the power system data <br> (first input argument in the `runpf` function) 

<br>
</br>
METHOD

  | Command | Description 
  | --- | --- |
  |`'nr'`| runs the AC power flow analysis using Newton-Raphson algorithm
  |`'gs'`| runs the AC power flow analysis using Gauss-Seidel algorithm
  |`'dnr'`| runs the AC power flow analysis using decoupled Newton-Raphson algorithm
  |`'fdnr'`| runs the AC power flow analysis using fast decoupled Newton-Raphson algorithm 
  |`'dc'`| runs the DC power flow analysis
 
<br>
</br>
 LIMITS

  | Command | Description 
  | --- | --- |
  |`'reactive'`| forces reactive power constraints
  |`'voltage'`| forces voltage magnitude constraints 

<br>
</br>
 ATTACH

  | Command | Description 
  | --- | --- |
  |`'maxIter',value`| specifies the maximum number of iterations x for the AC power flow <br>  `value = x, default setting: 500`


<br>
</br>
 DISPLAY

  | Command | Description 
  | --- | --- |
  |`'main'`| shows main bus data display
  |`'flow'`| shows power flow data display

<br>
</br>
 EXPORT

  | Command | Description 
  | --- | --- |
  |`'save'`| saves data display


### Flowchart
The power flow flowchart depicts the algorithm process according to user settings.
<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_flow_chart.svg">
</p>

