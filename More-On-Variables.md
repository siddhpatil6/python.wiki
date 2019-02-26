## Note:
* id use to specify the address of a variable
* type() use to specify the type of variable whether its int or float.
* PI=3.15 you can specify intention writing variable in the capital that it's constant but you can't stop anyone by changing it.

```
>>> num=5
>>> id(num) // id use to specify address
4334501168

>>> name='siddhant'
>>> a=10
>>> b=a
>>> a
10

>>> b
10

>>> id(a)
4334501328

>>> id(b)
4334501328

>>> id(10)
4334501328

>>> k=10
>>> id(k)
4334501328

>>> a=9
>>> a
9

>>> id(id)
4335808304

>>> id(a)
4334501296

>>> id(b)
4334501328

>>> k=a
>>> id(k)
4334501296

>>> PI=3.14
>>> PI
3.14
>>> PI=3.15
>>> type(PI) // type is use to define type of variable. example Int or Float 
<class 'float'>
```