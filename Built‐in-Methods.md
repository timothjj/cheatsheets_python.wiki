# Python Basic Syntax

## Variables

**capitalize(): Converts the first character to upper case**

`variable = "mississippi"`

`variable.capitalize()`

> 'Mississippi'

**center(): Returns a centered string**

**count(): Returns the number of times a specified value occurs in a string**

`variable = "mississippi"`

`variable.count("s")`

> 4

**encode(): Returns an encoded version of the string**

`variable.encode(encoding='utf-8', errors='strict')`

**endswith(): Returns true if the string ends with the specified value**

`variable = "mississippi"`

`variable.endswith("ippi")`

> True

**expandtabs(): Sets the tab size of the string**

**find(): Searches the string for a specified value and returns the position of where it was found**

`variable = "Mississippi River"`

`variable.find("v")`

> 14

**format(): Formats specified values in a string**

[Format strings for printing](https://github.com/timothjj/cheatsheets_python/wiki/Built%E2%80%90in-Print-Formatting)

**format_map(): Formats specified values in a string**

**index(): Searches the string for a specified value and returns the position of where it was found**

`variable = "Mississippi River"`

`variable.index("s")`

> 3

**isalnum(): Returns True if all characters in the string are alphanumeric**

**isalpha(): Returns True if all characters in the string are in the alphabet**

**isascii(): Returns True if all characters in the string are ascii characters**

**isdecimal(): Returns True if all characters in the string are decimals**

**isdigit(): Returns True if all characters in the string are digits**

**isidentifier(): Returns True if the string is an identifier**

**islower(): Returns True if all characters in the string are lower case**

**isnumeric(): Returns True if all characters in the string are numeric**

**isprintable(): Returns True if all characters in the string are printable**

**isspace(): Returns True if all characters in the string are whitespaces**

**istitle(): Returns True if the string follows the rules of a title**

**isupper(): Returns True if all characters in the string are upper case**

**join(): Converts the elements of an iterable into a string**

`mylist = ["Mississippi", "River"]`

`joined = " ".join(mylist)`

`print(joined)`

> Mississippi River

**ljust(): Returns a left justified version of the string**

**lower(): Converts a string into lower case**

**lstrip(): Returns a left trim version of the string**

`txt = "     banana     "`

`x = txt.lstrip()`

`print("of all fruits", x, "is my favorite")`

> of all fruits banana      is my favorite

**maketrans(): Returns a translation table to be used in translations**

`txt = "Hi Sam!"`

`x = "mSa"`

`y = "eJo"`

`mytable = str.maketrans(x, y)`

`print(txt.translate(mytable))`

> Hi Joe!

**partition(): Returns a tuple where the string is parted into three parts**

`txt = "I could eat bananas all day"`

`x = txt.partition("bananas")`

`print(x)`

> ('I could eat ', 'bananas', ' all day')

**replace(): Returns a string where a specified value is replaced with a specified value**

`txt = "I like bananas"`

`x = txt.replace("bananas", "apples")`

`print(x)`

> I like apples

**rfind(): Searches the string for a specified value and returns the last position of where it was found**

**rindex(): Searches the string for a specified value and returns the last position of where it was found**

**rjust(): Returns a right justified version of the string**

**rpartition(): Returns a tuple where the string is parted into three parts**

**rsplit(): Splits the string at the specified separator, and returns a list**

**rstrip(): Returns a right trim version of the string**

**split(): Splits the string at the specified separator, and returns a list**

`txt = "welcome to the jungle"`

`x = txt.split()`

`print(x)`

> ['welcome', 'to', 'the', 'jungle']

**splitlines(): Splits the string at line breaks and returns a list**

`txt = "Thank you for the music\nWelcome to the jungle"`

`x = txt.splitlines()`

`print(x)`

> ['Thank you for the music', 'Welcome to the jungle']

**startswith(): Returns true if the string starts with the specified value**

**strip(): Returns a trimmed version of the string**

**swapcase(): Swaps cases, lower case becomes upper case and vice versa**

**title(): Converts the first character of each word to upper case**

**translate(): Returns a translated string**

`txt = "Hi Sam!"`

`x = "mSa"`

`y = "eJo"`

`mytable = str.maketrans(x, y)`

`print(txt.translate(mytable))`

> Hi Joe!

**upper(): Converts a string into upper case**

**zfill(): Fills the string with a specified number of 0 values at the beginning**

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

**clear(): Removes all the elements from the dictionary**

**copy(): Returns a copy of the dictionary**

**fromkeys(): Returns a dictionary with the specified keys and value**

**get(): Returns the value of the specified key**

**items(): Returns a list containing a tuple for each key value pair**

**keys(): Returns a list containing the dictionary's keys**

**pop(): Removes the element with the specified key**

**popitem(): Removes the last inserted key-value pair**

**setdefault(): Returns the value of the specified key. If the key does not exist: insert the key, with the specified value**

**update(): Updates the dictionary with the specified key-value pairs**

**values(): Returns a list of all the values in the dictionary**

## Sets

**add(): Adds an element to the set**

**clear(): Removes all the elements from the set**

**copy(): Returns a copy of the set**

**difference(): Returns a set containing the difference between two or more sets**

**difference_update(): Removes the items in this set that are also included in another, specified set**

**discard(): Remove the specified item**

**intersection(): Returns a set, that is the intersection of two or more sets**

**intersection_update(): Removes the items in this set that are not present in other, specified set(s)**

**isdisjoint(): Returns whether two sets have a intersection or not**

**issubset(): Returns whether another set contains this set or not**

**issuperset(): Returns whether this set contains another set or not**

**pop(): Removes an element from the set**

**remove(): Removes the specified element**

**symmetric_difference(): Returns a set with the symmetric differences of two sets**

**symmetric_difference_update(): inserts the symmetric differences from this set and another**

**union(): Return a set containing the union of sets**

**update(): Update the set with another set, or any other iterable**

## Files

**close(): Closes the file**

**detach(): Returns the separated raw stream from the buffer**

**fileno(): Returns a number that represents the stream, from the operating system's perspective**

**flush(): Flushes the internal buffer**

**isatty(): Returns whether the file stream is interactive or not**

**read(): Returns the file content**

**readable(): Returns whether the file stream can be read or not**

**readline(): Returns one line from the file**

**readlines(): Returns a list of lines from the file**

**seek(): Change the file position**

**seekable(): Returns whether the file allows us to change the file position**

**tell(): Returns the current file position**

**truncate(): Resizes the file to a specified size**

**writable(): Returns whether the file can be written to or not**

**write(): Writes the specified string to the file**

**writelines(): Writes a list of strings to the file**

REFERENCE = [https://www.w3schools.com/python/python_reference.asp](https://www.w3schools.com/python/python_reference.asp)
