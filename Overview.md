The book contains a number of code listings, which I have extracted here for rapid review.

# Chapter 1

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


# Chapter 2

# Chapter 3

# Chapter 4

# Chapter 5

# Chapter 6

# Chapter 7

# Chapter 8
