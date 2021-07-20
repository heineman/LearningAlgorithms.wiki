The following are the code listings for Chapter 2. [book.py](http://oreil.ly/learn-algorithms)

* Listing 2-1. Calculate models based on partial data



***

## Listing 2-1. Calculate models based on partial data

```py
import numpy as np
from scipy.optimize import curve_fit

def linear_model(n, a, b):
  return a*n + b

# Sample data
xs = [100, 1000, 10000]
ys = [0.063, 0.565, 5.946]

# Coefficients are returned as first argument
[(a,b), _]   = curve_fit(linear_model, np.array(xs), np.array(ys))
print('Linear = {}*N + {}'.format(a, b))
```
