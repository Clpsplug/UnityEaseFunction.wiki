# Linear

```cs
public static float Linear(double start, double end, double current, double max, bool overshoot, bool undershoot)
```

Returns linear shaping easing value.

## Parameters

|Type|Name|Role|
|:--|:--|:--|
|double|start|Value when `current` is 0|
|double|end|Value when `current == max`|
|double|current|Current Progress (against Max)|
|double|max|Maximum Progress|
|double|overshoot|True to allow the return to exceed `end`, when current > max|
|double|undershoot|True to allow the return to fall behind `start`, when current < 0|

## Examples

```
Linear(0, 100, 100, 200, false, false)
```

This returns `50`.  
It simply gives the value between `start` and `end` based on the progression (calculated by `current / max`).  
In this case, `100 / 200 = 0.5`, and 50% way between 0 and 100 is 50.

---

```
Linear(100, 600, 20, 100, false, false)
```

This returns `200`.  
`20 / 100 = 0.2`, and 20% way between 100 and 600 is 200.

---

```
Linear(0, 50, 1000, 100, false, false)
```

This returns `50`.  
Since `current` exceeds `max`, the return clips to `end`.

---

```
Linear(0, 50, 1000, 100, true, false)
```

This returns `500`.  
`current` exceeds `max` but `overshoot` is `true`. This allows the return to go over `end`.  
`1000 / 100 = 10`, and 1000% way between 0 and 50 is 500.

---

```
Linear(10, 50, -50, 100, false, false)
```

This returns `10`.  
Since `current` falls behind 0, the return clips to `start`, which is 10.

---

```
Linear(10, 50, -50, 100, false, true)
```

This returns `-10`.  
`current` falls behind 0 but `undershoot` is true. This allows the return to fall behind `start`.  
`abs(-50) / 100 = 0.5`, and 50% way between 10 and 50 should be `10 + 20` because their margin is 40 (40 * 0.5 = 20). However, since `current` is falling behind 0, the progression **goes backward as if it is mirrored**, so `10 + (-20) = -10` will be returned.