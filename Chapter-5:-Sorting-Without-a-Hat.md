The following are the code listings for Chapter 5. [[book.py]](https://github.com/heineman/LearningAlgorithms/blob/main/ch05/book.py)

* [Listing 5-1. Selection Sort]()
* [Listing 5-2. ]()
* [Listing 5-3. ]()

***
### Listing 5-1. Selection Sort
```py
def selection_sort(A):
  N = len(A)
  for i in range(N-1):                     ❶
    min_index = i                          ❷
    for j in range(i+1, N):
      if A[j] < A[min_index]:              ❸
        min_index = j

    A[i],A[min_index] = A[min_index],A[i]  ❹
```
❶ Before each pass through the `i` `for` loop, you know `A[0 .. i-1]` is sorted.  
❷ `min_index` is the index location of the smallest value in `A[i .. N-1]`.  
❸ If any `A[j]` < `A[min_index]`, then update `min_index` to remember index location for this newly discovered smallest value.  
❹ Swap `A[i]` with `A[min_index]` to ensure that `A[0 .. i]` is sorted.  

### Listing 5-2. Insertion Sort
```py
def insertion_sort(A):
  N = len(A)
  for i in range(1,N):           ❶
    for j in range(i,0,-1):      ❷
      if A[j-1] <= A[j]:         ❸
        break
      A[j],A[j-1] = A[j-1],A[j]  ❹
```
❶ Before each pass through the `i` `for` loop, you know `A[0 .. i-1]` is sorted.
❷ Decrement `j` from index location `i` back to 0 but not including 0.
❸ If `A[j-1]` &#8804; `A[j]`, then `A[j]` has found its proper spot, so stop.
❹ Otherwise, swap these out-of-order values.


