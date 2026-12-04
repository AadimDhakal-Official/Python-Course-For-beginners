So what is F Strings.

Lets look at the previous block of code we wrote to print  your name.

```python
name = input('What is your name? ')
print('hello, '+name)
```

So could not we do this.
```python
name = input('What is your name? ')
print('hello,')
print(name)
```

or,
```python
name = input('What is your name? ') # why is there a space at last.
print('hello, '+name) # or here, why is there space after hello
```

Before continuing, I want you to try all the above programs, like printing name on another line and not giving space.

If you did that then you may realize or know the output look ugly or simply bad and not good.

You can also use `,` instead of `+` 
```python
name = input('What is your name? ') 
print('hello,',name) #notice i remove the space
```

So what `,` does is now the `print` function prints two arguments. One before the comma and one after the comma. And through comma, you can add as many argument as you may need.

Now you don't have to give one space cause the `,` which separates argument gives space after separating.

Simply it just automatically insert space. Which in case of `+` sign it was not there.

So what is the difference.

Well `,` used two arguments and `+` uses one argument. `+` concatenates the string. Meaning it joins the string. So when you added space it joined space and when you didn't it joined whatever there was without space.

So no matter how much string you joined via `+` it will be one argument. But if you join x string via `,` then it has x argument.

But most important, our topic F string, F stands for formatting or format, so we are just formatting and making it beautiful or grammatically correct.


