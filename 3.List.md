Note -

* max() - finds max element from array
* sum() - make sum of elements from array
* min() - finds minimum element from array
* extends() - extends the list
* del - deletes element of range or single element
* remove() - removes element 
* pop() - removes last element
* append() - append element at last
* insert() - insert element at position

```

>>> nums=[2,3,4,5,7]
>>> nums
[2, 3, 4, 5, 7]

>>> nums[1]	  
3

>>> nums[15]
Traceback (most recent call last):
  File "<pyshell#57>", line 1, in <module>
    nums[15]
IndexError: list index out of range

>>> nums[2:]	  
[4, 5, 7]

>>> nums[-3]	  
4

>>> names['siddhant','Nikhil','Vinayan']	  
Traceback (most recent call last):
  File "<pyshell#60>", line 1, in <module>
    names['siddhant','Nikhil','Vinayan']
NameError: name 'names' is not defined

>>> values=['Siddhant',43,71.45]	  
>>> values
['Siddhant', 43, 71.45]

>>> mil=[nums,names]	// two array combined
  
>>> mil	  
[[2, 3, 4, 5, 7], ['siddhant', 'Nikhil', 'Vinayan']]

>>> nums.append(45)	  
>>> nums	  
[2, 3, 4, 5, 7, 45]

>>> nums.clear	  // clear use to clear list
<built-in method clear of list object at 0x10ad79b08>

>>> nums.insert(2,77)	// insert is use to insert more element  
>>> nums.remove(1)	  
Traceback (most recent call last):
  File "<pyshell#70>", line 1, in <module>
    nums.remove(1)
ValueError: list.remove(x): x not in list

>>> nums.append(14)	  // use to append element
>>> nums	  
[3, 77, 4, 5, 7, 45, 14]

>>> nums.pop()	  // pops the last element
14

>>> nums	  
[3, 77, 4, 5, 7, 45]

>>> nums.remove(1)	  
Traceback (most recent call last):
  File "<pyshell#76>", line 1, in <module>
    nums.remove(1)
ValueError: list.remove(x): x not in list

>>> nums.remove(45)  // removes element 45
>>> nums	  
[3, 77, 4, 5, 7]

>>> del nums[2:]	  // delete element of range
>>> nums	  
[3, 77]

>>> nums.extend([29,32,12])	  // it extends list
>>> nums	  
[3, 77, 29, 32, 12]

>>> min(nums)	  // min - finds minimum element from array
3

>>> max(nums)	  // max - finds max element from array
77

>>> sum(nums)	  // sum - make sum of elements from array
153
```