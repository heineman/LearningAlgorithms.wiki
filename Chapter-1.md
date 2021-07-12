The following are the code listings for Chapter 1.

***
_Listing 1-1. Flawed implementation to locate largest value in list_  
```py
def flawed(A):
  my_max = 0        ❶
  for v in A:       ❷
    if my_max < v:
      my_max = v    ❸
  return my_max	     	    
```
❶ `my_max` is a variable that holds the maximum value; here `my_max` is initialized to `0`.  
❷ The `for` loop defines a variable `v` that iterates over each element in `A`. The `if` statement executes once for each value, `v`.  
❸ Update `my_max` if `v` is larger.  
***

_Listing 1-2. Correct function to find largest value in list_
```py
def largest(A):
  my_max = A[0]                 ❶
  for idx in range(1, len(A)):  ❷
    if my_max < A[idx]:
      my_max = A[idx]           ❸
  return my_max
```
❶ Set `my_max` to the first value in `A`, found at index position `0`.  
❷ `idx` takes on integer values from `1` up to, but not including, `len`(`A`).  
❸  Update `my_max` if the value in `A` at position `idx` is larger.
