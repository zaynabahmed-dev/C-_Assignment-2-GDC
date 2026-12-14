# C# Assignment - Session 04 (GDG .NET Track)

Solutions for the Session 04 C# assignment covering arrays, basic methods, parameter passing (`value` vs `ref`), optional parameters, and named arguments.

## How to Run
1. Open the solution in **Visual Studio**.
2. Press **Ctrl + F5** to build and run the console application.

## Answers to Theoretical Questions

### Q5: Bonus Pages (`AddBonusPages`)
* **Expected Value:** `400`
* **Why:** Because `int` is a value type and is passed by value, so the method only gets a copy of `pages`. Adding `50` inside the method does not change the original variable in `Main`.

### Q6: Price Discount (`ApplyDiscount`)
* **Expected Value:** `20.5`
* **Why:** Because an array is a reference type, passing it to the method lets the method access the original array in memory and subtract `5` from `prices[0]`.

### Q7: Passing an Integer by Reference (`AddBonusPagesByRef`)
* **Difference from Q5:** The output changes from `400` to `450`.
* **Why:** Using the `ref` keyword passes the original variable itself to the method instead of a copy, so adding `50` updates the actual value of `pages` in `Main`.
