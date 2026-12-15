Now what is Split. In real life examples, you may have seen in some websites when you login using your gmail you are greeted using your user name only that is before @. How do they do this. Using one of the string methods called `split()`

```python
#Lets try one
mail = input('Enter your mail address: ')

#Now lets split it
#But while splitting we split it into two parts. first the user name and the last domain name called something.com
# so while giving variables we give both
user, domain = mail.split('@')
#put the value that ypu are using for splitting
print(f'hello, {user} \nYour domain is {domain}')
```
