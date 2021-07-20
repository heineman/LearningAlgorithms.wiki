The following are the code listings for Chapter 3. [[book.py]](https://github.com/heineman/LearningAlgorithms/blob/main/ch03/book.py)

* Listing 3-1. Code to print readable calendar for any month and year
* Listing 3-2. Convert word to an integer assuming base 26
* Listing 3-3. Ineffective hashtable implementation
* Listing 3-4. Open addressing implementation of Hashtable
* Listing 3-5. LinkedEntry node structure to support linked list of (key, value) pairs
* Listing 3-6. Separate chaining implementation of Hashtable
* Listing 3-7. remove() function for separate chaining implementation of Hashtable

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

### Listing 3-4.
```py
class Hashtable:
  def __init__(self, M=10):
    self.table = [None] * M
    self.M = M
    self.N = 0

  def get(self, k):
    hc = hash(k) % self.M           ❶
    while self.table[hc]:
      if self.table[hc].key == k:   ❷
        return self.table[hc].value
      hc = (hc + 1) % self.M        ❸
    return None                     ❹

  def put(self, k, v):
    hc = hash(k) % self.M           ❶
    while self.table[hc]:
      if self.table[hc].key == k:   ❺
        self.table[hc].value = v
        return
      hc = (hc + 1) % self.M        ❸

    if self.N >= self.M - 1:        ❻
      raise RuntimeError ('Table is Full.')

    self.table[hc] = Entry(k, v)    ❼
    self.N += 1
```
❶ Start at the first bucket where an entry whose key is `k` could be.  
❷ If found, return the value associated with `k`.  
❸ Otherwise advance to the next bucket, wrapping around to 0 as needed.  
❹ If `table[hc]` is empty, you know `k` is not in `table`.  
❺ If found, update the value associated with the `Entry` for `k`.  
❻ Once you've established that `k` is not in `table`, throw `RuntimeError` if `hc` is the last empty bucket.  
❼ Create new `Entry` in `table[hc]` and update `N`, the count of keys.  

### Listing 3-5. LinkedEntry node structure to support linked list of (key, value) pairs
```py
class LinkedEntry:
  def __init__(self, k, v, rest=None):
    self.key = k
    self.value = v
    self.next = rest      ❶
----
❶ `rest` is an optional argument, which allows the newly created node to link directly to an existing list pointed to by `rest`.  

### Listing 3-6. Separate chaining implementation of Hashtable

```py
class Hashtable:
  def __init__(self, M=10):
    self.table = [None] * M
    self.M = M
    self.N = 0

  def get(self, k):
    hc = hash(k) % self.M       ❶
    entry = self.table[hc]      ❷
    while entry:
      if entry.key == k:        ❸
        return entry.value
      entry = entry.next
    return None

  def put(self, k, v):
    hc = hash(k) % self.M       ❶
    entry = self.table[hc]      ❷
    while entry:
      if entry.key == k:        ❸
        entry.value = v         ❹
        return
      entry = entry.next
                                ❺
    self.table[hc] = LinkedEntry(k, v, self.table[hc])  
    self.N += 1
```
❶ Compute index position, `hc`, of linked list for hash code that could contain `k`.  
❷ Start with first node in the linked list.  
❸ Traverse `next` reference until you find entry whose `key` matches `k`.  
❹ Overwrite value associated with `k`.  
❺ Prepend new node for (`k`, `v`) in `table[hc]` and increment count, `N`.  
```

### Listing 3-7. remove() function for separate chaining implementation of Hashtable
```py
def remove(self, k):
  hc = hash(k) % self.M
  entry = self.table[hc]             ❶
  prev = None
  while entry:                       ❷
    if entry.key == k:               ❸
      if prev:
        prev.next = entry.next       ❹
      else:
        self.table[hc] = entry.next  ❺

      self.N -= 1                    ❻
      return entry.value

    prev, entry = entry, entry.next  ❼

  return None
```
❶ `self.table[hc]` refers to the first entry in the linked list associated with hash code `hc`.  
❷ Continue iterating as long as there are entries in this linked list.  
❸ Locate entry to remove by comparing target `k` with the `key` field for `entry`.  
❹ When found, if there is a `prev` reference, link around `entry`, which removes it from the list.  
❺ If there is no `prev` reference, then `entry` is first. Set the linked list at `self.table[hc]` to point to the second node in the linked list.  
❻ Decrement count of entries, N. It is common to return the value associated with the entry being removed.  
❼ If key is not found, continue iteration by setting `prev` to `entry` and advancing `entry` to the next entry.  
