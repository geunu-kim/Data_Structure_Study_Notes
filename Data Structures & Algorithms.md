# Data Structures & Algorithms

### 자료구조의 정의

Memory 에 저장된 자료 즉 Data 를 기본연산 [읽기 / 쓰기 / 삽입 / 삭제 / 탐색] 하는 구조 

자료구조는 자료를 담는 그릇(구조)이다.

(Example) Variable, Array, List

- 선형 자료구조 , Linear : List, Stack, Queue, Dequeue
- 비선형 자료구조 , Non-Linear : Tree, Graph, Set

---

### 알고리즘의 정의

Input 을 수학적, 논리적으로 정의된 연산과정을 거쳐 Output 으로 변환 및 계산 (Computation) 하는 절차

알고리즘은 그릇에 담긴 자료(입력 데이터)를 여러 단계의 연산(명령)을 통해 원하는 값을 계산하는 

논리적인 절차이다.

- Input : 배열(array(C) 또는 list(Python)), 연결리스트(linked list), 트리(tree), 해시테이블(hash table), 그래프(Graph)와 같은 자료의 접근과 수정이 빠른 **자료구조**(Data Structure)에 저장
- Natural Language, Flowchart, Pseudo-Code 등을 통해 알고리즘을 기술한다.
- C나 Python과 같은 언어로 표현하면 프로그램(Program) 또는 코드(Code)가 된다.

- Pseudo-Code 참고) 인류 최초의 알고리즘 [GCD 계산 알고리즘]
    
    ```python
    algorithm gcd(a, b) :
    	while a*b != 0 do # 두 수 중 하나가 0이 되기 전까지 빼기 연산 반복한다.
    		if a > b :
    			a -= b
    		else :
    			b -= a
    	return a + b # 두 수 중 0이 아닌 수가 gcd이므로 합 자체가 gcd가 된다.
    ____________________________________________________________________________
    algorithm gcd(a, b) :
    	while a*b != 0 do
    		if a > b
    			a %= b
    		else
    			b %= a
    	return  a + b # 이전 알고리즘의 효율화 ver
    ____________________________________________________________________________
    algorithm gcd(a, b) :
    	if a*b == 0 :
    		return a + b
    	if a > b :
    		return gcd(b, a%b)
    	else :
    		return gcd(a, b%a) # 이전 알고리즘의 재귀함수 ver
    ____________________________________________________________________________
    # Q) 각각의 알고리즘에 대해서 시간복잡도를 계산한다면 어떤 알고리즘이 가장 효율적일까?
    ```
    

---

### 알고리즘의 성능 분석

효율적인 알고리즘의 기준은 통상 실행시간으로 삼지만 “실행시간 측정”에서 어려움들이 존재한다.

**Problem)** 실제 코드(C, Java, Python 등)로 구현하여 실제 컴퓨터에서 실행한 후 

                  수행 시간을 측정할 수도 있지만 HW/SW 환경을 하나로 통일해야 한다는 어려움이 존재한다.

**Solution) 가상언어**로 작성된 **가상코드**를 **가상컴퓨터**에서 시뮬레이션하여 

             **HW/SW에 독립적인 계산 환경(computational model)에서 측정**한다.

- 가상컴퓨터 (Virtual Machine)
    
    현재 가장 많이 사용하는 현실적인 가상 컴퓨터 모델은 **RAM**(Random Access Machine) 모델이다.
    
    RAM 모델 = CPU + memory + register + primitive operation으로 정의되는 가상컴퓨터 모델 중 하나
    
    *** **기본연산**(primitive/atomic operation) : 단위 시간에 수행할 수 있는 연산 ***
    
    a. **복사연산** : A = B (B 레지스터의 값을 A 레지스터에 복사 또는 B 레지스터의 값을 A 레지스터에 복사)
    
    b. **산술연산** : +, -, *, / 
    
    c. **비교연산** : >, >=, <. <=, ==, !=
    
    d. **논리연산** : AND, OR, NOT
    
    e. **비트연산** : bit-AND, bit-OR, bit-NOT,bit-XOR, <<,
    
- 가상언어
    
    영어나 한국어와 같은 실제 언어보다 간단 명료하지만 C, Python 같은
    프로그래밍 언어보다 융통성있는 언어로써 Python과 유사하게 정의한다.
    (수학적/논리적으로 모호함 없이 명령어가 정의되기만 하면 된다.)
    
    ***** 기본 명령어 :** (기본연산을 정의하는 명령어로 일반 프로그래밍 언어와 유사함) ***
    
    a. 복사연산: A = B
    
    b. 산술연산: +,
    
    c. 비교연산: >, >=, <. <=, ==, !=
    
    d. 논리연산: AND, OR, NOT
    
    e. 비트연산: bit-AND, bit-OR, bit-NOT, bit-XOR, <<, >>
    
    f. 비교문: if, if else, if else if ... else 문
    
    g. 반복문: for 문, while 문
    
    h. 함수정의, 함수호출, return 문
    
- 가상코드
    
    가상언어로 작성된 코드
    
    Example)
    
    ```python
    algorithm arrayMax(A,n)
    	input : n개의 정수를 저장한 배열 A
    	output : A의 수 중에서 최대값
    	currentMax = A[0]
    	for i = 1 to n-1 do
    		if currentMax < A[i] :
    			currentMax = A[i]
    	return currentMax
    ```