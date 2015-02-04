## 개념
1. 함수의 시작 번지를 가르키는 포인터 (어셈블리 언어의 호출 스택을 생각해보자)
2. 포인터 형식 자체가 다르다.
  - 리턴타입(*함수 포인터 이름)(인수목록)
  - 함수 : int Func(int a) => 포인터 : int(*funcPtr)(int)
  - 함수의 시작번지에 들어가기 앞서 인수들의 목록과 리턴 형식(주소) 정보를 (스택에) 저장해야하므로 

## 함수 포인터 활용
1. 대입 & 호출 
  - 대입 : funcPtr = Func; (괄호없이 단독으로 사용된 함수명은 함수의 시작 번지를 나타내는 포인터 상수.)
  - 호출 : 원칙적으로 (*funcPtr)(2); 하지만 컴파일러는 funcPtr(2); 도 동작하게한다.
  - 인자가 잘못 들어가거나 리턴형식을 잘못된 타입으로 받으면 당연히 컴파일 에러, 함수 포인터 형식이 복잡한 이유
2. 하나의 고유한 타입인 함수 포인터.
  - 원형이 다른 함수 포인터끼리 직접 대입, 복사 불가.
  ```c++
  int(*funcPtr1)(int), double(*funcPtr2)(float);
  funcPtr1 = funcPtr2; //에러
  ```
  - 캐스팅 가능
  ```c++
  int(*funcPtr1)(int), double(*funcPtr2)(float);
  funcPtr1 = (int(*)(int))funcPtr2;
  ```
3. 응용
  - 함수 포인터 배열
  ```c++
  int(*funcPtrArr[MAX_FUNC_NUM])(int); //함수 포인터 변수명 다음에 배열 크기 선언
  funcPtrArr[0] = funcPtr1;
  ```
  - 함수 포인터의 포인터
  ```c++
  int(**funcPPtr)(int); //일단 이건데 불편, 위에도 마찬가지
  typedef int(*FUNCPTR)(int); //함수 포인터 타입을 typedef로 정의하고(정의 형식 주의)
  FUNCPTR* funcPPtr //이렇게나
  FUNCPTR funcPtr[MAX_FUNC_NUM] //이렇게 사용하는 것이 가독성이 높다.
  ```
