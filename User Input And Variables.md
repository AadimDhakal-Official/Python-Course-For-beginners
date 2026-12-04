So in the last program we printed something called `hello, world`. But what if you wanted your name printed. Like lets take Jake for example. You want `hello,  jake`. what do we do?

That's where ***User Input*** comes.

You may also ask instead of writing `hello, world` why don't we just write `hello, Jake`. A good question, but what if i want `hello, Sarah` now. Do you just change the code again. Do you change the code when you use software. A big **NO**.

So again that is where ***User Input*** comes.

So to ask the user we can just use the `print Function` but to get the value or info given by the user we need another `Function`.

```python
print('What is your name?') #You ask the user.
```

But you can also do this.

```python
input('What is your name? ') #There is a reason for space at the end.
```

Here not only you asked the user but you also take user info at one function `input`.

So you can do both.

Either,
```python
print('What is your name?')
input()
```
or,
```python
input('What is your name? ') #Same reason for space.
```

Now is this enough? No, cause we are not printing the output. So there is no `hello, name`.

For that it is very simple. So we took the user input, but we have not stored it anywhere. This is where Variable comes to.

A variable is just a container where we store data. Any form of data. A picture, text, video just anything the user may want.

But what to do after storing. We need a function. A function that return values. Like how `input` takes values, we need a function that gives values and for which in this case, it is the one and only `print` function.

First lets store it.

```python
name = input('What is your name? ')
```

Now the name the user inputs is stored in the variable called `name`.

But before that. Do you see that `=` sign? It is actually important. That sign does not mean equality. Its an assignment operator. Simply its assigning the value of right side to left side. So a single equals sign is an assignment operator.

Also to be clear, `print` function prints whatever is inside this `''` or this `""` as it is, so don't do this.

```python
name = input('What is your name? ')
print('hello, name')
```
Well you can actually try what happens.


Oh also the `#` I did in some of above program. Its nothing just `comments`. 

```python
print('Comments') #comments are just note that you leave for your future self or another programmer who may look at your program.
```

You may also explain what a program does via comments.

```python
#gives the output of 'hello, world'
print('hello, world')
```

Also it is a very good habit to write comments every after few lines explaining what the block of code does.

You can also use it as pseudo code. And what is that, I will love if you research on it yourself but its just explaining yourself in any language English, Spanish, Korean on how you are going to write that code. Like an instruction.

Simply its a to do list or a structured to do list of your program.

Oh and let me tell you how important a pseudo code is. In the past I downloaded my google photos in my pc and i wanted to separate the images and videos and how did i do that. I actually didn't know. 

I studied python through tutorial and i was stuck. So i made a pseudo code of it and i actually did it myself. I did it one by one. Though it took me time to write the code, it gave me understanding of it and how to write programs or complex programs.

Okay finally, lets complete the code and move to the next concept.

```python
name = input('What is your name? ')
print('hello, '+ name)
```

We will go in more detail on this on next topic.
