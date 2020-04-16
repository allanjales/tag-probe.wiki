# Primary

### Type: class

This class is holding primary fit functions for histograms.

See also: [class Fitfunction](../wiki/class-FitFunctions)

## Contents

### Functions

* Double_t [Gaus](#Gaus)

* Double_t [Pol1](#Pol1)

* Double_t [Exp](#Exp)

* Double_t [CrystalBall](#CrystalBall)

## Functions details

### Gaus

```cpp
static Double_t Gaus(Double_t *x, Double_t *par)
```

Parameters:

`par = [height, position, sigma]`

### Pol1

```cpp
static Double_t Pol1(Double_t *x, Double_t *par)
```

Parameters:

`par = [a, b]`

![Function Pol1 form](http://latex2png.com/pngs/920bdf1f51a457b76739b06e84e4cedd.png)

### Exp

```cpp
static Double_t Exp(Double_t *x, Double_t *par)
```

Parameters:

`par = [height, width]`

### CrystalBall

```cpp
static Double_t CrystalBall(Double_t *x, Double_t *par)
```

Parameters:

`par = [alpha, n, mean, sigma, yield]`