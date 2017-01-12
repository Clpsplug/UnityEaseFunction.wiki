# Behind the Scenes

So you want to know under what concept are this functions based on. Here it is.

## Origin

These functions have an origin.
There's a scripting language called HSP which comes with some ease functions.
To access them, you go like so:

```
setEase 50, 250, ease_linear

a = getEase(50, 100)

mes a // prints 150
```

You define the function and then give a parameter for it in separate statements.  
The first line sets the beginning value, ending value, and the type of functions.  
The second line gets a value from the predefined function (in line 1) by giving the current progress, which is `50 / 100` here.
The function returns the value halfway from 50 to 250, which is 150

I didn't really like this and created a function `setgetease` which does the 2 statements at the same time - parameters from both statements merged into one as well. the function pretty much look like the same as the functions in this script.

`setGetEase(begin, end, type, current, max)`

## Inside the function

Basic procedures are as follows:

1. The function uses `current` and `max` to get the **progress**.
1. If needed, raise it to the power of `power` / make it `power`-th root of itself.
1. Get the difference between `start` and `end`.
1. Multiply it with the progress. If the difference is 10 and progress is 0.3, you get 3
1. Add the result to `start` and return the answer.