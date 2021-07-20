Code
* Listing 3-1. Code to print readable calendar for any month and year
* Listing 3-2. Convert word to an integer assuming base 26
* Listing 3-3. Ineffective hashtable implementation
***

### Listing 3-1. Code to print readable calendar for any month and year
```py
from datetime import date
import calendar

def print_month(month, year):
  idx = key_array.index(month)                ❶
  day = 1

  wd = date(year,idx + 1,day).weekday()       ❷
  wd = (wd + 1) % 7                           ❸
  end = month_length[idx]                     ❹
  if calendar.isleap(year) and idx == 1:      ❺
    end += 1

  print('{} {}'.format(month,year).center(20))
  print('Su Mo Tu We Th Fr Sa')
  print('   ' * wd, end='')                   ❻
  while day <= end:
    print('{:2d} '.format(day), end='')
    wd = (wd + 1) % 7                         ❼
    day += 1
    if wd == 0: print()                       ❽
  print()
```

❶ Find index to use for `month_length`, an integer from 0 to 11.  
❷ Returns weekday for first day of given month, using 0 for Monday. Note `date()` uses `idx + 1` since its month argument must be an integer from 1 to 2.  
❸ Adjust to have Sunday be the weekday with a value of 0, instead of Monday.  
❹ Determine length of the month corresponding to input parameter.  
❺ In a leap year, February (index 1 when counting from 0) has 29 days.  
❻ Add spaces in first week to start day 1 at right indentation.  
❼ Advance day and weekday for next day.  
❽ Insert line break before Sunday to start a new line.  

### Listing 3-2. Convert word to an integer assuming base 26
```py
def base26(w):
  val = 0
  for ch in w.lower():                   ❶
    next_digit = ord(ch) - ord('a')      ❷
    val = 26*val + next_digit            ❸
  return val
```
❶Convert all characters to lowercase.  
❷ Compute digit in next position.  
❸ Accumulate total and return.  

### Listing 3-3. Ineffective hashtable implementation
```py
class Hashtable:
  def __init__(self, M=10):
    self.table = [None] * M    ❶
    self.M = M

  def get(self, k):            ❷
    hc = hash(k) % self.M
    return self.table[hc].value if self.table[hc] else None

  def put(self, k, v):         ❸
    hc = hash(k) % self.M
    entry = self.table[hc]
    if entry:
      if entry.key == k:
        entry.value = v
      else:                    ❹
        raise RuntimeError('Key Collision: {} and {}'.format(k, entry.key))
    else:
      self.table[hc] = Entry(k, v)
```
❶ Allocate a `table` to hold `M` `Entry` objects.  
❷ The `get()` function locates the `entry` associated with the hash code for `k` and returns its value, if present.  
❸ The `put()` function locates the `entry` associated with the hash code for `k`, if present, and overwrites its value; otherwise it stores a new entry.  
❹ A collision occurs when two different keys map to the same bucket identified by its hash code value.
