# Merged

### Type: class

This class is holding merged fit functions for histograms.

See also: [class FitFunctions::Primary](../wiki/class-FitFunctions::Primary)

## Contents

### Functions

* Double_t [Signal_InvariantMassAll](#Signal_InvariantMassAll)

* Double_t [Background_InvariantMassAll](#Background_InvariantMassAll)

* Double_t [FFit_InvariantMassAll](#FFit_InvariantMassAll)

## Functions details

### Signal_InvariantMassAll

```cpp
static Double_t Signal_InvariantMassAll(Double_t *x, Double_t *par)
```

Form:

[Gaus](../wiki/class-FitFunctions::Primary#Gaus)
+
[CrystalBall](../wiki/class-FitFunctions::Primary#CrystalBall)

Parameters:

`par = [height, position, sigma, alpha, n, mean, sigma, yield]`

### Background_InvariantMassAll

```cpp
static Double_t Background_InvariantMassAll(Double_t *x, Double_t *par)
```

Form:

[Exp](../wiki/class-FitFunctions::Primary#Exp)
+
[Exp](../wiki/class-FitFunctions::Primary#Exp)

Parameters:

`par = [a1, b1, a2, b2]`

### FFit_InvariantMassAll

```cpp
static Double_t FFit_InvariantMassAll(Double_t *x, Double_t *par)
```

Form:

[Gaus](../wiki/class-FitFunctions::Primary#Gaus)
+
[CrystalBall](../wiki/class-FitFunctions::Primary#CrystalBall)
+
[Exp](../wiki/class-FitFunctions::Primary#Exp)
+
[Exp](../wiki/class-FitFunctions::Primary#Exp)

Parameters:

`par = [height, position, sigma, alpha, n, mean, sigma, yield, a1, b1, a2, b2]`
