# Binary Search Tree (BST)

### Binary Search Tree ; BST , 이진탐색트리

- None 은 empty BST 이다.
- BST의 노드 v의 key 값 (v.key) 은 v의 왼쪽 자손 노드들의 Key 값보다 작으면 안되고,
    
    오른쪽 자손 노드들의 key 값보다 작아야 한다. **[L < M < R]**
    

**(IDEA)** Heap Tree 는 Tree 의 메모리 낭비를 해결하기 위한 특징 트리였다. 그렇다면 BST와 기존 트리들의

     차이점은 무엇일까. Search 탐색이라는 단어에서 느낄 수 있듯이, 탐색에 용이한 특징을 지니지 않았을까?

      그런 용이점을 위해서 L < M < R 을 특징으로 갖는 것이 아닐까? Heap 트리에서 search 연산이 매우 

느리다고 했다. **탐색에 용이한 특징을 지녔다면, BST의 Search 연산은 다른 트리에 비해서 얼마나** 

**효율적이고 시간복잡도 측면은 어떻게 해석될까?**

![스크린샷 2025-06-11 오후 2.25.34.png](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-11_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.25.34.png)

---

### 기본연산

- **탐색연산 : Search**
    
    ![스크린샷 2025-06-11 오후 2.36.18.png](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-11_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.36.18.png)
    
    **(IDEA)** 시간 복잡도 측면에서 분석한다면, find_loc 의 시간 복잡도는 내부 while 루프의 시간 복잡도로 
    
           생각해볼수 있는데, 이는 BST의 높이 h **만큼의 시간복잡도를** 지닌다. 이러한 측면에서 
    
      Heap 트리와의 비교선상에서 BST가 갖는 탐색 연산 시간복잡도의 우월성을 관찰 할 수 있다.
    
- **삽입연산 : Insert**
    
    ![IMG_0041.jpg](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/IMG_0041.jpg)
    
    ![IMG_0042.jpg](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/IMG_0042.jpg)
    
- **삭제연산 : DeleteByMerging / DeleteByCopying**
    
    ![스크린샷 2025-06-11 오후 2.53.29.png](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-11_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.53.29.png)
    
    ![스크린샷 2025-06-11 오후 2.54.03.png](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-11_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.54.03.png)
    
    ![IMG_0043.jpg](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/IMG_0043.jpg)
    
    ![IMG_0044.jpg](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/IMG_0044.jpg)
    
    ![IMG_0045.jpg](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/IMG_0045.jpg)
    
    ![스크린샷 2025-06-11 오후 3.02.14.png](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-11_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.02.14.png)
    

📍 **기본연산의 연산 수행시간 분석**

![스크린샷 2025-06-11 오후 3.09.06.png](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-11_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.09.06.png)

⁉️ **n개의 노드를 갖는 이진트리의 높이는 최소 얼마 이상인가?**

ㄴ 노드가 최대한 자식 노드를 많이 가져야 트리 높이가 작아지므로 heap 이진트리 일때가 최소 아닐까?

---

![IMG_0046.jpg](Binary%20Search%20Tree%20(BST)%2020f2bdc5a2f58064a1efe5251f5e49dc/IMG_0046.jpg)

**(IDEA)** **Tree → Heap Tree → Binary Search Tree** 의 흐름대로 흘러가고 있다.

       Tree 라는 자료구조에서 **메모리 활용도를 높이기 위해 Heap Tree 라는 개념이 제시**되었다.

 Heap Tree 는 메모리 활용도는 높지만 기본 연산 측면 그 중에서 모든 연산의 근간이 되는 find 연산의

 시간 복잡도가 매우 커서 활용도가 낮다는 단점이 있었다. 그러한 **단점을 보완하기 위해**

 **Binary Search Tree 라는 개념이 제시**되었다. BST는 기본연산 (find, search, insert, delete) 모두

 O(h) 의 시간복잡도를 갖는다. 이때 h의 범위는 어떻게 되는가? 최악의 경우 n-1, 최선의 경우 Heap

 Tree 의 h인 log n이 된다. **이렇게 넓은 범위를 갖는 h를 minimize 하기 위해 여러 수단을 동원**하는데,

 이러한 수단이 동원되는 Tree를 **균형이진탐색트리** 라는 개념으로 다음 장에 설명한다.