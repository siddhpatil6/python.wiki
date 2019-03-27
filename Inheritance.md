# Single Inheritance
```
class A:
    def feature1(self):
        print('feature 1 is working')

    def feature2(self):
        print('feature 2 is working')


class B(A):
    def feature3(self):
        print('feature 3 is working')

    def feature4(self):
        print('feature 4 is working')


b = B()
b.feature1()
b.feature2()
b.feature3()
b.feature4()
```

Output:
```
feature 1 is working
feature 2 is working
feature 3 is working
feature 4 is working
```

# Multiple Inheritance 
```
class A:
    def feature1(self):
        print('feature 1 is working')

    def feature2(self):
        print('feature 2 is working')


class B():
    def feature3(self):
        print('feature 3 is working')

    def feature4(self):
        print('feature 4 is working')

class C(A, B):
    def feature5(self):
        print('feature 5 is working')


c = C()
c.feature1()
c.feature2()
c.feature3()
c.feature4()
c.feature5()
```

Output:
```
feature 1 is working
feature 2 is working
feature 3 is working
feature 4 is working
feature 5 is working
```
# Multilevel
```
class A:
    def feature1(self):
        print('feature 1 is working')

    def feature2(self):
        print('feature 2 is working')


class B(A):
    def feature3(self):
        print('feature 3 is working')

    def feature4(self):
        print('feature 4 is working')





class C(B):
     def feature5(self):
         print('feature 5 is working')


c = C()
c.feature1()
c.feature2()
c.feature3()
c.feature4()
c.feature5()

```

Output:
```
feature 1 is working
feature 2 is working
feature 3 is working
feature 4 is working
feature 5 is working

```