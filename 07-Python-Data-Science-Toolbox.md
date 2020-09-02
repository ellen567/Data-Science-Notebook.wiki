[01 Writing functions](#01-writing-functions)  
[02 Default arguments, variable-length arguments and scope](#02-default-arguments-variable-length-arguments-and-scope)  
[03 Lambda functions and error-handling](#03-lambda-functions-and-error-handling)  
[04 Using iterators in PythonLand](#04--using-iterators-in-pythonland)  
[05 List comprehensions and generators](#05-list-comprehensions-and-generators)


## 01 Writing functions
### Multiple parameters and return values
- Tuples.
    - Like a list.
    - Immutable.
    - Constructed using parentheses () : `even_nums = (2, 4, 6)`
- Unpacking tuples:
```python3
even_nums = (2, 4, 6)
a, b, c = even_nums
```
- accessing tuple elements: `print(even_nums[0])`
- an example: **Functions that return multiple values**
```python3
# Define shout_all with parameters word1 and word2
def shout_all(word1, word2):
    
    # Concatenate word1 with '!!!': shout1
    shout1 = word1 + '!!!'
    
    # Concatenate word2 with '!!!': shout2
    shout2 = word2 + '!!!'
    
    # Construct a tuple with shout1 and shout2: shout_words
    shout_words = (shout1, shout2) 

    # Return shout_words
    return shout_words  # /return shout1, shout2/ would do the same thing

# Pass 'congratulations' and 'you' to shout_all(): yell1, yell2
yell1, yell2 = shout_all('congratulations', 'you')

# Print yell1 and yell2
print(yell1)
print(yell2)
```

## 02 Default arguments, variable-length arguments and scope
### Global vs. local scope
- Use the keyword `global` within a function to alter the value of a variable defined in the global scope.
```python3
new_val = 10

def square(value):
    ***returns the square of a value.***
    global new_val
    new_val = new_val ** 2
    return new_val
square(3) # output: 100  
new_val # output: 100
```
### Nested Functions
- to avoid writing out the same computations within functions repeatedly
- **closure**
    - the nested or inner function remembers the state of its enclosing scope when called
- the keyword `nonlocal` can be used to alter the value of a variable defined in the enclosing scope
```python3 
# Define echo
def echo(n):
    """Return the inner_echo function."""

    # Define inner_echo
    def inner_echo(word1):
        """Concatenate n copies of word1."""
        echo_word = word1 * n
        return echo_word

    # Return inner_echo
    return inner_echo

# Call echo: twice
twice = echo(2)

# Call echo: thrice
thrice = echo(3)

# Call twice() and thrice() then print
print(twice('hello'), thrice('hello')) # hellohello hellohellohello
```

### Default and flexible arguments
- Functions with variable-length arguments (*args)
```python3
# Define gibberish
def gibberish(*args):
    """Concatenate strings in *args together."""

    # Initialize an empty string: hodgepodge
    hodgepodge=''

    # Concatenate the strings in args
    for word in args:
        hodgepodge += word

    # Return hodgepodge
    return hodgepodge

# Call gibberish() with one string: one_word
one_word = gibberish('luke')

# Call gibberish() with five strings: many_words
many_words = gibberish("luke", "leia", "han", "obi", "darth")

# Print one_word and many_words
print(one_word)
print(many_words)
```
- Functions with variable-length keyword arguments (**kwargs)
   - `kwargs` is a dictionary : keyword-value

```python3
# Define report_status
def report_status(**kwargs):
    """Print out the status of a movie character."""

    print("\nBEGIN: REPORT\n")

    # Iterate over the key-value pairs of kwargs
    for key, value in kwargs.items():
        # Print out the keys and values, separated by a colon ':'
        print(key + ": " + value)

    print("\nEND REPORT")
```

## 03 Lambda functions and error-handling
### Lambda functions
- Some function definitions are simple enough that they can be converted to a lambda function.
```python3
raise_to_power = lambda x, y = x ** y

raise_to_power(2,3) #8
```
- The **best use** case for lambda functions, however, are for when you want these simple functionalities to be anonymously embedded within larger expressions. 
- use in `map(func, seq)` 
    - `map()` applies the function to all the elements in the given sequence 
```python3
# Create a list of strings: spells
spells = ["protego", "accio", "expecto patronum", "legilimens"]

# Use map() to apply a lambda function over spells: shout_spells
shout_spells = map(lambda item: item + '!!!', spells)

# Convert shout_spells to a list: shout_spells_list
shout_spells_list = list(shout_spells)

# Print the result
print(shout_spells_list)
```
- use in `filter(func, seq)`
```python3
# Create a list of strings: fellowship
fellowship = ['frodo', 'samwise', 'merry', 'pippin', 'aragorn', 'boromir', 'legolas', 'gimli', 'gandalf']

# Use filter() to apply a lambda function over fellowship: result
result = filter(lambda x: len(x)>6, fellowship)

# Convert result to a list: result_list
result_list = list(result)

# Print result_list
print(result_list) #['samwise', 'aragorn', 'boromir', 'legolas', 'gandalf']
```
- `reduce()` : returns a single value as a result.
```python3
# Import reduce from functools
from functools import reduce

# Create a list of strings: stark
stark = ['robb', 'sansa', 'arya', 'brandon', 'rickon']

# Use reduce() to apply a lambda function over stark: result
result = reduce(lambda x,y : x+y, stark)

# Print the result
print(result) #   robbsansaaryabrandonrickon
```
### Error handling
- `try-except`
```python3
def sqrt(x): 
    """Returns the square root of a number."""

    try:
        return x ** 0.5
    except:
        print('x must be a float or an integer')
```
- can also specify the error tyoe
```python3
def sqrt(x): 
    """Returns the square root of a number."""

    try:
        return x ** 0.5
    except TypeError:
        print('x must be a float or an integer')
```
- raise a error
```python3
def sqrt(x): 
    """Returns the square root of a number."""
    if x < 0:
        raise ValueError('x must be non-negative.')
    try:
        return x ** 0.5
    except:
        print('x must be a float or an integer')
```
## 04  Using iterators in PythonLand


## 05 List comprehensions and generators 
