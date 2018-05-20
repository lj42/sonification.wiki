Once you have the Anaconda Distribution and Sonic Pi set up, we start making sounds with data. 

Throughout the process, I recommend that you write your code in a [Jupyter Notebook](https://en.wikipedia.org/wiki/Project_Jupyter). Jupyter Notebooks allow you to write and execute chunks of Python code in cells, and annotate your code with human-readable notes in adjacent cells. This integration of program logic and natural language is known as ["literate programming"](https://en.wikipedia.org/wiki/Literate_programming), and it is widely adopted in the data science world. 

For more information on how to work in a Jupyter Notebook, see: https://www.datacamp.com/community/tutorials/tutorial-jupyter-notebook

## Python 

Let's start writing some code in Python.

_Make sure that you are using Python 3, because general support for Python 2 will end in 2020. Many data science packages have already dropped support for Python 2 in favor of Python 3._

### The very basics

As is custom in programming, the first thing you learn in any programming language is how to print the string "Hello World". In Python, you execute:
```python
print('Hello World')
```
In the chunk of code above, `print()` is a function. A function is a reusable piece of code that tells the computer to do something. In this case, it prints whatever argument you provide within the parentheses. 

Programming involves telling your computer how to manipulate data. For example, you can tell Python to execute:
```python
2 + 5
```
It will take two pieces of data -- the integers `2` and `5` --  and add them together to produce the integer `7`. 

Data in Python can come in several different types. The most common ones are:
* **Integers** - Numbers with no decimal places, such as `2`, `3`, or `500`
* **Floats** - Numbers with decimal places, such as `1.5` or `5.0`.
* **Strings** - A sequence of text characters, such as `'Hello World'` or `"ITS A TRAP!"`. Notice that strings are always wrapped by quotations marks. These can be single (`'`) or double (`"`) quotation marks, but the your string must end with the same quotation marks. 
* **Booleans** - A `True` or a `False`. Notice that, in Python, `True` and `False` utilize title case.

In programming, you can take a piece of data and assign it to a **variable**. When a variable is created, it is stored in your computer's memory, and can be retrieved and reused for the duration of your Python session. The assignment operator to create variables in Python is `=`. For example:
```python
greeting = 'Hello World'
```
The string `'Hello World'` is now assigned to the variable `greeting`. If you run `print(greeting)`, Python will return `'Hello World'`.

To check the data type of a variable, use the `type()` function. If you run `type(greeting)`, you Python will return `'str'`, indicating that it is a string.

**Comments** in Python begin with `#`. Everything coming after `#` are for human eyes only -- the Python interpreter will ignore it. This allows you to write notes to yourself directly in-line with the code. For example:
```python
# This is a print statement
print('Hello World')
```
Python will ignore your comment about how this is a print statement. If `#` isn't there, Python will raise an error. 

### Python Data Structures

The most basic way to store data that you want to manipulate in Python is in a variable. But for more sophisticated tasks, you will need to use more sophisticated data structures. 

**MORE CONTENT!!!!!**

## NumPy and pandas
NumPy and pandas are packages that effectively transform Python into a full-fledged statistical programming environment. Thus, they are heavily relied upon by data scientists.

You will need to import both. Run:
```python
import numpy as np
import pandas as pd
```

**MORE CONTENT!!!!!**