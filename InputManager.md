##InputManager

키보드, 마우스 등 모든 종류의 입력을 관리하는 역할을 한다.

>관련 자료형

* KeyCode
  ```C++
  enum KeyCode
  {
  	KC_UP = cocos2d::EventKeyboard::KeyCode::KEY_UP_ARROW,
  	KC_RIGHT = cocos2d::EventKeyboard::KeyCode::KEY_RIGHT_ARROW,
  	KC_DOWN = cocos2d::EventKeyboard::KeyCode::KEY_DOWN_ARROW,
  	KC_LEFT = cocos2d::EventKeyboard::KeyCode::KEY_LEFT_ARROW,
  	KC_FLY = cocos2d::EventKeyboard::KeyCode::KEY_SHIFT,
  	KC_ATTACK = cocos2d::EventKeyboard::KeyCode::KEY_A,
  	KC_ATTACK2 = cocos2d::EventKeyboard::KeyCode::KEY_S,
  	KC_JUMP = cocos2d::EventKeyboard::KeyCode::KEY_SPACE,
  	KC_TEST1 = cocos2d::EventKeyboard::KeyCode::KEY_F1,
  	KC_TEST2 = cocos2d::EventKeyboard::KeyCode::KEY_F2,
  	KC_MENU = cocos2d::EventKeyboard::KeyCode::KEY_ESCAPE,
  	KC_CHARACTER_UI = cocos2d::EventKeyboard::KeyCode::KEY_C,
  	KC_RETURN = cocos2d::EventKeyboard::KeyCode::KEY_ENTER,
  	KC_MAP = cocos2d::EventKeyboard::KeyCode::KEY_M,
  	KC_GEAR1 = cocos2d::EventKeyboard::KeyCode::KEY_1,
  	KC_GEAR2 = cocos2d::EventKeyboard::KeyCode::KEY_2,
  	KC_GEAR3 = cocos2d::EventKeyboard::KeyCode::KEY_3,
  	KC_SET_TRANSMITTER = cocos2d::EventKeyboard::KeyCode::KEY_T,
  };
  ```
  게임 내에서 쓰이는 각각의 키들을 정의해놓은 것이다. 게임내에서 쓸 수 있는 행동을 기준으로 작성되어 있으며 이후 해당 행동을 수행하는 키가 변경될 시 키 코드 값은 변경될 수 있다.

* KeyState
  ```C++
  enum KeyState
  {
  	KS_NONE, // 뗀 상태
  	KS_PRESS, //딱 누름
  	KS_HOLD, //꾹 누르는 중
  	KS_RELEASE, // 딱 뗌
  };
  ```
  주석에 적힌 그대로 각각의 키가 현재 어떤 상태인지를 나타낸다.

> 메소드

* init(), initKeyState()
  ```C++
  bool init();
  void initKeyState();
  ```
  init은 클래스의 초기화를 담당하며(initKeyState함수를 내부적으로 호출한다) initKeyState 함수는 저장된 keyState들만 초기화시키는 함수다.

* receiveInputData(), receiveKeyboardData()
  ```c++
  KeyStateSentinel* receiveInputData(WorldScene* scene);	//호출하면 모든 인풋 정보가 자동으로 업데이트됨.
  KeyStateSentinel* receiveKeyboardData(WorldScene* scene); //호출하면 키보드 정보가 자동으로 업데이트됨.
  ```
  각각의 함수를 씬에서 호출하면 해당 씬에 KeyStateSentinel을 자식으로 추가하여 해당 센티넬이 인풋이 들어올때마다 그 내용을 InputManager에게 전달하여 InputManager가 input내용을 관리하게 한다.

* getKeyState()
  ```C++
  KeyState getKeyState(KeyCode keyCode);
  ```

 해당 KeyCode의 KeyState가 어떤지 돌려준다.