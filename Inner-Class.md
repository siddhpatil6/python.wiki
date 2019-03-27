```
class Student: # Outside class

    def __init__(self, name, rollno):
        self.name = name
        self.rollno = rollno
        self.laptop = self.Laptop()

    def show(self):
        print(self.name, self.rollno)
        self.laptop.show()

    class Laptop: #Inner Class
        def __init__(self):
            self.brand = 'HP'
            self.processor = 'i3'

        def show(self):
            print(self.brand, self.processor)


s1 = Student('siddhant', 1)

s2 = Student('mayur', 2)
print(s1.name, s1.rollno)

s1.show()
s2.show()

lap1 = s1.laptop.brand
lap2 = s2.laptop.brand

print(id(lap1))
print(id(lap2))

```
Output 👍 

```
siddhant 1
siddhant 1
HP i3
mayur 2
HP i3
4407394800
4407394800

```
