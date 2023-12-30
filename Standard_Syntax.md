# Python Basic Syntax

## Variables

`variable = "string"`

## Lists

**append(): Adds an element at the end of the list**

`items = []`

`items.append("element1")`

 Output
 > ['element1']

**clear(): Removes all the elements from the list**

`items.clear()`

Output
> []

**copy(): Returns a copy of the list**

**count(): Returns the number of elements with the specified value**

`items = ["element1", "element1"]`

`items.count("element1")`

Output
> 2

**extend(): Add the elements of a list (or any iterable), to the end of the current list**

`list1 = ["A", "B","C"]`

`list2 = [1,2,3]`

`list1.extend(list2)`

`list1`

Output
> ['A', 'B', 'C', 1, 2, 3]

**index(): Returns the index of the first element with the specified value**

`list1.index("A")`

Output
> 0

**insert(): Adds an element at the specified position**

`list1.insert(3,"D")`

`list1`

> ['A', 'B', 'C', 'D', 1, 2, 3]

**pop(): Removes the element at the specified position**

`list1.pop(3)`

`list1`

> ['A', 'B', 'C', 1, 2, 3]
















## Dictionaries

`dict = {}`


