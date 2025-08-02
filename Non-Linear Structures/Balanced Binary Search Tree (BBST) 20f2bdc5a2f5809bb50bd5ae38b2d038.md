# Balanced Binary Search Tree (BBST)

- BST의 연산 시간은 오직 트리 높이 h 에 의해 결정 되는데, 문제는 **최악의 경우엔 h = O(n)** 이 되어,
    
    탐색, 삽입, 삭제 **연산이 매우 느리다는 것**이다.
    
- 연산 속도를 빠르게 하기 위해서는 트리 높이 h를 되도록 작게 유지하는 것이 중요하다.
- 삽입 및 삭제 연산을 반복하더라도 n개의 노드를 갖는 이진트리의 높이를 항상 O(log n) 이 되도록
    
    유지할 수 있다. 이렇게 유지할 수 있는 이진탐색트리를 **균형이진탐색트리** 라고 부른다.
    
    - 대표적인 **균형이진탐색트리**에는 **AVL 트리, Red-Black 트리, 2-3-4 트리, Splay 트리** 등이 있다.
    - 삽입과 삭제로 인해 h = O(log n)이라는 높이 조건을 만족할 수 있도록 필요한 경우에는
        
        이진트리의 모양을 **선제적으로 변경**해 높이를 줄이게 된다. 이러한 모양 변경은 주로 
        
        **Rotation**이라는 **기본 연산**에 의해 이루어진다.
        
        ![스크린샷 2025-06-11 오후 4.00.36.png](Balanced%20Binary%20Search%20Tree%20(BBST)%2020f2bdc5a2f5809bb50bd5ae38b2d038/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-11_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_4.00.36.png)
        
    
    ![IMG_0047.jpg](Balanced%20Binary%20Search%20Tree%20(BBST)%2020f2bdc5a2f5809bb50bd5ae38b2d038/IMG_0047.jpg)
    

📍 **How to Rotate ?**

![Rotate의 시간복잡도는 O(c)이다. 만일, Rotate 의 시간복잡도가 타 연산의 시간복잡도 보다 크다면 배보다 배꼽이 크게 된다.](Balanced%20Binary%20Search%20Tree%20(BBST)%2020f2bdc5a2f5809bb50bd5ae38b2d038/IMG_0048.jpg)

Rotate의 시간복잡도는 O(c)이다. 만일, Rotate 의 시간복잡도가 타 연산의 시간복잡도 보다 크다면 배보다 배꼽이 크게 된다.

---

### Balanced Binary Search Tree ; BBST , 균형이진탐색트리

[AVL Tree](Balanced%20Binary%20Search%20Tree%20(BBST)%2020f2bdc5a2f5809bb50bd5ae38b2d038/AVL%20Tree%2020f2bdc5a2f5808c822bfaf99adace25.md)

[Red - Black Tree](Balanced%20Binary%20Search%20Tree%20(BBST)%2020f2bdc5a2f5809bb50bd5ae38b2d038/Red%20-%20Black%20Tree%2020f2bdc5a2f580b2abe5e8326541d5bb.md)

[2-3-4 Tree](Balanced%20Binary%20Search%20Tree%20(BBST)%2020f2bdc5a2f5809bb50bd5ae38b2d038/2-3-4%20Tree%2020f2bdc5a2f58047a787d66fc76df618.md)