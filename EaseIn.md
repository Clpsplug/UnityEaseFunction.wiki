# EaseIn

```cs
public static float EaseIn(double start, double end, double power, double current, double max, bool overshoot, bool undershoot) {
```

Returns Monomial shaping easing value.  
It uses `f(x) = x^(power)` to shape the function,  
which means the way it works is the same as [`Linear`](Linear), except the progression is raised to the power of parameter `power`.


## Parameters

|Type|Name|Role|
|:--|:--|:--|
|double|start|Value when `current` is 0|
|double|end|Value when `current == max`|
|double|power|Progress will be raised to the power of this|
|double|current|Current Progress (against Max)|
|double|max|Maximum Progress|
|bool|overshoot|True to allow the return to exceed `end`, when current > max|
|bool|undershoot|True to allow the return to fall behind `start`, when current < 0|

## Remarks

* The shaping function **will still be in effect** even if `overshoot` is `true`. Be careful when setting `current` exceeding `max` in that case, or you might end up creating very flashy action, or even a mathematical overflow!
* Setting the `power` to 1 is the same as using [`Linear`](Linear).

## Examples

```
EaseIn(0, 100, 2, 100, 200, false, false)
```

This returns `25`.  
In this case, `100 / 200 = 0.5`, and `0.5 ^ 2 = 0.25`, so it returns 25% way between 0 and 100, which is 25.

---

```
EaseIn(0, 50, 3, 200, 100, false, false)
```

This returns `50`.  
Since `current` exceeds `max`, the return clips to `end`.

---

```
EaseIn(0, 50, 3, 200, 100, true, false)
```

This returns `400`.  
`current` exceeds `max` but `overshoot` is `true`. This allows the return to go over `end`.  
`200 / 100 = 2`, and `2 ^ 3 = 8`, so it returns 800% way between 0 and 50, which is 400.

---

```
EaseIn(0, 50, 3, -50, 100, false, false)
```

This returns `0`.  
Since `current` falls behind 0, the return clips to `start`, which is 0.

---

```
EaseIn(0, 50, 3, -50, 100, false, true)
```

This returns `-6.25`.  
`current` falls behind 0 but `undershoot` is true. This allows the return to fall behind `start`.  
`abs(-50) / 100 = 0.5`, and `0.5 ^ 3 = 0.125`. 12.5% way between 0 and 50 should be `6.25`, but since `current` is falling behind 0, the progression **goes backward as if it is mirrored**, so `-6.25` will be returned.