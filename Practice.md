# Practice

### Point Class 설계 및 선언

```python
# Point class 선언

class Point :
	def __init__ (self, x=0 , y=0) :
		self.x = x
		self.y = y
	
	def __str__ (self) :
		return f"({self.x} , {self.y})"

p = Point(1, 2)
print(p)

_____________________________________________________________________________

p = Point(1, 2)
s = str(p)
print(s)
```

### Overloading Concept

```python
def add(self, other) :
	return Point(self.x + other.x , self.y + other.y)
	
p = Point(1,2)
q = Point(3.4)
r = p.add(q)
print(r)

_____________________________________________________________________________

class Point :
	def __init__ (self, x=0 , y=0) :
		return self.x = x , self.y = y
	
	def __str__ (self) :
		return f"({self.x} , {self.y})"
	
	def __add__ (self, other) :
		return Point(self.x + other.x , self.y + other.y)

p = Point(1, 2)
q = Point(3, 4)
r = p + q
s = p.__add__(q)
print(r, s)
```

![스크린샷 2025-07-14 오후 3.48.31.png](Practice%202302bdc5a2f58076a36ec646dd06186a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-07-14_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.48.31.png)

### Overloading 스칼라배 표현

```python
class Point :
	def __sub__ (self , other) :
		return Point(self.x - other.x , self.y - other.y)
	
	def __rmul__ (self , other) :
		return Point(self.x * other , self.y * other) #왼쪽에 배치된 스칼라를 other로 인식함.

p = Point(1, 2)
q = Point(3, 4)
r = p - q
print(r)
r = 3 * p
print(r)
r = p * 3		# 이 문장은 에러를 발생시킨다!
print(r)
```

### Method를 통한 다양한 산술 연산의 구현

```python
import math

class Point :
	def __init__ (self, x=0 , y=0) :
		self.x = x 
		self.y = y
	
	def __str__ (self) :
		return f"({self.x} , {self.y})"
		
	def __sub__ (self, other) :
		return Point(self.x - other.x , self.y - other.y)
	
	def length (self) :
		return math.sqrt(self.x**2 + self.y**2)
	
	def dot(self, q) :
		return self.x*q.x + self.y*q.y
	
	def dist(self, q) :
		return (self-q).length()
	
	def move(self, dx=0 , dy=0) :
		self.x += dx
		self.y += dy
	
	def getX (self) :
		return self.x
	
	def getY (self) :
		return self.y
		
	def get (self) :
		return f"({self.x},{self.y})"
		
	def setX (self, val=0) :
		self.x = val
		
	def setY (self, val=0) :
		self.y = val
		
	def set (self, val1 = 0 , val2 = 0) :
		self.x = val1
		self.y = val2

p = Point(1, 2)
q = Point(2, 3)
print(f"p = {p}, q = {q}")
print("length of p =", p.length())
print("dot of p and q =", p.dot(q))
print("dist of p and q =", p.dist(q))
p.move(3, 5)
print("move p by (3, 5) =", p)
```

### **Vector 클래스 (3차원 이상 벡터 구현) 설계**

```python
class Vector : 
	def __init__ (self, *args) :
		self._coords = list(args)
	
	def __str__ (self) :
		return str(self._coords)
	
	def __len__ (self) :
		return len(self._coords)
	
	def __getitem__ (self,k) :
		return self._coords[k]
	
	def __setitem__ (self, k, val) :
		self._coords[k] = val

v = Vector(1, 2, 3)
v[-1] = 9

for c in v :
	print(c, end=" ")
	
print()
```