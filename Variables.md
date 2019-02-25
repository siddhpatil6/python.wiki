Note -

String is immutable <br>
len function is used to print length of string<br>
_ used to store last value<br>


```
>>> x=2
	  
>>> x+4
6

>>> y=3
	  
>>> x+y
5

>>> x=9
	  
>>> x+y
12

>>> x  
9

>>> abc  
Traceback (most recent call last):
  File "<pyshell#28>", line 1, in <module>
    abc
NameError: name 'abc' is not defined

>>> x+10
19

>>> 19+y  
22

>>> _ + 10	// _ it adds into previous value   
32

>>> name = 'youtube'
	  

>>> name 'rocks'
SyntaxError: invalid syntax

>>> name+ ' rocks'
'youtube rocks'

>>> name[0]  
'y'

>>> name[6]
'e'

>>> name[8]
Traceback (most recent call last):
  File "<pyshell#39>", line 1, in <module>
    name[8]
IndexError: string index out of range
>>> name[-1] // - value starts printing reverse
	  
'e'
>>> name[-2]

'b'
>>> name[-7] 
'y'

>>> name[0:2]	  
'yo'

>>> name[1:4]	  
'out'

>>> name[1:]	  
'outube'

>>> name[:4]	  
'yout'

>>> name[3:10]	  
'tube'

>>> name[0:1]='my' // String is immutable
Traceback (most recent call last):
  File "<pyshell#48>", line 1, in <module>
    name[0:1]='my'
TypeError: 'str' object does not support item assignment

>>> name[0]='r'
Traceback (most recent call last):
File "<pyshell#49>", line 1, in <module>
    name[0]='r'
TypeError: 'str' object does not support item assignment

>>> 'my '+name['3:6']
	  
Traceback (most recent call last):
  File "<pyshell#50>", line 1, in <module>
    'my '+name['3:6']
TypeError: string indices must be integers

>>> 'my '+name[3:6]
'my tub'

>>> name='Siddhant'
	  
>>> len('siddhant')
8
```