# 1 Program 👍 
```
class A:
        def __init__(self):
            print('in a init')

        def feature1(self):
            print('feature 1 is working')

        def feature2(self):
            print('feature 2 is working')

class B(A):
    def __init__(self):
        super().__init__()
        print('In B Init')

    def feature3(self):
        print('feature 3 is working')

    def feature4(self):
        print('feature 4 is working')



b=B()
```

# Output:
```
in a init
In B Init
```

# 2 Program 👍 
```
class A:
    def __init__(self):
        print('in A init')

    def feature1(self):
        print('feature 1 is working')

    def feature2(self):
        print('feature 2 is working')


class B():

    def __init__(self):
        print('In B Init')

    def feature3(self):
        print('feature 3 is working')

    def feature4(self):
        print('feature 4 is working')


class C(A, B):
    def __init__(self):
        super().__init__()
        print('in C Init')


c = C()
```

* Note - It prefers Left Inheritance so it prints A init method.

# Output:
```
in A init
in C Init
```

# Program

```
class A:
    def __init__(self):
        print('in A init')

    def feature1(self):
        print('feature 1-A is working')

    def feature2(self):
        print('feature 2 is working')


class B():

    def __init__(self):
        print('In B Init')

    def feature1(self):
        print('feature 1-B is working')

    def feature4(self):
        print('feature 4 is working')


class C(A, B):
    def __init__(self):
        super().__init__()
        print('in C Init')


c = C()
c.feature1()
```

# Output

```
in A init
in C Init
feature 1-A is working
```

# 4 Program

```
class A:
    def __init__(self):
        print('in A init')

    def feature1(self):
        print('feature 1-A is working')

    def feature2(self):
        print('feature 2 is working')


class B():

    def __init__(self):
        print('In B Init')

    def feature1(self):
        print('feature 1-B is working')

    def feature4(self):
        print('feature 4 is working')


class C(A, B):
    def __init__(self):
        super().__init__()
        print('in C Init')

    def feat(self):
        super().feature1()


c = C()
c.feat()
```

# Output

```
in A init
in C Init
feature 1-A is working
```