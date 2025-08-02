# 자료구조 지엽 Code

```python
class Stack :
	def __init__ (self) :
		self.items()
	
	def push(self,val) :
		self.items.append(val)
		
	def pop(self) :
		try :
			return self.items.pop()
		except IndexError :
			print("Stack is empty")
			
	def top(self) :
		try :
			return self.items[-1]
		except IndexError :
			print("Stack is empty")
	
	def __len__(self) :
		return len(self.items)
	
	def isEmpty (self) :
		return len(self) == 0
			
```

```python
from stack_queue import Stack
S = Stack()
S.push(10) # [10]
S.push(2) # [10,2]
print(S.top()) # 2
print(S.pop()) # [10]
print(len(S)) # 1
print(S.isEmpty()) # False
```

```python
def parChecker(parSeq : str) :
	S = Stack()
	for symbol in parSeq :
		if symbol == "(" :
			S.push(symbol)
		else :
			if S.isEmpty() :
				return False
			else :
				S.pop()
				
	if S.isempty() :
		return True
	else :
		return False
```

```python
	for each token in exp : # 연산자와 피연산자를 token이라 부름
		if token == operand # 피연산자 : outstack.append(token)
		
		if token == "(" : opstack.push(token)
		
		if token == ")" :
			# opstack에 저장된 연산자를 (를 만날 때까지 계속 pop한 연산자를 outstack에 append 한다.
			outstack.append(token)
		
		if token in "+-*/" : # 사칙 연산자 중에 하나라면
			# opstack에 있는 자신보다 우선순위가 높거나 같은 연산자는 차례로 모두 pop한 연산자를 outstack에 append 한다.
			opstack.push(token)
		
		opstack에 남아 있는 연산자를 모두 pop한 후 outstack에 append 한다.
		
		print(outstack)
```

```python
class Queue :
	def __init__(self) :
		self.items = []
		self.front_index = 0
	
	def __len__(self) :
		return len(self.items) - self.front_index
	
	def enqueue(self) :
		self.items.append(val)
	
	def dequeue(self) :
		if self.front_index == len(self.items) :
			print("Queue is empty")
			return None
		else : # dequeue는 front_index를 조정하여 삭제 효과를 얻는다.
			x = self.items[self.front_index]
			self.front_index += 1
			return x
```