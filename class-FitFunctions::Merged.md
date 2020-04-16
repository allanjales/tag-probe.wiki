# Merged

### Type: class

This class is holding merged fit functions for histograms.

See also: [class FitFunctions::Primary](../wiki/class-FitFunctions::Primary)

## Contents

* [function Signal_InvariantMassAll](#Signal_InvariantMassAll)

* [function Background_InvariantMassAll](#Background_InvariantMassAll)

* [function FFit_InvariantMassAll](#FFit_InvariantMassAll)

## Functions details

### Signal_InvariantMassAll

```cpp
static Double_t Signal_InvariantMassAll(Double_t *x, Double_t *par)
```

Parameters:

`par = [height, position, sigma]`

### Background_InvariantMassAll

```cpp
static Double_t Background_InvariantMassAll(Double_t *x, Double_t *par)
```

Parameters:

`par = [a, b]`

### FFit_InvariantMassAll

```cpp
static Double_t FFit_InvariantMassAll(Double_t *x, Double_t *par)
```

Parameters:

`par = [height, width]`
