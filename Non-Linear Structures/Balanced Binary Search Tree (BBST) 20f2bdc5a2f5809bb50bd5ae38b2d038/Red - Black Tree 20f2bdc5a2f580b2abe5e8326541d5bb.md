# Red - Black Tree

**Suppose)  리프노드의 두 자식노드인 None 노드는 NIL 노드라고 부른다.**

              **Red-Black Tree를 정의하는 동안 이 NIL 노드를 리프노드 또는 외부 노드라고 부른다.**

        **NIL 노드가 아닌 일반 노드를 내부 노드라고 부른다.**

**Definition)  모든 노드들은 Red or Black 노드로 구성된다.**

               **Root 노드는 Black 노드로 표현된다.**

          **Leaf / None / Null [외부노드] 은 Black 노드로 표현된다.**

    **Red 노드의 child는 Black 노드로 표현된다. [역은 성립되지 않는다]**

    **각 노드에서 leaf 노드로 갈때 Black Node 의 수는 항상 같아야 한다.**

![IMG_0057.jpg](Red%20-%20Black%20Tree%2020f2bdc5a2f580b2abe5e8326541d5bb/IMG_0057.jpg)

📍 **h = log n [R-B Tree의 목적] proof**

![IMG_0056.jpg](Red%20-%20Black%20Tree%2020f2bdc5a2f580b2abe5e8326541d5bb/IMG_0056.jpg)

---

### Red-Black Tree **기본연산 - Insertion [2회독 時 코드로 직접 구현해낼 것]**

![스크린샷 2025-06-12 오후 3.05.14.png](Red%20-%20Black%20Tree%2020f2bdc5a2f580b2abe5e8326541d5bb/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-12_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.05.14.png)

![스크린샷 2025-06-12 오후 3.05.40.png](Red%20-%20Black%20Tree%2020f2bdc5a2f580b2abe5e8326541d5bb/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-12_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.05.40.png)

![스크린샷 2025-06-12 오후 3.06.09.png](Red%20-%20Black%20Tree%2020f2bdc5a2f580b2abe5e8326541d5bb/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-06-12_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.06.09.png)

![IMG_0058.jpg](Red%20-%20Black%20Tree%2020f2bdc5a2f580b2abe5e8326541d5bb/IMG_0058.jpg)