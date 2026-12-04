Do you remember what happened when we did this,
```python
name = input('What is your name? ')
print('hello,')
print(name)
```

The name got printed on another line. Meaning the print statement automatically gave us a new line. So can we change it. Yes we can.

Function takes argument which changes the behavior of the function, which in this case is the new extra line we got.

So how can we change it. First we have to know what the argument is.

For those who want to have habit of reading documents, Click this [python docs]([Python 3.15.2 documentation](https://docs.python.org/3/)) and go at [Built-ins reference](https://docs.python.org/3/builtins/index.html) and inside that go at- [Built-in functions](https://docs.python.org/3/builtins/functions.html) and inside that go at [`print()`](https://docs.python.org/3/builtins/functions.html#print "print") inside P section. Or if you are lazy or have no time just click at last link `print()`.

Just make a habit of reading docs.

Now how to make sure that print statement does not create new line.

In that document page, find this **print(_*objects_, _sep=' '_, _end='\n'_, _file=None_, _flush=False_)** Takes time, took me almost a minute but find it. Have a look how python docs are and how you can read.

So the argument inside the print function enclosed in () parameters. They are actually called `Parameters` to the function.

But the values you pass in is called `Arguments`.

So they are effectively the same thing. What they can take is `Parameter` what you pass is `Argument`.

Now lets understand this.
```python
print(*objects, sep=' ', end='\n', file=None, flush=False)
```
Here,
\*objects means you can pass any amount of string meaning you can pass 0 strings or even infinite amount.

Before writing about `sep` or anything else, lets look at the end.
`end='\n'` what does it mean. well `\n` means give me a new line.

Means whenever you use the `print` function it gives new line.

Now lets come to `sep=' '`
where have we seen that. Recall the moment when we used `,` and passed two arguments on one print function. Didn't it automatically give space. Yes it was cause of this.

Now lets do this, make sure that print does not give new line.

```python
name = input('What is your name? ')
print('hello,',end='')
print(name)
```

Yes, this is it. We removed the newline escape sequence or whatever it is called, we won't get new line.

Now play and test with this as you like and understand it.
```python
print(*objects, sep=' ', end='\n', file=None, flush=False)
```
