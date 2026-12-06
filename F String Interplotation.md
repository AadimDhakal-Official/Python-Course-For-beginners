Lets go at the second program we did.

```python
name = input('What is your name? ')
print('hello, '+ name)
```
Is this the best way to do it. Or do other programmers also do it like this.

The answer is Big NO.

```python
name = input('What is your name? ')
print('hello, {name}')
```
Try it, just print this. Its print as it is. So we have to tell python this something else.

This an F String a format string. So to tell python its a format string, we put f in the beginning.

```python
name = input('What is your name? ')
print(f'hello, {name}')
```

See the color of the `name` changed. The `name` we put is the variable name we gave. So it should match.

There are any other ways of formatting strings. Which are very detailed and a difficult concept which we will return later.

