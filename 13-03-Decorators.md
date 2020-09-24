> Decorators are an extremely powerful concept in Python. They allow you to modify the behavior of a function without changing the code of the function itself. This chapter will lay the foundational concepts needed to thoroughly understand decorators (functions as objects, scope, and closures), and give you a good introduction into how decorators are used and defined. 
## Functions are objects
- as variables
- lists and dictionaries of functions
- referencing a function
```python3
def my_function():
  return 42

x = my_function
my_function() # 42

my_function #<function my_function at ...>
```
- as arguments
- define a function inside another 
- functions as return values
```python3
def get_function():
  def print_me(s):
    print(s)
  
  return print_me
```

## Scope
- global
- nonlocal
- local
## Closures
- A tuple of variables that are no longer in scope, but that a function needs in order to run.
### Attaching nonlocal variables to nested functions
- `type(func.__closure__)` : `<class 'tuple'>`
- `len(func.__closure__)`: number of variables stored
- `func.__closure__[0].cell_contents`
```python3
def my_special_function():
  print('You are running my_special_function()')
  
def get_new_func(func):
  def call_func():
    func()
  return call_func

new_func = get_new_func(my_special_function)

# Redefine my_special_function() to just print "hello"
def my_special_function():
  print('hello')

new_func() #You are running my_special_function()
```
```python3
# Delete my_special_function()
del(my_special_function)

new_func() #You are running my_special_function()
```
```python3
# Overwrite `my_special_function` with the new function
my_special_function = get_new_func(my_special_function)

my_special_function() #You are running my_special_function()
```
```python3
my_special_function.__closure__[0].cell_contents
Out[6]: <function __main__.my_special_function>
```
## Decorators
- A wrapper that you can place around a function that changes that function's behavior.
- `@decorator` = `my_func = decorator(my_func)`
```python3
def print_before_and_after(func):
  def wrapper(*args):
    print('Before {}'.format(func.__name__))
    # Call the function being decorated with *args
    func(*args)
    print('After {}'.format(func.__name__))
  # Return the nested function
  return wrapper

@print_before_and_after
def multiply(a, b):
  print(a * b)

multiply(5, 10)
```
```
<script.py> output:
    Before multiply
    50
    After multiply
```