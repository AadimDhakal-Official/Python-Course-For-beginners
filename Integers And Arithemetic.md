Now String are not only data types. Of course not.

There is another very popular datatype called `int`.
`int` the keyword for Integer in python.
And what's integer. Just numbers. Whole numbers.

There are lots of operators for doing arithmetic like `+` `-` `/` `*` `%`.
Well you may know most of it but `%` percentage. What does it do. Its a modular operator. Its for finding the Remainder of a number after dividing it by another.

Lets do a project. A simple calculator.

From only things you have learned.

```python
x =1

y =2

z = x+y

print(z)
```

Well this a very simple but kind of useless program cause it only gives us one output always.

Lets do this. Lets ask user for the input.

```python
x = input('Enter x: ')

y = input('Enter y: ')

z = x+y

print(z)
```

Lets run it
```output
Enter x: 1
Enter y: 2
12
```
Wait what!
We all know 1+2 is 3. Did python go mad.

Well no. We actually have already done this. Remember this.

```python
name = 'Dutch Van Der Linde'
print('Hello'+name)
```

Yes it joined the strings remember. It did the same here. 1 and 2 are concatenated.

For now 1 and 2 the input i gave for computer is actually just strings.

So just understand when you use the function input(), it always gives the data in string.

Now how to change it. Yes you can change it. For that we need a new function `int()`. Is it  hard. No its hella easy. If you are finding this hard what will you do in life.

Ok sorry back to concept.

First you have this option to convert in the operation you are doing.

```python
x = input('Enter x: ')

y = input('Enter y: ')

z = int(x)+int(y)

print(z)
```

Or just change it when you are asking.

```python
x = int(input('Enter x: '))

y = int(input('Enter y: '))

z = x+y

print(z)
```
But don't be a idiot and convert your name into string. Well you can try it as well.

```output
Enter x: Micah
Traceback (most recent call last):
  File "d:\Projects\Python\Learn\calculator.py", line 1, in <module>
    x = int(input('Enter x: '))
ValueError: invalid literal for int() with base 10: 'Micah'
```
This is the error. And its actually easy to understand.

But do I really need the `z` variable. What if I do this.

```python
x = int(input('Enter x: '))

y = int(input('Enter y: '))

print(x+y)
```

Well depends in your choice. What you prefer. I prefer giving the variable.

But if the variable has the probability of being used again not just once like here in our program. Then Create one.
But while chasing short programs. Don't be a idiot and do this.

```python
print( int(input('Enter y: '))+int(input('Enter x: ')) )
```

Yes its correct but. Just don't do it.


