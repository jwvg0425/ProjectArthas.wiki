#STL

STL 은 Standard Template Library의 약자로, ‘많이 사용되는 자료구조와 알고리즘을 모아 놓은 라이브러리’라고 보면 된다.

링크드 리스트, 동적 배열, 트리, 스택, 큐 등 자료구조부터 검색, 정렬 등의 알고리즘에 이르기까지 일반적으로 널리 이용되고 매번 구현이 비슷비슷한데 이 걸 매번 다시 만들어 쓰기 귀찮으니 모든 종류의 자료형에 대해 일반적으로 동작하도록 잘 만들어 둔 것이 바로 STL이다.

##1.구조

![](https://github.com/jwvg0425/ProjectArthas/blob/master/STL%20%EA%B5%AC%EC%84%B1%20%EC%9A%94%EC%86%8C.png)

STL의 구성 요소를 간략히 표현하면 위와 같다. 이 중 컨테이너, 반복자, 알고리즘 세 요소가 가장 중요한 요소이다. 가장 중요한 세 요소에 대해 우선적으로 공부해보고 시간이 남으면 나머지 세 요소에 대해서도 좀 살펴보자...

##2. 컨테이너

STL에서 컨테이너의 역할은 간단히 말해 *동일한* 타입의 객체를 저장해두는 통이라고 보면 된다. STL은 C++의 template 문법을 이용해 임의 타입에 대해 동작할 수 있게 만들어져 있기 때문에 어떠한 객체라 해도 타입만 동일하다면 모두 한 컨테이너에 담을 수 있다.

STL의 컨테이너에는 크게 세 가지의 종류가 있다.

* **시퀀스 컨테이너(Sequence Container)** : 자료를 선형적으로 관리하는 컨테이너이다. 대표적인 컨테이너로는 벡터(vector)와 리스트(list), 데크(deque) 세 가지가 있으며, 벡터는 일반적으로 생각하는 동적 배열과 거의 동일한 방식으로 구현되어있으며, 리스트는 연결리스트라고 생각하면 된다. 데크의 경우는 앞 뒤에서 모두 삽입, 삭제가 가능한 큐라고 보면 된다.

* **연관 컨테이너(Associative Container)** : 자료를 일정한 규칙에 따라 관리하여 저장하는 컨테이너이다. 삽입되는 자료들을 항상 일정한 기준에 따라 저장하므로 검색 속도가 빠르다는 장점이 있다. 셋(set), 맵(map)등의 컨테이너가 대표적인 연관 컨테이너이다.

* **어댑터 컨테이너(Adapter Container)** : 시퀀스 컨테이너를 적절히 변형하여 자료를 미리 정해진 일정한 방식에 따라 관리하는 컨테이너다. 자료를 마음대로 넣고 뺄 수 없으며 컨테이너에서 정해놓은 방식대로만 조작할 수 있다. 대표적인 어댑터 컨테이너에는 큐(queue), 스택(stack), 우선순위 큐(Priority queue) 등이 있다.

각각의 컨테이너에는 장단점이 있으므로 어떤 컨테이너가 주어진 상황에 가장 적합한지 충분한 고민을 거친 후 컨테이너를 선택해야 한다. 자료구조를 잘 선택하냐 못하냐에 따라 프로그램의 수행 시간과 효율이 극명한 차이를 보일 수 있기 때문이다.

###2-1. 시퀀스 컨테이너

우선 여러가지 컨테이너들 중 가장 쓰기 쉽고 직관적인 시퀀스 컨테이너에 대해 배워보자. 

####2-1-1. 벡터(vector)

> 기본 형태

T 타입의 객체를 n개 저장할 수 있는 배열을 만들려고 한다면 아래와 같이 선언하면 된다.

```C++
std::vector<T> name(n);
```

이렇게 선언할 경우 T 타입의 객체를 n개 저장할 수 있는 배열 name이 생성된다. 따로 크기를 지정하지 않아도 생성 가능하며, STL의 모든 컨테이너는 신축적이기 때문에 얼마든지 자료를 더 삽입할 수 있다. 따로 n개라고 개수를 지정한 경우에도 물론 그보다 더 많은 개수를 저장할 수 있다.

> 기본 메서드

* size

  size는 요소의 개수를 조사하는 함수이다. 현재 실제로 vector에 저장되어 있는 요소가 몇 개인지를 나타낸다.

* capacity

  capacity는 메모리가 얼마나 할당되어 있는지를 조사하는 함수이다. vector는 메모리 상에 할당된 용량을 넘어서서 삽입이 일어났을 때 딱 한 개의 요소 크기만큼 늘려서 재할당을 하는 것이 아니라, 이후 더 많은 삽입이 일어날 것을 대비하여 미리 어느 정도 여유가 있도록 할당한다. capacity는 vector가 메모리 상에 할당된 크기가 얼마인지를 요소 개수 기준으로 구하여 돌려준다.

* empty

  empty는 vector에 요소가 하나도 들어있지 않은 경우 true를, 그렇지 않은 경우 false를 리턴한다. size가 0인지를 비교하는 것보다 empty를 사용하는 쪽이 더 성능이 좋기 때문에 vector가 비어있는지 검사를 하고 싶을 때는 empty를 사용하는 쪽이 권장된다.

* clear
 clear를 사용하면 vector에 존재하는 모든 요소를 삭제할 수 있다.

> 삽입 / 삭제

가장 간단하게 쓸 수 있는 삽입, 삭제 함수에는 push_back, pop_back 함수가 있다. push_back 함수는 맨 vector의 맨 끝에 요소 하나를 추가하며 pop_back 함수는 맨 끝에서 요소 하나를 삭제한다.

**예제 코드**

위에서 설명한 요소들을 모두 포함한 간단한 예제 코드이다.

```C++
#include <iostream>
#include <vector>


int main()
{
	int intArr[5] = { 0, 1, 2, 3, 4 };
	//intArr의 0번째 요소부터 4번째 요소(두 번째 인자 바로 앞)까지 
	//5개의 요소로 intVector를 초기화한다.
	std::vector<int> intVector(&intArr[0], &intArr[5]);

	//출력 결과:0 1 2 3 4. 일반 배열처럼 사용 가능하다.
	for (int i = 0; i < intVector.size(); i++)
	{
		printf("%d ", intVector[i]);
	}

	//출력 결과: size: 5, capacity: 5
	printf("\nsize: %d, capacity: %d\n",
 		intVector.size(), intVector.capacity());

	//맨 끝 요소 4 삭제
	intVector.pop_back();

	//출력 결과: 0 1 2 3
	for (int i = 0; i < intVector.size(); i++)
	{
		printf("%d ", intVector[i]);
	}

	//출력 결과: size: 4, capacity: 5
	printf("\nsize: %d, capacity: %d\n", 
		intVector.size(), intVector.capacity());

	//맨 끝에 6,7 추가
	intVector.push_back(6);
	intVector.push_back(7);

	//출력 결과: 0 1 2 3 6 7
	for (int i = 0; i < intVector.size(); i++)
	{
		printf("%d ", intVector[i]);
	}

	//출력 결과: size: 6, capacity: 7. capacity가 여유 있게 1 더 할당된 것을 확인 가능.
	printf("\nsize: %d, capacity: %d\n", 
		intVector.size(), intVector.capacity());

	//vector 내용 삭제.
	intVector.clear();
	
	//출력 결과: size: 0, capacity: 7. 
	//capacity는 그대로 유지된다.
	printf("size: %d, capacity: %d\n", 
		intVector.size(), intVector.capacity());

	//출력 결과: is empty? YES
	printf("is empty? %s\n", intVector.empty() ? "YES" : "NO");

	return 0;
}
```

맨 끝이 아닌 중간에서 삽입 삭제등을 할 수도 있다. 이런 작업들은 모두 STL의 구성 요소중 반복자(Iterator)를 이용해서 이뤄지기 때문에 