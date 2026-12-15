So the parameters like `name = 'Aadim'` they are called positional parameters. The reason is very simple cause they print whatever comes first. Meaning whichever parameter is first, it gets printed.

Before moving forward, let me clearly explain what is arguments and parameters. This will be a very long note. But try to understand.

# Python: Parameters and Arguments

## 1. Parameter

A parameter is a variable that acts as a placeholder to receive a value when the function is called. And what is function. It comes later.

Example:

python

```
name = "Ram"
age = 20
```

Here:

- `name` is a variable that stores `"Ram"`.
    
- `age` is a variable that stores `20`.
    

## 2. Argument

An argument is the actual value supplied to a parameter.

In simple words:

- Parameter = Placeholder (variable).
    
- Argument = Actual value.
    

## 3. Positional Parameter

A positional parameter is a parameter whose value is determined by its position or order.

For example, imagine two placeholders:

python

```
first = 10
second = 20
```

The first position represents `first`, and the second position represents `second`.

## 4. Positional Argument

A positional argument is a value supplied according to its position or order.

Example:

python

```
print("Ram", 20, "Kathmandu")
```

Here, the values are supplied in the following order:

|Position|Value|
|---|---|
|First|`"Ram"`|
|Second|`20`|
|Third|`"Kathmandu"`|

Important: Positional arguments are interpreted according to their order.

## 5. Keyword Argument (Named Argument)

A keyword argument, also called a named argument, is a value supplied using a specific parameter name.

Example:

python

```
print("Ram", end=" ")
print("Kathmandu")
```

Here:

- `end` is a named parameter of Python's `print()` function.
    
- `" "` is the value supplied to it.
    
- `end=" "` is a keyword argument.
    

Normally, `print()` ends its output with a newline. By using `end=" "`, we tell Python to end the output with a space instead.

Output:

text

```
Ram Kathmandu
```

## 6. Difference Between Positional and Keyword Arguments

|Positional argument|Keyword argument|
|---|---|
|Passed according to position.|Passed using a parameter name.|
|Order matters.|Order generally does not matter.|
|Example: `print("Ram", 20)`|Example: `print("Ram", end=" ")`|

## 7. Important Points to Remember

1. A parameter is a placeholder that receives a value.
    
2. An argument is the actual value supplied.
    
3. Positional arguments depend on order.
    
4. Keyword arguments use parameter names.
    
5. Python's `print()` statement supports both positional and keyword arguments.
    

## 8. Practice Examples Using print()

Example 1: Positional arguments

python

```
print("Hello", "World")
```

Output:

text

```
Hello World
```

Example 2: Keyword arguments

python

```
print("Hello", "World", sep="-")
```

Output:

text

```
Hello-World
```

Here, `sep` is a named parameter, and `"-"` is its argument.

Example 3: Using `end`

python

```
print("Hello", end=" ")
print("World")
```

Output:

text

```
Hello World
```

Example 4: Using `sep` and `end` together

python

```
print("Ram", "Hari", "Sita", sep=", ", end="!")
```

Output:

text

```
Ram, Hari, Sita!
```

Oof! Lets continue escaping character notes on other one. This getting too long.
