# Python Basic Syntax

## Variables

**capitalize(): Converts the first character to upper case**

`variable = "mississippi"`

`variable.capitalize()`

> 'Mississippi'



## Lists

**append(): Adds an element at the end of the list**

`items = []`

`items.append("element1")`

> ['element1']

**clear(): Removes all the elements from the list**

`items.clear()`

> []

**copy(): Returns a copy of the list**

**count(): Returns the number of elements with the specified value**

`items = ["element1", "element1"]`

`items.count("element1")`

> 2

**extend(): Add the elements of a list (or any iterable), to the end of the current list**

`list1 = ["A", "B","C"]`

`list2 = [1,2,3]`

`list1.extend(list2)`

`list1`

> ['A', 'B', 'C', 1, 2, 3]

**index(): Returns the index of the first element with the specified value**

`list1.index("A")`

> 0

**insert(): Adds an element at the specified position**

`list1.insert(3,"D")`

`list1`

> ['A', 'B', 'C', 'D', 1, 2, 3]

**pop(): Removes the element at the specified position**

`list1.pop(3)`

`list1`

> ['A', 'B', 'C', 1, 2, 3]

**list1.remove(): Removes the first item with the specified value**

`list1.remove(3)`

`list1`

> ['A', 'B', 'C', 1, 2]

**reverse(): Reverses the order of the list**

`list1.reverse()`

`list1`

> [2, 1, 'C', 'B', 'A']

**sort(): Sorts the list**

`list3 = [3,6,4,8,1]`

`list3.sort()`

`list3`

> [1, 3, 4, 6, 8]














## Dictionaries

`dict = {}`


