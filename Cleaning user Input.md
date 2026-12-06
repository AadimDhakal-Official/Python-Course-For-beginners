But are you sure the user will type what you want!
Well me personally, due to my mechanical keyboard, sometimes i accidentally press a non related key and submit or sometimes space or maybe not the format you were expecting of.

So you can't trust humans using your software to follow your rules.

Go to this link [Built-in Types — Python 3.15.2 documentation](https://docs.python.org/3/builtins/stdtypes.html#string-methods)
Python comes with lots of ways to format string meaning we can manipulate the users input.

Lets go back to this code
```python
name = input('What is your name? ')
print(f'hello, {name}')
```
And just mess with this. With space or space before name or anything just mess with it.

So if user gives `   Arthur     `

The the output will be
```output
hello,   Arthur     
```

Which looks bad. And for us programmers it is not aesthetic. 

But we actually have powers. Built into Strings with ability to do something to that string.

```python
name = input('What is your name? ')

# remove white spaces from string
name = name.strip() # equal sign for assigning the new without space value

print(f'hello, {name}')
```

Now the output will be
```output
hello, Arthur
```

So `strip()` is a function that removes whitespaces, in front and behind of the string.

But lets call it method instead of function. Of course it looks same as function but the difference is where they belong.

`Same thing can be either function or method depending or whether is it independent or being used.`

Simply think that if it call by its name and ends with parenthesis (). Its function.

But if its called using dot`.` and ends with parenthesis its method.

So `.strip()` is a string method.

Now `.strip()` is not the only string method. There are loads that you can view on the link above in python docs.

Moving on, what if user starts his/her name with a lower case. If you had become a good student and opened the link then first method you would have seen was `.capitalize()`.

```python
name = input('What is your name? ')

# remove white spaces from string
name = name.strip() # equal sign for assigning the new without space value
name = name.capitalize() # capitallize the first letter of first word and makes other lowercase.

print(f'hello, {name}')
```

But as I said it only capitalizes the first letter of first word. What if we want both name first and last and how to know whether the user gives it as we need.

For that, if you had become a very good student and poked around a lot of the above link then you would have found something called `.title()` its not your fault if you didn't find cause it took me almost a minute to find it on rush.

```python
name = input('What is your name? ')

# remove white spaces from string
name = name.strip() # equal sign for assigning the new without space value
name = name.title() # capitallize the first letter of all word and makes other lowercase.

print(f'hello, {name}')
```

But now look at this. The code is getting longer and there is saying the shorter the code the better. Of course it should work.

Instead of using the string method on two lines, we can actually use it both on one line.

```python
name = input('What is your name? ')

# remove white spaces from string and capitallize the first letter of all word and makes other lowercase. 
name = name.strip().title() # equal sign for assigning the new without space value 

print(f'hello, {name}')
```

So this line `name = name.strip().title()` first it strips then titles and assigns the value.

But is it this the shortest working code.

NO

```python
# we can actually do all when asking for user
name = input('What is your name? ').strip().title()

print(f'hello, {name}')
```

Well there are some people who argue the above code is better then this but i am not one of them. There is fewer lines easy to read, what better then this.
