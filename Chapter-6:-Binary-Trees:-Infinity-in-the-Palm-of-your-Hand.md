The following are the code listings for Chapter 6. [[book.py]](https://github.com/heineman/LearningAlgorithms/blob/main/ch06/book.py)

* [Listing 6-1. Recursive and iterative functions to sum the values in a linked list]() 
* [Listing 6-2. Expression data structure to represent mathematical expressions]()
* [Listing 6-3. Structure of a binary search tree]()
* [Listing 6-4. BinaryTree class to improve usability of binary search tree]()
* [Listing 6-5. Determining whether a BinaryTree contains a value]()

***

### Listing 6-1. Recursive and iterative functions to sum the values in a linked list
```py
class Node:
  def __init__(self, val, rest=None):
    self.value = val
    self.next = rest

def sum_iterative(n):
  total = 0                         ❶
  while n:
    total += n.value                ❷
    n = n.next                      ❸
  return total

def sum_list(n):
  if n is None:                     ❹
    return 0
  return n.value + sum_list(n.next) ❺
```
❶ Initialize `total` to 0 to prepare for computation.  
❷ For each node, `n`, in linked list, add its value to `total`.  
❸ Advance to the next node in the linked list.  
❹ Base case: the sum of a nonexistent list is 0.  
❺ Recursive case: the sum of a linked list, `n`, is the sum of its value added to the sum of the rest of the list.  

### Listing 6-2. Expression data structure to represent mathematical expressions
```py
class Value:                                    ❶
  def __init__(self, e):
    self.value = e

  def __str__(self):
    return str(self.value)

  def eval(self):
    return self.value

class Expression:                               ❷
  def __init__(self, func, left, right):
    self.func  = func
    self.left  = left
    self.right = right

  def __str__(self):                            ❸
    return '({} {} {})'.format(self.left, self.func.__doc__, self.right)

  def eval(self):                               ❹
    return self.func(self.left.eval(), self.right.eval())

def add(left, right):                           ❺
  """+"""
  return left + right
```
❶ A `Value` stores a numeric value. It can return its value and string representation.  
❷ An `Expression` stores a function, `func`, and `left` and `right` sub-expressions.  
❸ Provides built-in `__str()__` method to recursively produce strings with
parentheses around expressions.  
❹ Evaluate an `Expression` by evaluating `left` and `right` children and
passing those values to `func`.  
❺ Function to perform addition; `mult()` for multiplication is similar. The `docString` `__doc__` for the function contains the operator symbol.  

### Listing 6-3. Structure of a binary search tree
```py
class BinaryNode:
  def __init__(self, val):
    self.value = val             ❶
    self.left  = None            ❷
    self.right = None            ❸
----
❶ Each node stores a `value`.  
❷ Each node's `left` subtree, if it exists, contains values &#8804; `value`.  
❸ Each node's `right` subtree, if it exists, contains values &#8805; `value`.  

### Listing 6-4. BinaryTree class to improve usability of binary search tree
```py
class BinaryTree:
  def __init__(self):
    self.root = None                             ❶

  def insert(self, val):                         ❷ 
    self.root = self._insert(self.root, val)

  def _insert(self, node, val):
    if node is None:
      return BinaryNode(val)                     ❸

    if val <= node.value:                        ❹
      node.left = self._insert(node.left, val)
    else:                                        ❺
      node.right = self._insert(node.right, val)
    return node                                  ❻
```
❶ `self.root` is the root node of the `BinaryTree` (or `None` if empty).  
❷ Use `_insert()` helper function to insert `val` into tree rooted at `self.root`.
❸ Base case: to add `val` to an empty subtree, return a new `BinaryNode`.   
❹ If `val` is smaller than or equal to `node`'s value, set `node.left` to be the subtree that results when inserting `val` into subtree `node.left`.  
❺ If `val` is larger than `node` value, set `node.right` to be the subtree that results when inserting `val` into subtree `node.right`.  
❻ This method _must return_ `node` to uphold its contract that it returns the root of the subtree into which `val` was inserted.  

### Listing 6-5. Determining whether a BinaryTree contains a value
```py
class BinaryTree:
  def __contains__(self, target):
    node = self.root                 ❶
    while node:
      if target == node.value:       ❷
        return True

      if target < node.value:        ❸
        node = node.left
      else:
        node = node.right            ❹

    return False                     ❺
```
❶ Start the search at the `root`.  
❷ If `target` value is same as `node`'s `value`, return `True` for success.  
❸ If `target` is smaller than `node`'s `value`, set `node` to its `left` subtree to continue search in that subtree.  
❹ If `target` had been larger than `node`'s value, continue search in `right` subtree.  
❺ If the search runs out of nodes to inspect, the value does not exist in the tree, so return `False`.  

