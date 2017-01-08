# Unity Ease Function Reference

Since Unity seems to lack in ease function, here's what I created.

## Feature

* Good for faking physical movement
* Can be used to create counter
* Configurable Monomial Shaping Ease Function
* Overshoot / Undershoot controlling
* More to come!

# EaseFunction Class Reference

Provides Ease Functions.

## Static Public Member Functions

|Type|Function|
|--:|:--|
|static float|`Linear(double start, double end, double current, double max, bool overshoot, bool undershoot)`<br>[Linear Ease Function](Linear)|
|static float|`EaseIn(double start, double end, double power, double current, double max, bool overshoot, bool undershoot)`<br>[Monomial Shaping Ease Function (Accelerated)](EaseIn)|
|static float|`EaseOut(double start, double end, double power, double current, double max, bool overshoot, bool undershoot)`<br>[Monomial Shaping Ease Function (Decelerated)](EaseOut)|

