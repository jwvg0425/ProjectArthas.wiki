# Cocos2d-x Action

## Action 기본
Cocos2d-x에서 스프라이트를 움직이는 Action에 대해 알아보겠습니다.

액션은 스프라이트 생성과 동일하게 애니메이션을 생성합니다. 아래와 같이 생성할 때는 어떤 움직임으로 움직일 것인지 Action Type을 지정해줘야 합니다. Action Type에 따라 다양한 움직임을 지정할 수 있습니다. Action에 필요한 인자들을 입력해주면 액션 생성이 끝납니다.

auto action = (Action Type)::create((Arguments));

create 후 해당 스프라이트에 runAction으로 붙여주기만 하면 지정한 Action Type에 맞게 움직입니다.

> Example 1

현재 위치에서 2초동안 좌표 (100, 100)으로 catSprite가 이동하는 예시입니다.
 ```C++
Sprite* smithSprite = Sprite::create("smith.png");
this->addChild(catSprite);

auto action = MoveTo::create(2, Point(100, 100));
smithSprite->runAction(action);
 ```

###  　
Action에서 사용할 수 있는 기본 액션의 종류는 다음과 같습니다. 이외에도 다양한 Action이 있으니 원하는 Action Type을 골라쓰시면 됩니다.
### Position
MoveBy
MoveTo
JumpBy
JumpTo
EaseIn
EaseOut
EaseInOut
BezierBy
BezierTo
Place
### Scale
ScaleBy
ScaleTo
### Rotation
RotateBy
RotateTo
### Visibility
Show
Hide
Blink
ToggleVisibility
### Opacity
FadeIn
FadeOut
FadeTo
### Color
TintBy
TintTo
###  　
## Action Sequence
액션들을 순차적으로 실행할 수도 있습니다. Sequence를 이용하면 여러 개의 액션으로 묶을 수 있습니다.

auto sequenceAction = Sequence::create(action1, action2, action3, ..., NULL);

Sequence를 생성할 때 마지막 NULL은 모든 action이 끝나는 신호 정도라고 생각하시고 써주시면 됩니다.

auto sequenceAction = Sequence::create(cocos2d::Vector<cocos2d::FiniteTimeAction*>);

의 형태로도 사용할 수 있습니다.

> Example 2

smithSprite를 1초동안 (100, 100)으로 옮긴 뒤, 2초동안 (200, 200)으로 이동시키는 예시입니다.
 ```C++
auto action1 = MoveTo::create(1, Point(100, 100));
auto action2 = MoveTo::create(2, Point(200, 200));
auto sequenceAction = Sequence::create(action1, action2, NULL);
smithSprite->runAction(sequenceAction);
 ```
### 　
## Action DelayTime
앞서 배운 Sequence 사이에 DelayTime을 넣으면 시퀀스 중간에 대기할 수 있는 액션도 만들 수 있습니다.

> Example 3

smithSprite를 1초동안 (100, 100)으로 옮긴 뒤, 2.5초동안 멈췄다가 2초동안 한 바퀴 회전하는 예시입니다.
 ```C++
auto action1 = MoveTo::create(1, Point(100, 100));
auto delay = DelayTime::create(2.5f);
auto action2 = RotateTo::create(2, 360);
auto sequenceAction = Sequence::create(action1, delay, action2, NULL);
smithSprite->runAction(sequenceAction);
 ```
### 　
## Action Spawn
두 가지 액션을 동시에 실행할 수도 있습니다. 예를 들면 smithSprite가 이동하면서 회전할 수도 있겠죠? 그 때는 Spawn을 사용합니다.

> Example 4

smithSprite를 3초동안 (300, 300)으로 옮기면서 3초동안 한 바퀴 회전시키는 예시입니다.
 ```C++
auto action1 = MoveTo::create(3, Point(300, 300));
auto action2 = RotateTo::create(3, 360);
auto spawnAction = Spawn::create(action1, action2, NULL);
smithSprite->runAction(spawnAction);
 ```
### 　
## Action Repeat
다음은 같은 액션을 반복하는 방법입니다. 위에서 연습해본 Action, Sequence, Spawn을 모두 반복시킬 수 있습니다.

> Example 5

앞서 만든 Sequence를 5번 반복하는 예시입니다.
 ```C++
auto repeatAction = Repeat::create(sequenceAction, 5);
smithSprite->runAction(spawnAction);
 ```
계속(영원히?) 반복하게 만들고 싶다면 RepeatForever를 쓸 수 있습니다.
 ```C++
auto repeatForeverAction = RepeatForever::create(sequenceAction);
smithSprite->runAction(spawnAction);
 ```
### 　
## Action CallBack
콜백 함수는 말그대로 호출(Call)을 나중에(Back) 해주는 역할입니다. 콜백 함수는 따로 공부를 더 해야할 것 같구요, 여기서는 action이 끝나는 시점에 원하는 함수를 실행시켜주는 기능을 만들어 보겠습니다. 예를 들어, smithSprite를 옮긴 뒤에 노래가 나오게 하고 싶을 때 콜백 함수를 이용할 수 있습니다. 콜백 함수를 만들어서 앞에서 배운 Sequence에 넣으면 사용할 수 있습니다.

auto callBackAction = CallFunc::create(CC_CALL_BACK_0(GameLayer::Function, this));
의 형식으로 콜백 함수를 만들고 Sequence에 넣어주면 됩니다.

> Example 6

smithSprite를 2초동안 (100, 200)으로 이동한 뒤 GameLayer 클래스에 playBackgroundMusic이라는 함수를 호출하는 예시입니다.

```C++
auto action1 = MoveTo::create(2, Point(100, 200));
auto callBackAction = CallFunc::create(CC_CALL_BACK_0(GameLayer::playBackgroundMusic, this));
auto sequenceAction = Sequence::create(action1, callBackAction, NULL);
smithSprite->runAction(sequenceAction);
```
### 　

이상 Cocos2d-x에서 Action 기능을 사용하는 방법이었습니다.