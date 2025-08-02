# Shortest Path Problem

### Single Source Shortest Path Problem

- 일상생활에서 자주 경험하는 문제이다.
- 문제 자체의 역사도 깊고 응용 가치도 커 많은 연구가 이루어진 그래프 분야의 고전 문제이다.
- Edge 에 양수 가중치 (cost) 가 주어진 방향 그래프를 대상으로 한다.
- 출발 노드 s가 입력으로 지정되고, 출발 노드 s에서 다른 모든 노드까지의 최단 경로를 찾는 문제를 다룬다.

### **Shortest Path Problem Characteristics**

![IMG_0120.jpg](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/IMG_0120.jpg)

![스크린샷 2025-06-21 오후 2.46.55.png](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.46.55.png)

![스크린샷 2025-06-21 오후 2.47.19.png](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.47.19.png)

### **Shortest Path Problem Characteristics - Example**

![IMG_0121.jpg](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/IMG_0121.jpg)

### **Shortest Path Problem Solution 1 - BellmanFord Algorithm**

![IMG_0122.jpg](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/IMG_0122.jpg)

![스크린샷 2025-06-21 오후 3.04.48.png](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.04.48.png)

![스크린샷 2025-06-21 오후 3.05.10.png](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.05.10.png)

### **Shortest Path Problem Solution 2 - Dijkstra Algorithm**

![IMG_0124.jpg](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/IMG_0124.jpg)

![IMG_0123.jpg](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/IMG_0123.jpg)

📍 **Dijkstra Algorithm - Example [직접 해보는 것에 Focus]**

![IMG_0125.jpg](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/37ca37d8-983d-41c2-a528-2ef29e6974db.png)

---

### How to ALL-TO-ALL ?

Dijkstra 알고리즘은 출발 노드에서 다른 노드까지의 최단경로를 모두 계산해주는 **One-to-all** 알고리즘이다.

그렇다면, 각 노드에서 목적 노드까지의 최단경로를 알고 싶다면 어떻게 해야할까?

즉, **ALL-TO-ONE & ALL-TO-ALL** 문제는 어떠한 알고리즘을 통해서 풀어야할까?

![IMG_0126.jpg](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/IMG_0126.jpg)

Min-heap 성질을 이용하는 **Dijkstra 알고리즘의 각 Min-node에 모든 노드들을 할당** 해주는 방법,

즉, **다익스트라 알고리즘을 모든 노드에 적용하는 방법**이 존재한다. 

그러나 **Big-O가 매우 커진다는 단점이 존재**한다.

그래서 그러한 단점을 보완해주는 **Floyd-Warshall 알고리즘**을 사용한다.

**Floyd-Warshall 의 Big-O** 는 이전 방법과 다르게 n의 세제곱 정도로써 비교적 작다.

![IMG_0127.jpg](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/IMG_0127.jpg)

![IMG_0128.jpg](Shortest%20Path%20Problem%202192bdc5a2f58094acd7fce64c952be8/IMG_0128.jpg)